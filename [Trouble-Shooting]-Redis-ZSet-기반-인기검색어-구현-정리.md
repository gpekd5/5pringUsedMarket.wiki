## 1. 배경

* 이번 프로젝트는 중고거래 사이트와 유사한 상품 거래 서비스를 구현하는 프로젝트이다.

* 내가 맡은 기능은 **상품 검색, 검색어 기록, 인기검색어, 캐싱, 관심상품**이다.

* 이 중 인기검색어 기능은 사용자가 많이 검색한 키워드를 순위로 보여주는 기능이다.

* 인기검색어는 단순히 검색어 목록을 저장하는 기능이 아니라, 검색어가 얼마나 자주 검색되었는지를 기준으로 순위를 계산해야 한다.

* 예를 들어 여러 사용자가 아래처럼 검색했다고 가정해보자.

```text
맥북 10회
아이폰 7회
자전거 3회
```

* 그러면 인기검색어 Top 10은 검색 횟수가 많은 순서대로 제공된다.

```text
1. 맥북
2. 아이폰
3. 자전거
```

* 즉 인기검색어 기능의 핵심은 다음과 같다.

```text
검색어가 입력될 때마다 해당 키워드의 검색 횟수를 증가시킨다.
조회할 때는 검색 횟수가 높은 순서대로 상위 N개를 가져온다.
```

* 이번 프로젝트에서는 상품 검색 API를 호출할 때 keyword가 존재하면 인기검색어 집계 대상으로 사용할 수 있다.

```text
GET /api/v1/products/search?keyword=맥북
```

* 이 요청이 들어오면 `맥북`이라는 키워드의 검색 횟수를 1 증가시킨다.

* 다만 이번 프로젝트에서는 다음 정책을 적용했다.

```text
상품 검색
→ 로그인 / 비로그인 모두 가능

검색어 기록
→ 로그인 사용자의 keyword 검색만 저장

인기검색어 집계
→ 로그인 사용자의 keyword 검색만 반영
```

---

## 2. 문제 상황

* 인기검색어를 구현할 때 처음에는 검색 로그 테이블인 `search_logs`를 그대로 집계하면 된다고 생각할 수 있다.

* 예를 들어 다음과 같은 SQL로 인기검색어를 조회할 수 있다.

```sql
SELECT keyword, COUNT(*)
FROM search_logs
GROUP BY keyword
ORDER BY COUNT(*) DESC
LIMIT 10;
```

* 이 방식은 구현이 단순하고, 기존 검색 로그 테이블을 그대로 사용할 수 있다는 장점이 있다.

* 하지만 검색 로그가 계속 쌓이면 문제가 생길 수 있다.

| 문제점 | 영향 |
| --- | --- |
| 검색 로그 증가 | `search_logs` 데이터가 많아질수록 집계 대상이 커짐 |
| GROUP BY 비용 증가 | 인기검색어 조회 시 매번 keyword별 집계가 필요함 |
| DB 부하 증가 | 인기검색어 조회가 자주 발생하면 DB에 부담이 커짐 |
| 실시간 랭킹 처리 불편 | 검색이 발생할 때마다 빠르게 순위에 반영하기 어려움 |
| 캐싱 전략 필요 | DB 집계 결과를 캐싱하지 않으면 반복 조회 비용이 큼 |

* 특히 인기검색어는 여러 사용자가 자주 조회할 수 있는 데이터이다.

* 그런데 매번 DB에서 전체 검색 로그를 기준으로 `GROUP BY`, `COUNT`, `ORDER BY`를 수행하면 검색 로그가 많아질수록 성능 부담이 커질 수 있다.

> 따라서 인기검색어처럼 검색 횟수 기반 랭킹을 빠르게 증가시키고 조회해야 하는 기능에는 DB 집계만 사용하는 방식보다 랭킹 자료구조에 적합한 저장소를 사용하는 것이 더 적합하다고 판단했다.

---

## 3. 해결 방법 검토

* 인기검색어 기능을 구현하기 위해 다음 방법들을 검토했다.

* 핵심 기준은 다음과 같았다.

  * 검색어별 검색 횟수를 빠르게 증가시킬 수 있는가?
  * 인기검색어 Top 10을 빠르게 조회할 수 있는가?
  * 검색 로그가 많아져도 DB 부하를 줄일 수 있는가?
  * 이후 일별, 주간, 실시간 인기검색어로 확장하기 쉬운가?
  * 구현 복잡도가 현재 프로젝트 규모에 적절한가?

