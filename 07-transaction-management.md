# 07 — Transaction Management in Spring Boot

A transaction groups related database operations into a logical unit. A wallet transfer must debit the sender and credit the receiver atomically; otherwise a failure between operations could lose money. Examples are teaching snippets rather than a complete payment implementation. Assume PostgreSQL, Spring Data JPA/Hibernate, one database unless stated, and BigDecimal monetary amounts.

## 1. SQL and ACID

```sql
BEGIN;
UPDATE wallets SET balance = balance - 200 WHERE id = 1;
UPDATE wallets SET balance = balance + 200 WHERE id = 2;
COMMIT;
-- On failure: ROLLBACK;
```

| Property | Meaning |
|---|---|
| Atomicity | All changes commit together or none do |
| Consistency | Correct transactions and constraints maintain invariants |
| Isolation | Concurrent transactions have defined visibility/conflict behavior |
| Durability | A committed transaction survives failures under database durability guarantees |

Atomicity alone does not stop lost updates or overdrafts. Constraints and correct concurrency control are still necessary.

## Foundation: commit, rollback and visibility

Consider PostgreSQL at READ COMMITTED, with a committed balance of 1000.

| Step | Transaction A | Transaction B (ordinary SELECT) |
|---|---|---|
| 1 | BEGIN | BEGIN |
| 2 | UPDATE balance to 800 | |
| 3 | SELECT sees own 800 | SELECT sees committed 1000 |
| 4a | COMMIT | Next SELECT sees 800 |
| 4b (alternative) | ROLLBACK | Next SELECT still sees 1000 |

Commit completes a transaction so its changes become durable and visible to later snapshots; uncommitted means changes executed but not completed. A transaction can read its own writes. Rollback discards uncommitted transactional database changes. It does not undo prior committed transactions, sequence allocation in PostgreSQL, or external HTTP/email operations. A compensating refund is a separate business transaction, not SQL rollback.

PostgreSQL's MVCC (multi-version concurrency control) keeps row versions and uses a visibility snapshot. Ordinary readers can often read earlier committed versions while writers hold row locks, instead of waiting for every writer. MVCC does not eliminate write locks or conflicts. At READ COMMITTED each command sees a fresh snapshot of committed data; at REPEATABLE READ the transaction sees a stable snapshot from its first non-transaction-control statement.

## Concurrency anomalies with timelines

### Dirty read

Initial committed balance 1000. A updates to 800 but does not commit. B reads 800. A rolls back, restoring 1000. B acted on a value that never committed. READ COMMITTED and higher prevent this. PostgreSQL also prevents dirty reads at its READ UNCOMMITTED setting.

### Non-repeatable read

1. A begins and selects wallet ID 1: 1000.
2. B updates wallet ID 1 to 800 and commits.
3. A executes the same SELECT again: 800 under READ COMMITTED.

Both values are committed when read, but A's view changed within its transaction. REPEATABLE READ provides a stable snapshot (excluding A's own writes). Hibernate first-level cache can mask the anomaly when re-reading an already managed entity; use JDBC/native scalar queries or carefully clear/refresh the persistence context when demonstrating database-level behavior.

### Phantom read

1. A executes SELECT id, amount FROM payments WHERE amount >= 100, sees IDs 101 (150), 102 (200), 103 (120).
2. B inserts ID 104 for 250 and commits.
3. A repeats identical query and sees IDs 101–104 under READ COMMITTED.

The set changed. Deleting or updating a row so it enters/leaves the predicate can also cause this. In contrast, non-repeatable read refers to a changed value of an existing row. SQL standard REPEATABLE READ may allow phantoms; PostgreSQL's implementation prevents them using snapshot isolation.

### Lost update

Start 100. A reads balance; B reads balance. A calculates 100-80=20, B calculates 100-70=30. A commits 20, B writes absolute 30 and commits after A. Both requests may report success; A's update is overwritten. Both read valid committed data, so READ COMMITTED alone is insufficient. Use version checking, SELECT FOR UPDATE before checking balance, or atomic UPDATE with a balance predicate.

### Write skew

