## 1. 배경

* 이번 프로젝트는 중고거래 사이트와 유사한 상품 거래 서비스를 구현하는 프로젝트이다.

* 내가 맡은 기능은 **상품 검색, 검색어 기록, 인기검색어, 캐싱, 관심상품**이다.

* 이 중 상품 검색 기능은 사용자가 원하는 상품을 빠르게 찾을 수 있도록 하는 핵심 기능이다.

* 상품 검색은 단순히 상품명을 기준으로만 조회하는 기능이 아니라, 다음과 같은 다양한 조건을 함께 처리해야 한다.

  | 검색 조건 | 설명                       |
  | ----- | ------------------------ |
  | 키워드   | 상품명 또는 상품 설명에 포함된 단어로 검색 |
  | 카테고리  | 상품 카테고리별 필터링             |
  | 판매 상태 | 판매중, 예약중, 판매완료 상태별 필터링   |
  | 정렬 조건 | 최신순, 가격 낮은순, 가격 높은순 등    |
  | 페이징   | 검색 결과를 페이지 단위로 조회        |

* 예를 들어 사용자는 다음과 같은 요청을 보낼 수 있다.

```text
GET /api/v1/products/search?keyword=자전거&category=SPORTS&status=ON_SALE&sort=LATEST&page=0&size=10
```

* 하지만 실제 검색 요청에서는 모든 조건이 항상 들어오지 않는다.

  | 요청 형태         | 예시                            |
  | ------------- | ----------------------------- |
  | 키워드만 검색       | `keyword=자전거`                 |
  | 카테고리만 검색      | `category=SPORTS`             |
  | 키워드 + 카테고리 검색 | `keyword=자전거&category=SPORTS` |
  | 키워드 + 상태 검색   | `keyword=아이폰&status=ON_SALE`  |
  | 조건 없이 전체 조회   | `page=0&size=10`              |
  | 정렬 조건만 변경     | `sort=PRICE_ASC`              |

> 이처럼 상품 검색은 요청에 따라 검색 조건이 달라지는 **동적 검색 기능**이다.

---

## 2. 문제 상황

* 상품 검색 기능을 구현할 때 처음에는 Spring Data JPA의 기본 Repository 메서드만으로도 가능할 것이라고 생각했다.

* 예를 들어 상품명 검색은 다음처럼 구현할 수 있다.

```java
Page<Product> findByTitleContaining(String keyword, Pageable pageable);
```

* 카테고리 검색도 가능하다.

```java
Page<Product> findByCategory(ProductCategory category, Pageable pageable);
```

* 판매 상태 검색도 가능하다.

```java
Page<Product> findByStatus(ProductStatus status, Pageable pageable);
```

* 하지만 검색 조건이 조합되기 시작하면 문제가 생긴다.

```java
Page<Product> findByTitleContainingAndCategory(
        String keyword,
        ProductCategory category,
        Pageable pageable
);

Page<Product> findByTitleContainingAndStatus(
        String keyword,
        ProductStatus status,
        Pageable pageable
);

Page<Product> findByCategoryAndStatus(
        ProductCategory category,
        ProductStatus status,
        Pageable pageable
);

Page<Product> findByTitleContainingAndCategoryAndStatus(
        String keyword,
        ProductCategory category,
        ProductStatus status,
        Pageable pageable
);
```

* 조건이 추가될수록 Repository 메서드가 계속 늘어난다.

* 또한 정렬 조건까지 함께 고려하면 메서드 이름은 더 길어지고, 조건 조합도 복잡해진다.

  | 문제점               | 영향                            |
  | ----------------- | ----------------------------- |
  | Repository 메서드 증가 | 검색 조건 조합마다 메서드를 추가해야 함        |
  | 메서드명 복잡도 증가       | 메서드 이름이 길어지고 가독성이 떨어짐         |
  | 조건 추가에 취약         | 새로운 검색 조건이 추가될 때 수정 범위가 커짐    |
  | 정렬 조건 처리 불편       | 요청 값에 따른 동적 정렬 처리가 어려움        |
  | 유지보수 어려움          | 검색 조건이 늘어날수록 Repository가 복잡해짐 |

