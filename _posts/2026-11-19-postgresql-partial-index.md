---
title: "[PostgreSQL] 부분 인덱스란?"
description: 부분 인덱스의 사용 조건과 JPA 실행 계획에 따른 인덱스 사용 여부 확인하기
author: kancho
date: 2026-11-19 00:00:00 +0900
categories: [Systems, Database]
tags: [PostgreSQL, Index, JPA, Hibernate]
pin: false
---

## 부분 인덱스란

부분 인덱스는 테이블 전체가 아니라, **지정한 조건을 만족하는 행만 담는 인덱스**다.

가상의 쇼핑몰 관리 페이지를 예로 들어보자. 주문 테이블에는 배송이 끝난 주문도 계속 쌓이지만, 관리자가 주로 조회하는 것은 오래된 배송 대기 주문이다. 이 조회를 위해 전체 주문을 인덱스에 담아야 할까?

부분 인덱스를 사용하면, `status` 가 `'READY_TO_SHIP'`인 주문만 담고, 해당 주문을 `created_at` 순서의 인덱스로 관리할 수 있다.

```sql
CREATE INDEX idx_orders_ready_to_ship
ON orders (created_at) -- 아래 조건에 맞는 행들을 인덱싱할 키
WHERE status = 'READY_TO_SHIP'; -- 인덱스에 담을 행을 결정하는 조건
```

여기서 `WHERE status = 'READY_TO_SHIP'`은 **인덱스에 담을 행을 결정하는 조건**이고, `ON orders (created_at)`의 `created_at`은 **그 행들을 어떤 키로 인덱싱할지**를 지정한다.

> MySQL에는 PostgreSQL처럼 `CREATE INDEX … WHERE …`로 일부 행만 담는 부분 인덱스가 없다. 대신 이 예시의 상태 조건과 생성 시간순 조회에는 `(status, created_at)` 복합 인덱스를 고려할 수 있다.
{: .prompt-info }

<br/>

## 언제 사용할까

### ✅ 전체 데이터 중 일부 데이터에 조회가 집중되는 경우