| 방법 | 설명 | 장점 | 단점 | 판단 |
| --- | --- | --- | --- | --- |
| DB 검색 로그 집계 | `search_logs`에서 `GROUP BY keyword`, `COUNT(*)`로 집계 | 구현이 쉽다. 검색 로그를 그대로 사용할 수 있다. 데이터가 DB에 남아 안정적이다. | 검색 로그가 많아질수록 집계 쿼리가 느려질 수 있다. 인기검색어 조회가 자주 발생하면 DB 부하가 커질 수 있다. | 초기에는 가능하지만 확장성 부족 |
| 별도 집계 테이블 사용 | `popular_keywords` 같은 테이블을 만들어 검색어별 count를 누적 | 매번 전체 검색 로그를 집계하지 않아도 된다. DB만으로 구현 가능하다. | 검색 로그와 집계 테이블의 정합성을 신경 써야 한다. 동시에 같은 키워드가 검색될 때 count 증가 처리에 주의해야 한다. | 가능하지만 동시성 고려 필요 |
| DB 집계 + Cache | DB에서 집계한 결과를 Cache에 저장 | 반복 조회 시 DB 부하를 줄일 수 있다. 일정 시간 동안 빠르게 조회 가능하다. | 실시간 반영이 어렵다. 캐시 만료 시간과 갱신 정책이 필요하다. | 실시간성 부족 |
| Redis ZSet | Redis Sorted Set에 검색어를 member로, 검색 횟수를 score로 저장 | 검색 횟수 증가가 빠르다. Top N 조회가 빠르다. 랭킹 데이터에 적합하다. DB 부하를 줄일 수 있다. | Redis 설정이 필요하다. Redis 데이터 유지 정책을 고민해야 한다. | 선택 |

---

## 4. Redis Sorted Set, ZSet이란?

* Redis ZSet은 Sorted Set의 줄임말이다.

* 일반 Set은 중복되지 않는 값만 저장하지만, ZSet은 값마다 score를 함께 저장한다.

```text
member: 맥북    score: 10
member: 아이폰  score: 7
member: 자전거  score: 3
```

* 인기검색어에 대입하면 다음과 같다.

```text
검색어 keyword
→ ZSet member

검색 횟수 count
→ ZSet score
```

* 즉 `맥북`이라는 검색어가 검색될 때마다 `맥북` member의 score를 1씩 증가시키면 된다.

```text
맥북 검색
→ 맥북 score + 1
```

* Redis 명령어로는 `ZINCRBY`를 사용할 수 있다.

```redis
ZINCRBY popular:keywords 1 "맥북"
```

* 이 명령어의 의미는 다음과 같다.

```text
popular:keywords라는 ZSet에서
"맥북"이라는 member의 score를 1 증가시킨다.
```

* 인기검색어 Top 10을 조회할 때는 score가 높은 순서로 가져오면 된다.

```redis
ZREVRANGE popular:keywords 0 9 WITHSCORES
```

* 이 명령어의 의미는 다음과 같다.

```text
popular:keywords에서
score가 높은 순서대로
0번부터 9번까지 조회한다.
즉 Top 10을 조회한다.
```

---

## 5. Redis ZSet이 인기검색어에 적합한 이유

* 인기검색어는 결국 “검색 횟수 기반 랭킹”이다.

```text
검색어별 점수를 증가시킨다.
점수가 높은 순서대로 조회한다.
```

* Redis ZSet은 이 구조와 잘 맞는다.

```text
ZSet member
→ 검색어

ZSet score
→ 검색 횟수

ZINCRBY
→ 검색 횟수 증가

ZREVRANGE
→ 상위 인기검색어 조회
```

* DB로 구현하면 인기검색어 조회 시 매번 아래와 같은 집계 쿼리가 필요할 수 있다.

```sql
SELECT keyword, COUNT(*)
FROM search_logs
GROUP BY keyword
ORDER BY COUNT(*) DESC
LIMIT 10;
```

* 검색 로그가 적을 때는 문제가 없지만, 검색 로그가 많아지고 인기검색어 조회가 자주 발생하면 DB 부하가 커질 수 있다.

* 반면 Redis ZSet을 사용하면 검색 시점에 score를 증가시키고, 조회 시점에는 이미 score 기준으로 관리되는 데이터에서 Top 10만 가져오면 된다.

```text
검색 시점
→ Redis ZSet score + 1

조회 시점
→ Redis ZSet에서 score 높은 순서로 Top 10 조회
```

* 즉 인기검색어처럼 “증가”와 “랭킹 조회”가 핵심인 기능에는 Redis ZSet이 적합하다.

---

## 6. 이번 프로젝트에서는 어떤 방식을 선택했나?

* 이번 프로젝트에서는 인기검색어 구현 방식으로 Redis ZSet을 선택했다.

* 이유는 인기검색어 기능의 특징이 Redis ZSet과 잘 맞기 때문이다.

