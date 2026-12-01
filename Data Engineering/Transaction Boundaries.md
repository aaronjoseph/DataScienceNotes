---
tags:
  - system-design
  - backend
  - databases
---

## Overview

A **transaction boundary** defines exactly where a database transaction starts, which operations run inside it, what isolation guarantees apply, and under what conditions it commits or rolls back. In production backend systems, misconfigured transaction boundaries are among the **highest-impact bugs in PR reviews**:

- **Too narrow or silently bypassed:** Partial writes persist after a crash (for example, inventory is decremented without creating the order), violating business invariants.
- **Too wide (wrapping external network calls):** Database row locks and connection-pool slots stay pinned during slow HTTP timeouts, turning a third-party brownout into a full service outage.

Worse still, most transaction boundary bugs **pass local unit tests** (because mocked repositories never acquire real locks, proxies, or connection pools) and surface only under real production concurrency.

## Spring Boot `@Transactional` Mechanics and Pitfalls

Spring's declarative `@Transactional` annotation feels effortless—drop one annotation on a method and Spring handles `BEGIN`, `COMMIT`, and `ROLLBACK`. Understanding *how* Spring achieves this prevents the three most common production bugs[^spring-declarative].

### 1. Proxy-Based AOP Interception and the Self-Invocation Trap

Spring implements `@Transactional` using **AOP (Aspect-Oriented Programming) proxies** (JDK dynamic proxies for interfaces or CGLIB subclasses for concrete classes)[^spring-intro]. When Service A calls a `@Transactional` method on Service B, Spring actually routes the call through **Service B's proxy**, which opens a transaction before delegating to the underlying bean and commits or rolls back afterward.

**The Self-Invocation Trap:** If a non-transactional method inside `OrderService` calls another `@Transactional` method on **the same class** via `this.saveOrder()`, the call jumps directly inside the unwrapped bean instance and **completely bypasses the Spring proxy**. No transaction starts, and any `propagation`, `isolation`, or `rollbackFor` settings on the inner method are silently ignored[^spring-annotations].

```mermaid
sequenceDiagram
    participant Ctrl as OrderController
    participant Proxy as OrderService Proxy (AOP)
    participant Bean as OrderService (Raw Bean)
    participant DB as Database

    Note over Ctrl,DB: External call goes through proxy (WORKS)
    Ctrl->>Proxy: createOrder()
    Proxy->>DB: BEGIN TRANSACTION
    Proxy->>Bean: createOrder()
    Bean->>DB: INSERT order + decrement stock
    Bean-->>Proxy: return
    Proxy->>DB: COMMIT

    Note over Ctrl,DB: Self-invocation bypasses proxy (TRAP)
    Ctrl->>Proxy: handleCheckout() [no @Transactional]
    Proxy->>Bean: handleCheckout()
    Bean->>Bean: this.debitInventory() [@Transactional IGNORED!]
    Bean->>DB: UPDATE stock (auto-commit, no rollback!)
```

**Buggy vs Fixed Java Sketch (illustrative, not executed here):**

```java
// BUGGY: Self-invocation bypasses the Spring AOP proxy
@Service
public class CheckoutService {

    public void checkout(CheckoutRequest req) {
        validate(req);
        // Calling via `this` bypasses proxy -> @Transactional is NEVER applied!
        this.persistOrderAndDebitStock(req);
    }

    @Transactional
    public void persistOrderAndDebitStock(CheckoutRequest req) {
        orderRepo.save(req.toOrder());
        inventoryRepo.decrement(req.sku(), req.qty()); // If this throws, order is NOT rolled back!
    }
}

// CLEAN FIX 1: Extract a collaborating bean so the call crosses a proxy boundary
@Service
public class CheckoutService {
    private final OrderPersistenceService orderPersistence;

    public void checkout(CheckoutRequest req) {
        validate(req); // Runs outside transaction
        orderPersistence.persistOrderAndDebitStock(req); // Crosses proxy -> transactional!
    }
}

// CLEAN FIX 2: Use programmatic TransactionTemplate inside the same class
@Service
public class CheckoutService {
    private final TransactionTemplate txTemplate;

    public void checkout(CheckoutRequest req) {
        validate(req);
        txTemplate.executeWithoutResult(status -> {
            orderRepo.save(req.toOrder());
            inventoryRepo.decrement(req.sku(), req.qty());
        });
    }
}
```