Two on-call engineers are available; rule: at least one must remain on call. A reads both and marks engineer 1 unavailable. B reads both and marks engineer 2 unavailable. They update different rows, so both might commit at PostgreSQL REPEATABLE READ. Result: nobody on call. There is no lost update on a single row, but the cross-row invariant is broken. Use SERIALIZABLE with retries or lock a shared invariant row and recheck.

## Choosing isolation

| Level | Mental model | PostgreSQL example |
|---|---|---|
| READ_UNCOMMITTED | Can theoretically see uncommitted writes | Acts like READ_COMMITTED |
| READ_COMMITTED | New committed snapshot for each statement | Ordinary list query, default |
| REPEATABLE_READ | Reuse a consistent snapshot | Multi-query reports |
| SERIALIZABLE | Successful transactions equivalent to some serial execution | Cross-row invariant requiring conflict detection |

SERIALIZABLE does not mean every transaction literally runs one at a time. The database can allow concurrency and abort a transaction if it cannot guarantee serializable results. Retry the full database transaction outside the failed transaction, with bounded backoff. Do not blindly repeat external side effects. Isolation is separate from propagation: isolation controls concurrency visibility; propagation controls whether a method joins an existing transaction.

## Spring rollback walkthrough

Consider a @Transactional service doing a debit and credit. If the credit throws an unchecked IllegalStateException and that exception leaves the method through the Spring proxy, the transaction is normally marked for rollback, so the debit is discarded too. If this method joined an outer transaction, physical rollback is handled by the outer boundary.

If a checked IOException escapes, standard Spring settings do not automatically roll back unless rollbackFor includes it or global rules are changed. Example: @Transactional(rollbackFor = IOException.class). noRollbackFor explicitly excludes selected exception types but cannot rescue a database transaction already failed or marked rollback-only.

If the exception is caught and suppressed inside the transactional method, the proxy sees a normal return and may commit. Rethrow when the business operation failed or mark rollback-only if a normal return is required. Not all errors are recoverable: a PostgreSQL statement error can abort the transaction until rollback. If a participating inner REQUIRED method crosses its proxy and marks a shared transaction rollback-only, the outer may receive UnexpectedRollbackException even after catching the inner exception.

Rollback can occur on commit too, including a constraint violation discovered during flush/commit or a serialization conflict. Returning from the service method body does not itself prove the database committed; the owning transaction interceptor still completes it.

## 2. Declarative transactions

```java
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
class WalletService {
    private final WalletRepository wallets;

    @Transactional
    public void transfer(Long from, Long to, BigDecimal amount) {
        Wallet sender = wallets.findById(from).orElseThrow();
        Wallet receiver = wallets.findById(to).orElseThrow();
        sender.debit(amount);
        receiver.credit(amount);
    }
}
```

This introductory code demonstrates transaction boundaries, not concurrency safety. Managed JPA entities are tracked by the persistence context. Hibernate detects changes through dirty checking and flushes them. Calling save on existing managed entities is normally unnecessary.

Spring Boot normally configures transaction management for JPA when the relevant dependencies and data source are available. Standalone Spring may require @EnableTransactionManagement. Prefer Spring's @Transactional when using its propagation/isolation options. Place transaction boundaries around complete business use cases at service level; individual repository calls are insufficient if several writes must commit together.

```mermaid
flowchart TD
 A[Caller] --> B[Spring AOP proxy]
 B --> C[TransactionInterceptor]
 C --> D[PlatformTransactionManager starts or joins transaction]
 D --> E[WalletService]
 E --> F[Flush and commit or rollback when appropriate]
```

JpaTransactionManager coordinates JPA EntityManager resources; JdbcTransactionManager/DataSourceTransactionManager coordinate JDBC connections; JtaTransactionManager can coordinate supported XA resources. Spring uses thread-bound resources in imperative applications; reactive transaction management uses Reactor context rather than ordinary ThreadLocal. Multiple databases need explicit manager selection and do not become atomic merely because a method is annotated.

## 3. Annotation options and rollback

| Element | Default | Meaning |
|---|---|---|
| propagation | REQUIRED | Relationship to existing transaction |
| isolation | DEFAULT | Database/manager default |
| readOnly | false | Hint for read-only work |
| timeout | Underlying default | Time limit (seconds), manager-dependent |
| rollbackFor | RuntimeException/Error by default | Additional rollback exception types |
| noRollbackFor | None | Exceptions specifically excluded from rollback |
| transactionManager | Configured default | Select manager by name/qualifier |