> 따라서 상품 검색처럼 조건이 선택적으로 조합되는 기능에서는 일반적인 JPA 메서드 네이밍 방식만으로 구현하는 데 한계가 있다고 판단했다.

---

## 3. 해결 방법 검토

* 상품 검색의 동적 조건을 처리하기 위해 다음 방법들을 검토했다.

* 핵심 기준은 다음과 같았다.

  * 검색 조건을 동적으로 조합할 수 있는가?
  * 검색 조건이 추가되어도 코드 수정 범위가 작게 유지되는가?
  * 정렬, 페이징, DTO 조회, count 쿼리 분리를 함께 처리하기 쉬운가?
  * v1, v2, v3 검색 API에서 동일한 검색 로직을 재사용할 수 있는가?

| 방법                      | 설명              | 장점                     | 단점                   | 판단    |
| ----------------------- | --------------- | ---------------------- | -------------------- | ----- |
| Spring Data JPA 메서드 네이밍 | 메서드 이름으로 쿼리 생성  | 단순 조회에 편리함             | 조건 조합이 늘어나면 메서드가 증가  | 부적합   |
| JPQL                    | 문자열 기반 직접 쿼리 작성 | 하나의 쿼리로 조건 처리 가능       | 조건이 많아질수록 가독성 저하     | 한계 있음 |
| Specification           | 조건 객체를 조합하는 방식  | 동적 조건 처리 가능            | 코드가 장황해질 수 있음        | 대안 가능 |
| Native Query            | SQL 직접 작성       | 복잡한 SQL 작성 가능          | DB 종속성 증가, 타입 안정성 부족 | 불필요   |
| QueryDSL                | 타입 안전한 동적 쿼리 작성 | 조건 분리, 재사용, DTO 조회에 유리 | 설정 필요                | 선택    |

---

## 4. 일반 JPA와 QueryDSL의 차이

### 4-1. 일반 JPA 메서드 네이밍 방식

* Spring Data JPA의 메서드 네이밍 방식은 단순 조건 조회에는 매우 편리하다.

```java
Page<Product> findByTitleContaining(String keyword, Pageable pageable);
```

* 하지만 조건이 여러 개이고, 각 조건이 선택적으로 들어오는 경우에는 모든 조합에 대한 메서드를 만들기 어렵다.

```java
findByTitleContainingAndCategoryAndStatus(...)
```

* 검색 조건이 하나만 추가되어도 기존 메서드 조합이 늘어날 수 있다.

* 즉, 일반 JPA 메서드 네이밍 방식은 **정적인 조건 조회**에는 적합하지만, 이번 상품 검색처럼 조건이 유동적인 경우에는 유지보수성이 떨어질 수 있다.

---

### 4-2. JPQL 방식

* JPQL을 사용하면 하나의 쿼리 안에서 null 체크를 통해 동적 조건처럼 처리할 수 있다.

```java
@Query("""
    select p
    from Product p
    where (:keyword is null or p.title like concat('%', :keyword, '%'))
      and (:category is null or p.category = :category)
      and (:status is null or p.status = :status)
""")
Page<Product> searchProducts(
        String keyword,
        ProductCategory category,
        ProductStatus status,
        Pageable pageable
);
```

* 이 방식은 Repository 메서드 수를 줄일 수 있다.

* 하지만 조건이 많아질수록 `:param is null or ...` 형태의 조건이 계속 늘어난다.

* 또한 정렬 조건을 동적으로 처리하거나, DTO 직접 조회, count 쿼리 분리까지 함께 고려하면 JPQL 문자열이 길어지고 가독성이 떨어진다.

---

### 4-3. QueryDSL 방식

* QueryDSL은 자바 코드로 쿼리를 작성하면서도 타입 안정성을 제공한다.

