## 1. 배경

프로젝트는 Java/Spring Boot 기반 중고거래 플랫폼이며, 운영 환경은 AWS 기반으로 구성했다.

* 애플리케이션은 Docker 컨테이너로 패키징했다.
* GitHub Actions를 통해 `main` 브랜치 머지 시 자동 배포되도록 구성했다.
* 운영 서버는 EC2에서 실행된다.
* 운영 데이터베이스는 AWS RDS MySQL을 사용한다.
* Redis는 ElastiCache를 사용한다.
* 운영 설정값은 AWS Parameter Store에서 주입한다.

배포 구조는 다음과 같다.

```text
main merge

↓

GitHub Actions CI/CD

↓

Docker Image Build

↓

ECR Push

↓

EC2 Docker Pull

↓

Container Restart

↓

Health Check
```

운영 배포 자체는 성공했고, `/actuator/health` 헬스체크도 통과했다.

---

## 2. 문제 상황

운영 배포 이후 Postman으로 실제 운영 API 테스트를 진행하던 중, 일부 API에서 `500 Internal Server Error`가 발생했다.

대표적으로 마이페이지 조회 API에서 문제가 발생했다.

```http
GET /api/mypage
Authorization: Bearer {accessToken}
```

응답은 다음과 같았다.

```json
{
  "success": false,
  "code": "INTERNAL_SERVER_ERROR",
  "message": "서버 내부 오류가 발생했습니다."
}
```

CloudWatch 로그를 확인하니 다음과 같은 오류가 발생하고 있었다.

```text
Table 'used_market.wishes' doesn't exist
```

`wishes` 테이블을 생성한 후 다시 테스트하자, 다음에는 다른 테이블 누락 오류가 발생했다.

```text
Table 'used_market.user_coupons' doesn't exist
```

즉, 애플리케이션은 정상적으로 배포되었지만 운영 RDS에 일부 도메인 테이블이 존재하지 않아 API 실행 시점에 오류가 발생하고 있었다.

---

## 3. 원인 분석

원인은 **운영 DB 스키마와 애플리케이션 Entity 구조가 일치하지 않은 것**이었다.

애플리케이션 코드는 다음과 같은 도메인 테이블이 존재한다고 가정하고 동작한다.

```text
members
products
product_images
wishes
coupons
user_coupons
search_logs
chat_rooms
chat_members
chat_messages
```

하지만 운영 RDS에는 초기 테스트 과정에서 생성된 일부 테이블만 존재했다.

```text
members
products
product_images
chat_rooms
chat_members
chat_messages
```

마이페이지 조회 API는 여러 도메인의 카운트 정보를 조회한다.

```text
판매 상품 수      → products
관심 상품 수      → wishes
채팅방 수         → chat_members / chat_rooms
보유 쿠폰 수      → user_coupons
```

따라서 `wishes`, `user_coupons` 같은 테이블이 없으면 마이페이지 조회 시 Hibernate가 SQL을 실행하는 순간 `Table doesn't exist` 오류가 발생한다.

핵심 문제는 다음과 같다.

```text
코드에는 Entity가 존재한다.

↓

운영 DB에는 해당 Entity에 대응하는 테이블이 없다.

↓

애플리케이션 기동은 성공할 수 있다.

↓

하지만 해당 테이블을 조회하는 API 호출 시점에 500 오류가 발생한다.
```

즉, 배포 성공과 운영 API 정상 동작은 별개의 문제였다.

---

## 4. 해결 방법

### 1차 응급 조치: 누락 테이블 확인

CloudWatch 로그에서 누락된 테이블명을 확인했다.

```text
Table 'used_market.wishes' doesn't exist
Table 'used_market.user_coupons' doesn't exist
```

이후 DBeaver로 운영 RDS에 접속해 현재 테이블 목록을 확인했다.

```sql
USE used_market;

SHOW TABLES;
```

초기에는 일부 테이블만 존재했고, `wishes`, `user_coupons`, `search_logs` 등이 누락되어 있었다.

---

### 2차 해결: `ddl-auto=update` 임시 적용

운영 DB에 누락된 테이블을 하나씩 수동 생성하는 방식은 가능하지만, 현재 Entity와 정확히 일치하는 컬럼과 제약조건을 사람이 직접 맞춰야 한다는 문제가 있었다.

따라서 튜터님 피드백에 따라 운영 프로파일의 Hibernate DDL 설정을 임시로 `update`로 변경했다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update
```

이 설정을 적용한 hotfix 브랜치를 생성하고 `main`에 머지하여 운영 배포를 다시 수행했다.

```text
hotfix/prod-ddl-auto-update

↓

main merge

↓

GitHub Actions CD

↓

EC2 재배포

↓

