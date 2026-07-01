## 1. 배경

상품 등록 기능에서는 상품 이미지 업로드가 필요하다.

초기 구현에서는 강의 흐름을 참고하여 서버가 `MultipartFile`을 직접 받아 S3에 업로드하는 구조를 사용했다.

```text
Client
  ↓ multipart/form-data
Spring Server
  ↓ S3Client.putObject()
Private S3
```

그리고 DB에는 S3 Public URL이나 Presigned URL을 저장하지 않고, S3 객체를 식별할 수 있는 `imageKey`만 저장했다.

상품 조회 시에는 저장된 `imageKey`를 기반으로 서버가 Presigned GET URL을 생성해 클라이언트에 반환했다.

```text
DB
→ imageKey 저장

상품 조회
→ imageKey 조회
→ Presigned GET URL 생성
→ imageUrls / thumbnailUrl 반환
```

이 구조는 Private S3 접근 제어 측면에서는 의미가 있었다.

하지만 업로드 자체는 여전히 서버를 거치고 있었기 때문에, Presigned URL의 장점 중 하나인 **서버 트래픽과 부하 감소**는 충분히 활용하지 못했다.

---

## 2. 문제 상황

기존 이미지 업로드 API는 다음과 같은 구조였다.

```text
POST /api/images

multipart/form-data
- file: MultipartFile
```

서버는 이미지를 직접 받은 뒤 S3에 업로드했다.

```text
Client
  ↓
Spring Server
  ↓
S3
```

이 방식은 구현이 단순하고 서버에서 파일 검증을 수행할 수 있다는 장점이 있다.

하지만 다음 문제가 있었다.

```text
1. 이미지 파일이 반드시 애플리케이션 서버를 거친다.
2. 이미지 크기가 커질수록 서버 네트워크 트래픽이 증가한다.
3. 동시 업로드가 많아지면 서버 메모리와 I/O 부담이 커진다.
4. 서버는 상품 도메인과 별개로 파일 업로드 트래픽까지 감당해야 한다.
5. Presigned URL을 조회에만 사용하므로 업로드 최적화 장점을 활용하지 못한다.
```

또한 튜터 피드백 과정에서 `Content-Type` 검증만으로는 안전하지 않다는 점도 확인했다.

기존 검증은 다음과 같았다.

```text
- 빈 파일 거부
- 파일 크기 제한
- Content-Type 허용 목록 검증
- 확장자 허용 목록 검증
```

하지만 `Content-Type`은 클라이언트가 전달하는 HTTP Header 값이고, 확장자 역시 파일명을 바꾸면 조작할 수 있다.

```text
malware.exe
→ malware.png

Content-Type
→ image/png
```

즉, 서버 직접 업로드 방식에서는 `ImageIO`, `Tika` 같은 방식으로 실제 파일 내용 검증을 추가할 수 있지만, 서버 부하 감소 측면에서는 여전히 한계가 있었다.

---

## 3. 원인 분석

Presigned URL은 크게 두 가지 방식으로 사용할 수 있다.

```text
Presigned GET URL
→ Private S3 객체를 일정 시간 동안 조회할 수 있게 하는 URL

Presigned PUT URL
→ 클라이언트가 일정 시간 동안 S3에 직접 업로드할 수 있게 하는 URL
```

기존 프로젝트는 Presigned URL을 **조회용 GET URL**로만 사용했다.

```text
상품 조회
→ 서버가 imageKey로 Presigned GET URL 생성
→ 클라이언트가 해당 URL로 S3 이미지 조회
```

이 방식은 Private Bucket을 유지하면서 이미지를 보여줄 수 있다는 장점이 있다.

하지만 업로드는 여전히 다음 구조였다.

```text
Client
  ↓ 이미지 파일
Spring Server
  ↓ 이미지 파일
S3
```

따라서 Presigned URL의 업로드 측면 장점은 활용하지 못했다.

Presigned PUT URL을 사용하면 서버가 이미지 파일을 직접 받지 않고, 업로드 가능한 서명 URL만 발급한다.

```text
Client
  ↓ 업로드 URL 발급 요청
Spring Server
  ↓ uploadUrl + imageKey 반환

Client
  ↓ PUT uploadUrl
S3
```

즉, 서버는 파일 바이트를 직접 처리하지 않고, S3 업로드 권한이 담긴 임시 URL만 발급한다.

이렇게 하면 서버의 네트워크 트래픽과 파일 처리 부담을 줄일 수 있다.

다만 Presigned PUT 방식에는 새로운 한계도 있다.

