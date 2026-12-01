---
tags:
  - system-design
  - backend
  - distributed-systems
---

## Overview

When a business workflow spans multiple services that each own a private database—such as placing an e-commerce order across Order, Inventory, Payment, and Shipping services—you cannot wrap the entire workflow in a single local ACID database transaction. Holding cross-service database locks with a protocol like [[Two-Phase Commit]] degrades availability and latency, and breaks down completely when a step talks to a third-party API or a store without distributed transaction support.

The **Saga Pattern**, introduced by Hector Garcia-Molina and Kenneth Salem in 1987 for long-lived database transactions[^saga-paper] and adapted for [[Microservices]] by Chris Richardson[^microservices-saga], solves this by breaking one distributed workflow into a sequence of **local transactions** ($T_1, T_2, \dots, T_n$). Each local transaction commits immediately in its own database and publishes an event or reply to trigger the next step. If step $T_k$ fails, the saga cannot roll back already-committed steps physically; instead, it runs a sequence of **compensating transactions** ($C_{k-1}, \dots, C_1$) in reverse order to semantically undo their business effects.

In short, a saga trades strict **isolation** for **high availability, loose coupling, and eventual consistency**.

## Core Building Blocks

A saga consists of two complementary chains of operations:

- **Local transaction ($T_i$):** An ordinary ACID transaction inside a single service's database (for example, inserting an order row or reserving stock). Its changes become visible to other requests as soon as $T_i$ commits.
- **Compensating transaction ($C_i$):** A semantic undo operation that reverses the business effect of a committed $T_i$ (for example, marking an order `CANCELLED`, releasing reserved stock, or issuing a payment refund). Unlike a database rollback, $C_i$ does not erase history; it appends a new business state that offsets $T_i$.

Because real workflows include steps that cannot be undone (such as shipping a physical package or sending an email), every saga step falls into one of three categories:

1. **Compensatable transactions ($T_1 \dots T_{p-1}$):** Steps before the point of no return that have a defined compensating action ($C_1 \dots C_{p-1}$).
2. **Pivot transaction ($T_p$):** The single go/no-go decision step in a saga. If the pivot succeeds, the saga commits to running forward to completion; if the pivot fails, the saga reverses and compensates all prior compensatable steps. A pivot transaction is neither compensatable nor retriable (or it marks the boundary where compensation stops).
3. **Retriable transactions ($T_{p+1} \dots T_n$):** Steps after the pivot that are guaranteed to eventually succeed when retried (for example, scheduling fulfilment or sending a receipt). They must be idempotent so retries never create duplicate side effects; see [[Delivery Semantics and Idempotency]].

```mermaid
flowchart LR
    T1["T1: Create Order (Compensatable)"] --> T2["T2: Reserve Stock (Compensatable)"]
    T2 --> TP["Tp: Authorise Payment (Pivot)"]
    TP -->|"Succeeds: forward recovery"| T4["T4: Confirm Order (Retriable)"]
    T4 --> T5["T5: Dispatch Shipment (Retriable)"]
    TP -->|"Fails: backward recovery"| C2["C2: Release Stock"]
    C2 --> C1["C1: Cancel Order"]
```

Notice the structural rule: **a saga can have at most one pivot transaction**, and every step after it must be retriable. If a step *after* an uncompensatable action can permanently fail for a business reason, the workflow can end up stranded in a half-completed state that requires manual operational intervention.

## Coordination Styles: Choreography vs Orchestration

Sagas differ primarily in *who decides what happens next*.

### 1. Choreography (Event-Driven, Decentralised)

In **choreography**, there is no central coordinator. Each service commits its local transaction, publishes a domain event to a message broker such as [[Kafka]], and downstream services subscribe to the events they care about. To avoid losing events if a service crashes right after committing its database transaction, each service writes the event via the transactional outbox pattern (covered in [[Delivery Semantics and Idempotency]]).

```mermaid
sequenceDiagram
    participant OS as Order Service
    participant Bus as Event Bus (Kafka)
    participant IS as Inventory Service
    participant PS as Payment Service

    OS->>OS: T1: Create Order (PENDING)
    OS->>Bus: Publish OrderCreated
    Bus->>IS: Deliver OrderCreated
    IS->>IS: T2: Reserve Stock
    IS->>Bus: Publish StockReserved
    Bus->>PS: Deliver StockReserved
    PS->>PS: T3: Charge Payment (FAILS)
    PS->>Bus: Publish PaymentFailed
    Bus->>IS: Deliver PaymentFailed
    IS->>IS: C2: Release Stock
    IS->>Bus: Publish StockReleased
    Bus->>OS: Deliver StockReleased
    OS->>OS: C1: Mark Order CANCELLED
```