Hibernate가 Entity 기준으로 누락 테이블 생성
```

`ddl-auto=update`는 애플리케이션 실행 시 Entity와 DB 스키마를 비교하여 부족한 테이블이나 컬럼을 자동으로 추가한다.

이를 통해 운영 RDS에 누락되어 있던 테이블들이 생성되었다.

```text
wishes
user_coupons
search_logs
```

---

### 3차 안정화: `ddl-auto=validate` 복구

`ddl-auto=update`는 운영 환경에서 장기적으로 유지하기에 적절하지 않다.

이유는 다음과 같다.

* 애플리케이션 실행 시 운영 DB 스키마가 자동 변경된다.
* 어떤 DDL이 실행되었는지 명시적으로 추적하기 어렵다.
* 팀 단위 협업에서 DB 변경 이력이 코드 리뷰 대상에서 빠질 수 있다.
* 운영 환경에서는 DB 스키마 변경을 더 통제해야 한다.

따라서 누락 테이블 생성이 완료된 후 운영 프로파일 설정을 다시 `validate`로 변경했다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

`validate`는 DB 스키마를 자동 변경하지 않고, Entity와 DB 테이블/컬럼이 일치하는지만 검증한다.

```text
Entity와 DB 스키마 일치

↓

애플리케이션 정상 기동

Entity와 DB 스키마 불일치

↓

애플리케이션 기동 실패
```

다시 `main`에 머지하여 운영 배포를 수행했고, GitHub Actions의 `Build, Test, and Push Image`와 `Deploy to EC2`가 모두 성공했다.

---

## 5. 결과

운영 DB에는 현재 코드 기준 핵심 테이블이 모두 생성되었다.

```text
members
products
product_images
wishes
coupons
user_coupons
search_logs
chat_rooms
chat_members
chat_messages
```

이후 운영 API 테스트를 다시 진행했다.

```text
마이페이지 조회
상품 조회
검색 API
인기검색어 조회
쿠폰 조회
회원 정보 조회
```

기존에 발생하던 `Table doesn't exist` 오류는 사라졌고, 운영 환경에서 핵심 API가 정상 동작하는 것을 확인했다.

최종적으로 운영 환경의 DDL 설정은 다음 상태로 복구했다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
```

즉, 운영 DB 스키마를 Entity 기준으로 한 번 맞춘 뒤, 이후에는 자동 변경이 아니라 스키마 검증만 수행하도록 변경했다.

---

## 6. 배운 점

* 배포 성공은 운영 API 정상 동작을 보장하지 않는다.
* `/actuator/health`가 성공해도 실제 API에서 사용하는 테이블이 누락되어 있으면 런타임 오류가 발생할 수 있다.
* 운영 DB 스키마와 애플리케이션 Entity 구조는 반드시 일치해야 한다.
* `ddl-auto=update`는 누락 테이블을 빠르게 복구하는 임시 조치로 사용할 수 있지만, 운영 최종 설정으로 유지하면 위험하다.
* 운영 환경에서는 최종적으로 `ddl-auto=validate`를 사용해 스키마 불일치를 조기에 감지하는 것이 안전하다.
* 실무에서는 Flyway나 Liquibase 같은 DB 마이그레이션 도구를 사용해 DB 변경 이력을 명시적으로 관리하는 것이 정석이다.
* 운영 테스트에서는 헬스체크뿐만 아니라 실제 핵심 API를 호출하여 DB, Redis, 인증, 권한 흐름까지 검증해야 한다.

---

## 7. 개선 방향

이번 프로젝트에서는 제출 직전 운영 복구가 우선이었기 때문에 `ddl-auto=update`를 임시로 사용했다.

하지만 실무 또는 최종 프로젝트에서는 Flyway를 도입하는 것이 바람직하다.

개선 흐름은 다음과 같다.

```text
Entity 변경

↓

Migration SQL 작성

↓

PR 리뷰

↓

CI에서 테스트 DB에 migration 적용

↓

운영 배포 시 migration 실행

↓

ddl-auto=validate로 스키마 검증
```

예를 들어 테이블 생성 SQL을 다음과 같은 파일로 관리한다.

```text
src/main/resources/db/migration/V1__create_members_table.sql
src/main/resources/db/migration/V2__create_products_table.sql
src/main/resources/db/migration/V3__create_wishes_table.sql
src/main/resources/db/migration/V4__create_coupons_table.sql
```

Flyway는 `flyway_schema_history` 테이블을 통해 어떤 마이그레이션이 언제 실행되었는지 기록한다.

이를 통해 다음을 명확히 관리할 수 있다.

```text
누가
언제
어떤 DB 변경을
어떤 순서로
운영 환경에 반영했는지
```

따라서 향후 프로젝트에서는 `ddl-auto=update`에 의존하지 않고, Flyway 기반 DB 마이그레이션을 적용해 운영 DB 스키마 변경을 더 안전하게 관리할 계획이다.