```text
서버가 파일을 직접 받지 않음
→ ImageIO.read() 같은 즉시 파일 내용 검증 불가
→ Content-Type, 확장자, fileSize는 발급 요청 단계에서만 검증 가능
→ 실제 파일 내용 검증은 Lambda, 배치, S3 Event 기반 후처리 구조가 필요
```

---

## 4. 해결 방법

### 업로드 방식을 Presigned PUT URL 방식으로 변경

기존 Multipart 업로드 API를 제거하고, 업로드용 Presigned URL을 발급하는 API로 변경한다.

기존 구조:

```text
POST /api/images
Content-Type: multipart/form-data

file: MultipartFile
```

변경 구조:

```text
POST /api/images/presigned-url
Content-Type: application/json
```

요청 예시:

```json
{
  "fileName": "shoes.png",
  "contentType": "image/png",
  "fileSize": 123456
}
```

응답 예시:

```json
{
  "success": true,
  "message": "이미지 업로드 URL이 발급되었습니다.",
  "data": {
    "imageKey": "products/11111111-1111-1111-1111-111111111111.png",
    "uploadUrl": "https://bucket-name.s3.ap-northeast-2.amazonaws.com/products/11111111-1111-1111-1111-111111111111.png?X-Amz-Signature=..."
  }
}
```

클라이언트 또는 Postman은 응답받은 `uploadUrl`로 S3에 직접 PUT 요청을 보낸다.

```text
PUT {uploadUrl}
Content-Type: image/png
Body: binary image file
```

이후 상품 등록 API에는 기존처럼 `imageKey`만 전달한다.

```json
{
  "title": "운동화",
  "price": 30000,
  "description": "상태 좋은 운동화입니다.",
  "category": "FASHION",
  "imageKeys": [
    "products/11111111-1111-1111-1111-111111111111.png"
  ]
}
```

상품 조회 시에는 기존 구조를 유지한다.

```text
DB imageKey 조회
→ 서버가 Presigned GET URL 생성
→ imageUrls / thumbnailUrl 반환
```

즉, 변경 후 전체 흐름은 다음과 같다.

```text
1. 클라이언트가 서버에 업로드용 Presigned PUT URL 요청
2. 서버가 fileName, contentType, fileSize 검증
3. 서버가 UUID 기반 imageKey 생성
4. 서버가 imageKey와 uploadUrl 반환
5. 클라이언트가 uploadUrl로 S3에 직접 PUT 업로드
6. 클라이언트가 상품 등록 시 imageKey 전달
7. 서버는 imageKey 형식 검증 후 DB에 저장
8. 상품 조회 시 imageKey를 Presigned GET URL로 변환해 반환
```

---

## 5. 적용한 검증 정책

Presigned PUT 방식에서는 서버가 파일 바이트를 직접 보지 않는다.

따라서 이번 단계에서는 서버가 확인 가능한 메타데이터 중심으로 검증한다.

```text
- fileName null 또는 blank 거부
- contentType null 또는 blank 거부
- fileSize 0 이하 거부
- fileSize 최대 크기 초과 거부
- 허용 Content-Type만 허용
- 허용 확장자만 허용
- UUID 기반 imageKey 생성
- 상품 등록/수정 시 imageKey 정규식 검증
```

허용 타입은 안정성을 위해 다음으로 제한한다.

```text
Content-Type:
- image/jpeg
- image/png

Extension:
- jpg
- jpeg
- png
```

`webp`는 Java 기본 이미지 검증과 도구별 처리 차이가 있어 이번 범위에서는 제외한다.

상품 등록/수정 시에는 클라이언트가 전달한 `imageKey`를 그대로 신뢰하지 않고, 서버가 생성한 형식만 허용한다.

```text
허용:
products/{uuid}.jpg
products/{uuid}.jpeg
products/{uuid}.png

거부:
https://bucket.s3.../products/uuid.png
profiles/uuid.png
products/not-uuid.png
products/uuid.webp
blank
null
```

---

## 6. 결과

이미지 업로드 방식이 서버 경유 Multipart 방식에서 Presigned PUT URL 방식으로 변경된다.

기존 구조:

```text
Client
  ↓ 이미지 파일
Spring Server
  ↓ 이미지 파일
S3
```

변경 구조:

```text
Client
  ↓ Presigned URL 요청
Spring Server
  ↓ uploadUrl + imageKey 반환

Client
  ↓ 이미지 파일 직접 PUT
S3
```

그 결과 애플리케이션 서버는 이미지 파일 자체를 직접 받지 않는다.

서버는 다음 책임만 가진다.

```text
- 업로드 요청 메타데이터 검증
- UUID 기반 imageKey 생성
- Presigned PUT URL 발급
- 상품 등록 시 imageKey 형식 검증
- 상품 조회 시 Presigned GET URL 생성
```

