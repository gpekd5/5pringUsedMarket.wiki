## 1. 배경

프로젝트는 JWT 기반 인증 방식을 사용하며, Access Token과 Refresh Token을 함께 발급한다.

* Access Token은 API 인증에 사용한다.
* Refresh Token은 Access Token 재발급에 사용한다.
* Refresh Token은 Redis Whitelist 방식으로 관리한다.
* 로그아웃 시에는 Redis에 저장된 Refresh Token을 삭제하고, 아직 만료되지 않은 Access Token은 Redis Blacklist에 저장한다.
* Refresh Token 재발급 시에는 기존 Refresh Token을 폐기하고 새로운 Refresh Token으로 교체하는 Rotation 전략을 적용했다.

---

## 2. 문제 상황

JWT는 Stateless 방식이기 때문에 서버가 발급한 Access Token의 상태를 저장하지 않는다.

따라서 사용자가 로그아웃하더라도 Access Token이 아직 만료되지 않았다면, 해당 토큰으로 API 요청을 계속 수행할 수 있다.

```text
1. 로그인
2. Access Token, Refresh Token 발급
3. 로그아웃
4. 클라이언트가 Access Token을 계속 보관
5. Access Token 만료 전까지 인증 API 요청 가능
```

또한 Refresh Token Rotation 구현 과정에서도 문제가 발생할 수 있었다.

기존 재발급 흐름은 다음과 같았다.

```text
1. Redis에서 저장된 Refresh Token 조회
2. 요청 Refresh Token과 비교
3. 같으면 새 Access Token, Refresh Token 발급
4. Redis에 새 Refresh Token 저장
```

코드 형태는 다음과 같았다.

```java
String savedToken = redis.get(key);

if (!savedToken.equals(requestToken)) {
    throw new CustomException(ErrorCode.INVALID_REFRESH_TOKEN);
}

redis.set(key, newRefreshToken, ttl);
```

단일 요청에서는 정상적으로 동작했지만, 동일한 Refresh Token으로 거의 동시에 두 개의 재발급 요청이 들어오면 Race Condition이 발생할 수 있었다.

```text
Redis 저장값 : old-refresh-token

요청 A : old-refresh-token
요청 B : old-refresh-token
```

실행 순서는 다음과 같이 진행될 수 있다.

```text
A : Redis 조회 → old-refresh-token 확인
B : Redis 조회 → old-refresh-token 확인

A : 비교 성공
B : 비교 성공

A : new-refresh-token-A 저장
B : new-refresh-token-B 저장
```

결과적으로 하나의 Refresh Token으로 두 번의 재발급이 모두 성공할 수 있었다.

Rotation의 목적은 하나의 Refresh Token이 단 한 번만 사용되도록 보장하는 것이다.

하지만 위와 같은 상황에서는 하나의 Refresh Token으로 서로 다른 두 개의 새로운 Refresh Token이 발급될 수 있으며, Rotation 정책이 깨지게 된다.

---

## 3. 원인 분석

첫 번째 문제는 JWT의 Stateless 특성에서 발생했다.

```text
Access Token은 서버가 상태를 저장하지 않는다.

따라서 로그아웃 이후에도 Access Token이 만료되지 않았다면
서버는 해당 토큰이 로그아웃된 토큰인지 알 수 없다.
```

Refresh Token 문제의 원인은 조회, 비교, 저장이 각각 독립된 Redis 명령으로 수행된다는 점이었다.

```text
GET

↓

Java 비교

↓

SET
```

GET 이후 SET이 수행되기 전까지 다른 요청도 동일한 Refresh Token을 조회할 수 있다.

즉,

```text
조회 → 비교 → 저장
```

이 하나의 원자적인 작업(Atomic Operation)이 아니기 때문에 Race Condition이 발생한다.

결과적으로 Refresh Token Rotation의 핵심 정책인

> **"Refresh Token은 한 번 재발급에 성공하면 즉시 폐기되어야 한다."**

를 보장할 수 없었다.

---

## 4. 해결 방법

### Access Token Blacklist 적용

로그아웃 시 요청에 사용된 Access Token을 Redis Blacklist에 저장하도록 구현했다.

```text
blacklist:access-token:{accessToken}
```

Value는 로그아웃 상태를 나타내는 문자열을 저장했다.

```text
logout
```

TTL은 Access Token의 전체 만료 시간이 아니라, 로그아웃 시점 기준 남은 만료 시간으로 설정했다.

```text
Access Token 남은 만료 시간
=
Access Token 만료 시각 - 현재 시각
```

이를 통해 Access Token이 원래 만료되는 시점 이후에는 Redis Blacklist 데이터도 자동으로 제거된다.