| 인기검색어 요구사항 | Redis ZSet 적용 방식 |
| --- | --- |
| 검색어별 검색 횟수 관리 | keyword를 member로 저장 |
| 검색 횟수 증가 | score를 1 증가 |
| 검색 횟수 기준 정렬 | score 기준 정렬 |
| Top 10 조회 | `reverseRangeWithScores` 사용 |
| DB 집계 부하 감소 | Redis에서 랭킹 조회 |

* 이번 프로젝트에서는 다음 Redis key를 사용했다.

```text
popular:keywords
```

* 검색어가 들어오면 다음 흐름으로 처리한다.

```text
로그인 사용자가 keyword로 상품 검색
→ 검색어 trim 처리
→ search_logs에 검색 기록 저장
→ Redis ZSet에서 keyword score 증가
```

* Java 코드에서는 `StringRedisTemplate`을 사용했다.

```java
stringRedisTemplate.opsForZSet()
        .incrementScore("popular:keywords", trimmedKeyword, 1);
```

* 인기검색어 조회 시에는 score가 높은 순서로 최대 10개를 조회한다.

```java
stringRedisTemplate.opsForZSet()
        .reverseRangeWithScores("popular:keywords", 0, 9);
```

* 처음에는 `RedisTemplate<Object, Object>` 사용도 가능했지만, Redis key와 value가 IntelliJ Redis 화면에서 깨져 보일 수 있었다.

* 인기검색어는 문자열 key와 문자열 keyword만 다루기 때문에 `StringRedisTemplate`을 사용하는 것이 더 적합하다고 판단했다.

---

## 7. 이번 프로젝트의 인기검색어 정책

* 이번 프로젝트에서는 인기검색어 정책을 다음과 같이 정했다.

| 정책 | 내용 |
| --- | --- |
| 집계 대상 | 로그인 사용자가 검색한 keyword |
| 집계 제외 | 비로그인 사용자 검색어, keyword가 없거나 공백인 경우 |
| 검색어 처리 | 앞뒤 공백 trim 처리 |
| 중복 검색 | 동일 사용자가 같은 키워드를 여러 번 검색해도 각각 카운트 |
| 집계 기간 | 전체 기간 기준 |
| 조회 개수 | Top 10 고정 |
| 저장소 | Redis ZSet |

* 상품 검색 자체는 로그인/비로그인 사용자 모두 사용할 수 있다.

* 하지만 검색어 기록과 인기검색어 집계는 로그인 사용자의 keyword 검색에 한해서만 수행한다.

```text
비로그인 사용자 검색
→ 상품 검색 가능
→ search_logs 저장 안 함
→ Redis 인기검색어 집계 안 함

로그인 사용자 검색 + keyword 있음
→ 상품 검색 가능
→ search_logs 저장
→ Redis ZSet score 증가

로그인 사용자 검색 + keyword 없음
→ 상품 검색 가능
→ search_logs 저장 안 함
→ Redis 인기검색어 집계 안 함
```

* 같은 사용자가 `맥북`을 3번 검색하면 `맥북`의 score는 3 증가한다.

```text
맥북 검색 1회 → score 1
맥북 검색 2회 → score 2
맥북 검색 3회 → score 3
```

* 이 방식은 검색 행위 자체를 기준으로 인기검색어를 집계하는 방식이다.

---

## 8. 적용 결과

* Redis ZSet을 사용하면서 검색어별 검색 횟수를 score로 관리할 수 있었다.

* 로그인 사용자가 keyword로 검색할 때마다 해당 keyword의 score를 1 증가시키도록 구현했다.

* 인기검색어 조회 API에서는 Redis ZSet에서 score가 높은 순서대로 Top 10을 조회하도록 구현했다.

* 또한 `StringRedisTemplate`을 사용하여 Redis key와 member가 문자열로 저장되도록 처리했다.

* 이를 통해 다음과 같은 효과를 얻을 수 있었다.

| 구분 | 적용 전 예상 문제 | 적용 후 |
| --- | --- | --- |
| 검색어 count 증가 | DB 집계 또는 별도 테이블 update 필요 | Redis ZSet score 증가로 처리 |
| 인기검색어 조회 | 매번 DB `GROUP BY`, `COUNT`, `ORDER BY` 필요 | Redis ZSet에서 Top 10 조회 |
| DB 부하 | 검색 로그 증가 시 집계 부하 증가 가능 | 인기검색어 조회는 Redis가 담당 |
| 랭킹 처리 | 직접 정렬 쿼리 필요 | score 기준 정렬 구조 활용 |
| Redis 확인 | Object 직렬화 시 key가 깨져 보일 수 있음 | StringRedisTemplate으로 문자열 key 유지 |
| 확장성 | 기간별 랭킹 구현 시 별도 구조 필요 | key 분리로 일별/주간/실시간 확장 가능 |