ProductService는 여전히 S3 업로드 구현을 직접 알 필요가 없다.

상품 등록 API는 기존과 동일하게 이미지 파일이 아니라 `imageKeys`만 받는다.

```text
상품 등록 API
→ imageFiles 받지 않음
→ imageKeys만 받음
```

DB에도 Public URL이나 Presigned URL이 아니라 안정적인 S3 Object Key만 저장한다.

```text
product_images.image_key
→ products/{uuid}.png
```

Presigned URL은 만료 시간이 있는 임시 URL이므로 DB에 저장하지 않고, 조회 시점마다 새로 생성한다.

---

## 7. 남은 한계

Presigned PUT 방식은 서버 부하를 줄이는 장점이 있지만, 파일 검증 측면에서는 한계가 있다.

서버가 이미지 파일을 직접 받지 않기 때문에 다음 검증을 즉시 수행하기 어렵다.

```text
- 실제 파일 시그니처 검증
- 실제 MIME Type 검증
- 악성 파일 여부 검사
- ImageIO.read() 기반 이미지 파싱 검증
```

현재 서버가 검증하는 `contentType`, `extension`, `fileSize`는 모두 Presigned URL 발급 요청 단계에서 받은 값이다.

따라서 클라이언트가 다음처럼 속일 가능성은 남아 있다.

```text
fileName: image.png
contentType: image/png

실제 업로드 파일:
이미지가 아닌 파일
```

이 문제는 Presigned PUT 구조 자체의 한계라기보다는, **직접 업로드 방식에서 파일 검증을 후처리로 분리해야 하는 문제**다.

---

## 8. 향후 개선 방향

실무적으로는 임시 업로드 경로와 후처리 검증 파이프라인을 도입할 수 있다.

개선 구조:

```text
1. 서버가 temp/products/{uuid}.png 형태의 임시 imageKey 발급
2. 클라이언트가 Presigned PUT URL로 S3 temp 경로에 직접 업로드
3. S3 Event 또는 일정 주기 Lambda가 temp 경로 객체 검사
4. 파일 시그니처, 실제 MIME Type, 파일 크기, 악성 파일 여부 검사
5. 검증 성공 시 products/{uuid}.png 최종 경로로 이동
6. 검증 실패 시 객체 삭제
7. 상품 등록/수정 API는 검증 완료된 최종 imageKey만 허용
```

또는 `image_uploads` 테이블을 둘 수 있다.

```text
image_uploads
- id
- member_id
- image_key
- status: PENDING / APPROVED / REJECTED
- expires_at
- created_at
```

이 구조를 사용하면 다음이 가능하다.

```text
- 업로드 요청자와 imageKey 소유권 검증
- 업로드 완료 여부 확인
- 검증 완료된 이미지만 상품 등록 허용
- 일정 시간 지난 PENDING 이미지 정리
- 실패한 업로드 또는 고아 이미지 삭제
```

이번 프로젝트에서는 구현 복잡도와 마감 일정을 고려하여 Lambda 검증 파이프라인과 `image_uploads` 테이블은 구현하지 않고, 향후 개선 방향으로 남긴다.

---

## 9. 배운 점

* Presigned URL은 조회용 GET뿐 아니라 업로드용 PUT으로도 사용할 수 있다.
* Presigned GET URL은 Private S3 객체를 안전하게 조회하기 위한 방식이다.
* Presigned PUT URL은 클라이언트가 S3에 직접 업로드하게 하여 서버 트래픽과 부하를 줄이는 방식이다.
* 조회에만 Presigned URL을 사용하는 것도 Private S3 접근 제어 측면에서는 의미가 있지만, 업로드 최적화 장점까지 활용하려면 Presigned PUT 구조가 필요하다.
* 서버 경유 Multipart 업로드는 파일 검증이 쉽지만, 이미지 파일 트래픽이 서버를 거친다는 단점이 있다.
* Presigned PUT 업로드는 서버 부하를 줄이지만, 서버가 파일 바이트를 직접 보지 못하므로 실제 파일 내용 검증은 후처리 구조가 필요하다.
* `Content-Type`과 확장자는 클라이언트가 조작할 수 있으므로 완전한 보안 검증으로 보기 어렵다.
* 실무적으로는 `temp` 경로 업로드 후 Lambda, S3 Event, 배치 등을 통해 검증하고, 정상 파일만 최종 경로로 이동시키는 구조가 더 안전하다.
* DB에는 만료 시간이 있는 Presigned URL이 아니라 안정적인 S3 Object Key만 저장하는 것이 적절하다.
* 상품 등록과 이미지 업로드를 분리하면 ProductService가 S3 업로드 구현에 직접 의존하지 않아 유지보수성이 좋아진다.