```java
long remainingExpirationMillis =
        jwtUtil.getRemainingExpirationMillis(accessToken);

accessTokenBlacklistRepository.save(
        accessToken,
        remainingExpirationMillis
);
```

인증 필터에서는 API 요청마다 Access Token이 Blacklist에 존재하는지 확인하도록 구현했다.

```java
if (accessTokenBlacklistRepository.exists(token)) {
    throw new CustomException(ErrorCode.BLACKLIST_TOKEN);
}
```

---

### Refresh Token Whitelist 삭제

로그아웃 시 Redis에 저장된 Refresh Token도 함께 삭제하도록 구현했다.

```text
refresh-token:{memberId}
```

이를 통해 로그아웃 이후 Refresh Token을 이용한 Access Token 재발급을 차단했다.

```java
refreshTokenRedisRepository.deleteByMemberId(memberId);
```

---

### Refresh Token Rotation 원자성 보장

Refresh Token 재발급 시 Redis Lua Script를 이용하여 비교와 교체를 하나의 원자적인 연산으로 수행하도록 변경했다.

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
    redis.call('SET', KEYS[1], ARGV[2], 'PX', ARGV[3])
    return 1
end
return 0
```

Redis는 단일 스레드 기반으로 명령을 순차적으로 처리한다.

Lua Script 역시 하나의 명령으로 실행되므로 스크립트가 실행되는 동안 다른 Redis 명령이 중간에 끼어들 수 없다.

이를 Repository의 `rotateIfMatches()` 메서드로 구현했다.

```java
public boolean rotateIfMatches(
        Long memberId,
        String expectedRefreshToken,
        String newRefreshToken,
        long ttlMillis
)
```

동작 방식은 다음과 같다.

```text
1. 저장된 Refresh Token 조회
2. 요청 Refresh Token과 비교
3. 일치하면 새 Refresh Token 저장
4. TTL 갱신
5. 성공 여부 반환
```

조회와 저장이 하나의 원자적인 작업으로 수행되므로 Race Condition이 발생하지 않는다.

---

## 5. 결과

로그아웃 시 다음 두 가지 작업이 함께 수행된다.

```text
1. Access Token → Redis Blacklist 저장
2. Refresh Token → Redis Whitelist에서 삭제
```

따라서 로그아웃 이후에는 다음 요청들이 차단된다.

```text
로그아웃된 Access Token으로 API 요청
→ BLACKLIST_TOKEN

로그아웃 후 Refresh Token으로 재발급 요청
→ INVALID_REFRESH_TOKEN
```

Refresh Token 재발급 과정에서도 동시에 여러 요청이 들어오는 경우 하나의 요청만 성공한다.

```text
Redis 저장값 : old-refresh-token

A
Lua Script 실행
→ 비교 성공
→ new-refresh-token-A 저장
→ 성공

B
Lua Script 실행
→ 저장된 값이 이미 변경됨
→ 비교 실패
→ 재발급 실패
```

이를 통해 다음과 같은 효과를 얻었다.

* 로그아웃 후 Access Token 즉시 무효화
* 로그아웃 후 Refresh Token 재발급 차단
* 동일 Refresh Token 재사용 방지
* 동시 재발급 요청에서도 하나의 요청만 성공
* Refresh Token Rotation 정책 보장
* 새 Refresh Token 발급 시 TTL도 함께 갱신

---

## 6. 배운 점

* JWT는 Stateless 방식이기 때문에 로그아웃을 서버에서 완전히 처리하려면 별도의 저장소가 필요하다.
* Access Token은 Blacklist 방식으로, Refresh Token은 Whitelist 방식으로 관리하면 각 토큰의 목적에 맞는 무효화 전략을 적용할 수 있다.
* Access Token Blacklist의 TTL은 고정 시간이 아니라 Access Token의 남은 만료 시간으로 설정해야 Redis 데이터를 불필요하게 오래 보관하지 않는다.
* Refresh Token Rotation은 단순히 새로운 토큰을 발급하는 기능이 아니라, 기존 Refresh Token의 재사용을 방지하는 보안 전략이다.
* 조회, 비교, 저장처럼 여러 단계로 나뉜 작업은 동시 요청 환경에서 Race Condition이 발생할 수 있다.
* Race Condition은 멀티 스레드뿐 아니라 Redis처럼 단일 스레드 기반 시스템에서도 여러 명령(GET → 비교 → SET)으로 작업을 나누면 발생할 수 있다.
* Redis Lua Script를 사용하면 여러 Redis 명령을 하나의 원자적인 작업으로 실행하여 Race Condition을 해결할 수 있다.
