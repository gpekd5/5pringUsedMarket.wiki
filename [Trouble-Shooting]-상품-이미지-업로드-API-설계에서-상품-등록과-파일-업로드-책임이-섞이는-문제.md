## 1. 배경

상품 등록 기능에서는 상품 정보와 함께 상품 이미지를 저장해야 한다.

이미지는 AWS S3에 저장하고, DB에는 이미지 파일 자체가 아니라 S3 객체를 식별할 수 있는 이미지 키 또는 URL을 저장해야 한다.

이때 상품 등록 API에서 이미지 파일까지 함께 받을지, 이미지 업로드 API를 분리할지 설계 판단이 필요했다.

---

## 2. 문제 상황

처음에는 상품 등록 API에서 상품 정보와 이미지 파일을 함께 받는 구조를 고려했다.

```text
POST /products

multipart/form-data
- title
- price
- description
- imageFiles
````

이 방식은 클라이언트 입장에서 직관적이다.

하지만 상품 등록 API가 다음 책임을 모두 가지게 된다.

```text
상품 정보 검증
상품 저장
이미지 파일 검증
Multipart 요청 처리
S3 업로드
상품 이미지 DB 저장
```

그 결과 ProductService가 상품 도메인 로직뿐 아니라 이미지 업로드와 S3 저장 방식까지 알아야 하는 문제가 생긴다.

또한 Presigned URL을 사용하지 않고 서버가 직접 이미지를 받는 구조에서는 모든 이미지 파일이 애플리케이션 서버를 거쳐야 한다.

```text
Client
  ↓
Spring Server
  ↓
S3
```

이 경우 서버는 이미지 파일을 직접 받고, 파싱하고, 검증하고, 다시 S3로 업로드해야 한다.

즉, 상품 등록 요청이 많아지거나 이미지 파일 크기가 커질수록 애플리케이션 서버의 네트워크 트래픽, CPU, 메모리 사용량이 증가한다.

---

## 3. 원인 분석

상품 등록과 이미지 업로드는 변경 이유가 다르다.

```text
상품 등록
→ 상품명, 가격, 설명, 카테고리, 판매 상태 등 비즈니스 데이터 처리

이미지 업로드
→ 파일 검증, 객체 키 생성, S3 저장, Presigned URL 관리
```

두 책임을 하나의 API와 서비스에 넣으면 다음 문제가 발생한다.

* ProductService가 S3 구현에 의존한다.
* 상품 저장 실패와 이미지 업로드 실패를 함께 처리해야 한다.
* DB 트랜잭션과 S3 업로드 작업을 하나의 원자적 작업처럼 다루기 어렵다.
* 이미지 업로드 정책이 바뀌면 상품 등록 코드도 함께 변경된다.
* 이미지 파일이 서버를 거치기 때문에 서버 트래픽과 리소스 사용량이 증가한다.
* 향후 Presigned URL 방식으로 전환하기 어렵다.

특히 S3 업로드는 DB 트랜잭션에 포함되지 않는다.

따라서 상품 저장은 실패했는데 S3 업로드는 성공하거나, 반대로 S3 업로드는 실패했는데 상품 저장 로직 일부가 진행되는 상황을 별도로 처리해야 한다.

---

## 4. 해결 방법

### 이미지 업로드 API와 상품 등록 API 분리

이미지 업로드를 먼저 수행하고, 반환된 이미지 키를 상품 등록 API에 전달하는 구조로 설계했다.

```text
1. 이미지 업로드 API 호출

POST /images

↓

imageKey 반환
```

```text
2. 상품 등록 API 호출

POST /products

{
  "title": "상품명",
  "price": 10000,
  "description": "상품 설명",
  "imageKeys": [
    "products/uuid-1.jpg",
    "products/uuid-2.jpg"
  ]
}
```

이 구조에서는 ImageUploadController가 파일 업로드 책임을 담당하고, ProductService는 전달받은 이미지 키를 상품 이미지 정보로 저장하는 책임만 가진다.

```text
ImageUploadController
→ 이미지 파일 검증
→ S3 업로드
→ imageKey 반환

ProductController / ProductService
→ 상품 정보 검증
→ 상품 저장
→ imageKey 기반 상품 이미지 저장
```

또한 이 구조는 향후 Presigned URL 방식으로 확장하기 쉽다.

Presigned URL을 적용하면 서버는 이미지 파일을 직접 받지 않고 업로드 가능한 URL만 발급한다.

```text
Client
  ↓
Spring Server
  ↓
Presigned URL 발급

Client
  ↓
S3 직접 업로드
```

이 경우 실제 이미지 파일은 클라이언트가 S3로 직접 업로드하므로, 애플리케이션 서버가 이미지 파일 트래픽을 직접 부담하지 않아도 된다.

---

## 5. 결과

상품 등록과 이미지 업로드의 책임이 분리되었다.

```text
이미지 업로드 책임
→ ImageUploadController / ImageUploadService

상품 등록 책임
→ ProductController / ProductService
```

그 결과 ProductService가 S3 업로드 구현을 직접 알 필요가 없어졌다.

상품 등록 API는 이미지 파일 자체가 아니라 이미 업로드된 이미지 키만 전달받아 저장한다.

```text
상품 등록 API
→ imageFiles 받지 않음
→ imageKeys만 받음
```

또한 Private S3 + Presigned URL 전략으로 확장할 수 있는 구조가 되었다.

```text
기존 구조
Client → Spring Server → S3

확장 가능 구조
Client → Spring Server에서 Presigned URL 발급
Client → S3 직접 업로드
Client → 상품 등록 시 imageKey 전달
```

다만 이미지 업로드 후 상품 등록을 하지 않으면 S3에 고아 이미지가 남을 수 있다.

이 문제는 다음 방식으로 보완할 수 있다.

* 일정 시간이 지난 미사용 이미지를 삭제하는 배치 작업
* 업로드 직후 이미지를 TEMP 상태로 관리하고 상품 등록 시 USED 상태로 변경
* S3 Lifecycle 정책으로 임시 경로 이미지를 자동 삭제

이번 프로젝트에서는 구현 복잡도를 고려하여 이미지 업로드 API와 상품 등록 API를 분리하고, 고아 이미지 정리는 추후 개선 사항으로 남긴다.

---

## 6. 배운 점

* API 설계에서는 단순히 요청 횟수를 줄이는 것보다 책임 분리와 유지보수성이 중요하다.
* 상품 등록과 이미지 업로드는 변경 이유가 다르므로 분리하는 것이 좋다.
* S3 업로드는 DB 트랜잭션으로 롤백되지 않기 때문에 상품 저장과 한 흐름에 묶을 때 주의해야 한다.
* 서버가 이미지를 직접 받으면 Multipart 처리, 파일 검증, S3 재업로드까지 담당해야 하므로 서버 트래픽과 리소스 사용량이 증가한다.
* Presigned URL 구조를 사용하면 서버는 업로드 URL만 발급하고 클라이언트가 S3에 직접 업로드하므로 서버 부하를 줄일 수 있다.
* 이미지 업로드 API를 분리하면 Private S3와 Presigned URL 구조로 확장하기 쉽다.
* 고아 이미지 문제는 API 분리 방식의 단점이므로 배치, 상태값, Lifecycle 정책 등으로 별도 관리해야 한다.

```
```