- **Strengths:** No single point of orchestration logic; natural fit for simple 2–4 step workflows; services remain decoupled from a central controller.
- **Weaknesses:** The overall workflow is scattered across subscriptions, making it hard to understand, trace, or debug as steps multiply; cyclic event dependencies can appear accidentally; adding a new step often requires modifying multiple existing services' event handlers.

### 2. Orchestration (Command-Driven, Centralised)

In **orchestration**, a dedicated **Saga Orchestrator** (implemented as a state machine backed by durable storage, or a workflow engine) sends explicit command messages to participants, awaits their replies, and decides whether to advance forward or trigger compensations.

```mermaid
sequenceDiagram
    participant Orch as Saga Orchestrator
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service

    Orch->>OS: Command: CreateOrder (PENDING)
    OS-->>Orch: Reply: OrderCreated
    Orch->>IS: Command: ReserveStock
    IS-->>Orch: Reply: StockReserved
    Orch->>PS: Command: AuthorisePayment
    PS-->>Orch: Reply: PaymentDeclined
    Note over Orch: Pivot failed, start backward recovery
    Orch->>IS: Command: ReleaseStock
    IS-->>Orch: Reply: StockReleased
    Orch->>OS: Command: CancelOrder
    OS-->>Orch: Reply: OrderCancelled
```

- **Strengths:** The entire workflow, timeout handling, and compensation order live in one place; no cyclic dependencies (participants only reply to commands, they do not know about each other); easy to inspect the exact state of any in-flight saga.
- **Weaknesses:** Risk of turning the orchestrator into a "god service" packed with domain business rules (keep domain logic inside participants, and keep the orchestrator focused strictly on state transitions and coordination); the orchestrator itself must be deployed redundantly so it is not a single point of failure.

### Choosing Between Choreography and Orchestration

| Dimension | Choreography | Orchestration |
|---|---|---|
| Control flow | Implicit across event subscribers | Explicit state machine in orchestrator |
| Coupling | Low upfront, harder to evolve past 4–5 steps | Orchestrator knows participants; participants stay independent |
| Failure & timeout tracking | Hard to detect stalled sagas globally | Straightforward with persisted state and timers |
| Best fit | Small, loosely coupled event pipelines | Complex multi-step workflows (checkout, fulfilment, cancellations) |

Many production architectures use a **hybrid**: orchestration inside a bounded business workflow (such as [[System_Design - HLD/Order Management System|Order Management System]] or [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]]) and choreography across broader downstream domains (analytics, search indexing, [[System_Design - HLD/Notification Service|Notification Service]]).

## Isolation Anomalies and Countermeasures (Why Sagas Are ACD, Not ACID)

A classic ACID transaction guarantees **Atomicity, Consistency, Isolation, and Durability**. Because every local transaction in a saga commits immediately before the saga finishes, **sagas do not provide Isolation**—they are often described as **ACD**. Concurrent sagas can observe intermediate uncommitted business states, causing three well-known anomalies[^microservices-saga]:

1. **Lost update:** Saga A writes a record (for example, creates an order), Saga B overwrites that same record without knowing Saga A is still in flight, and Saga A later compensates or finishes—silently wiping out Saga B's change.
2. **Dirty read:** Saga A increments a user's available credit or reserves inventory, Saga B reads that intermediate value and makes a decision based on it, and then Saga A fails and compensates. Saga B acted on state that was semantically undone.
3. **Fuzzy (non-repeatable) read:** A saga reads the same entity at step 1 and again at step 4, but another concurrent saga modified it in between, producing inconsistent decisions within one workflow.

Because database-level distributed locks are off the table, applications defend against these anomalies with **application-level countermeasures**[^microservices-saga]:

- **Semantic lock:** A compensatable transaction sets a visible state flag on the record (such as `APPROVAL_PENDING`, `RESERVATION_PENDING`, or `CANCELLATION_PENDING`). Other sagas inspect that flag and either wait, reject the conflicting operation, or proceed knowing the state is tentative. The final step (or compensation) clears the flag.
- **Commutative updates:** Design state mutations so they produce the same outcome regardless of execution order—for example, `balance = balance - 50` followed by `balance = balance + 50` instead of overwriting an absolute balance value. This directly prevents lost updates.
- **Pessimistic view:** Reorder steps so that riskier or user-visible changes happen later. For instance, decrement a customer's credit balance *before* cancelling an order during a cancellation saga, or reserve inventory *before* creating a confirmed order, minimising the window where a dirty read causes financial harm.
- **Reread value:** Before mutating a record (especially during compensation or final confirmation), reread it and verify its version or expected state via optimistic concurrency (`WHERE order_id = ? AND version = ?`). If another saga changed it, abort and retry or escalate.
- **Version file (operation log):** Record every operation applied to an entity so out-of-order requests can be reconciled—for example, if a `CancelOrder` command arrives before `CreateOrder` finishes processing due to network reordering, the service records the cancellation intent and ignores the late creation.
- **By value (risk-based routing):** Use sagas for low-risk or routine requests and fall back to stricter serialisation or human review only for high-value transactions.

