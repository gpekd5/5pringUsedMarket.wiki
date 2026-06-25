
## 1. 목적

검색 결과 캐시 기능을 구현하는 여러 방식을 비교하고, 각 방식이 실제 코드에서 어떤 흐름으로 동작하는지 이해한다.

비교 대상은 다음과 같다.

- 직접 Map 사용
- Spring Cache + Simple Cache
- Spring Cache + Caffeine

## 2. 직접 Map 사용

캐시 저장소와 조회/저장 로직을 개발자가 직접 구현하는 방식이다.

```java
private final Map<String, Object> cache = new ConcurrentHashMap<>();

public Object search(String keyword) {
    Object cached = cache.get(keyword);

    if (cached != null) {
        return cached;
    }

    Object result = repository.search(keyword);
    cache.put(keyword, result);

    return result;
}
```

```text
요청 → key 생성 → Map 조회 → 있으면 반환 → 없으면 DB 조회 → Map 저장 → 반환
```

## 3. Spring Cache + Simple Cache

Spring Cache 추상화를 사용하고, 기본 Map 기반 캐시를 사용하는 방식이다.

```java
@EnableCaching
@Configuration
public class CacheConfig {
}
```

```java
@Cacheable(cacheNames = "productSearch", key = "#keyword")
public Object search(String keyword) {
    return repository.search(keyword);
}
```

```text
요청 → @Cacheable → Spring이 캐시 조회 → 있으면 메서드 실행 생략 → 없으면 DB 조회 → 자동 저장
```

## 4. Spring Cache + Caffeine

Spring Cache 추상화는 그대로 사용하고, 실제 저장소를 Caffeine으로 교체하는 방식이다.

```java
@Bean
public CacheManager cacheManager() {
    CaffeineCacheManager manager = new CaffeineCacheManager("productSearch");

    manager.setCaffeine(
        Caffeine.newBuilder()
            .expireAfterWrite(Duration.ofMinutes(5))
            .maximumSize(500)
    );

    return manager;
}
```

```java
@Cacheable(cacheNames = "productSearch", key = "#keyword")
public Object search(String keyword) {
    return repository.search(keyword);
}
```

```text
요청 → @Cacheable → Spring이 캐시 조회 → Caffeine이 TTL/최대개수 관리 → 없으면 DB 조회 → 자동 저장
```

## 5. 핵심 차이

| 구분 | 직접 Map | Spring + Simple | Spring + Caffeine |
|---|---|---|---|
| 캐시 조회 | 직접 구현 | Spring 처리 | Spring 처리 |
| 캐시 저장 | 직접 구현 | Spring 처리 | Spring 처리 |
| TTL | 직접 구현 | 기본 없음 | 설정 가능 |
| 최대 개수 제한 | 직접 구현 | 기본 없음 | 설정 가능 |
| 코드 복잡도 | 높음 | 낮음 | 낮음 |
| 목적 | 원리 이해 | Spring Cache 학습 | 실제 적용 |
| 단점 | 관리 부담 큼 | 정책 제어 약함 | 로컬 캐시 한계 |

## 6. 정리

직접 Map 방식은 캐시 원리를 이해하기 좋지만, 실제 프로젝트에서는 TTL, 최대 크기, 삭제 정책을 직접 구현해야 해서 유지보수 부담이 크다.

Spring Cache + Simple Cache는 캐시 추상화를 이해하기 좋지만, 만료 시간과 최대 크기 제어가 약하다.

Spring Cache + Caffeine은 Spring Cache의 간결함을 유지하면서 TTL과 최대 크기 제한을 설정할 수 있어, 단일 서버 기반의 검색 캐시에 적합하다.