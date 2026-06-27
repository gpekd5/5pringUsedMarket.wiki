# 향후 개선사항 - DB Image Key와 S3 Object 정합성 보장

## 1. 배경

프로젝트는 Private S3 Bucket 정책을 적용하여 상품 이미지를 관리한다.

이미지 업로드 시 S3 Object의 Public URL을 저장하지 않고, S3 Object Key(`imageKey`)만 DB에 저장한다.

상품 조회 시에는 저장된 `imageKey`를 기반으로 Presigned URL을 생성하여 일정 시간 동안만 이미지를 조회할 수 있도록 구현하였다.

```text
이미지 업로드

↓

S3 Object 저장

↓

imageKey DB 저장

↓

상품 조회

↓

Presigned URL 생성
```

---

## 2. 개선이 필요한 상황

테스트 과정에서 S3에 저장된 이미지를 직접 삭제한 후 상품 상세 조회를 수행하였다.

DB에는 `imageKey`가 그대로 남아 있었기 때문에 상품 조회 API는 정상적으로 Presigned URL을 생성하였다.

```text
상품 조회

↓

imageKey 조회

↓

Presigned URL 생성
```

하지만 실제 S3에는 해당 Object가 존재하지 않아 생성된 URL로 접근하면 이미지를 조회할 수 없었다.

즉,

```text
DB

↓

imageKey 존재

S3

↓

Object 삭제
```

와 같은 데이터 불일치 상황이 발생할 수 있음을 확인하였다.

---

## 3. 원인 분석

현재 Presigned URL은 DB에 저장된 `imageKey`만을 기반으로 생성한다.

```text
imageKey 존재

↓

Presigned URL 생성
```

Presigned URL 생성 과정에서는 S3 Object의 실제 존재 여부를 확인하지 않는다.

따라서

```text
DB에는 imageKey 존재

S3에는 Object 없음
```

인 경우에도 Presigned URL은 정상적으로 생성된다.

하지만 사용자가 해당 URL에 접근하면 S3에서는 이미 삭제된 Object이므로 이미지 조회가 실패한다.

---

## 4. 개선 방향

상품 삭제 또는 이미지 삭제 기능을 구현할 때 DB와 S3를 함께 관리하도록 개선할 수 있다.

현재

```text
DB imageKey 삭제

또는

S3 Object 삭제
```

가 각각 수행될 가능성이 있다.

향후에는 하나의 트랜잭션 흐름에서

```text
상품 이미지 삭제

↓

S3 Object 삭제

↓

product_images 데이터 삭제
```

순으로 처리하여 DB와 S3의 상태를 항상 일치시키는 정책을 적용할 수 있다.

또한 예외 상황으로 인해 두 저장소의 데이터가 불일치하는 경우를 대비하여, 주기적으로 사용되지 않는 S3 Object 또는 DB에만 남아 있는 `imageKey`를 정리하는 배치 작업도 고려할 수 있다.

---

## 5. 기대 효과

DB와 S3의 데이터 정합성을 유지할 수 있다.

```text
DB imageKey 존재

↓

S3 Object 존재
```

를 항상 보장함으로써

* 삭제된 이미지를 조회하는 문제를 방지할 수 있다.
* 불필요한 S3 저장 공간을 줄일 수 있다.
* DB와 S3 간 데이터 불일치 가능성을 최소화할 수 있다.
* 장기적인 운영 및 유지보수성을 향상시킬 수 있다.

---

## 6. 배운 점

* Presigned URL은 `imageKey`를 기반으로 생성되며, S3 Object의 존재 여부까지 보장하지는 않는다.
* DB와 외부 스토리지(S3)는 서로 독립적인 저장소이므로 데이터 정합성을 별도로 관리해야 한다.
* 이미지 삭제 기능에서는 DB와 S3를 함께 처리하는 정책이 필요하다.
* 외부 스토리지를 사용하는 서비스에서는 데이터 정합성 또한 중요한 설계 요소임을 확인할 수 있었다.