> [!warning] Additional Proxy Caveats
> In proxy mode, `@Transactional` only intercepts **`public`** methods (and non-`final` methods/classes when using CGLIB proxies). Annotating a `private` method with `@Transactional` compiles cleanly and silently does nothing.

### 2. Propagation Levels and the `REQUIRES_NEW` Pool-Exhaustion Deadlock

**Propagation** governs what happens when one transactional method invokes another transactional method across a proxy boundary:[^spring-annotations]

| Propagation | Behaviour When Caller Has Active Tx | Behaviour When Caller Has No Tx | Key Caveat |
|---|---|---|---|
| `REQUIRED` (default) | Joins the caller's existing physical transaction | Starts a new physical transaction | Inner unchecked failure marks the *entire* shared transaction `rollback-only` |
| `REQUIRES_NEW` | **Suspends** caller's tx and opens a **second** independent DB connection + physical tx | Starts a new physical transaction | Holds 2 DB connections simultaneously per thread — high connection-pool deadlock risk! |
| `NESTED` | Creates a **JDBC Savepoint** inside the existing physical transaction | Starts a new physical transaction | Only 1 DB connection used; requires JDBC driver support (not supported by all JPA providers) |
| `SUPPORTS` | Joins existing transaction | Runs non-transactionally | Inconsistent read/write semantics depending on caller |
| `MANDATORY` | Joins existing transaction | Throws `IllegalTransactionStateException` | Useful for internal repository/helper methods that must never run auto-commit |
| `NOT_SUPPORTED` | Suspends existing transaction, runs non-transactionally | Runs non-transactionally | Suspended outer tx still holds its DB connection open! |
| `NEVER` | Throws `IllegalTransactionStateException` | Runs non-transactionally | Guardrail to prevent external-I/O services from accidentally being called inside a tx |

#### Why Nesting `REQUIRES_NEW` Can Deadlock Your Connection Pool

Suppose your HikariCP pool has size $P = 10$ connections, and `placeOrder()` (`REQUIRED`) calls `auditService.logAttempt()` (`REQUIRES_NEW`). Because the outer transaction is **suspended** (not released), it keeps Connection #1 checked out while the same thread requests Connection #2 for `logAttempt()`.

If $10$ concurrent requests enter `placeOrder()` simultaneously, all $10$ connections in the pool are acquired by outer transactions. Every single thread then blocks waiting for an 11th connection to execute `logAttempt()`—which can never become free because every connection holder is waiting on `logAttempt()`. The entire service deadlocks until `connectionTimeout` expires!

```mermaid
sequenceDiagram
    participant T1 as Threads 1..10 (placeOrder)
    participant Pool as HikariCP Pool (max=10)
    participant Audit as AuditService (REQUIRES_NEW)

    T1->>Pool: Acquire Conn 1..10 for outer REQUIRED tx
    Pool-->>T1: Granted all 10 connections (0 free)
    T1->>Audit: logAttempt() [REQUIRES_NEW]
    Note over T1: Outer tx suspended, Conn 1..10 STILL HELD!
    Audit->>Pool: Request 2nd connection per thread
    Pool--xAudit: BLOCKED (0 free connections -> Self-Deadlock!)
    Note over Pool: All 10 threads stall until connectionTimeout throws SQLTransientConnectionException
```

To guarantee zero self-deadlock with maximum concurrency $T$ and nesting depth $d$ of `REQUIRES_NEW` calls (each thread holding up to $d + 1$ connections simultaneously), the pool size $P$ would need to satisfy:

$$
P \ge T \cdot d + 1
$$

In practice, avoid `REQUIRES_NEW` inside hot request paths altogether—write audit logs asynchronously (or after the outer transaction commits via `TransactionSynchronization` / transactional outbox).

### 3. Rollback Rules and Silent Commit Bugs

By default, Spring's transaction interceptor follows a narrow exception rule inherited from legacy EJB conventions:[^spring-rollback]

- **Rolls back automatically:** Unchecked exceptions (`RuntimeException` and `Error`).
- **Commits automatically:** Checked exceptions (direct subclasses of `Exception` such as `IOException`, `SQLException`, or custom checked domain exceptions) — **unless** you explicitly configure `@Transactional(rollbackFor = Exception.class)`!

Two additional rollback traps appear frequently in code reviews:

1. **Swallowing exceptions inside the transactional method:** If a `try { ... } catch (RuntimeException e) { log.error(...); }` block catches an exception and returns normally, the Spring proxy never sees a thrown exception and **commits** whatever partial SQL statements executed before the failure.
2. **Catching an exception from a `REQUIRED` inner bean (`UnexpectedRollbackException`):** When `ServiceA.outer()` (`REQUIRED`) calls `ServiceB.inner()` (`REQUIRED`), both share **one** physical transaction. If `inner()` throws a `RuntimeException`, `ServiceB`'s proxy marks the shared transaction `rollback-only` before propagating the exception. Even if `outer()` catches that exception and tries to continue and return normally, Spring throws `UnexpectedRollbackException` at commit time because the underlying transaction was already poisoned.

## Database Isolation Levels and Read Anomalies

While atomicity governs *all-or-nothing* durability, **isolation** governs what concurrent transactions can see from each other before committing[^pg-iso]. Higher isolation prevents subtler race conditions at the cost of lock contention or serialization retries.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew | Typical Concurrency Mechanism |
|---|---|---|---|---|---|
| **Read Uncommitted** | Possible (prevented in PostgreSQL) | Possible | Possible | Possible | Minimal read locks (rarely used) |
| **Read Committed** (PostgreSQL / SQL default) | Prevented | Possible | Possible | Possible | Fresh snapshot per statement; short read locks or MVCC |
| **Repeatable Read** (MySQL InnoDB default) | Prevented | Prevented | Possible in SQL standard (prevented in PostgreSQL MVCC; gap locks in InnoDB) | Possible under Snapshot Isolation | Transaction-scoped MVCC snapshot |
| **Serializable** | Prevented | Prevented | Prevented | Prevented | Serializable Snapshot Isolation (SSI) or strict 2PL; callers must retry on serialization failure (`40001`) |

- **Dirty Read:** Transaction A reads uncommitted changes written by Transaction B that B later rolls back.
- **Non-Repeatable Read:** Transaction A reads the same row twice and sees different values because Transaction B updated and committed it in between.
- **Phantom Read:** Transaction A re-runs a range query (`WHERE status = 'OPEN'`) and sees newly inserted rows committed by Transaction B.
- **Write Skew:** Two concurrent transactions under Snapshot Isolation read overlapping data, make disjoint updates that individually look valid, and jointly violate a multi-row invariant (e.g., two on-call doctors both removing themselves from a shift because each saw 2 doctors on call). Prevent with `SELECT ... FOR UPDATE`, unique constraints, or `SERIALIZABLE` isolation with retry logic.

> [!tip] Use `@Transactional(readOnly = true)` on Read Paths
> Marking pure query methods `@Transactional(readOnly = true)` tells Hibernate/JPA to skip dirty-checking snapshots (saving CPU and heap) and lets Spring route reads to a read replica when configured.

## The Golden Rule: Keep External I/O Out of DB Transactions