> “…where the unbilled orders take up **a small fraction of the total table** and yet those are the **most-accessed rows**…”
>
> \[출처\] [PostgreSQL Partial Index - 11.2 예시](https://www.postgresql.org/docs/16/indexes-partial.html#INDEXES-PARTIAL-EX2)

주문 60,000건 중 배송 대기 주문이 60건이고, 관리자가 해당 주문을 자주 조회한다고 해보자. 이 경우 배송 대기 주문만 담는 부분 인덱스를 사용하면, 자주 조회하지 않는 나머지 주문까지 인덱스로 관리하지 않아도 된다.

배송 대기처럼 특정 값에 해당하는 데이터만 대상으로 하지 않는다. 공식 문서에서는 [접속 로그 중 회사 내부 IP 대역을 제외한 로그만 인덱스에 담는 예시](https://www.postgresql.org/docs/16/indexes-partial.html#INDEXES-PARTIAL-EX1)도 소개한다. 즉 자주 조회하는 데이터가 **특정 범위에 속하는가**를 기준으로 인덱스에 담을 대상을 정할 수도 있다.

### ⚠️ 조회가 특정 데이터에 집중되지 않는 경우

> “This results in the same advantages as listed above, but it **prevents the ‘uninteresting’ values from being accessed via that index**, even if an index scan might be profitable in that case.”
>
> 인덱싱 대상에서 제외한 값들은 인덱스를 사용하는 것이 더 효율적인 상황이 발생하더라도, 해당 인덱스를 통해 조회할 수 없다는 단점이 있다.
>
> \[출처\] [PostgreSQL Partial Index · 예시 11.2 앞 문단](https://www.postgresql.org/docs/16/indexes-partial.html#INDEXES-PARTIAL-EX2)

배송 대기뿐 아니라 배송중 혹은 배송 완료 주문도 골고루 조회한다면, 부분 인덱스의 이점은 배송 대기 주문 조회에만 한정된다. 따라서 전체 조회 패턴을 고려했을 때도 충분히 이점이 있는지 판단해야 한다. 배송 대기 주문 외 상태들을 생성 시간순으로 조회해야 한다면, `(status, created_at)` 복합 인덱스를 고려해볼 수 있다.

<br/>

## 어떤 이점이 있을까

1. **저장 공간 절약**<br/>
   부분 인덱스는 조회에 필요한 일부 행만 담으므로, 전체 행을 담는 인덱스보다 저장 공간을 적게 차지한다.
2. **조회 성능 개선**<br/>
   관리하는 항목과 페이지가 줄어 해당 인덱스를 사용하는 조회 성능 개선에도 도움이 될 수 있다.
3. **인덱스 유지 비용 감소**<br/>
   조건에 해당하지 않는 행은 인덱스에 추가하지 않으므로, 데이터 변경 방식에 따라 일부 인덱스 유지 비용을 줄일 수 있다.

<br/>

## 부분 인덱스를 사용할 수 있는 조건

부분 인덱스가 사용 후보가 되려면, **실행 계획을 만드는 시점에** 조회 조건을 만족하는 행이 모두 **인덱스 조건에도 해당한다고 판단**할 수 있어야 한다.

> 단, 조건을 반드시 글자 그대로 똑같이 작성해야 하는 것은 아니다.<br />예를 들면, `x < 2`인 행만 담은 인덱스는 `WHERE x < 1` 조회에도 사용 후보가 될 수 있다.

### ❓ 조회 조건의 값이 파라미터로 전달된다면?

앞의 예시에서는 `WHERE status = 'READY_TO_SHIP'`처럼 상태값을 SQL에 직접 작성했다. 그렇다면 SQL에는 `WHERE status = $1`처럼 파라미터 자리만 두고, 실제 값은 따로 전달하면 어떻게 될까? Spring Data JPA를 사용하는 예시로 살펴보자.

Spring Data JPA에서 메서드 이름으로 쿼리를 생성하거나 `@Query`의 JPQL에 조회 조건을 작성할 때, 메서드 인자로 전달한 값은 바인딩 파라미터로 처리된다.

다음은 상태를 인자로 받아 주문을 조회하는 `@Query` 예시다.

```java
@Query("""
    select o.id
    from CustomerOrder o
    where o.status = :status
    order by o.createdAt
    """)
List<Long> findIdsByStatus(
    @Param("status") OrderStatus status,
    Limit limit
);
```

이 메서드에 `READY_TO_SHIP`을 전달하면 다음과 같은 SQL이 생성된다.

```sql
SELECT ...
FROM orders
WHERE status = ?
ORDER BY created_at
FETCH FIRST ? ROWS ONLY;
```

> JDBC SQL의 `?`는 PostgreSQL에 전달되는 SQL에서 `$1`, `$2`와 같은 파라미터 표기로 표현된다.

부분 인덱스를 사용하려면 PostgreSQL이 조회 조건으로부터 인덱스 조건이 충족됨을 판단할 수 있어야 한다. **그렇다면 상태가 파라미터로 전달되는 이 조회도 배송 대기 주문용 부분 인덱스를 사용할 수 있을까?**

<br/>

### ✏️ 계획을 만들 때 전달된 값을 참고하는가?

SQL에 상태값이 직접 적혀 있지 않더라도, PostgreSQL에는 `READY_TO_SHIP`이라는 값이 함께 전달된다. 실행 계획을 만들 때 이 값을 참고한다면, 배송 대기 주문만 조회한다는 것을 알고 부분 인덱스를 후보로 고려할 수 있다.

하지만 PostgreSQL이 항상 전달된 값을 반영해 계획을 만드는 것은 아니다. 이번 실행의 파라미터 값을 참고해 만드는 계획을 **Custom Plan**, 특정 값에 의존하지 않고 여러 실행에서 재사용하는 계획을 **Generic Plan**이라고 한다.

- **Custom Plan** : 이번 실행의 파라미터 값을 참고한다. `READY_TO_SHIP`을 전달했다면 배송 대기 주문용 부분 인덱스를 사용할 수 있다.
- **Generic Plan** : 특정 파라미터 값에 의존하지 않는다. 다른 상태가 들어올 수도 있으므로, `status = $1`만으로는 해당 부분 인덱스를 사용할 수 없다.

반면 SQL에 `status = 'READY_TO_SHIP'`이 고정되어 있다면 Generic Plan에서도 해당 부분 인덱스를 사용할 수 있다. 다만 실제 선택 여부는 비용 판단에 따라 달라진다.

<br/>

### 🧪 JPA 테스트 해보기

#### 1️⃣ SQL과 바인딩 로그 확인하기

로컬 PostgreSQL 16.13에서 주문 6만 건 중 배송 대기 주문이 60건인 테스트 데이터를 구성하고, 두 조회 방식을 비교해 보았다.

- (A) 파라미터 방식: 상태를 메서드 인자로 전달
- (B) 리터럴 방식: JPQL에 enum 값을 직접 지정
  ```java
  where o.status = lab.partialindex.OrderStatus.READY_TO_SHIP
  ```

![Hibernate SQL과 바인딩 로그: (A) 파라미터 방식과 (B) 리터럴 방식 비교](/assets/img/posts/postgresql-partial-index-sql-binding.png)
_Hibernate SQL과 바인딩 로그: (A) 파라미터 방식과 (B) 리터럴 방식 비교_

(A)는 SQL에 `status = ?`가 남고 상태값을 별도로 바인딩했다. (B)는 `status = 'READY_TO_SHIP'`이 SQL에 직접 포함됐다. 두 조회는 모두 동일한 주문 ID 20건을 같은 순서로 반환했다.

<br/>

#### 2️⃣ Generic Plan에서 비교하기

먼저 파라미터 값을 참고하지 않는 Generic Plan에서 두 SQL이 부분 인덱스를 사용할 수 있는지 확인했다. 이를 위해 Hibernate가 생성한 SQL에 별도로 `EXPLAIN (GENERIC_PLAN)`을 요청했다.

![EXPLAIN (GENERIC_PLAN)으로 각 방식의 실행 계획 비교](/assets/img/posts/postgresql-partial-index-generic-plan.png)
_EXPLAIN (GENERIC_PLAN)으로 각 방식의 실행 계획 비교_

Generic Plan에서 (A)는 전체 스캔 후 정렬했고, (B)는 부분 인덱스를 사용했다. 다만 실제 JPA 조회가 항상 Generic Plan으로 실행되는 것은 아니다. 따라서 이 차이가 기본 설정에서도 나타나는지 확인하려면, 실제 조회를 반복 실행하면서 PostgreSQL이 어떤 계획을 선택하는지 살펴보아야 한다.

<br/>

#### 3️⃣ 기본 설정에서도 같은 결과일까?

기본 `plan_cache_mode=auto`에서 같은 연결로 두 JPA 조회를 각각 20회 실행해 보았다.

> “By default (that is, when `plan_cache_mode` is set to `auto`), the server will automatically choose whether to use a generic or custom plan for a prepared statement that has parameters.“
>
> `auto` 로 설정되어 있을 때 서버는 파라미터가 있는 Prepared Statement에 대해 Generic Plan을 사용할지 Custom Plan을 사용할지 자동으로 선택한다.
>
> \[출처\] [PostgreSQL PREPARE · 자동 계획 선택 규칙](https://www.postgresql.org/docs/16/sql-prepare.html#SQL-PREPARE-NOTES)

이전 테스트와 마찬가지로 상태값은 `READY_TO_SHIP`, 조회 제한은 `20`으로 유지했다.

실제 JPA 연결에서 Custom Plan과 Generic Plan 각각의 사용 횟수를 확인하고, 실행한 쿼리의 계획을 서버 로그에 기록하는 [auto_explain](https://www.postgresql.org/docs/16/auto-explain.html) 기능으로 부분 인덱스 사용 여부를 확인했다.

![기본 auto에서 (A)는 Custom Plan을 유지했고, (B)는 10번째부터 Generic Plan을 사용했다. invocation은 JPA 호출 횟수, custom과 generic은 서버의 이름 있는 Prepared Statement에서 각 계획을 사용한 횟수다.](/assets/img/posts/postgresql-partial-index-auto-counts.png)
_기본 auto에서 (A)는 Custom Plan을 유지했고, (B)는 10번째부터 Generic Plan을 사용했다.<br/>invocation은 JPA 호출 횟수, custom과 generic은 서버의 이름 있는 Prepared Statement에서 각 계획을 사용한 횟수다._

위 결과를 표로 나타내면, 다음과 같이 정리할 수 있다.

| 조회 방식 | 선택된 실행 계획 방식 | 부분 인덱스 사용 여부 |
| --- | --- | --- |
| (A) 파라미터 방식 | Custom Plan 유지 | 20회 모두 사용 |
| (B) 리터럴 방식 | 10번째부터 Generic Plan으로 전환 | 20회 모두 사용 |

계획 방식은 달랐지만, 반복 실행 후에도 두 방식 모두 부분 인덱스를 사용하는지 확인하기 위해 마지막인 20번째 조회의 실행 계획을 비교해 보았다.

![위는 (A) 파라미터 방식, 아래는 (B) 리터럴 방식의 마지막(20번째) 실행 결과이다. 두 방식 모두 부분 인덱스인 idx_orders_ready_to_ship을 사용했다.](/assets/img/posts/postgresql-partial-index-auto-plans.png)
_위는 (A) 파라미터 방식, 아래는 (B) 리터럴 방식의 마지막(20번째) 실행 결과이다.<br/>두 방식 모두 부분 인덱스인 idx_orders_ready_to_ship을 사용했다._

(A)는 파라미터 값을 반영해야 부분 인덱스를 사용할 수 있어 Custom Plan을 유지했다. 반면 (B)는 Generic Plan에서도 부분 인덱스를 사용할 수 있었고, 계획을 매번 새로 만들지 않아도 되는 Generic Plan으로 전환됐다.

이처럼 파라미터 방식도 선택된 실행 계획에 따라 부분 인덱스를 사용할 수 있다. 따라서 파라미터 방식이라는 이유만으로 리터럴로 변경하기보다는, 기본 설정에서 실제 선택되는 계획과 부분 인덱스 사용 여부를 먼저 확인할 필요가 있다.

> Prepared statement에서 custom plan과 generic plan을 언제 만들고 어떤 기준으로 선택하는지는 후속 글에서 자세히 다룰 예정이다. (작성 후 링크 예정)

<br/>

## ✅ 정리

- 부분 인덱스는 특정 조건에 해당하는 행만 인덱스로 관리하는 방법이다.
- 다만 인덱스를 만드는 것만으로 끝나는 것은 아니다. 조회 조건이 해당 인덱스를 사용할 수 있는 형태인지, 실제 실행 계획에서도 선택되는지 함께 확인해야 한다.
- 대상 데이터의 비중이나 조회 패턴이 달라지면, 부분 인덱스가 여전히 적합한지 재검토해야 한다.



<br/>

## 참고

- [PostgreSQL 16 · Partial Indexes](https://www.postgresql.org/docs/16/indexes-partial.html)
- [MySQL 8.4 · CREATE INDEX](https://dev.mysql.com/doc/refman/8.4/en/create-index.html)