```mermaid
stateDiagram-v2
    [*] --> APPROVAL_PENDING: T1 - Create order (semantic lock)
    APPROVAL_PENDING --> APPROVED: Pivot succeeds (clear lock)
    APPROVAL_PENDING --> REJECTED: Pivot fails -> C1 (clear lock)
    APPROVED --> CANCEL_PENDING: User requests cancel (semantic lock)
    CANCEL_PENDING --> CANCELLED: Refund + restock done
    CANCEL_PENDING --> APPROVED: Cancel rejected (already shipped)
    REJECTED --> [*]
    CANCELLED --> [*]
```

## Worked Example: Order Placement and Late Cancellation

Consider an e-commerce checkout where a customer places an order (`ORD-9042`) for 2 units of SKU `LAPTOP-15` priced at USD 1,000 each (total USD 2,000), using an orchestrated saga.

### Scenario A: Failure at the Pivot Step (Payment Declined)

**Inputs:**
- Available stock for `LAPTOP-15`: $5$ units.
- Order total: $2 \times 1{,}000 = 2{,}000$ USD.
- Steps: $T_1$ (`Order: PENDING`), $T_2$ (`Inventory: reserve 2 units`), $T_p$ (`Payment: authorise 2,000 USD`), $T_4$ (`Order: CONFIRMED`), $T_5$ (`Shipping: schedule pickup`).

**Execution trace:**
1. **Step 1 ($T_1$):** Order Service inserts `ORD-9042` with status `PENDING` (a semantic lock preventing duplicate cancellation or editing).
2. **Step 2 ($T_2$):** Inventory Service atomically updates stock from $5 \to 3$ and inserts a reservation row keyed by `ORD-9042` with status `HELD`.
3. **Step 3 ($T_p$, pivot):** Payment Service calls the card processor with idempotency key `pay-ORD-9042`. The bank returns `INSUFFICIENT_FUNDS`.
4. **Step 4 ($C_2$, compensation):** Orchestrator sends `ReleaseStock(ORD-9042)`. Inventory Service marks the reservation `RELEASED` and adds $2$ units back ($3 \to 5$). Note that if another customer bought 1 unit while `ORD-9042` was in flight (stock $3 \to 2$), the commutative add restores stock to $2 + 2 = 4$ rather than overwriting it with the stale snapshot $5$.
5. **Step 5 ($C_1$, compensation):** Orchestrator sends `RejectOrder(ORD-9042)`. Order Service transitions `PENDING` $\to$ `REJECTED`, clearing the semantic lock and notifying the customer.

### Scenario B: What If a Compensation Step Fails?

Suppose in Step 4 the Inventory Service crashes or its database times out before acknowledging `ReleaseStock(ORD-9042)`.

**Why you cannot "roll back a rollback":** A saga cannot give up on a compensating transaction, or those 2 laptops remain locked forever. Therefore, **every compensating transaction must be retriable and idempotent**:

1. The orchestrator persists the saga state as `COMPENSATING (waiting on C2)`.
2. It retries `ReleaseStock(ORD-9042)` using exponential backoff with jitter (see [[Delivery Semantics and Idempotency]]).
3. If the first attempt actually committed in Inventory Service before the response was lost, the retry checks the reservation row for `ORD-9042`, sees status is already `RELEASED`, and returns `OK` without adding 2 units a second time.
4. Only if retries exceed a threshold due to a bug or permanent corruption does the orchestrator route the saga to a dead-letter / manual-reconciliation queue and page an operator.

## Saga Pattern vs Two-Phase Commit

Both patterns solve cross-service consistency, but they make opposite bets under failure and scale. See [[Two-Phase Commit]] for the protocol mechanics.

| Property | Saga Pattern | Two-Phase Commit (2PC) |
|---|---|---|
| Consistency model | Eventual consistency (ACD) | Strong atomic consistency (ACID) |
| Locking behaviour | Local, short-lived locks only; semantic locks at app layer | Distributed locks held across network round trips |
| Blocking on coordinator crash | Non-blocking for local DBs; workflow pauses until orchestrator recovers | Blocking: prepared participants hold locks until coordinator recovers |
| Rollback mechanism | Application-written semantic compensations | Automatic database-level undo via Write-Ahead Log |
| Heterogeneous systems / 3rd-party APIs | Works naturally (HTTP APIs, NoSQL, queues, SQL) | Requires every participant to support XA / 2PC |
| Implementation complexity | Higher in application code (compensations, idempotency, anomalies) | Lower in app code, high operational fragility at scale |

