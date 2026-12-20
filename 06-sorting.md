# 06 — Filtering, Sorting and Pagination in Spring Data JPA

Most list APIs combine three operations: filtering selects the matching rows, sorting orders them, and pagination limits the returned subset. Examples assume Payment has id (Long), organizationId (Long), status (PaymentStatus), currency (String), amount (BigDecimal), and createdAt (LocalDateTime). Adapt organizationId to your actual mapped tenant relationship. Example amounts and dates are illustrative.

```http
GET /api/organizations/42/payments?status=COMPLETED&currency=GBP&minAmount=100&sort=createdAt,desc&page=0&size=20
```

```sql
SELECT * FROM payments
WHERE organization_id = 42 AND status = 'COMPLETED'
  AND currency = 'GBP' AND amount >= 100
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 0;
```

The database logically filters, orders, then applies the limit/offset. The execution plan may use an index instead of literally performing three separate operations.

# Part A — Filtering

## A1. Fixed filters: derived queries

```java
Page<Payment> findByOrganizationIdAndStatusAndCurrency(
    Long organizationId, PaymentStatus status, String currency, Pageable pageable);
```

Derived queries are readable for a small number of required conditions. Avoid creating a method for every combination of optional filters.

## A2. JPQL: optional filters

```java
@Query("""
    SELECT p FROM Payment p
    WHERE p.organizationId = :organizationId
      AND (:status IS NULL OR p.status = :status)
      AND (:currency IS NULL OR p.currency = :currency)
      AND (:minAmount IS NULL OR p.amount >= :minAmount)
    """)
Page<Payment> search(
    @Param("organizationId") Long organizationId,
    @Param("status") PaymentStatus status,
    @Param("currency") String currency,
    @Param("minAmount") BigDecimal minAmount,
    Pageable pageable);
```

A null optional parameter disables its condition. This is distinct from searching for rows where a column itself is null. JPQL binds values and uses entity names. Optional OR predicates may complicate execution plans; measure the actual query. For many optional filters, build only the required predicates.

## A3. Specifications: dynamic, composable filters

Extend JpaSpecificationExecutor in addition to JpaRepository:

```java
public interface PaymentRepository
    extends JpaRepository<Payment, Long>, JpaSpecificationExecutor<Payment> {}
```

Specification is a functional interface whose toPredicate receives root (entity query reference), query (CriteriaQuery), and cb (CriteriaBuilder). Spring translates the resulting predicates into SQL.

```java
import org.springframework.data.jpa.domain.Specification;
import java.math.BigDecimal;
import java.time.LocalDateTime;

public final class PaymentSpecifications {
    private PaymentSpecifications() {}

    public static Specification<Payment> belongsTo(Long organizationId) {
        return (root, query, cb) ->
            cb.equal(root.get("organizationId"), organizationId);
    }

    public static Specification<Payment> hasStatus(PaymentStatus status) {
        return (root, query, cb) -> cb.equal(root.get("status"), status);
    }

    public static Specification<Payment> hasCurrency(String currency) {
        return (root, query, cb) -> cb.equal(root.get("currency"), currency);
    }

    public static Specification<Payment> minAmount(BigDecimal amount) {
        return (root, query, cb) ->
            cb.greaterThanOrEqualTo(root.<BigDecimal>get("amount"), amount);
    }

    public static Specification<Payment> createdFrom(LocalDateTime from) {
        return (root, query, cb) ->
            cb.greaterThanOrEqualTo(root.<LocalDateTime>get("createdAt"), from);
    }

    public static Specification<Payment> createdBefore(LocalDateTime toExclusive) {
        return (root, query, cb) ->
            cb.lessThan(root.<LocalDateTime>get("createdAt"), toExclusive);
    }
}
```

Combine with and(), or(), and not(). Start with a mandatory tenant scope and compose optional predicates:

```java
Specification<Payment> spec = PaymentSpecifications.belongsTo(organizationId);
if (status != null) spec = spec.and(PaymentSpecifications.hasStatus(status));
if (currency != null) spec = spec.and(PaymentSpecifications.hasCurrency(currency));
if (minAmount != null) spec = spec.and(PaymentSpecifications.minAmount(minAmount));
if (from != null) spec = spec.and(PaymentSpecifications.createdFrom(from));
if (toExclusive != null) spec = spec.and(PaymentSpecifications.createdBefore(toExclusive));

Page<Payment> page = paymentRepository.findAll(spec, pageable);
```

For a date range use start-inclusive and end-exclusive boundaries; define timezone semantics explicitly, especially across DST. For UTC timestamps prefer Instant if that matches your entity mapping. Never sum or compare monetary thresholds across currencies without defining the intended semantics. The API below requires currency for a minimum amount.