The single most dangerous pattern in backend services is performing **network I/O** (payment gateway HTTP calls, email/SMS APIs, RPC calls to other microservices, or synchronous [[Kafka]]/[[RabbitMQ]] publishes) *inside* an open `@Transactional` method.

Why this fails catastrophically:

1. **Lock and connection-pool exhaustion:** A database transaction holds its JDBC connection (and any row locks from `UPDATE` / `SELECT FOR UPDATE`) from the first SQL statement until the method exits. A 5-second payment gateway timeout holds the DB connection for 5,000 ms instead of 5 ms—a $1000\times$ reduction in throughput.
2. **Impossible rollback (dual-write inconsistency):** If the external payment gateway charges the customer's card (`200 OK`) and your database commit then fails (deadlock, constraint violation, network blip), the database rolls back the order while the customer's card remains charged.
3. **Uncommitted visibility:** Publishing a `OrderCreated` message to [[Kafka]] inside `@Transactional` lets fast consumers query the database for `order_id` *before* your transaction commits, seeing `404 Not Found` (or processing an order whose transaction subsequently rolls back!).

### Anti-Pattern: Payment API + Broker Call Inside `@Transactional`

```mermaid
sequenceDiagram
    participant App as OrderService (@Transactional)
    participant DB as PostgreSQL (Conn Pool + Locks)
    participant Pay as External Payment API

    App->>DB: BEGIN + INSERT order (PENDING) + LOCK inventory row
    Note over DB: Connection #4 & row lock HELD during network I/O!
    App->>Pay: POST /charge ($50) [takes 3,000 ms...]
    Pay-->>App: 200 OK (Card Charged)
    App->>DB: UPDATE order SET status='PAID'
    App->>DB: COMMIT
    DB--xApp: ERROR (Serialization failure / DB failover)
    Note over App,Pay: DB rolled back, but customer WAS charged!
```

### Clean Refactor: Split Transactions + Transactional Outbox / Saga

Break the work into short, local database transactions with **zero network I/O inside them**, using the **Transactional Outbox** pattern (covered in [[Delivery Semantics and Idempotency]]) or an orchestrated [[Saga Pattern]]:

1. **Short Tx 1 (~5 ms):** Insert the order in `PENDING_PAYMENT` state and insert an outbox event (or persist an idempotent payment-intent key) in the **same** local DB transaction. Commit immediately and release the connection.
2. **External I/O (outside any DB transaction):** Call the Payment API (either synchronously after Tx 1 commits, or asynchronously via an outbox worker) passing the persisted `idempotency_key`.
3. **Short Tx 2 (~5 ms):** Persist the outcome (`PAID` or `PAYMENT_FAILED`) in a fresh, short local transaction. If Tx 2 crashes before committing, a reconciliation/retry worker safely queries or retries using the same `idempotency_key`.

```mermaid
sequenceDiagram
    participant App as CheckoutOrchestrator
    participant DB as PostgreSQL
    participant Pay as External Payment API

    Note over App,DB: Short Local Tx 1 (~5 ms)
    App->>DB: BEGIN -> INSERT order (PENDING) + INSERT outbox_event -> COMMIT
    Note over DB: Connection & locks RELEASED before HTTP call

    App->>Pay: POST /charge ($50, Idempotency-Key: ord_9042)
    Pay-->>App: 200 OK (charge_id: ch_123)

    Note over App,DB: Short Local Tx 2 (~5 ms)
    App->>DB: BEGIN -> UPDATE order SET status='PAID', charge_id='ch_123' -> COMMIT
```

*(Note: For pure event publishing to [[Kafka]] or [[RabbitMQ]], a separate outbox relay/CDC process reads `outbox_event` after Tx 1 commits, guaranteeing at-least-once event delivery without holding transactions open during broker calls.)*

## Worked Example: Diagnosing Connection-Pool Starvation

**Scenario:** An Order Service connects to PostgreSQL with a HikariCP pool of $P = 20$ connections. A developer places an external `POST /fraud-check` HTTP call inside `@Transactional` alongside two fast SQL writes.