---

## 9. 개선점 및 추가 고려 사항

* Redis ZSet을 사용한다고 해서 모든 정합성 문제가 자동으로 해결되는 것은 아니다.

* 현재 구조에서는 `search_logs` 저장과 Redis ZSet score 증가가 하나의 강한 트랜잭션으로 묶이지 않는다.

* 하지만 인기검색어는 결제, 재고, 쿠폰 발급처럼 반드시 정확해야 하는 핵심 데이터가 아니라 보조 집계 데이터이다.

* 따라서 이번 프로젝트에서는 약간의 집계 오차를 허용하는 방식으로 구현했다.

```text
DB 저장 성공
Redis score 증가 실패
→ 최근 검색어는 남지만 인기검색어 count가 1 덜 증가할 수 있음

DB 저장 실패
Redis score 증가 성공
→ 인기검색어 count가 1 더 증가할 수 있음
```

* 현재 프로젝트 규모에서는 이 정도 오차를 허용할 수 있다고 판단했다.

* 추후 정확한 통계가 필요해지면 다음 방식으로 보완할 수 있다.

| 개선 방향 | 설명 |
| --- | --- |
| search_logs 기준 재집계 | DB 검색 로그를 기준으로 Redis ZSet을 다시 생성 |
| 기간별 Redis key 분리 | 일별, 주간, 전체 인기검색어 key를 따로 관리 |
| TTL 적용 | 실시간 인기검색어 구현 시 시간 단위 key에 TTL 적용 |
| 이벤트 기반 처리 | DB 트랜잭션 커밋 이후 Redis score 증가 처리 |
| 배치 작업 | 일정 주기로 인기검색어 데이터를 재계산 |

* 기간별 인기검색어가 필요해지면 Redis key를 다음처럼 나눌 수 있다.

```text
popular:keywords:daily:20260625
popular:keywords:weekly:2026-W26
popular:keywords:all
```

* 실시간 인기검색어를 구현하고 싶다면 시간 단위 key와 TTL을 함께 사용할 수 있다.

```text
popular:keywords:realtime:2026062514
```

---

## 10. 전체 흐름

* 이번 프로젝트에서 인기검색어 기능의 전체 흐름은 다음과 같다.

```text
상품 검색 API 호출
→ 로그인 사용자 여부 확인
→ keyword 존재 여부 확인
→ keyword trim 처리
→ search_logs DB 저장
→ Redis ZSet score 증가
→ 인기검색어 조회 API 호출
→ Redis ZSet에서 Top 10 조회
```

* 역할을 나누면 다음과 같다.

```text
SearchLog DB
→ 로그인 사용자의 검색 기록 저장
→ 최근 검색어 조회/삭제에 사용

Redis ZSet
→ 로그인 사용자 검색어 기반 인기검색어 랭킹 관리
→ Top 10 빠른 조회에 사용
```

* 즉 DB는 검색 기록을 안정적으로 남기는 역할을 하고, Redis는 인기검색어 랭킹을 빠르게 관리하는 역할을 한다.

---

## 11. 정리

* 인기검색어는 서비스 전체에서 많이 검색된 키워드를 순위로 보여주는 기능이다.

* 구현의 핵심은 검색 시점에 검색어별 count를 증가시키고, 조회 시점에 count가 높은 순서대로 Top N을 가져오는 것이다.

* DB 검색 로그를 직접 집계하는 방식은 구현이 단순하지만, 데이터가 많아지고 인기검색어 조회가 자주 발생하면 DB 부하가 커질 수 있다.

* Redis ZSet은 member와 score를 함께 저장하는 자료구조이고, 검색어 랭킹 데이터와 잘 맞는다.

* 이번 프로젝트에서는 keyword를 ZSet member로, 검색 횟수를 score로 관리했다.

* 검색어가 입력될 때는 `ZINCRBY`에 해당하는 `incrementScore`로 score를 증가시켰고, 인기검색어 조회 시에는 `ZREVRANGE`에 해당하는 `reverseRangeWithScores`로 Top 10을 조회했다.

* 상품 검색 자체는 로그인/비로그인 사용자 모두 가능하지만, 검색어 저장과 인기검색어 집계는 로그인 사용자의 keyword 검색만 대상으로 했다.

* 결론적으로 이번 인기검색어 기능에서는 검색 횟수 기반 랭킹이라는 특성 때문에 DB 집계 방식보다 Redis ZSet이 더 적합했고, DB 부하를 줄이면서 Top 10 조회를 빠르게 처리할 수 있었다.