* 각 조건을 메서드로 분리할 수 있고, 요청 값이 없는 조건은 제외할 수 있다.

```java
private BooleanExpression categoryEq(ProductCategory category) {
    if (category == null) {
        return null;
    }

    return product.category.eq(category);
}
```

* QueryDSL의 `where()` 절은 `null` 조건을 무시할 수 있다.

```java
.where(
    keywordContains(condition.getKeyword()),
    categoryEq(condition.getCategory()),
    statusEq(condition.getStatus())
)
```

* 따라서 요청에 포함된 조건만 자연스럽게 쿼리에 반영할 수 있다.

> 이번 상품 검색처럼 조건이 여러 개이고, 요청에 따라 조건이 선택적으로 적용되는 경우에는 QueryDSL 방식이 더 적합하다고 판단했다.

---

## 5. QueryDSL로 동적 쿼리를 해결하는 방법

* QueryDSL에서 동적 쿼리를 처리하는 대표적인 방식은 두 가지가 있다.

  | 방식                | 설명                              |
  | ----------------- | ------------------------------- |
  | BooleanExpression | 조건을 메서드 단위로 분리하고 `where()`에서 조합 |
  | BooleanBuilder    | 하나의 Builder 객체에 조건을 순차적으로 추가    |

---

## 6. BooleanExpression 방식

* `BooleanExpression` 방식은 조건 하나하나를 메서드로 분리하는 방식이다.

* 예를 들어 키워드 검색 조건은 다음처럼 작성할 수 있다.

```java
private BooleanExpression keywordContains(String keyword) {
    if (!StringUtils.hasText(keyword)) {
        return null;
    }

    return product.title.contains(keyword)
            .or(product.description.contains(keyword));
}
```

* 카테고리 조건도 별도 메서드로 분리한다.

```java
private BooleanExpression categoryEq(ProductCategory category) {
    if (category == null) {
        return null;
    }

    return product.category.eq(category);
}
```

* 판매 상태 조건도 분리할 수 있다.

```java
private BooleanExpression statusEq(ProductStatus status) {
    if (status == null) {
        return null;
    }

    return product.status.eq(status);
}
```

* 그리고 `where()` 절에서 필요한 조건을 조합한다.

```java
List<ProductSearchResponse> content = queryFactory
        .select(new QProductSearchResponse(
                product.id,
                product.title,
                product.price,
                product.category,
                product.status,
                product.createdAt
        ))
        .from(product)
        .where(
                keywordContains(condition.getKeyword()),
                categoryEq(condition.getCategory()),
                statusEq(condition.getStatus())
        )
        .offset(pageable.getOffset())
        .limit(pageable.getPageSize())
        .orderBy(getOrderSpecifier(condition.getSort()))
        .fetch();
```

* `where()` 절은 `null` 조건을 무시하므로, 값이 없는 검색 조건은 자동으로 제외된다.

### BooleanExpression 방식의 장점

| 장점        | 설명                            |
| --------- | ----------------------------- |
| 가독성       | 조건이 메서드 단위로 분리되어 읽기 쉬움        |
| 재사용성      | 같은 조건 메서드를 다른 쿼리에서도 재사용 가능    |
| 유지보수성     | 조건 추가/수정 시 해당 메서드만 수정 가능      |
| 테스트 용이성   | 조건별로 분리되어 검증하기 쉬움             |
| 검색 버전 재사용 | v1, v2, v3에서 동일한 검색 조건 재사용 가능 |

### BooleanExpression 방식의 단점

| 단점             | 설명                             |
| -------------- | ------------------------------ |
| 메서드 수 증가       | 조건별 메서드가 늘어날 수 있음              |
| 복잡한 조건 조립에는 불편 | 반복문이나 조건 누적이 많은 경우 다소 불편할 수 있음 |

---

## 7. BooleanBuilder 방식

