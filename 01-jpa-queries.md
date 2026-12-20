# 01 — Spring Data JPA Queries

## 1. Querying approaches

| Approach | Use |
|---|---|
| JpaRepository methods | Common CRUD |
| Derived query names | Simple filters |
| @Query JPQL | Custom entity-oriented queries |
| @Query native SQL | Database-specific SQL, window functions, CTEs |
| Specifications | Dynamic filters |
| Criteria API | Programmatic JPA queries |
| QueryDSL | Type-safe query building |
| JdbcTemplate/JdbcClient | Direct SQL, without JPA entity mapping |

Spring Data generates repository implementations. JPA is the persistence API; Hibernate commonly implements it, translating JPQL to SQL and mapping rows to entities.

## 2. Example entity

```java
@Entity
@Table(name = "payments")
public class Payment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "transaction_ref", unique = true, nullable = false)
    private String transactionReference;

    private BigDecimal amount;

    @Enumerated(EnumType.STRING)
    private PaymentStatus status;

    private String currency;

    @Column(name = "created_at")
    private LocalDateTime createdAt;
    // getters/setters
}

enum PaymentStatus { PENDING, COMPLETED, FAILED, REFUNDED }

public interface PaymentRepository extends JpaRepository<Payment, Long> {}
```

The generic arguments are entity type and primary-key type. The request normally flows controller → service → repository → Hibernate → database.

## 3. Built-in methods

```java
Optional<Payment> payment = repo.findById(1L);
List<Payment> all = repo.findAll();
Payment saved = repo.save(paymentEntity);
repo.deleteById(1L);
boolean exists = repo.existsById(1L);
long count = repo.count();
```

Save returns the persisted/merged entity. Use its result; don't assume it is always the same Java object. Managed entities can also be updated using JPA dirty checking within a transaction. Avoid unbounded findAll in large systems.

## 4. Derived query methods

Declare these signatures within the repository. Spring parses the method names and matches Java properties, not database column names.

```java
Optional<Payment> findByTransactionReference(String reference);
List<Payment> findByStatusAndCurrency(PaymentStatus status, String currency);
List<Payment> findByAmountGreaterThan(BigDecimal amount);
List<Payment> findByCreatedAtBetween(LocalDateTime start, LocalDateTime end);
List<Payment> findTop5ByStatusOrderByCreatedAtDesc(PaymentStatus status);
List<Payment> findByStatusIn(Collection<PaymentStatus> statuses);
boolean existsByTransactionReference(String reference);
long countByStatus(PaymentStatus status);
long deleteByStatus(PaymentStatus status);
```

For instance, findByTransactionReference translates conceptually into:

```sql
SELECT * FROM payments WHERE transaction_ref = ?;
```

| Keyword | Meaning |
|---|---|
| And / Or | AND / OR |
| Between | Inclusive BETWEEN |
| GreaterThan / GreaterThanEqual | > / >= |
| LessThan / LessThanEqual | < / <= |
| Not | Not equal |
| Like | LIKE |
| Containing / StartingWith / EndingWith | Substring/prefix/suffix |
| In / NotIn | IN / NOT IN |
| IsNull / IsNotNull | Null checks |
| OrderBy | Sort |
| Distinct | DISTINCT |
| IgnoreCase | Case-insensitive comparison |
| Top / First | Limit |

Derived delete methods require a transaction. Use Optional for zero-or-one result, backed by a database uniqueness constraint where appropriate. Long chains of conditions are usually clearer with @Query.

## 5. JPQL and @Query

JPQL uses entity class names and Java fields. Native SQL uses table and column names.

```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

@Query("SELECT p FROM Payment p")
List<Payment> getAllPayments();

@Query("""
    SELECT p FROM Payment p
    WHERE p.transactionReference = :reference
    """)
Optional<Payment> getPayment(@Param("reference") String reference);
```

@Param binds a method parameter to a named query placeholder, rather than constructing query text from user input.

Positional parameters are also supported:

```java
@Query("SELECT p FROM Payment p WHERE p.status = ?1 AND p.currency = ?2")
List<Payment> getPayments(PaymentStatus status, String currency);
```

Prefer named parameters for complex queries. ?1 means the first parameter, not index zero.

```java
@Query("""
    SELECT p FROM Payment p
    WHERE p.status = :status
      AND p.currency = :currency
      AND p.amount >= :minAmount
    """)
List<Payment> searchPayments(
    @Param("status") PaymentStatus status,
    @Param("currency") String currency,
    @Param("minAmount") BigDecimal minAmount);

@Query("""
    SELECT p FROM Payment p
    WHERE LOWER(p.transactionReference)
    LIKE LOWER(CONCAT(CONCAT('%', :keyword), '%'))
    """)
List<Payment> searchByReference(@Param("keyword") String keyword);
```

For a literal substring search, escape LIKE wildcard characters in user input when required. Leading-wildcard searches often cannot use ordinary B-tree indexes efficiently.

Aggregations:

```java
@Query("""
    SELECT COALESCE(SUM(p.amount), 0)
    FROM Payment p
    WHERE p.status = :status AND p.currency = :currency
    """)
BigDecimal getTotalAmount(
    @Param("status") PaymentStatus status,
    @Param("currency") String currency);
```

SUM can return null for no matches; COALESCE returns zero. Never sum mixed currencies without an explicit conversion policy. JPQL also supports COUNT, AVG, MIN, MAX, GROUP BY and HAVING.

