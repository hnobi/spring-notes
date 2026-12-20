# 06 — Sorting in Spring Data JPA

Sorting controls the order of returned records. Prefer database sorting for large data and pagination; sort small in-memory collections only when already loaded.

## 1. Static derived queries

```java
public interface PaymentRepository extends JpaRepository<Payment, Long> {
    List<Payment> findAllByOrderByAmountAsc();
    List<Payment> findAllByOrderByCreatedAtDesc();
    List<Payment> findByStatusOrderByAmountDesc(PaymentStatus status);
}
```

The first translates conceptually to SELECT * FROM payments ORDER BY amount ASC. Derived methods use entity property names; use a static method name for fixed requirements.

## 2. Dynamic Sort

```java
import org.springframework.data.domain.Sort;

Sort ascending = Sort.by("amount").ascending();
Sort descending = Sort.by(Sort.Direction.DESC, "amount");
List<Payment> payments = paymentRepository.findAll(descending);
```

Use Java property names such as createdAt, not SQL column names such as created_at. For @Query, supported result aliases may also be used.

## 3. Multiple columns and Sort.Order

```java
Sort sameDirection = Sort.by("amount", "createdAt").descending();
Sort mixed = Sort.by(Sort.Order.desc("amount"), Sort.Order.asc("createdAt"));
Sort sameMixed = Sort.by("amount").descending()
    .and(Sort.by("createdAt").ascending());
```

The database orders by amount first and only compares createdAt when amount is equal. An ID tie-breaker creates deterministic ordering for otherwise equal rows.

Sort.Order can request ignoreCase() for text or nullsFirst()/nullsLast() as null-handling hints. Support depends on datastore, provider and query mechanism; use explicit supported database ordering if null placement is a contractual requirement.

## 4. Filter with sorting

```java
List<Payment> findByStatus(PaymentStatus status, Sort sort);

// service
List<Payment> payments = repository.findByStatus(
    PaymentStatus.COMPLETED, Sort.by("createdAt").descending());
```

Equivalent SQL: WHERE status = ? ORDER BY created_at DESC.

## 5. Pagination and sorting

```java
Page<Payment> findByStatus(PaymentStatus status, Pageable pageable);

Pageable pageable = PageRequest.of(0, 20,
    Sort.by(Sort.Order.desc("createdAt"), Sort.Order.desc("id")));
Page<Payment> result = repository.findByStatus(PaymentStatus.COMPLETED, pageable);
```

Page numbering is zero-based. Sorting belongs inside Pageable; don't pass a separate Sort and Pageable to the same query method. Use a deterministic tie-breaker such as id. Concurrent inserts/updates can still shift offset pages; keyset pagination is often better for high-volume feeds.

## 6. JPQL, static and dynamic

```java
@Query("""
    SELECT p FROM Payment p
    WHERE p.status = :status
    ORDER BY p.amount DESC, p.id DESC
    """)
List<Payment> getByStatus(@Param("status") PaymentStatus status);

@Query("SELECT p FROM Payment p WHERE p.status = :status")
List<Payment> getSortedByStatus(@Param("status") PaymentStatus status, Sort sort);
```

Spring can append supported Sort expressions to many declared JPQL queries. Native SQL offers database-specific ordering such as PostgreSQL NULLS LAST or CASE expressions; dynamic rewriting support depends on query complexity and Spring Data version.

Ordinary Sort rejects function expressions in string-based queries. JpaSort.unsafe can allow a hard-coded expression such as LENGTH(p.transactionReference) where supported. Never feed untrusted user input to JpaSort.unsafe or concatenate it into SQL/JPQL.

## 7. REST API: allowlisted dynamic sort

Example: GET /api/payments?sortBy=amount&direction=desc&page=0&size=20

```java
@GetMapping("/api/payments")
public Page<PaymentSummary> getPayments(
    @RequestParam(defaultValue = "createdAt") String sortBy,
    @RequestParam(defaultValue = "desc") String direction,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size
) {
    if (!Set.of("amount", "createdAt", "id").contains(sortBy)
        || !Set.of("asc", "desc").contains(direction.toLowerCase(Locale.ROOT))
        || page < 0 || size < 1 || size > 100) {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid paging or sort");
    }

    Sort sort = Sort.by(Sort.Direction.fromString(direction), sortBy);
    if (!sortBy.equals("id")) {
        sort = sort.and(Sort.by("id").descending());
    }

    return paymentService.listPayments(PageRequest.of(page, size, sort));
}
```

PaymentSummary is an illustrative response DTO; paymentService must enforce tenant/resource authorization and return DTOs rather than unintentionally exposing persistence fields. Limit page size and allow only supported sort fields. Spring MVC also supports binding Pageable automatically, e.g. ?page=0&size=20&sort=createdAt,desc&sort=id,desc; validate its sort properties and sizes for public APIs.

## 8. Database performance

A large OFFSET, unindexed ordering or ordering on computed expressions can be expensive. An index matching filtering and ordering can help:

```sql
CREATE INDEX idx_payments_status_created_id
    ON payments (status, created_at DESC, id DESC);
```

Example query:
```sql
SELECT * FROM payments
WHERE status = 'COMPLETED'
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The index can locate rows for the status and supply ordering directly; the actual plan depends on selectivity, row count and optimizer. Check EXPLAIN (ANALYZE, BUFFERS) on appropriate test data. Indexes add storage and write overhead.

For deep pages, a keyset query can use a cursor from the last record:
```sql
SELECT * FROM payments
WHERE status = 'COMPLETED'
  AND (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

This PostgreSQL example assumes non-null sort columns, stable cursor values and equal sort directions. Keyset pagination avoids scanning/discarding a growing OFFSET, but does not support arbitrary page jumps.

## 9. Java collection sorting vs database sorting

```java
payments.sort(Comparator.comparing(Payment::getAmount).reversed());
```

Use Java Comparator for a small collection already loaded in memory. Database sorting applies to the full matching dataset before LIMIT/OFFSET; sorting one fetched page in Java only sorts that page and is usually wrong for global ordering.

## Revision

- OrderBy is fixed; Sort is dynamic; Pageable includes sorting and paging.
- Sort properties refer to Java model fields or supported aliases.
- Multiple sort criteria are evaluated left to right.
- Use a unique tie-breaker for deterministic pagination.
- Allowlist user sort keys; don't trust SQL fragments.
- Match indexes to frequent filtering and ordering patterns and validate execution plans.

Official documentation:
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
- https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html