### CriteriaBuilder operations

| Method | SQL concept |
|---|---|
| equal / notEqual | = / <> |
| greaterThanOrEqualTo / lessThan | >= / < |
| between | Inclusive BETWEEN |
| like | LIKE |
| root.get("status").in(values) | IN |
| isNull / isNotNull | IS NULL / IS NOT NULL |
| and / or / not | Boolean predicates |

For literal substring searches escape user-supplied wildcard characters (% and _) and explicitly choose an escape character. Never use untrusted SQL fragments. Consider PostgreSQL full-text search or trigram indexes when appropriate.

## A4. Query by Example and QueryDSL

Query by Example is convenient for straightforward equality and selected string matching:

```java
Payment probe = new Payment();
probe.setStatus(PaymentStatus.COMPLETED);
probe.setCurrency("GBP");
Example<Payment> example = Example.of(probe);
Page<Payment> results = paymentRepository.findAll(example, pageable);
```

It assumes unrelated probe fields are null or explicitly ignored; primitive defaults can unintentionally match. Tenant scope must be included in the example or enforced separately. Query by Example is limited for complex grouped conditions and range predicates, so prefer Specifications for this endpoint. QueryDSL provides generated type-safe query paths and is useful for more complex dynamic queries when the project already adopts it.

# Part B — Sorting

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

# Part C — Pagination in depth

## C1. Page, Slice and List

| Return type | Bounded content | Total matching records/pages | Has next |
|---|---|---|---|
| Page<T> | Yes | Yes | Yes |
| Slice<T> | Yes | No | Yes |
| List<T> with Pageable | Yes | No | No |

```java
Page<Payment> findByOrganizationIdAndStatus(
    Long organizationId, PaymentStatus status, Pageable pageable);

Slice<Payment> findSliceByOrganizationIdAndStatus(
    Long organizationId, PaymentStatus status, Pageable pageable);

List<Payment> findListByOrganizationIdAndStatus(
    Long organizationId, PaymentStatus status, Pageable pageable);
```

A Page usually requires a separate count query (Spring may avoid it if the total can be inferred). A Slice typically fetches one more row than requested to determine whether more results exist. List does not provide paging metadata. Use Page for dashboards with total/page numbers, Slice for next/previous or infinite scrolling, and keyset pagination for deep sequential navigation.

PageRequest.of(page, size, sort) uses zero-based page numbers. At size 20, page 0 uses OFFSET 0, page 1 uses OFFSET 20, page 2 uses OFFSET 40. The total refers to records matching the same filters, not all database rows.

```java
Page<PaymentSummary> result = repository.findAll(spec, pageable).map(PaymentSummary::from);
result.getContent();
result.getNumber(); // zero-based page
result.getSize();
result.getTotalElements();
result.getTotalPages();
result.hasNext();
```

Use a stable custom response DTO instead of depending on the raw PageImpl JSON representation:

```java
public record PageResponse<T>(
    List<T> content, int page, int size, long totalElements,
    int totalPages, boolean hasNext
) {
    public static <T> PageResponse<T> from(Page<T> p) {
        return new PageResponse<>(p.getContent(), p.getNumber(), p.getSize(),
            p.getTotalElements(), p.getTotalPages(), p.hasNext());
    }
}
```

Native paginated queries may need countQuery explicitly, matching all filtering conditions. Use COUNT(DISTINCT p.id) if joins otherwise duplicate payment rows. Avoid collection fetch joins when paging; use projections, batch fetching or separate loading.

## C2. Offset vs keyset (cursor) pagination

Offset pagination supports jumping directly to an arbitrary page; deep offsets can require discarding many earlier rows. Concurrent inserts or deletes may shift page boundaries.

Keyset uses the previous page's last sort values rather than an offset. For DESC createdAt, DESC id, use:

```sql
SELECT * FROM payments
WHERE organization_id = :organizationId
  AND status = :status
  AND (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 21;
```

Ask for 21 to determine if a 20-record page has a successor. Return at most 20 and construct the next cursor from the last returned row, only if more data exists. Encode and validate cursor values, binding them to the query/filter/sort/tenant context; consider signing opaque cursors. Do not trust an organization identifier embedded in a cursor as authorization. Keyset benefits from a matching composite index, non-null and reasonably stable sort keys, a unique tie-breaker and compatible ordering. Spring Data also offers scrolling with Window and ScrollPosition for supported query methods; verify version and query support.

## C3. Complete combined API example

