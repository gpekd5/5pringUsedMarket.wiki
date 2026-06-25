## 1. 배경

* JWT 인증 방식에서는 Access Token이 만료되면 Refresh Token을 이용해 새로운 Access Token과 Refresh Token을 발급하는 Rotation 전략을 사용했다.
* Rotation의 핵심은 **재발급에 성공한 기존 Refresh Token을 즉시 폐기하고 새로운 Refresh Token으로 교체하는 것**이다.
* Refresh Token은 Redis Whitelist 방식으로 관리하며, 재발급 시 Redis에 저장된 토큰을 새 토큰으로 교체하도록 구현했다.

---

## 2. 문제 상황

기존 구현은 다음과 같은 순서로 동작했다.

```text
1. Redis에서 저장된 Refresh Token 조회
2. 요청 Refresh Token과 비교
3. 같으면 새 Refresh Token 발급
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

단일 요청에서는 정상적으로 동작했지만, 같은 Refresh Token으로 거의 동시에 두 개의 재발급 요청이 들어오면 문제가 발생할 수 있었다.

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

결과적으로 하나의 Refresh Token으로 두 번의 재발급이 모두 성공하게 된다.

---

## 3. 원인 분석

문제의 원인은 조회, 비교, 저장이 각각 독립된 Redis 명령으로 수행된다는 점이었다.

```text
GET

↓

Java 비교

↓

SET
```

조회가 끝난 이후 저장하기 전까지 다른 요청이 동일한 Refresh Token을 조회할 수 있기 때문에 Race Condition이 발생한다.

즉, Rotation의 핵심 정책인

> **"Refresh Token은 한 번 재발급에 성공하면 즉시 폐기되어야 한다."**

를 보장하지 못했다.

---

## 4. 해결 방법

Redis Lua Script를 이용해 **비교와 교체를 하나의 원자 연산(Atomic Operation)** 으로 수행하도록 변경했다.

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
    redis.call('SET', KEYS[1], ARGV[2], 'PX', ARGV[3])
    return 1
end
return 0
```

Lua Script는 Redis 내부에서 하나의 명령처럼 실행되므로, 스크립트가 실행되는 동안 다른 Redis 명령이 중간에 끼어들 수 없다.

이를 Repository에 `rotateIfMatches()` 메서드로 구현했다.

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
1. Redis에서 저장된 Refresh Token 조회
2. 요청 Refresh Token과 비교
3. 같으면 새 Refresh Token으로 교체
4. TTL을 새 Refresh Token 기준으로 갱신
5. 성공 여부 반환
```

---

## 5. 결과

동시에 두 개의 재발급 요청이 들어오는 경우에도 하나의 요청만 성공한다.

```text
Redis 저장값 : old-refresh-token

A 실행
GET → old-refresh-token
비교 성공
SET(new-refresh-token-A)
성공

B 실행
GET → new-refresh-token-A
비교 실패
재발급 실패
```

이를 통해 다음과 같은 효과를 얻었다.

* 동일 Refresh Token 재사용 방지
* 동시 재발급 요청에서도 하나의 요청만 성공
* Refresh Token Rotation 정책 보장
* 새 Refresh Token 발급 시 TTL도 함께 갱신

---

## 6. 배운 점

* 여러 단계의 작업이라도 중간에 다른 요청이 끼어들 수 있다면 Race Condition이 발생할 수 있다.
* Redis Lua Script는 락을 사용하는 방식이 아니라, **여러 Redis 명령을 하나의 원자적인 명령처럼 실행**하여 이러한 문제를 해결한다.
* Refresh Token Rotation은 단순히 새 토큰을 발급하는 기능이 아니라, **기존 Refresh Token의 재사용을 방지하는 보안 전략**이라는 점을 다시 확인할 수 있었다.