* `BooleanBuilder`는 하나의 Builder 객체에 조건을 순차적으로 추가하는 방식이다.

```java
BooleanBuilder builder = new BooleanBuilder();

if (StringUtils.hasText(condition.getKeyword())) {
    builder.and(
        product.title.contains(condition.getKeyword())
                .or(product.description.contains(condition.getKeyword()))
    );
}

if (condition.getCategory() != null) {
    builder.and(product.category.eq(condition.getCategory()));
}

if (condition.getStatus() != null) {
    builder.and(product.status.eq(condition.getStatus()));
}
```

* 그리고 `where()` 절에 builder를 전달한다.

```java
.where(builder)
```

### BooleanBuilder 방식의 장점

| 장점            | 설명                             |
| ------------- | ------------------------------ |
| 직관적인 조건 누적    | if문으로 조건을 하나씩 추가하는 흐름이 명확함     |
| 복잡한 조건 조립에 유리 | 조건이 반복문이나 분기문으로 동적으로 생성될 때 편리함 |
| 초기 학습이 쉬움     | 조건을 추가하는 방식이 단순함               |

### BooleanBuilder 방식의 단점

| 단점            | 설명                               |
| ------------- | -------------------------------- |
| 메서드가 길어질 수 있음 | 조건이 많아질수록 하나의 메서드에 if문이 증가       |
| 가독성 저하        | 조건별 의미가 메서드로 분리되지 않아 한눈에 보기 어려움  |
| 재사용성 낮음       | 특정 쿼리 내부에서 조건을 누적하는 형태가 되기 쉬움    |
| 수정 영향 범위 증가   | 조건 추가/수정 시 검색 메서드 전체를 건드릴 가능성 있음 |

---

## 8. 이번 프로젝트에서는 어떤 방식을 선택했나?

* 이번 프로젝트에서는 QueryDSL의 `BooleanExpression` 방식을 선택했다.

* 이유는 상품 검색 조건이 명확하게 구분되어 있었기 때문이다.

  | 조건       | 분리 가능 여부                 |
  | -------- | ------------------------ |
  | 키워드 검색   | 독립 조건으로 분리 가능            |
  | 카테고리 검색  | 독립 조건으로 분리 가능            |
  | 판매 상태 검색 | 독립 조건으로 분리 가능            |
  | 정렬 조건    | 별도 OrderSpecifier로 분리 가능 |
  | 페이징      | Pageable 기반으로 분리 가능      |

* 또한 이번 프로젝트에서는 상품 검색 API를 v1, v2, v3로 나누어 구현할 계획이다.

  | 버전 | 설명                                |
  | -- | --------------------------------- |
  | v1 | 캐시가 적용되지 않은 기본 검색 API             |
  | v2 | Caffeine 기반 Local Cache 적용 검색 API |
  | v3 | Redis 기반 Remote Cache 적용 검색 API   |

* v1, v2, v3는 캐시 전략만 다를 뿐, 검색 조건과 검색 결과는 동일해야 한다.

* 따라서 검색 조건을 메서드 단위로 분리해두면 같은 검색 로직을 여러 API 버전에서 재사용하기 쉽다.

* BooleanBuilder 방식도 동적 쿼리를 처리할 수 있지만, 이번 검색 조건은 반복문이나 복잡한 조건 누적보다는 **명확히 분리 가능한 조건들의 조합**에 가까웠다.

> 따라서 이번 프로젝트에서는 조건을 누적하는 BooleanBuilder 방식보다, 조건을 분리하고 조합하는 BooleanExpression 방식이 더 적합하다고 판단했다.

---

## 9. 적용 결과

* QueryDSL의 `BooleanExpression` 방식을 사용하면서 검색 조건을 명확하게 분리할 수 있었다.

* 키워드 검색, 카테고리 조건, 판매 상태 조건을 각각 독립적인 메서드로 작성했고, 값이 없는 경우에는 `null`을 반환하도록 처리했다.