```java
@Transactional(rollbackFor = Exception.class)
public void transfer(...) throws Exception { /* ... */ }

@Transactional(readOnly = true, timeout = 5)
public List<PaymentSummary> payments() { /* ... */ }
```

By default unchecked exceptions (RuntimeException) and Error trigger rollback; ordinary checked exceptions do not unless configured. Spring 6.2+ also allows configuring a global rollback-on-all-exceptions default. Choose policy deliberately; do not assume every exception rolls back.

Catching an exception inside the transactional method may prevent it reaching transaction advice, so Spring may try to commit. A database/persistence error may already have marked the transaction rollback-only. Rethrow, or explicitly mark rollback-only when appropriate; do not continue using a broken transaction. Returning an error DTO does not itself imply rollback.

```java
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```

Use this only inside an actual transaction-advised context. A commit may still fail after the method body ends, so do not assume a returned result from internal code means durable commit.

## 4. Propagation: relationship to an existing transaction

| Propagation | Existing transaction | No transaction |
|---|---|---|
| REQUIRED | Join | Start |
| REQUIRES_NEW | Suspend outer; start independent | Start |
| SUPPORTS | Join | Run without actual transaction |
| MANDATORY | Join | Throw |
| NOT_SUPPORTED | Suspend | Run without actual transaction |
| NEVER | Throw | Run without actual transaction |
| NESTED | Savepoint within same physical transaction, if supported | Start |

REQUIRED is default. An outer service and a called Spring bean with REQUIRED typically share a physical database transaction. Inner rollback-only can make outer commit fail with UnexpectedRollbackException even if outer catches the exception.

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final InventoryService inventory;
    @Transactional
    public void placeOrder() {
        inventory.reserve(); // REQUIRED: shares transaction
        // save order
    }
}
```

REQUIRES_NEW uses a separate physical transaction and commit. An audit attempt may be stored independently; if the outer transaction fails, that audit record remains. Never claim success in such an audit before the outer outcome is known. The outer transaction's connection/resources remain held while the inner obtains its own resources. Consider pool exhaustion and lock waits. Do not use this as a way to bypass transactional correctness.

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void recordAttempt(...) { /* independent committed record */ }
```

NESTED uses a savepoint; an inner failure can roll back to it, but the outer rollback undoes everything including successful nested work. Its support is manager/resource-dependent and is not portable for JPA entity state. Typically use JDBC savepoints with a compatible manager. REQUIRES_NEW is NOT equivalent to NESTED.

Isolation, timeout and readOnly configuration generally apply when starting a new physical transaction, not when joining an existing one. Validate existing transaction settings where needed.

## 5. Isolation and concurrency anomalies

Isolation describes what a transaction can observe when other transactions run.

- Dirty read: see another transaction's uncommitted changes.
- Non-repeatable read: reread an individual row and see a newer committed value.
- Phantom: repeat a predicate query and see additional/deleted matching rows.
- Lost update: competing read/modify/write operations overwrite one another.
- Write skew: two transactions read a shared invariant, modify different rows and jointly violate it.

SQL standard minimum guarantees:

| Isolation | Dirty read | Non-repeatable | Phantom |
|---|---|---|---|
| READ_UNCOMMITTED | Possible | Possible | Possible |
| READ_COMMITTED | Prevented | Possible | Possible |
| REPEATABLE_READ | Prevented | Prevented | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented |

Database behavior can be stronger than the standard. PostgreSQL defaults to READ COMMITTED, treats READ UNCOMMITTED as READ COMMITTED, and its REPEATABLE READ snapshot isolation also prevents phantoms, but can permit write skew. Serializable transactions may abort due to conflicts; retry whole transaction with bounded backoff. SERIALIZABLE is not necessarily the fastest or appropriate default.

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void generateReport() { /* consistent snapshot on PostgreSQL */ }