**Inputs:**
- Connection pool size: $P = 20$ connections
- Pure database work time per request: $T_{\text{db}} = 10\text{ ms} = 0.01\text{ s}$
- External fraud API latency (normal): $T_{\text{ext,normal}} = 90\text{ ms} = 0.09\text{ s}$
- External fraud API latency (brownout): $T_{\text{ext,slow}} = 1{,}990\text{ ms} = 1.99\text{ s}$
- Incoming checkout traffic: $\lambda = 80\text{ req/s}$

**Step 1: Maximum sustainable throughput if the HTTP call is OUTSIDE the transaction.**

Each request holds a DB connection only for $T_{\text{db}} = 0.01\text{ s}$:

$$
\mu_{\text{clean}} = \frac{P}{T_{\text{db}}} = \frac{20}{0.01\text{ s}} = 2{,}000\text{ req/s}
$$

**Step 2: Maximum throughput with the HTTP call INSIDE `@Transactional` during normal latency.**

Each request holds a DB connection for $T_{\text{total,normal}} = T_{\text{db}} + T_{\text{ext,normal}} = 0.10\text{ s}$:

$$
\mu_{\text{coupled,normal}} = \frac{P}{T_{\text{total,normal}}} = \frac{20}{0.10\text{ s}} = 200\text{ req/s}
$$

Because $200\text{ req/s} > 80\text{ req/s}$, the bug hides completely in staging and normal production traffic!

**Step 3: Maximum throughput when the external fraud API slows to $1{,}990\text{ ms}$.**

Each request now holds a DB connection for $T_{\text{total,slow}} = 0.01 + 1.99 = 2.00\text{ s}$:

$$
\mu_{\text{coupled,slow}} = \frac{P}{T_{\text{total,slow}}} = \frac{20}{2.00\text{ s}} = 10\text{ req/s}
$$

**Interpretation:** Throughput collapses from $2{,}000\text{ req/s}$ to **$10\text{ req/s}$**—an $8\times$ deficit against the $80\text{ req/s}$ arrival rate. Within seconds, all 20 HikariCP connections are pinned waiting on HTTP sockets, causing even completely unrelated read endpoints (`GET /orders/{id}`) on the same service to fail with `SQLTransientConnectionException: Connection is not available`. Moving the fraud check outside the transaction keeps DB pool capacity at $2{,}000\text{ req/s}$ even during a fraud-service outage.

## PR Review Checklist for Transaction Bugs

- [ ] **Zero external I/O inside `@Transactional`?** Check every method (and transitive callee!) for HTTP clients, gRPC calls, Redis network calls that block, email/SMS SDKs, or synchronous Kafka/RabbitMQ publishes.
- [ ] **No self-invocation bypass?** Verify `@Transactional` methods are not called via `this.method()` inside the same Spring bean, and are `public` (and non-`final` under CGLIB).
- [ ] **Checked exceptions handled in `rollbackFor`?** If the method throws checked exceptions (or wraps code that can), confirm `rollbackFor = Exception.class` is explicitly declared.
- [ ] **No swallowed exceptions hiding rollbacks?** Ensure `catch` blocks inside transactional methods either rethrow or explicitly call `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`.
- [ ] **No `REQUIRES_NEW` inside hot outer transactions?** Check whether nesting `REQUIRES_NEW` can exhaust the JDBC connection pool under peak concurrency; prefer async/outbox or post-commit hooks.
- [ ] **Explicit concurrency control for read-modify-write?** For balance/inventory updates under `Read Committed`, verify atomic SQL (`UPDATE ... WHERE qty >= :n`), optimistic locking (`@Version`), or `SELECT ... FOR UPDATE`—never plain read-then-write in Java memory.
- [ ] **Read-only flag on pure queries?** Use `@Transactional(readOnly = true)` on read-only service methods.
- [ ] **Transaction timeouts configured?** Set `timeout` on `@Transactional` (and statement timeouts at the DB driver level) so runaway queries cannot pin locks indefinitely.

