## 1. 배경

프로젝트는 JWT 기반 인증 방식을 사용하며 Access Token과 Refresh Token을 함께 발급한다.

* Access Token은 API 인증에 사용한다.
* Refresh Token은 Access Token 재발급에 사용한다.
* Refresh Token은 Redis Whitelist 방식으로 관리한다.

사용자가 로그아웃하면 더 이상 인증이 가능하지 않아야 하지만, JWT는 Stateless 방식이기 때문에 일반적인 세션 방식처럼 서버에서 즉시 로그아웃 처리가 불가능하다.

---

## 2. 문제 상황

JWT는 서버가 Access Token의 상태를 저장하지 않는다.

따라서 로그아웃을 수행하더라도 이미 발급된 Access Token은 만료 전까지 계속 사용할 수 있다.

```text
1. 로그인
2. Access Token 발급
3. 로그아웃
4. Access Token 보관
5. Access Token 만료 전까지 API 호출 가능
```

이는 사용자가 로그아웃했다고 생각하더라도 탈취된 Access Token이 남아 있다면 계속 인증이 가능하다는 문제가 있다.

---

## 3. 원인 분석

JWT의 가장 큰 특징은 Stateless이다.

```text
서버는 Access Token을 저장하지 않는다.

↓

로그아웃해도 기존 Access Token의 상태를 변경할 수 없다.
```

즉, 서버는 요청으로 전달된 Access Token이

* 정상 토큰인지
* 로그아웃된 토큰인지

구분할 수 없다.

---

## 4. 해결 방법

### Access Token Blacklist 적용

로그아웃 시 Access Token을 Redis Blacklist에 저장하도록 변경했다.

```text
blacklist:access-token:{accessToken}
```

Value는 로그아웃 여부를 나타내는 문자열을 저장했다.

```text
logout
```

TTL은 Access Token의 전체 만료 시간이 아니라 로그아웃 시점 기준 남은 만료 시간을 사용했다.

```java
long remainingExpirationMillis =
        jwtUtil.getRemainingExpirationMillis(accessToken);

accessTokenBlacklistRepository.save(
        accessToken,
        remainingExpirationMillis
);
```

인증 필터에서는 API 요청마다 Blacklist를 조회하도록 구현했다.

```java
if (accessTokenBlacklistRepository.exists(token)) {
    throw new CustomException(ErrorCode.BLACKLIST_TOKEN);
}
```

### Refresh Token 삭제

로그아웃 시 Refresh Token도 Redis에서 삭제했다.

```java
refreshTokenRedisRepository.deleteByMemberId(memberId);
```

이를 통해 로그아웃 이후 Access Token 재발급도 차단했다.

---

## 5. 결과

로그아웃 시

```text
Access Token
↓

Redis Blacklist 저장

Refresh Token

↓

Redis Whitelist 삭제
```

이 함께 수행된다.

따라서

```text
로그아웃된 Access Token
↓

BLACKLIST_TOKEN

로그아웃된 Refresh Token

↓

INVALID_REFRESH_TOKEN
```

으로 인증이 차단된다.

---

## 6. 배운 점

* JWT는 Stateless이므로 로그아웃을 위해 별도의 저장소가 필요하다.
* Access Token은 Blacklist 방식으로 관리하면 즉시 무효화가 가능하다.
* Refresh Token을 함께 삭제하면 Access Token 재발급도 차단할 수 있다.
* Blacklist TTL은 Access Token의 남은 만료 시간으로 설정해야 Redis 메모리를 효율적으로 사용할 수 있다.