@Transactional(isolation = Isolation.SERIALIZABLE)
public void enforceInvariant() { /* retry externally if serialization conflict */ }
```

Isolation does not universally prevent all concurrency issues. Know the actual database semantics. Retries must begin in a new transaction, not inside an aborted one.

## 6. Lost update and locking

Initial balance = £100. Transaction A reads 100 and wants to withdraw 80. B reads 100 and wants to withdraw 70. Both pass a naive check, then write absolute balances 20 and 30. One overwrites the other's change. Both may believe they succeeded. @Transactional alone at READ COMMITTED does not fix this read/modify/write pattern.

### Option A — Optimistic locking

```java
@Version
private Long version;
```

Hibernate includes a version check in updates (conceptually UPDATE ... WHERE id=? AND version=?). One conflicting writer succeeds; the other fails with an optimistic-lock exception during flush/commit. Retry from outside the failed transaction with a fresh read and revalidation. Best for low-conflict records; retries must be bounded. Bulk JPQL updates bypass automatic version checking unless deliberately implemented.

### Option B — Pessimistic locking

```java
import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.Lock;

@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT w FROM Wallet w WHERE w.id = :id")
Optional<Wallet> findByIdForUpdate(@Param("id") Long id);
```

On PostgreSQL this normally produces SELECT ... FOR UPDATE or equivalent. Call inside a transaction; competing writers wait or fail depending on lock settings. Release locks at transaction completion. Lock two wallets in a consistent order to reduce deadlocks.

```java
@Transactional
public void transfer(Long from, Long to, BigDecimal amount) {
    if (from.equals(to) || amount == null || amount.signum() <= 0)
        throw new IllegalArgumentException("Invalid transfer");
    long first = Math.min(from, to);
    long second = Math.max(from, to);
    Wallet a = wallets.findByIdForUpdate(first).orElseThrow();
    Wallet b = wallets.findByIdForUpdate(second).orElseThrow();
    Wallet sender = from.equals(first) ? a : b;
    Wallet receiver = from.equals(first) ? b : a;
    if (!sender.getCurrency().equals(receiver.getCurrency()))
        throw new IllegalArgumentException("Currency mismatch");
    if (sender.getBalance().compareTo(amount) < 0)
        throw new InsufficientBalanceException();
    sender.debit(amount);
    receiver.credit(amount);
}
```

Assume authorized wallets, positive non-null amount, matching currency and an unchecked InsufficientBalanceException. Real financial ledgers need immutable entries, unique operation identifiers, permissions, reconciliation, amount precision, database constraints and auditability. For multi-tenant systems scope locks/queries to the permitted tenant.

### Option C — Atomic conditional update

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("""
    UPDATE Wallet w SET w.balance = w.balance - :amount
    WHERE w.id = :id AND w.balance >= :amount
    """)
int debitIfAvailable(@Param("id") Long id, @Param("amount") BigDecimal amount);
```

Call within a transaction and validate amount first. Affected row count 1 means success, 0 means insufficient balance or unmatched wallet. A transfer's corresponding credit and ledger entries belong in the same transaction. Bulk DML bypasses dirty checking, lifecycle callbacks and automatic optimistic locking; clearing detaches existing managed objects. Do not mix stale objects with bulk updates. Add a database CHECK where the domain forbids negative balances.

## 7. Flush, commit and persistence context

Flush sends pending SQL to database within the transaction. Commit makes the transaction durable and visible according to isolation. A successful flush can still roll back. saveAndFlush does not guarantee commit. Hibernate can flush before queries as well as at transaction completion.

readOnly=true is an optimization hint, not universal security/enforcement of read-only access. Prefer it for read use cases but do not rely on it to prevent every write. Avoid lazy loading outside the transaction; return DTOs, use deliberate fetching and avoid N+1s.

## 8. Proxy pitfalls and asynchronous work

```java
public void process() { this.savePayment(); }
@Transactional
public void savePayment() { /* ... */ }
```

Self-invocation bypasses standard Spring transaction proxies. An existing transaction may still be active, but the called method's own annotation has not been applied. Move the transactional method into another Spring-managed bean and invoke it through that bean, or use TransactionTemplate. Private/static methods do not work through proxy advice; final methods are not overridable by class proxies. Avoid manually instantiated services. Thread-bound transactions do not follow work launched via @Async or arbitrary threads; give the worker its own transaction and handle failures explicitly.