The following uses Spring MVC's Pageable binding and Specifications. DTO and authorization examples are illustrative.

```java
public record PaymentSummary(Long id, BigDecimal amount, String currency,
                             PaymentStatus status, LocalDateTime createdAt) {
    static PaymentSummary from(Payment p) {
        return new PaymentSummary(p.getId(), p.getAmount(), p.getCurrency(),
                                  p.getStatus(), p.getCreatedAt());
    }
}
```

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/organizations/{organizationId}/payments")
public class PaymentController {
    private final PaymentService paymentService;

    @GetMapping
    public PageResponse<PaymentSummary> list(
        @PathVariable Long organizationId,
        @RequestParam(required = false) PaymentStatus status,
        @RequestParam(required = false) String currency,
        @RequestParam(required = false) BigDecimal minAmount,
        @RequestParam(required = false)
        @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) LocalDateTime from,
        @RequestParam(required = false)
        @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) LocalDateTime toExclusive,
        @PageableDefault(size = 20, sort = {"createdAt", "id"},
            direction = Sort.Direction.DESC) Pageable pageable
    ) {
        return PageResponse.from(paymentService.search(
            organizationId, status, currency, minAmount, from, toExclusive, pageable));
    }
}
```

```java
@Service
@RequiredArgsConstructor
public class PaymentService {
    private final PaymentRepository repository;
    private static final Set<String> ALLOWED_SORT =
        Set.of("id", "amount", "createdAt");

    @PreAuthorize("@organizationSecurity.hasPermission(#organizationId, 'payment:read', authentication)")
    @Transactional(readOnly = true)
    public Page<PaymentSummary> search(
        Long organizationId, PaymentStatus status, String currency,
        BigDecimal minAmount, LocalDateTime from, LocalDateTime toExclusive,
        Pageable requested
    ) {
        if (requested.isUnpaged() || requested.getPageSize() > 100
            || requested.getPageSize() < 1
            || requested.getPageNumber() < 0
            || (minAmount != null && (minAmount.signum() < 0 || currency == null))
            || (currency != null && !currency.matches("[A-Z]{3}"))
            || (from != null && toExclusive != null && !from.isBefore(toExclusive))) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid filters or paging");
        }
        Sort sort = requested.getSort();
        for (Sort.Order order : sort) {
            if (!ALLOWED_SORT.contains(order.getProperty())) {
                throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid sort field");
            }
        }
        if (sort.isUnsorted()) sort = Sort.by("createdAt").descending();
        if (sort.getOrderFor("id") == null) sort = sort.and(Sort.by("id").descending());
        Pageable pageable = PageRequest.of(requested.getPageNumber(),
                                           requested.getPageSize(), sort);

        Specification<Payment> spec = PaymentSpecifications.belongsTo(organizationId);
        if (status != null) spec = spec.and(PaymentSpecifications.hasStatus(status));
        if (currency != null) spec = spec.and(PaymentSpecifications.hasCurrency(currency));
        if (minAmount != null) spec = spec.and(PaymentSpecifications.minAmount(minAmount));
        if (from != null) spec = spec.and(PaymentSpecifications.createdFrom(from));
        if (toExclusive != null) spec = spec.and(PaymentSpecifications.createdBefore(toExclusive));
        return repository.findAll(spec, pageable).map(PaymentSummary::from);
    }
}
```

Use the organizationSecurity bean from chapter 04, enable method security, compile with parameter metadata, and ensure the Spring proxy is crossed. Set spring.data.web.pageable.max-page-size=100 in Boot where applicable; MVC's resolver may clamp excessive incoming sizes before service validation. Use domain currency validation rather than only the illustrative three-letter format check. Handle invalid enum/date values as 400 via the MVC configuration.

A tenant-specific index matching frequent query patterns might be:

```sql
CREATE INDEX idx_payments_org_status_created_id
    ON payments (organization_id, status, created_at DESC, id DESC);
```

It is not a universal index for every filter or sort combination; validate actual plans and include write overhead in decisions.

## C4. Testing checklist

- No optional filters and every supported combination, including zero matches.
- Invalid enum, currency, dates, negative paging, excessive page size and unsupported sort field.
- Same timestamp on multiple records; check ID tie-breaker.
- Tenant A must never see tenant B records, including count metadata.
- Page totals and Slice hasNext with exact multiples and last partial page.
- Deep offsets and keyset boundaries; measure real database execution plans.

Official documentation:
- https://docs.spring.io/spring-data/jpa/reference/jpa/specifications.html
- https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html
- https://docs.spring.io/spring-data/jpa/reference/repositories/core-extensions.html
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