**Rule of thumb:** Prefer **Sagas** across independent [[Microservices]] and external APIs where availability and loose coupling matter. Prefer **2PC** only inside tightly coupled, homogeneous databases (or distributed SQL engines that replicate the coordinator with consensus) where strict isolation is non-negotiable.

## Limitations & Common Pitfalls

- **Non-idempotent compensations:** If `ReleaseStock` blindly executes `stock = stock + 2` without recording that `ORD-9042` was already released, a network retry will create phantom inventory. Always pair sagas with deduplication keys; see [[Delivery Semantics and Idempotency]].
- **Dual-write bug between DB and broker:** Updating the local database and then calling `kafka.send()` in two separate operations allows a crash between them to silently stall the saga. Use the transactional outbox pattern.
- **Missing semantic locks:** Letting users edit or cancel an order while payment authorisation is still in flight creates race conditions that are notoriously hard to reconcile.
- **Uncompensatable actions placed before the pivot:** Sending a "Your order is confirmed!" email or shipping goods before payment settles forces messy real-world recovery (apology emails, return labels) instead of clean software compensation.
- **Blindly compensating on timeouts:** A network timeout from a payment provider does *not* mean payment failed—it means the outcome is unknown. Always query the provider or rely on webhooks before compensating; see [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]].
- **Ignoring the poison-pill / stuck-saga operational story:** Without persisted saga state, timeouts, and a reconciliation dashboard, stuck sagas silently leak reservations and money.

## Revision Exercise

> [!example] Exercise: Designing a Hotel + Flight + Car Booking Saga
> A travel platform books three external/internal resources in one trip checkout:
> 1. Reserve a hotel room (free cancellation within 24 hours).
> 2. Issue a non-refundable discount flight ticket (once issued, the airline will not refund it).
> 3. Reserve a rental car (free cancellation).
> 4. Send a trip confirmation email.
>
> **Questions:**
> 1. In what order should you execute these four steps, and which step is the **pivot transaction**?
> 2. Classify every step as **compensatable**, **pivot**, or **retriable**.
> 3. What isolation anomaly can occur if the user clicks "Cancel Trip" while step 2 is in flight, and which countermeasure prevents it?

> [!example]- Solution
> 1. **Order:** (1) Reserve hotel room $\rightarrow$ (2) Reserve rental car $\rightarrow$ (3) Issue non-refundable flight ticket $\rightarrow$ (4) Send confirmation email. Put the non-refundable flight ticket *after* both cancellable reservations so that if hotel or car booking fails, you never buy an unrefundable ticket.
> 2. **Classification:**
>    - Reserve hotel room: **Compensatable** (cancel hotel reservation).
>    - Reserve rental car: **Compensatable** (cancel car reservation).
>    - Issue non-refundable flight ticket: **Pivot transaction** (cannot be cleanly compensated; once it succeeds, the trip booking moves forward).
>    - Send confirmation email: **Retriable** (retry with idempotency key until delivered).
> 3. **Anomaly & countermeasure:** A concurrent cancellation can cause a **lost update** or **dirty read** (cancelling the trip record while the flight is still being issued, leaving an orphaned paid ticket). Prevent it with a **semantic lock**: keep the trip in `BOOKING_IN_PROGRESS` until the saga reaches `CONFIRMED` or `FAILED`, and reject or queue user cancellations while the lock is held.

## Related Notes

- [[Two-Phase Commit]] — Strong-consistency alternative and why its blocking behaviour pushes microservices toward sagas.
- [[Delivery Semantics and Idempotency]] — Transactional outbox, idempotency keys, and retry mechanics required to make saga steps and compensations safe.
- [[Kafka]] — Durable event log commonly used as the backbone for choreographed and orchestrated sagas.
- [[System_Design - HLD/Order Management System|Order Management System]] — Concrete e-commerce application of sagas, inventory reservations, and refunds.
- [[System_Design - HLD/Order State Orchestration and Live Tracking|Order State Orchestration and Live Tracking]] — Orchestrated order state machine with mid-flight compensation paths.
- [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]] — Authorisation holds as low-friction compensations.
- [[CAP Theorem]] — Theoretical backdrop for choosing availability over strict distributed isolation.

## References & Useful Links

[^saga-paper]: [Garcia-Molina & Salem (1987), *Sagas*, ACM SIGMOD Record](https://doi.org/10.1145/38714.38742) — Original paper defining sagas, sub-transactions, and compensating transactions for long-lived database transactions.
[^microservices-saga]: [Microservices.io: Pattern — Saga (Chris Richardson)](https://microservices.io/patterns/data/saga.html) — Practical taxonomy of choreography vs orchestration, pivot/compensatable/retriable steps, and ACD isolation countermeasures.