## 9. Programmatic transactions

```java
@Service
@RequiredArgsConstructor
class PaymentWorkflow {
    private final TransactionTemplate tx;
    private final PaymentRepository payments;

    public Long preparePayment() {
        return tx.execute(status -> {
            Payment p = payments.save(new Payment(/* ... */));
            return p.getId();
        });
    }
}
```

TransactionTemplate handles lifecycle and lets you choose explicit scoped boundaries. Configure propagation on the template if required. Default REQUIRED may join an ambient transaction, so design orchestration to start outside one. PlatformTransactionManager provides lower-level getTransaction/commit/rollback APIs; normally prefer the template over manual lifecycle code.

## 10. External APIs and distributed consistency

A database transaction cannot roll back a Stripe HTTP request. Never hold a database transaction or row lock while waiting for a payment provider or slow remote service. Example durable operation workflow:

1. Short transaction: persist payment operation with unique identifier and stable provider idempotency key; commit.
2. Outside transaction: call provider with that key.
3. Short transaction: record known outcome and associated ledger/state changes. Timeout is UNKNOWN, not automatically FAILED.
4. Reconcile using authoritative provider state/webhooks/recovery worker. Reuse idempotency key within provider-supported semantics; do not blindly repeat an uncertain money-moving action.
5. Use unique constraints, conditional transitions and operation-level audit records to handle duplicates.

A local transaction is not a distributed transaction. XA applies only to compatible transactional resources, not arbitrary HTTP endpoints. Across microservices consider Saga workflow with compensating actions, idempotent handlers and reconciliation. Compensation is a business action, not a database rollback.

## 11. Transactional events and outbox

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onPaymentCompleted(PaymentCompleted event) {
    // Best-effort local notification
}
```

Spring event listeners may run after successful commit; other phases are BEFORE_COMMIT, AFTER_ROLLBACK, AFTER_COMPLETION. After-commit work is not a reliable durable delivery guarantee. An application may crash after commit before the listener or publication succeeds. New database writes in an after-commit handler generally need a new transaction (REQUIRES_NEW) when appropriate.

Transactional outbox: in one local transaction, persist business changes and an outbox event row. A relay or CDC publishes later to Kafka. Mark progress safely; relay crashes may cause duplicate delivery. Consumers need idempotency/deduplication. Kafka transactions alone do not make relational DB updates and messages atomic together.

## 12. Testing and production considerations

- Test an exception after the first write: neither change committed.
- Test checked vs unchecked exception rollback rules and propagation behavior.
- Concurrent withdrawals of 80 and 70 from the same 100 balance: at most one succeeds.
- Verify idempotency, duplicate messages, uncertain provider responses and recovery.
- Test authorization, tenant scopes, validation, rollback-only, and DB constraints.
- Use a real PostgreSQL integration test (e.g. Testcontainers), with independent concurrent connections/transactions.
- Transactional tests often roll back by default and can hide commit-time errors; flush or exercise real commit boundaries where necessary.
- Keep transactions short; bound lock waits and retries, monitor pool saturation, deadlocks, slow queries and transaction duration.

## Revision questions

1. Atomicity vs isolation? All-or-nothing vs concurrency visibility/conflicts.
2. Why not save managed entities explicitly? Dirty checking flushes changes.
3. REQUIRED vs REQUIRES_NEW vs NESTED? Join/start vs independent vs savepoint.
4. Does a caught exception always roll back? No; consider rollback-only and exception rules.
5. Why not annotate private or self-invoked methods? Proxy cannot intercept them.
6. Does SERIALIZABLE eliminate all errors? No, serialization failures require retry.
7. Can @Transactional roll back Stripe/Kafka side effects? Not arbitrary external effects.
8. Why outbox? Persist event intent atomically with DB changes and relay reliably.
9. Why no network calls inside a database transaction? Resource holds, lock waits and non-atomic external side effects.
10. Which approach to choose? @Transactional default, TransactionTemplate for explicit boundaries, optimistic/atomic/pessimistic controls as workload requires.

Official documentation:
- https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html
- https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html
- https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html
- https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html
- https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html
- https://www.postgresql.org/docs/current/transaction-iso.html