## 6. Native SQL

```java
@Query(value = """
    SELECT * FROM payments WHERE transaction_ref = :reference
    """, nativeQuery = true)
Optional<Payment> getPaymentNative(@Param("reference") String reference);
```

Native SQL is useful when you need PostgreSQL-specific functions or advanced SQL. Recent Spring Data versions also have @NativeQuery. Named native parameters are supported with Hibernate; portability can vary by provider.

```java
@Query(value = """
    SELECT DATE(created_at) AS payment_date, SUM(amount) AS total
    FROM payments
    WHERE status = 'COMPLETED' AND currency = :currency
    GROUP BY DATE(created_at)
    ORDER BY payment_date DESC
    """, nativeQuery = true)
List<Object[]> getDailyRevenue(@Param("currency") String currency);
```

Prefer typed projections for maintainability. Define the reporting timezone explicitly in production.

## 7. Bulk updates and deletes

```java
@Modifying
@Transactional
@Query("UPDATE Payment p SET p.status = :status WHERE p.id = :id")
int updatePaymentStatus(@Param("id") Long id,
                        @Param("status") PaymentStatus status);
```

@Modifying identifies a modifying @Query; @Transactional supplies a transaction (often better defined at service level). The int is the affected row count.

Atomic conditional state transition:

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Transactional
@Query("""
    UPDATE Payment p SET p.status = :newStatus
    WHERE p.id = :id AND p.status = :expectedStatus
    """)
int updateStatus(@Param("id") Long id,
                 @Param("expectedStatus") PaymentStatus expectedStatus,
                 @Param("newStatus") PaymentStatus newStatus);
```

If the affected row count is zero, the row may not exist or the expected status did not match. This avoids a separate non-atomic read/check/write sequence, but does not alone guarantee full payment idempotency. Bulk DML bypasses normal dirty checking, lifecycle callbacks and automatic optimistic-version handling. Flush first and consider clearing stale persistence context; clearing detaches managed entities.

## 8. Pagination and sorting

```java
Page<Payment> findByStatus(PaymentStatus status, Pageable pageable);

Pageable page = PageRequest.of(0, 20,
    Sort.by("createdAt").descending().and(Sort.by("id").descending()));
Page<Payment> results = repo.findByStatus(PaymentStatus.COMPLETED, page);
```

Page starts from zero. Page 2 with size 20 corresponds to LIMIT 20 OFFSET 40. Page includes total elements and pages (often requiring a separate COUNT query). Slice reports whether there is another page without needing a total. List with Pageable limits records without pagination metadata. Add a unique tie-breaker for deterministic ordering. Deep offsets can be expensive; keyset pagination uses a cursor such as (createdAt, id).

For a complex native Page query supply a matching countQuery.

## 9. Entity relationships

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "customer_id")
private Customer customer;

// Derived query
List<Payment> findByCustomer_Id(Long customerId);

// JPQL
@Query("SELECT p FROM Payment p JOIN p.customer c WHERE c.id = :customerId")
List<Payment> getCustomerPayments(@Param("customerId") Long customerId);
```

JPQL uses mapped relationships rather than manually declaring foreign-key joins. JOIN is an inner join; LEFT JOIN retains unmatched left-side records. JOIN FETCH fetches an association in the same query. Avoid collection fetch joins with offset pagination; they can multiply rows or cause in-memory pagination.

## 10. Projections

```java
public interface PaymentSummary {
    Long getId();
    BigDecimal getAmount();
    String getCurrency();
}

List<PaymentSummary> findSummaryByStatus(PaymentStatus status);
```

Use DTO constructor projections for explicitly selected values:

```java
@Query("""
    SELECT new com.example.dto.PaymentSummaryDto(p.id, p.amount, p.currency)
    FROM Payment p WHERE p.status = :status
    """)
List<PaymentSummaryDto> getSummaries(@Param("status") PaymentStatus status);
```

The DTO must have a compatible constructor. Projections avoid returning every entity field when only a subset is required.

## 11. Specifications for dynamic search

```java
public interface PaymentRepository
    extends JpaRepository<Payment, Long>, JpaSpecificationExecutor<Payment> {}

Specification<Payment> spec = (root, query, cb) -> {
    List<Predicate> filters = new ArrayList<>();
    if (status != null) filters.add(cb.equal(root.get("status"), status));
    if (currency != null) filters.add(cb.equal(root.get("currency"), currency));
    return cb.and(filters.toArray(new Predicate[0]));
};
Page<Payment> matches = repo.findAll(spec, pageable);
```

Useful when optional filters vary. CriteriaBuilder builds predicates programmatically. Consider the JPA static metamodel for type safety.

## 12. Senior revision points

- Choose the simplest query technique that stays readable.
- Check generated SQL and execution plans; use appropriate database indexes.
- Avoid N+1 via deliberate fetching, projections, entity graphs or batch fetch.
- Do not equate JPA save with a guaranteed immediate SQL write; flush and commit matter.
- Use atomic updates/locking and a transaction for concurrent state changes.
- Enforce tenant and resource identifiers in database predicates.
- Bound result sets, and test with the real database dialect.

Official references:
- https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
- https://docs.spring.io/spring-data/jpa/reference/repositories/query-keywords-reference.html
- https://docs.spring.io/spring-data/jpa/reference/jpa/specifications.html
