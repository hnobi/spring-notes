# 07 — Complete Transaction Management in Spring Boot

A practical guide for senior Java backend engineers. Start with the database concepts, then Spring's transaction infrastructure, concurrency, and distributed workflows. Examples use PostgreSQL, Spring Boot, Spring Data JPA and Hibernate. Other databases and transaction managers may have different isolation and locking behavior. Java snippets illustrate individual concepts; supporting imports, DTOs and application infrastructure are omitted where not essential.

## Contents

1. [Transaction fundamentals and ACID](#1-transaction-fundamentals-and-acid)
2. [Concurrency anomalies](#2-concurrency-anomalies)
3. [Isolation levels and MVCC](#3-isolation-levels-and-mvcc)
4. [Spring transaction management](#4-spring-transaction-management)
5. [Transaction propagation](#5-transaction-propagation)
6. [Rollback rules and failure handling](#6-rollback-rules-and-failure-handling)
7. [Locking and concurrency control](#7-locking-and-concurrency-control)
8. [Hibernate transaction lifecycle](#8-hibernate-transaction-lifecycle)
9. [Advanced transaction boundaries](#9-advanced-transaction-boundaries)
10. [Distributed transactions and reliable workflows](#10-distributed-transactions-and-reliable-workflows)
11. [Transactional events](#11-transactional-events)
12. [Production engineering and tests](#12-production-engineering-and-tests)

# 1. Transaction fundamentals and ACID

## 1.1 What is a transaction?

A transaction groups operations into a single logical unit of work. Suppose wallet A has £1,000 and B has £500. A transfer of £200 needs two related balance changes. Both should succeed together or neither should remain.

```sql
BEGIN;

UPDATE wallets SET balance = balance - 200 WHERE id = 1;
UPDATE wallets SET balance = balance + 200 WHERE id = 2;

COMMIT;
```

The total remains £1,500. If the application fails after the first update, rollback prevents the incomplete transfer from persisting. This demonstrates atomicity only; concurrency, sufficient balance, currency, authorization and ledger rules need additional checks explained later.

## 1.2 Commit, uncommitted changes and rollback

An executed SQL write is not necessarily committed. Within a transaction the writer can ordinarily see its own changes. Other transactions see them according to their isolation level. Commit completes the transaction and makes changes durable according to database configuration; rollback abandons the uncommitted transactional changes.

Consider PostgreSQL at READ COMMITTED with initial balance £1,000. A and B are separate database sessions.

| Step | Transaction A | Transaction B |
|---|---|---|
| 1 | BEGIN | BEGIN |
| 2 | UPDATE balance to 800 | |
| 3 | SELECT returns 800 | SELECT returns 1000 |
| 4 | COMMIT | |
| 5 | | SELECT returns 800 |

If A had executed ROLLBACK instead, B's next read would still return £1,000. The two alternatives are mutually exclusive. Rollback does not undo a previously committed transaction or external API calls. A business refund is a new transaction; in PostgreSQL sequence values may also remain consumed after rollback.

## 1.3 Auto-commit and explicit transaction boundaries

With JDBC auto-commit enabled, each statement is normally its own transaction. Running a debit followed by a credit in separate auto-committed statements can leave a partial transfer if the second fails.

A JDBC example of explicit transaction demarcation:

```java
try (Connection c = dataSource.getConnection()) {
    c.setAutoCommit(false);
    try (PreparedStatement debit = c.prepareStatement(
             "UPDATE wallets SET balance = balance - ? WHERE id = ?");
         PreparedStatement credit = c.prepareStatement(
             "UPDATE wallets SET balance = balance + ? WHERE id = ?")) {

        debit.setBigDecimal(1, amount);
        debit.setLong(2, fromId);
        if (debit.executeUpdate() != 1) throw new SQLException("Sender not found");

        credit.setBigDecimal(1, amount);
        credit.setLong(2, toId);
        if (credit.executeUpdate() != 1) throw new SQLException("Receiver not found");

        c.commit();
    } catch (SQLException | RuntimeException ex) {
        c.rollback();
        throw ex;
    }
}
```

This is illustrative JDBC code, not a complete money-transfer implementation. The transaction manager normally manages connection acquisition, auto-commit, commit, rollback, cleanup and resource reuse in Spring. Do not manually change auto-commit or close a Spring-managed transactional connection.

## 1.4 ACID

| Property | Explanation | Example |
|---|---|---|
| Atomicity | All changes within the unit commit or are rolled back | Debit and credit occur together |
| Consistency | Valid transactions and database constraints preserve invariants | Non-negative balance and valid references |
| Isolation | Rules govern visibility and conflicts between concurrent transactions | Two withdrawals cannot both consume the same funds when appropriate controls are used |
| Durability | Committed data survives failures within the database's durability guarantees | Transfer survives process restart |

Consistency is not automatically guaranteed by putting arbitrary buggy logic inside a transaction. Define and enforce invariants. Durability also depends on storage, database settings, replication topology and the failure model. Durability is not the same as availability or backup/recovery.

# 2. Concurrency anomalies

Two concurrent transactions can each execute valid statements and still produce an invalid combined outcome. Understand these anomalies before learning isolation.

## 2.1 Dirty read

A reads a value written by B that B has not committed.

| Step | Transaction A (writer) | Transaction B (reader) |
|---|---|---|
| 1 | BEGIN | BEGIN |
| 2 | Update balance from 1000 to 800 | |
| 3 | | Reads 800 (dirty read) |
| 4 | ROLLBACK | |

B saw a value that never became committed. PostgreSQL does not allow this even at READ UNCOMMITTED. READ COMMITTED and higher prevent dirty reads under the SQL standard.

## 2.2 Non-repeatable read

The same transaction reads the same row twice, but the second result differs because another transaction committed a modification.

| Step | Transaction A | Transaction B |
|---|---|---|
| 1 | SELECT wallet ID 1 → 1000 | |
| 2 | | UPDATE balance to 800 |
| 3 | | COMMIT |
| 4 | SELECT wallet ID 1 → 800 | |

Both values were committed when read. Under PostgreSQL READ COMMITTED this is permitted because each statement sees a new snapshot. REPEATABLE READ prevents it for ordinary reads of other transactions' changes.

## 2.3 Phantom read

A predicate/range query is executed twice and the matching set of rows changes as a result of another transaction's committed insert, delete or update.

```sql
SELECT id, amount FROM payments WHERE amount >= 100;
```

| Step | Transaction A | Transaction B |
|---|---|---|
| 1 | Reads IDs 101, 102, 103 | |
| 2 | | INSERT payment 104, amount 250 |
| 3 | | COMMIT |
| 4 | Repeats query: IDs 101–104 | |

Payment 104 is the phantom. A row updated into or out of the query condition can also change the result set. A non-repeatable read focuses on a row's value; a phantom focuses on which records match a predicate.

The SQL standard permits phantoms at REPEATABLE READ, but PostgreSQL's snapshot-based REPEATABLE READ prevents them.

## 2.4 Lost update

Balance = 100. Two concurrent withdrawals of 80 and 70 use read-modify-write logic.

| Step | A | B |
|---|---|---|
| 1 | Reads 100 | Reads 100 |
| 2 | Computes new balance 20 | Computes new balance 30 |
| 3 | Writes 20, commits | |
| 4 | | Writes 30, commits |

B overwrites A's update; both requests may report success. The problem is not a dirty read: both originally read committed data. At READ COMMITTED an ordinary read followed by an absolute-value update does not protect the invariant. Use an atomic conditional update, row locks, or optimistic version checks (section 7).

## 2.5 Write skew

Unlike lost update, concurrent transactions modify different rows. Imagine two engineers are on call, and at least one must always remain available.

| Step | Transaction A | Transaction B |
|---|---|---|
| 1 | Reads both engineers as available | Reads both engineers as available |
| 2 | Marks engineer 1 unavailable | Marks engineer 2 unavailable |
| 3 | Commits | Commits |

No row was overwritten, but the combined result violates the invariant. PostgreSQL REPEATABLE READ can permit this because snapshot isolation alone does not guarantee serializability. SERIALIZABLE can detect the conflicting dependency pattern and abort a transaction; alternatively design explicit synchronization around a shared guard/aggregate row or enforce a suitable DB constraint.

# 3. Isolation levels and MVCC

## 3.1 What isolation controls

Isolation determines how a transaction interacts with others executing concurrently: what versions its reads can see and which conflicts are permitted or cause failure. It is different from propagation, which controls whether Spring method invocations share or create transactions.

SQL-standard minimum guarantees:

| Isolation | Dirty reads | Non-repeatable reads | Phantoms |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented |

These are minimum guarantees, not an exact account of every DB engine. PostgreSQL-specific behavior follows.

## 3.2 READ_UNCOMMITTED

The weakest standard level theoretically permits reading uncommitted changes. In PostgreSQL it behaves as READ COMMITTED, so dirty reads still do not occur. Do not choose this level to attempt to read dirty data on PostgreSQL. Avoid relying on it for business-critical decisions across databases.

```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
public void example() { /* PostgreSQL treats as READ_COMMITTED */ }
```

## 3.3 READ_COMMITTED

Default on PostgreSQL. An ordinary SELECT sees a snapshot of rows committed before that statement began, plus the transaction's own changes. A later SQL statement in the same transaction may see newer committed rows.

```sql
-- Session A
BEGIN ISOLATION LEVEL READ COMMITTED;
SELECT balance FROM wallets WHERE id = 1; -- 1000

-- Session B commits a change to 800

-- Session A
SELECT balance FROM wallets WHERE id = 1; -- 800
COMMIT;
```

This is appropriate for many CRUD requests and short writes when appropriate constraints and locking/atomic updates enforce business rules. It prevents dirty reads, but permits non-repeatable reads and phantoms. Do not depend on a stable multi-query snapshot or naive read-modify-write for balance changes.

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void updatePaymentStatus() { /* use appropriate state checks */ }
```

## 3.4 REPEATABLE_READ

In PostgreSQL, the transaction uses a stable snapshot taken at its first non-transaction-control statement. Repeated ordinary reads do not see commits made by other transactions after that snapshot. It sees its own writes.

In the preceding two-session example, A reads 1000 twice, even if B commits 800 between reads. When A finishes and begins a fresh transaction, it can see the newer committed balance. PostgreSQL also prevents phantom reads at this level, unlike the SQL standard minimum.

```java
@Transactional(readOnly = true, isolation = Isolation.REPEATABLE_READ)
public PaymentReport buildReport() {
    // Multiple queries that must use one consistent database snapshot
    return reportQueries.build();
}
```

Useful for multi-query consistent reports. It is not a guarantee that all concurrent write invariants are preserved: write skew remains possible. A concurrent update conflict can cause a serialization failure requiring a fresh transaction. Keep snapshot transactions short to avoid retaining old row versions for too long.

## 3.5 SERIALIZABLE

The strongest standard isolation level guarantees that successfully committed concurrent transactions have outcomes consistent with some one-at-a-time execution order. It does not mean every request literally executes sequentially.

PostgreSQL uses serializable snapshot isolation (SSI) to detect unsafe dependency patterns. When necessary it aborts one transaction with SQLSTATE 40001. The application should retry the entire operation in a fresh transaction if the operation is safe to retry.

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void enforceCrossRowInvariant() {
    // Read relevant rows, verify invariant, then update.
}
```

Use this when invariants span multiple reads/writes and explicit locking or constraints are less appropriate. A transaction can fail at commit, so no external side effects should be based on results before successful commit. Serializable has trade-offs: aborted attempts, retry overhead and workload-dependent contention. It is not automatically the best level for every endpoint.

## 3.6 DEFAULT and database differences

```java
@Transactional(isolation = Isolation.DEFAULT)
public void ordinaryOperation() { /* uses configured underlying isolation */ }
```

DEFAULT delegates to the underlying transaction system. It is not a separate SQL isolation level. PostgreSQL commonly defaults to READ COMMITTED; do not assume the same defaults or implementation details for MySQL/InnoDB or SQL Server.

Isolation settings normally take effect when starting a new physical transaction. If a REQUIRED method joins an existing transaction, it cannot silently turn that transaction into SERIALIZABLE. Configure manager validation when incompatible settings must be rejected.

## 3.7 MVCC and snapshots

MVCC means multi-version concurrency control. PostgreSQL keeps versions of rows and applies visibility rules to determine which version a snapshot can read. Suppose A updates a wallet from 1000 to 800 without committing. An ordinary concurrent SELECT can often read the earlier committed version (1000) rather than wait for A's write lock.

```mermaid
flowchart LR
  R1[Committed old version: 1000] --> R2[Uncommitted new version: 800]
  B[Reader with earlier snapshot] --> R1
  A[Writing transaction] --> R2
```

MVCC improves read/write concurrency; it does not eliminate write conflicts or locks. Long-running transactions can retain old versions, inhibit vacuum cleanup and increase table/index bloat. PostgreSQL REPEATABLE READ uses a transaction snapshot; READ COMMITTED uses statement snapshots. An ordinary reader and a locking SELECT do not have identical behavior.

## 3.8 Practical choice

| Need | Starting approach |
|---|---|
| Fetch payment details | READ COMMITTED |
| Multi-query report requiring one snapshot | REPEATABLE READ on PostgreSQL |
| Debit one contested balance | READ COMMITTED plus atomic conditional update or row lock |
| Low-contention entity editing | READ COMMITTED plus optimistic version checking |
| Cross-row invariant | Constraints, shared guard row, or SERIALIZABLE with retry |

Choose based on the invariant and actual database behavior, not the perceived strength of an annotation.

# 4. Spring transaction management

## 4.1 Declarative management

Use Spring's annotation (not the similarly named Jakarta annotation when you need Spring-specific settings).

```java
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class WalletService {
    private final WalletRepository wallets;

    @Transactional
    public void transfer(Long senderId, Long receiverId, BigDecimal amount) {
        Wallet sender = wallets.findById(senderId).orElseThrow();
        Wallet receiver = wallets.findById(receiverId).orElseThrow();
        sender.debit(amount);
        receiver.credit(amount);
    }
}
```

This explains transaction demarcation, not production concurrency protection. The full locking example is in section 7. The entities are managed inside the transaction; modifying managed properties is enough for Hibernate dirty checking.

Spring Boot generally enables transaction management automatically when relevant transaction manager infrastructure is available. In manual Spring configuration, @EnableTransactionManagement activates annotation-driven transaction management.

## 4.2 How it works internally

```mermaid
flowchart TD
    A[Controller or other caller] --> B[Spring AOP proxy]
    B --> C[TransactionInterceptor]
    C --> D[Transaction manager starts or joins transaction]
    D --> E[Target service method]
    E --> F[Flush if necessary and complete transaction]
    F --> G[Commit or rollback as appropriate]
```

TransactionInterceptor reads transaction attributes and uses the configured transaction manager to acquire/join resources. The business method executes, then the transaction advice determines completion. A JDBC transaction normally uses a connection bound to the current thread; JPA additionally coordinates an EntityManager and persistence context. When joining an outer transaction, the inner method does not physically commit the shared transaction.

| Interface/class | Responsibility |
|---|---|
| TransactionInterceptor | Applies declarative transaction behavior around method invocation |
| PlatformTransactionManager | Imperative abstraction for obtaining, committing and rolling back transactions |
| JpaTransactionManager | Coordinates JPA persistence resources for one EntityManagerFactory |
| JdbcTransactionManager / DataSourceTransactionManager | Manages local JDBC transactions |
| JtaTransactionManager | Integrates with JTA/XA-capable infrastructure |
| TransactionSynchronizationManager | Tracks thread-bound resources and synchronization in imperative transaction management |
| ReactiveTransactionManager | Transaction support for reactive pipelines via Reactor context |

## 4.3 @Transactional options

| Property | Default | Responsibility |
|---|---|---|
| propagation | REQUIRED | Join/create/suspend rules |
| isolation | DEFAULT | Database isolation when beginning a transaction |
| readOnly | false | Read-only optimization hint |
| timeout | System default | Transaction timeout in seconds, support depends on manager |
| timeoutString | Empty | Property-based timeout value |
| rollbackFor | RuntimeException/Error by default | Additional exception types to roll back |
| noRollbackFor | None | Exclude exception types from rollback |
| transactionManager / value | Default manager | Choose manager by qualifier/name |
| label | None | Descriptive labels for supported manager-specific behavior |

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 10,
    rollbackFor = IOException.class
)
public void processPayment() throws IOException {
    // Database operations
}
```

Timeouts are not a universal wall-clock cancellation mechanism for arbitrary Java or network calls. Configure database statement/lock timeouts and network timeouts separately.

## 4.4 Service boundaries and repository defaults

Spring Data JPA inherited CRUD reads are normally read-only transactional, inherited writes normally transactional. Declared repository query methods do not automatically get transaction settings solely because they are declared in the interface. Modifying queries require an active transaction.

Place transaction boundaries at the service/use-case level when several operations must succeed atomically. Two calls to repository.save outside an encompassing transaction can commit independently.

```java
@Transactional
public void createOrder() {
    orderRepository.save(order);
    orderItemRepository.saveAll(items);
    outboxRepository.save(event);
}
```

All repositories must participate in the same transaction manager/database for local atomicity.

## 4.5 Programmatic management: TransactionTemplate

Use when the transaction boundary should be an explicit subsection of a method.

```java
@Service
@RequiredArgsConstructor
public class SettlementService {
    private final TransactionTemplate transactionTemplate;
    private final SettlementRepository settlements;

    public Long prepareSettlement() {
        return transactionTemplate.execute(status -> {
            Settlement settlement = settlements.save(new Settlement());
            return settlement.getId();
        });
    }
}
```

Use executeWithoutResult for void work and status.setRollbackOnly() when deliberately returning instead of throwing. The template is thread-safe for execution when its configuration is not mutated concurrently. Default REQUIRED may join an existing transaction; design orchestration to run outside a transaction, or configure explicit propagation when independent semantics are required.

Lower-level alternative:

```java
TransactionDefinition definition = new DefaultTransactionDefinition();
TransactionStatus status = transactionManager.getTransaction(definition);
try {
    // database work
} catch (RuntimeException | Error ex) {
    transactionManager.rollback(status);
    throw ex;
}
transactionManager.commit(status);
```

Prefer TransactionTemplate rather than reproducing lifecycle and exception handling. Commit itself can fail; do not blindly call rollback after a failed commit, because completion may already have happened.

# 5. Transaction propagation

Propagation decides what happens when an annotated method is invoked with or without an existing transaction. It is not an isolation level.

| Propagation | When transaction exists | When no transaction exists |
|---|---|---|
| REQUIRED | Join it | Start |
| REQUIRES_NEW | Suspend it; start independent transaction | Start |
| SUPPORTS | Join it | Run without actual transaction |
| MANDATORY | Join it | Throw |
| NOT_SUPPORTED | Suspend it | Run without actual transaction |
| NEVER | Throw | Run without actual transaction |
| NESTED | Create savepoint if supported | Start |

Examples assume calls cross a Spring proxy, e.g. from OrderService to InventoryService, and use the same transaction manager.

## 5.1 REQUIRED (default)

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final InventoryService inventory;

    @Transactional
    public void placeOrder() {
        inventory.reserve();
        // persist order
    }
}

@Service
class InventoryService {
    @Transactional(propagation = Propagation.REQUIRED)
    public void reserve() {
        // persist reservation
    }
}
```

One physical transaction; inventory and order commit together. If reserve throws an unchecked exception and it escapes, the shared transaction rolls back. An inner method finishing normally does not mean its changes are committed yet. Good default for operations belonging to the same business unit.

## 5.2 REQUIRES_NEW

```java
@Service
class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordAttempt(Long operationId) {
        // store independent audit record
    }
}
```

```mermaid
sequenceDiagram
    participant O as Outer transaction
    participant I as Independent transaction
    O->>O: BEGIN
    O->>I: Suspend outer and BEGIN inner
    I->>I: COMMIT audit attempt
    I-->>O: Resume outer
    O->>O: ROLLBACK business operation
```

Audit attempt remains even after outer rollback. It should record an attempt, not claim business success before that outcome is known. If inner fails and exception escapes, outer can roll back too; if properly caught, outer is not automatically marked rollback-only by the independent inner transaction.

The outer connection and locks may remain held while inner needs another connection. If every active request holds one outer connection while waiting for an inner connection, the pool can exhaust. If inner needs rows locked by outer, it can block. Use selectively.

## 5.3 NESTED

A nested scope uses a savepoint in the same physical transaction when supported.

```sql
BEGIN;
INSERT INTO orders (...) VALUES (...);
SAVEPOINT optional_discount;
-- attempt optional database work
ROLLBACK TO SAVEPOINT optional_discount;
-- continue other work
COMMIT;
```

```java
@Transactional(propagation = Propagation.NESTED)
public void applyOptionalDiscount() { /* database work */ }
```

If nested work fails, the caller may catch the failure and continue after partial rollback. If the outer transaction rolls back, successful nested work rolls back too. Unlike REQUIRES_NEW, it does not independently commit.

Typically implemented using JDBC savepoints with a compatible transaction manager. JPA does not provide portable nested entity transactions; savepoint rollback does not necessarily restore managed entity state. Do not assume JpaTransactionManager supports this out of the box.

| Scenario | REQUIRED | REQUIRES_NEW | NESTED |
|---|---|---|---|
| Physical transactions | 1 | 2 | 1 |
| Inner successful and outer fails | Both roll back | Inner can remain committed | Both roll back |
| Inner fails, caller catches | Shared rollback-only possible | Outer may continue | Partial rollback if supported |
| Extra connection | No additional for same transaction | Usually yes | Usually no |

## 5.4 SUPPORTS

```java
@Transactional(propagation = Propagation.SUPPORTS, readOnly = true)
public List<Currency> getCurrencies() { return currencies.findAll(); }
```

Joins an existing transaction; otherwise the method executes without an actual encompassing transaction. Individual repository methods may still start their own transactions. Useful for optional transactional participation, not for work that must have one consistent snapshot.

## 5.5 MANDATORY

```java
@Transactional(propagation = Propagation.MANDATORY)
public void recordLedgerEntry() { /* persist ledger entry */ }
```

Requires a caller-owned transaction. Calling from a non-transactional context fails. Useful for a component that should only operate as part of a larger atomic use case.

## 5.6 NOT_SUPPORTED

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public ProviderResult contactProvider() { return provider.fetchStatus(); }
```

Suspends an existing transaction and executes without that transaction. This does not release the outer transaction's held locks/resources. For slow external network operations, design the outer workflow with no active transaction rather than simply suspending one.

## 5.7 NEVER

```java
@Transactional(propagation = Propagation.NEVER)
public void coordinatePaymentWorkflow() { /* orchestrate short transactions */ }
```

Fails if called inside an existing transaction. Can enforce that an orchestration method must not run under an ambient DB transaction. Individual calls to other beans may create their own local transactions.

# 6. Rollback rules and failure handling

## 6.1 Checked and unchecked exceptions

By default Spring rolls back for RuntimeException (unchecked) and Error. An ordinary checked exception does not automatically cause rollback. Spring Framework 6.2+ can configure a global all-exceptions rollback default; check application settings.

```java
@Transactional
public void transfer() {
    walletRepository.debit(...);
    throw new IllegalStateException("Credit failed");
}
```

If this unchecked failure escapes the advised method, Spring marks the transaction for rollback. Debit is not committed.

```java
@Transactional(rollbackFor = IOException.class)
public void importPayments() throws IOException {
    // database changes and validated parsing
    throw new IOException("Input could not be read");
}
```

The checked IOException now triggers rollback. Use rollbackFor = Exception.class when the unit should roll back for checked and unchecked exceptions, understanding that Error already rolls back by default. Use noRollbackFor for deliberate exceptions that should not abort valid work, but it cannot recover a transaction the DB or provider already marked failed.

## 6.2 Caught exceptions

```java
@Transactional
public void process() {
    repository.save(payment);
    try {
        validateFurther();
    } catch (IllegalArgumentException ex) {
        log.warn("Validation failed");
    }
}
```

The proxy sees a normal return, so it may commit. A log entry or returning an error DTO is not a rollback instruction. Prefer validation before database mutation and rethrow failures that invalidate the unit. A persistence error may also make the transaction rollback-only even if caught.

If a normal return is deliberately needed:

```java
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```

This explicitly marks the current transactional scope, but should only be used where that scope is actually active. Use TransactionTemplate's status.setRollbackOnly() for programmatic management.

## 6.3 UnexpectedRollbackException

Outer REQUIRED calls inner REQUIRED through a separate bean's proxy. Inner throws a RuntimeException; the inner interceptor marks the shared transaction rollback-only. Outer catches the exception and returns normally. At outer completion Spring cannot commit that transaction and throws UnexpectedRollbackException.

| Outer | Inner |
|---|---|
| Starts transaction | Joins existing transaction |
| Calls inner | Throws unchecked failure |
| Catches failure | Marks shared transaction rollback-only |
| Attempts commit | Shared transaction rolls back |

Do not hide this by blindly using REQUIRES_NEW. Decide whether the work really should be independent, atomic, or savepoint-based. PostgreSQL statement errors can leave the transaction aborted until rollback (or rollback to a suitable savepoint). Retrying a SQL statement inside an aborted transaction is not sufficient.

## 6.4 Flush/commit-time failures and retry

A method returning normally does not guarantee the transaction has committed. Hibernate may flush pending SQL on transaction completion; constraint failures, deadlocks or serialization conflicts can surface then. Catch the error outside the transaction boundary to retry a full unit with a fresh transaction and revalidated business state. Do not retry external side effects without a deliberate idempotency/reconciliation protocol.

# 7. Locking and concurrency control

## 7.1 Optimistic locking

Assumes conflicts are relatively uncommon. Add a version field:

```java
import jakarta.persistence.Version;

@Entity
class Wallet {
    @Id private Long id;
    @Version private Long version;
    private BigDecimal balance;
}
```

Conceptually Hibernate performs:

```sql
UPDATE wallets
SET balance = 20, version = version + 1
WHERE id = 1 AND version = 3;
```

A and B originally read version 3. A updates successfully to version 4; B's update with version 3 affects zero rows, triggering an optimistic locking failure. This can appear during flush or commit. A retry must reload current state, revalidate sufficient balance and repeat the complete business unit in a new transaction. Use bulk JPQL updates carefully because automatic optimistic version checks are bypassed unless explicitly applied.

Best for records with low/moderate contention and user editing. Under heavy conflicts excessive retries can degrade throughput.

## 7.2 Pessimistic locking

Acquires a database lock before performing dependent operations. A competing writer must wait or fail according to DB/lock configuration.

```java
import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.Lock;

@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT w FROM Wallet w WHERE w.id = :id")
Optional<Wallet> findByIdForUpdate(@Param("id") Long id);
```

Typical PostgreSQL SQL:

```sql
BEGIN;
SELECT * FROM wallets WHERE id = 1 FOR UPDATE;
-- read and check current balance, then update
COMMIT;
```

Ordinary MVCC readers may still see a committed version; the row lock mainly prevents conflicting writes/locking reads. PESSIMISTIC_READ and PESSIMISTIC_WRITE have provider/DB-specific lock mappings. PESSIMISTIC_FORCE_INCREMENT also forces a version increment for versioned entities.

Example of locking two wallets in consistent ID order:

```java
@Transactional
public void transfer(Long from, Long to, BigDecimal amount) {
    if (from.equals(to) || amount == null || amount.signum() <= 0) {
        throw new IllegalArgumentException("Invalid transfer");
    }

    long first = Math.min(from, to);
    long second = Math.max(from, to);
    Wallet a = wallets.findByIdForUpdate(first).orElseThrow();
    Wallet b = wallets.findByIdForUpdate(second).orElseThrow();

    Wallet sender = from.equals(first) ? a : b;
    Wallet receiver = from.equals(first) ? b : a;

    if (!sender.getCurrency().equals(receiver.getCurrency())) {
        throw new IllegalArgumentException("Currency mismatch");
    }

    if (sender.getBalance().compareTo(amount) < 0) {
        throw new InsufficientBalanceException();
    }
    sender.debit(amount);
    receiver.credit(amount);
}
```

Assume a RuntimeException for insufficient balance and a prior authorization/tenant-scoped lookup. This demonstrates concurrency and atomicity, not a complete financial ledger. Real systems need immutable ledger records, unique operation identifiers, precision rules, audit and reconciliation.

## 7.3 Atomic conditional updates

For a single balance change, let the database perform check and update atomically:

```java
@Modifying(flushAutomatically = true, clearAutomatically = true)
@Query("""
    UPDATE Wallet w SET w.balance = w.balance - :amount
    WHERE w.id = :id AND w.balance >= :amount
    """)
int debitIfAvailable(@Param("id") Long id,
                     @Param("amount") BigDecimal amount);
```

```java
@Transactional
public void withdraw(Long walletId, BigDecimal amount) {
    if (amount == null || amount.signum() <= 0) {
        throw new IllegalArgumentException("Invalid amount");
    }
    if (wallets.debitIfAvailable(walletId, amount) != 1) {
        throw new InsufficientBalanceException();
    }
    // Insert matching ledger entry in the same transaction
}
```

In PostgreSQL READ COMMITTED, a conflicting updater waits and rechecks the condition against the updated version. An affected-row count of zero means the row was not matched, which may be insufficient balance or a missing/out-of-scope wallet. Scope the query to the authorized tenant, enforce positive inputs and appropriate DB constraints. For transfers, credit and debit and related ledger writes remain in the same transaction. Use deterministic locking order for multiple contended rows.

Bulk DML bypasses entity dirty checking and automatic version handling; clearing detaches previously loaded entities. Do not keep modifying stale objects afterward.

## 7.4 Deadlocks

A locks wallet 1 then waits for wallet 2; B locks wallet 2 then waits for wallet 1. Neither can proceed. PostgreSQL detects the cycle and aborts one transaction (SQLSTATE 40P01).

```mermaid
flowchart LR
 A[Transaction A holds wallet 1] -->|waits for wallet 2| B[Transaction B holds wallet 2]
 B -->|waits for wallet 1| A
```

Reduce deadlocks by acquiring locks in consistent order, keeping transactions short, indexing targeted queries, and avoiding slow external calls. DB deadlock detection is still necessary. A lock wait is not necessarily a deadlock; it may end when the holder commits. Consider lock_timeout/statement_timeout and NOWAIT for fail-fast behavior. SKIP LOCKED may be appropriate for claiming queue jobs but produces an inconsistent view unsuitable for general financial balance checks.

## 7.5 Retrying conflicts

Use a coordinator outside the failed transaction, with bounded retry and backoff. Retry only classified transient failures. PostgreSQL 40001 (serialization failure) and 40P01 (deadlock) are common retry candidates; optimistic lock failures may also be retryable with fresh state.

```java
public void executeTransfer(TransferRequest request) {
    // This method has no ambient transaction.
    for (int attempt = 1; attempt <= 3; attempt++) {
        try {
            transactionalTransferService.transfer(request);
            return; // proxy has completed the commit
        } catch (OptimisticLockingFailureException | CannotSerializeTransactionException ex) {
            if (attempt == 3) throw ex;
            backoff(attempt);
        }
    }
}
```

The caught Spring exception types are examples; actual translation can vary by driver/provider, including deadlock subclasses or wrapped commit failures. Classify causes carefully rather than broadly retrying all exceptions. Ensure idempotency before retrying operations if outcome might be uncertain. Do not retry an insufficient-balance business failure.

| Technique | Main advantage | Main cost |
|---|---|---|
| Optimistic @Version | Avoid holding application-requested row locks across read/check | Conflict retries |
| Pessimistic row lock | Serialize dependent reads and updates on contested rows | Lock waiting/deadlocks |
| Conditional atomic update | Single DB operation for simple invariant | Limited to expressible predicates; bulk DML implications |
| SERIALIZABLE | Protect complex cross-row consistency through isolation | Serialization aborts/retry |

# 8. Hibernate transaction lifecycle

## 8.1 Persistence context and entity states

A persistence context tracks managed entity identity and changes (first-level cache).

| State | Meaning |
|---|---|
| Transient/new | Java object not associated with persistence context |
| Managed | Tracked in current context; changes can be flushed |
| Detached | Previously managed, no longer tracked |
| Removed | Scheduled for deletion in current context |

```java
@Transactional
public void changeStatus(Long paymentId) {
    Payment p = payments.findById(paymentId).orElseThrow();
    p.setStatus(PaymentStatus.COMPLETED);
    // Managed entity: Hibernate detects the change.
}
```

Dirty checking compares tracked entity state, then schedules SQL as appropriate. First-level cache means repeated entity lookup may return an existing managed object even when the database snapshot changed. Use explicit refresh/clear or scalar/JDBC queries to demonstrate underlying isolation; refreshing has its own consistency implications.

## 8.2 Flush is not commit

Flush synchronizes pending persistence-context changes to the database by executing SQL within the active transaction. Commit ends the transaction. SQL executed during flush is still uncommitted and can be rolled back.

| Action | Effect |
|---|---|
| save | Persist or merge via Spring Data; SQL timing varies |
| flush | Synchronize pending managed changes with the DB |
| saveAndFlush | Save then flush pending changes; not a commit |
| commit | Complete the physical transaction |

Hibernate may flush before a query, when explicitly requested, or at commit. Generation strategies such as IDENTITY can require earlier inserts. Use returned saved entity if merge creates a different managed instance. Do not assume every save issues SQL immediately.

## 8.3 Lazy loading and read-only transactions

A lazy association may require an active persistence context to initialize. Access after detachment can throw LazyInitializationException. Fetch required data intentionally in the transaction, preferably return DTOs; avoid N+1 queries using appropriate fetch joins, projections, entity graphs or batch fetch. Avoid solving this by making everything eager or depending on open-session-in-view.

```java
@Transactional(readOnly = true)
public PaymentSummary getPayment(Long id) {
    return PaymentSummary.from(payments.findById(id).orElseThrow());
}
```

readOnly is a hint permitting provider/driver optimizations (Hibernate may skip normal dirty checking/automatic flushing). It is not a universal enforcement mechanism or authorization control. PostgreSQL can reject writes in an actual database READ ONLY transaction, but that is distinct from relying on an annotation. readOnly does not automatically provide REPEATABLE READ isolation.

# 9. Advanced transaction boundaries

## 9.1 AOP self-invocation

```java
@Service
class PaymentService {
    public void process() {
        this.savePayment();
    }

    @Transactional
    public void savePayment() { /* database write */ }
}
```

The internal call bypasses standard Spring AOP advice; savePayment's annotation is not applied independently. An existing transaction could still be active.

Fix by moving the transactional method to a separate Spring bean:

```java
@Service
class PaymentPersistence {
    @Transactional
    public void savePayment() { /* database write */ }
}

@Service
@RequiredArgsConstructor
class PaymentService {
    private final PaymentPersistence persistence;
    public void process() {
        persistence.savePayment();
    }
}
```

Private/static methods are not advised by ordinary Spring proxies; final methods/classes are restricted for class-based proxies. Interface proxies intercept interface calls. Modern class proxy support can also include protected and package-visible methods, but public service entry points are safest for clear boundaries. Manually creating a service with new also bypasses Spring. Class-level @Transactional supplies defaults; method declarations can override them.

## 9.2 Async and thread-local transactions

```java
@Async
@Transactional
public void persistNotification() {
    // worker thread has its own transaction when properly proxied
}
```

An imperative transaction is normally thread-bound. It does not follow tasks started through @Async, CompletableFuture or arbitrary threads. The worker needs its own transaction and error handling. Use a separate bean and ensure both async and transactional advice are active. Never assume a caller's transaction can roll back already committed worker changes. Do not launch asynchronous work that depends on uncommitted state before commit; use durable outbox if reliable delivery matters.

Reactive Spring transaction management uses a Reactor context and compatible reactive manager; use TransactionalOperator or appropriately annotated reactive methods. Do not transfer imperative JPA assumptions directly to R2DBC.

## 9.3 Multiple transaction managers

```java
@Transactional(transactionManager = "ordersTransactionManager")
public void writeOrder() { /* orders database */ }

@Transactional(transactionManager = "ledgerTransactionManager")
public void writeLedger() { /* separate ledger database */ }
```

Configure named managers and their resource factories explicitly. Two local managers are not one atomic distributed transaction. A method annotated with one manager does not automatically include every other data source or broker in the same atomic commit.

## 9.4 Timeouts and transaction boundaries

Keep transactions short. Avoid calling Stripe, Kafka, email services or slow remote HTTP endpoints while holding row locks or DB connections. Separate short database units from network calls. A transaction timeout is different from JDBC query timeout, pool acquisition timeout, lock timeout and provider HTTP timeout. Configure each according to failure and latency budgets.

```java
@Transactional(timeout = 5)
public void reserveInventory() { /* short DB-only unit */ }
```

Timeouts may only apply to newly started transactions; they do not universally interrupt an arbitrary Java operation. For a long report, balance snapshot consistency against resource retention. For bulk writes, use bounded batches when business semantics allow independent commits.

# 10. Distributed transactions and reliable workflows

## 10.1 Local versus distributed transactions

Local transactions coordinate one database resource. A distributed workflow spans multiple autonomous services, databases or payment providers. Spring's local @Transactional cannot undo an HTTP request or guarantee that PostgreSQL and a separately published Kafka event commit atomically.

## 10.2 Two-phase commit (2PC / XA)

A coordinator asks compatible transactional participants to prepare (phase 1), then decides commit or rollback (phase 2). Prepared participants may hold resources until the coordinator's durable decision is recovered. JTA/XA integrates with compatible resource managers. Costs include coordination latency, in-doubt transactions, operational complexity and reduced availability during certain failures. An arbitrary HTTP payment API is not an XA participant.

## 10.3 Saga and compensation

A Saga decomposes a workflow into local transactions, each with a business-level forward action and, where feasible, compensation. For example:

```mermaid
flowchart LR
  A[Reserve inventory] --> B[Charge payment]
  B --> C[Confirm order]
  B -->|definite failure| D[Release inventory]
  C -->|irrecoverable failure| E[Initiate refund workflow]
```

Orchestration uses a coordinator to direct steps; choreography uses events to trigger steps. Compensations are new operations, not rollbacks of already committed data. They may themselves fail and require retry/reconciliation. An unknown payment outcome must be resolved before assuming failure and releasing resources when doing so would violate business rules.

## 10.4 Durable payment-operation workflow

Suppose Stripe succeeds but SafePay crashes before saving the outcome. An ordinary DB transaction cannot roll back Stripe. The workflow should record the intent before the network call.

1. **Transaction A:** persist a unique payment operation, stable provider idempotency key and initial durable state; commit.
2. **No DB transaction:** call provider using that same key.
3. **Transaction B:** persist authoritative result and related local ledger/status changes; commit.
4. If timeout/crash leaves outcome uncertain, mark/recover as UNKNOWN and reconcile using provider state, webhook events or recovery workers. Reuse a key according to provider guarantees; do not blindly retry an uncertain side effect.
5. Verify duplicate events/requests with unique constraints, stable identifiers and conditional state transitions.

```java
@Service
@RequiredArgsConstructor
class PaymentCoordinator {
    private final PaymentOperationService operations;
    private final PaymentProvider provider;

    @Transactional(propagation = Propagation.NEVER)
    public void execute(PaymentRequest request) {
        Operation operation = operations.prepare(request); // transactional and committed
        ProviderResult result;
        try {
            result = provider.charge(operation); // external operation, no DB transaction
        } catch (ProviderTimeoutException ex) {
            operations.markUnknown(operation.id()); // separate transaction
            return; // reconciliation will resolve uncertainty
        }
        operations.complete(operation.id(), result); // separate transaction
    }
}
```

Prepare/complete are invoked through a separate transactional bean. Treat the snippet as a workflow skeleton: define durable operation states, concurrency claims, safe result transitions, provider-specific error classification, duplicate handling and recovery for crashes at any point. A stable idempotency key is not automatically a complete business-level deduplication guarantee. Idempotency means repeating an operation with the same intended identity has no additional unintended effects. Database uniqueness and atomic state transitions often implement local idempotency; providers have their own key semantics.

## 10.5 Transactional outbox

Problem: save payment in PostgreSQL then publish Kafka message. A crash after commit but before publish loses the event. Publishing first risks emitting an event for a transaction that then rolls back.

```java
@Transactional
public void completePayment(Long id) {
    Payment payment = payments.findById(id).orElseThrow();
    payment.complete();
    outbox.save(new OutboxEvent(
        UUID.randomUUID(), "PaymentCompleted", id.toString()
    ));
}
```

Business state and outbox row commit together. A relay or CDC process publishes the durable event later. A crash after publishing but before marking progress can cause duplicate delivery, so consumers need idempotency (e.g. unique event ID in a processed-events table, stored in the same local transaction as consumer side effects). Use retries, monitoring and a recovery policy. Kafka's own transaction features do not make a relational DB write and arbitrary broker publish one atomic local transaction.

# 11. Transactional events

Spring application events are normally in-process notifications. @TransactionalEventListener binds a listener to a transaction phase.

```java
public record PaymentCompleted(Long paymentId) {}

@Transactional
public void complete(Long paymentId) {
    Payment payment = payments.findById(paymentId).orElseThrow();
    payment.complete();
    publisher.publishEvent(new PaymentCompleted(paymentId));
}

@Component
class PaymentListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onPaymentCompleted(PaymentCompleted event) {
        // Best-effort local follow-up
    }
}
```

| Phase | When | Example |
|---|---|---|
| BEFORE_COMMIT | Before successful commit is attempted | Additional same-transaction work; failure can abort |
| AFTER_COMMIT (default) | After successful commit | Best-effort notification/cache invalidation |
| AFTER_ROLLBACK | After rollback | Observe failed transaction |
| AFTER_COMPLETION | After commit or rollback | Completion monitoring/cleanup |

If there is no active transaction, transactional event listeners normally do not run unless fallbackExecution is enabled. A listener after commit cannot undo already committed business data. If it must write new durable DB changes, use a separate bean with an appropriate new transaction. A crash can occur before a local AFTER_COMMIT listener finishes; use an outbox for critical message delivery. Ordinary @EventListener and @TransactionalEventListener are different.

# 12. Production engineering and tests

## 12.1 Connection pools and contention

Pool size controls concurrent available connections, not request concurrency. A long transaction can occupy a connection while retaining locks or old snapshots. REQUIRES_NEW can require a second connection while an outer transaction still holds its first. Increasing pool size without measuring DB capacity may worsen throughput rather than fix the root problem.

Approximate concurrent connection demand using Little's Law for a stable workload: average throughput in transactions/second × average connection hold time in seconds. For example, 200 transactions/second × 0.05 seconds ≈ 10 concurrently occupied connections on average. Peaks, retries, per-request multiple connections and other workloads require headroom; size using measurements, database limits and service instance count.

Monitor transaction duration, pool acquisition wait, active/pending connections, lock waits, deadlocks, serialization failures, optimistic conflicts, slow queries, long snapshots and outbox lag. Avoid unbounded retries and application retry storms.

## 12.2 Test actual outcomes

Use PostgreSQL integration tests (e.g. Testcontainers), not only mocks or a different in-memory DB dialect.

| Test | Expected |
|---|---|
| Failure after debit | Debit and credit both rolled back |
| Checked exception | Matches configured rollback rule |
| Inner REQUIRED rollback-only | Outer commit cannot succeed |
| Inner REQUIRES_NEW and outer rollback | Independent inner record remains |
| Concurrent withdrawals 80 and 70 from 100 | At most one succeeds |
| Optimistic stale version | Conflict, no silent overwrite |
| Duplicate operation/webhook | One intended business effect |
| Provider timeout after possible success | Unknown/reconciliation, not automatic duplicate charge |
| Outbox relay duplicate | Consumer idempotency prevents duplicate side effect |
| Tenant mismatch | No foreign-tenant mutation or ledger access |

For concurrency tests use independent connections/threads, a barrier to synchronize competing requests, and assertions on committed state after both finish.

Spring transactional tests commonly roll back after each test. That is useful for isolation but can hide flush/commit-time failures. To verify actual commits, drive transactions from outside a test-managed transaction and inspect database state through a fresh transaction. In tests with asynchronous workers, do not assume the test transaction is shared by the worker.

## 12.3 Practical decisions

- Define the invariant, then decide transaction boundary, isolation and locking.
- Use service-level REQUIRED for a normal atomic use case.
- Validate rollback policy intentionally and never assume a caught error aborts work.
- Keep DB transactions short and avoid external calls within them.
- Protect contested balances using atomic updates, explicit row locks or optimistic version checks.
- Retries operate on fresh transactions and require safe idempotency behavior.
- Use durable operation records and outbox for cross-system workflows.
- Test concurrency, real commit failures, and uncertain provider outcomes.

## Official references

- [PostgreSQL BEGIN](https://www.postgresql.org/docs/current/sql-begin.html)
- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Spring @Transactional settings](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring transaction propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring rollback rules](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)
- [Spring programmatic transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)
- [Spring Data JPA transactionality](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html)
- [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [Spring transaction-bound events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