## Revision Exercise

> [!example] Exercise: Spot the Four Transaction Bugs
> Review the following Spring Boot service method and identify **four distinct transaction-boundary bugs**:
>
> ```java
> @Service
> public class RefundService {
>
>     public void initiateRefund(String orderId) throws PaymentException {
>         this.processRefundTx(orderId);
>     }
>
>     @Transactional
>     public void processRefundTx(String orderId) throws PaymentException {
>         Order order = orderRepo.findById(orderId).orElseThrow();
>         order.setStatus("REFUNDED");
>         orderRepo.save(order);
>
>         paymentGatewayClient.refund(order.getChargeId(), order.getAmount()); // throws checked PaymentException
>
>         try {
>             auditService.recordRefund(orderId); // @Transactional(propagation = REQUIRES_NEW)
>         } catch (RuntimeException ex) {
>             log.warn("Audit failed, ignoring", ex);
>         }
>     }
> }
> ```

> [!example]- Solution
> 1. **Self-invocation trap:** `initiateRefund()` calls `this.processRefundTx(orderId)` on the same bean, bypassing the Spring AOP proxy so `@Transactional` never activates at all.
> 2. **External HTTP I/O inside transaction:** Even once the proxy bug is fixed, `paymentGatewayClient.refund(...)` holds the DB connection and row locks during an external HTTP call, and if the DB commit fails after the gateway refunds, the customer is refunded while the order remains un-refunded. Split into short local transactions (`REFUND_PENDING` $\rightarrow$ external call with idempotency key $\rightarrow$ `REFUNDED`).
> 3. **Checked exception commits by default:** `PaymentException` is a checked exception. Without `rollbackFor = Exception.class`, if `paymentGatewayClient.refund(...)` throws `PaymentException`, Spring **commits** `order.setStatus("REFUNDED")` even though no money was refunded!
> 4. **`REQUIRES_NEW` pool-exhaustion risk:** Calling `auditService.recordRefund()` with `REQUIRES_NEW` inside an active transaction suspends the outer transaction while holding its DB connection and requests a second connection, risking HikariCP pool self-deadlock under load (move audit recording to an outbox or post-commit event).

## Related Notes

- [[Delivery Semantics and Idempotency]] — Transactional Outbox pattern, idempotency keys, and eliminating dual-write bugs.
- [[Saga Pattern]] — Coordinating multi-service business workflows via short local transactions and compensations.
- [[Two-Phase Commit]] — Why cross-service distributed transactions rarely replace local transaction boundaries in microservices.
- [[Money and Currency Representation]] — Precision and rounding invariants that depend on atomic transaction boundaries.
- [[Database Indexing]] — How missing indexes turn row locks into table locks inside transactions.
- [[RabbitMQ]] & [[Kafka]] — Event brokers that should be fed via transactional outbox rather than inside open DB transactions.
- [[System_Design - HLD/Order Management System|Order Management System]] — Practical application of short local transactions, outbox relays, and payment state machines.

## References & Useful Links

[^spring-declarative]: [Spring Framework Reference: Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html) — Official overview of Spring's declarative transaction architecture.
[^spring-intro]: [Spring Framework Reference: Understanding Declarative Transaction Implementation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/introduction.html) — Explains AOP proxy wrapping, `TransactionInterceptor`, and proxy boundaries.
[^spring-annotations]: [Spring Framework Reference: Using `@Transactional`](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) — Covers self-invocation limitations, visibility rules, propagation modes, and `readOnly` semantics.
[^spring-rollback]: [Spring Framework Reference: Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html) — Official specification of default unchecked-only rollback rules and `rollbackFor`/`noRollbackFor`.
[^pg-iso]: [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — Authoritative reference on ANSI SQL isolation levels, MVCC snapshots, read anomalies, write skew, and Serializable Snapshot Isolation (SSI).