* 그 결과 `where()` 절에서는 실제 요청에 포함된 조건만 조합되어 실행되었다.

* 또한 검색 결과를 Entity로 직접 반환하지 않고, 검색 목록에 필요한 데이터만 DTO로 조회하는 구조를 적용할 수 있었다.

* 이를 통해 다음과 같은 효과를 얻을 수 있었다.

  | 구분       | 적용 전 예상 문제                | 적용 후                   |
  | -------- | ------------------------- | ---------------------- |
  | 검색 조건 처리 | 조건 조합마다 Repository 메서드 증가 | 조건 메서드 분리 후 조합         |
  | 코드 가독성   | 메서드명 또는 JPQL이 길어짐         | 조건별 메서드로 분리            |
  | 유지보수성    | 조건 추가 시 여러 메서드 수정 가능      | 조건 메서드 추가로 확장 가능       |
  | 재사용성     | v1/v2/v3 검색 로직 중복 가능      | 동일 검색 조건 재사용 가능        |
  | 응답 구조    | Entity 직접 반환 위험           | DTO 직접 조회 가능           |
  | 성능 비교    | 검색 로직이 달라질 수 있음           | 동일 조건으로 v1/v2/v3 비교 가능 |

---

## 10. 개선점 및 추가 고려 사항

* QueryDSL을 사용한다고 해서 모든 검색 성능 문제가 자동으로 해결되는 것은 아니다.

* 특히 `LIKE '%keyword%'` 형태의 검색은 일반적인 B-Tree 인덱스를 효율적으로 사용하기 어렵다.

* 따라서 검색 성능 개선을 위해서는 QueryDSL 사용 외에도 다음 사항을 함께 고려해야 한다.

  | 개선 포인트      | 설명                                                     |
  | ----------- | ------------------------------------------------------ |
  | 인덱스 설계      | category, status, created_at, price 등 조건/정렬 컬럼에 인덱스 적용 |
  | DTO 직접 조회   | 검색 목록에 필요한 컬럼만 조회                                      |
  | count 쿼리 분리 | 페이징 전체 개수 조회 쿼리 최적화                                    |
  | 캐싱 적용       | 반복 조회되는 검색 결과에 Local Cache 또는 Redis Cache 적용           |
  | 검색 엔진 검토    | 부분 문자열 검색이 많아질 경우 Elasticsearch 등 검토 가능                |

* 이번 프로젝트에서는 우선 QueryDSL을 사용해 동적 검색 조건을 명확히 처리하고, 이후 v2 Local Cache와 v3 Redis Cache를 적용하여 반복 검색 요청의 성능 개선을 검증할 계획이다.

---

## 11. 정리

* 일반적인 Spring Data JPA 메서드 네이밍 방식은 단순 조회에는 편리하다.

* 하지만 상품 검색처럼 키워드, 카테고리, 판매 상태, 정렬 조건이 선택적으로 조합되는 기능에서는 Repository 메서드가 과도하게 늘어나고 유지보수가 어려워질 수 있다.

* JPQL이나 Specification도 대안이 될 수 있지만, 이번 프로젝트에서는 타입 안정성, 조건 분리, DTO 직접 조회, 페이징 처리, count 쿼리 분리, v1/v2/v3 검색 로직 재사용성을 고려해 QueryDSL을 선택했다.

* QueryDSL의 동적 쿼리 방식 중에서는 `BooleanExpression` 방식을 선택했다.

* 그 이유는 이번 상품 검색 조건들이 독립적으로 분리하기 쉬웠고, v1/v2/v3 검색 API에서 동일한 조건 로직을 재사용해야 했기 때문이다.

> 결론적으로 이번 상품 검색 기능에서는 “조건이 선택적으로 조합되는 검색 API”라는 특성 때문에 일반 JPA 메서드보다 QueryDSL 기반 동적 쿼리가 더 적합했고, 그중에서도 조건을 분리하고 재사용하기 쉬운 BooleanExpression 방식을 선택했다.
