---
tags:
  - system-design
  - hld
  - backend
  - distributed-systems
---

## Interview Question

Design a **scalable, multi-channel Notification Service** that delivers messages across **Push** (APNs and FCM), **SMS**, and **Email** for both latency-sensitive transactional events (such as one-time passwords, fraud alerts, and order confirmations) and high-volume bulk campaigns (such as product announcements and promotions).

Typical follow-up questions:

1. How do you guarantee that a user does not receive duplicate notifications when upstream services retry?
2. How do you prevent a 10-million-user marketing campaign from delaying login OTPs?
3. How do you handle flaky or rate-limited third-party SMS and email providers without triggering a retry storm?
4. How do you keep notifications consistent with upstream database writes when an order or payment commits or rolls back?

## Requirements

**Functional**

- Accept notification requests from internal services via synchronous API or asynchronous event streams.
- Support multiple delivery channels: mobile **Push** (iOS APNs, Android FCM), **SMS**, and **Email**.
- Support **reusable templates** with localization and variable substitution (for example, `{{otp_code}}` or `{{order_id}}`).
- Enforce **user preferences** (channel opt-ins, marketing opt-outs, and timezone-aware quiet hours for non-urgent messages) and **per-user frequency caps** (preventing notification fatigue).
- Track end-to-end delivery state (`ACCEPTED`, `SENT`, `DELIVERED`, `BOUNCED`, `FAILED`) via provider callbacks and expose an audit log.

**Non-Functional**

- **Latency tiers:**
  - Critical transactional (OTP, security alerts): p99 delivery handoff to provider under $3\text{ s}$.
  - Standard transactional (order updates, receipts): p99 under $30\text{ s}$.
  - Bulk / marketing campaigns: best-effort over minutes to hours, never starving transactional traffic.
- **Reliability:** **At-least-once delivery** with idempotent deduplication so transient failures do not drop critical alerts while retries do not spam users.
- **High availability:** Ingestion API should remain available even if a downstream third-party provider is degraded; decouple acceptance from provider dispatch.
- **Extensibility:** Adding a new channel (such as WhatsApp or in-app inbox) or swapping an SMS vendor should require only a new worker adapter, not core pipeline changes.

## Capacity & Back-of-the-Envelope Estimation

**Inputs (illustrative workload):**

- Daily active users: $50\text{M}$
- Average notifications per active user per day: $6$ (split roughly $65\%$ Push, $25\%$ Email, $10\%$ SMS)
- Total daily volume: $300\text{M}$ notifications/day
- Peak burst factor (flash sales, breaking events, campaign launches): $5\times$ average traffic
- Average stored record size (rendered metadata, template reference, status history): $2\text{ KB}$
- Hot retention for delivery audit logs: $90\text{ days}$

**Step 1: Average notification throughput.**

$$
\lambda_{\text{avg}} = \frac{300 \times 10^6}{86{,}400\text{ s}} \approx 3{,}472\text{ notifications/sec}
$$

**Step 2: Peak ingestion and dispatch throughput.**

$$
\lambda_{\text{peak}} = 5 \times 3{,}472 \approx 17{,}360\text{ notifications/sec}
$$

**Step 3: Daily and 90-day delivery log storage.**

$$
S_{\text{day}} = 300 \times 10^6 \times 2\text{ KB} = 600\text{ GB/day}
$$

$$
S_{90\text{d}} = 600\text{ GB/day} \times 90\text{ days} = 54\text{ TB}
$$

An average rate of roughly $3{,}500\text{ req/sec}$ looks modest on paper, but two realities shape the architecture: campaign launches create sudden spikes exceeding $17{,}000\text{ req/sec}$ (potentially much higher for a single simultaneous broadcast), and $54\text{ TB}$ of 90-day delivery logs requires time-partitioned storage and archival to cold object storage rather than a single unpartitioned relational table.

## High-Level Architecture

The design decouples **ingestion and policy checks** from **channel-specific delivery**, using priority-isolated [[Kafka]] topics as shock absorbers between internal producers and rate-limited external providers.

```mermaid
flowchart LR
    Prod["Upstream Services (Auth, Orders, Campaigns)"] --> GW["API Gateway and Auth"]
    GW --> Ingest["Notification Ingestion Service"]
    Ingest --> Dedup[("Dedup and Cap Store (Redis)")]
    Ingest --> Pref["Preference and Template Service"]
    Pref --> PrefCache[("Config Cache (Redis)")]
    Pref --> MetaDB[("Preferences and Templates DB")]
    Ingest --> Router["Priority and Channel Router"]
    Router --> QCrit["Kafka: Critical Topics (OTP Push, OTP SMS)"]
    Router --> QStd["Kafka: Transactional Topics (Push, SMS, Email)"]
    Router --> QBulk["Kafka: Bulk Topics (Marketing Push, Email)"]
    QCrit --> WCrit["Dedicated Critical Workers"]
    QStd --> WPush["Push Workers"]
    QStd --> WSMS["SMS Workers"]
    QStd --> WEmail["Email Workers"]
    QBulk --> WBulk["Bulk Campaign Workers"]
    WCrit --> Adapters["Provider Adapters (APNs, FCM, SMS, Email)"]
    WPush --> Adapters
    WSMS --> Adapters
    WEmail --> Adapters
    WBulk --> Adapters
    Adapters --> Ext["External Providers"]
    Ext --> Webhook["Delivery Webhook Collector"]
    Webhook --> LogDB[("Partitioned Delivery Log DB")]
    Adapters --> LogDB
    Adapters --> DLQ["Kafka: Dead-Letter Queue"]
```

### Core Components

- **Notification Ingestion Service:** Validates schema, checks authentication and tenant quotas via [[System_Design - HLD/Rate Limiter|Rate Limiter]], enforces request deduplication (`idempotency_key`), persists an `ACCEPTED` record, and hands the event to the router.
- **Preference & Template Service:** Resolves user contact addresses (device tokens, verified email, phone number), checks channel opt-ins and quiet hours, enforces per-user frequency caps (for example, at most 3 marketing pushes per day), and fetches localized templates. Hot preferences and templates sit in a read-through cache (see [[Search Caching]] for cache-aside and invalidation trade-offs).
- **Priority & Channel Router:** Splits multi-channel requests into single-channel delivery tasks and publishes each task to the matching `(priority, channel)` Kafka topic.
- **Channel Worker Pools:** Stateless consumers partitioned by channel and priority. Each worker renders the final payload, enforces provider-side outbound rate limits, calls the vendor adapter, and updates delivery state.
- **Provider Adapters:** Thin, vendor-agnostic wrappers around external gateways (APNs/FCM for Push, multiple SMS aggregators, SMTP/HTTP email APIs) with circuit breakers and multi-vendor failover.
- **Delivery Webhook Collector:** Ingests asynchronous provider callbacks (`delivered`, `bounced`, `complained`, `unregistered_token`), updates the audit log, and asynchronously disables invalid device tokens or hard-bounced email addresses.

## Delivery Semantics, Deduplication & Retries

End-to-end **exactly-once** delivery to an external SMS or Push provider is impossible in general: if a worker sends an HTTPS request to an SMS gateway and the network drops before the response returns, the worker cannot know whether the provider accepted the message unless the provider itself supports idempotency keys. Because external providers have heterogeneous guarantees, the service targets **at-least-once delivery with strict deduplication** (see [[Delivery Semantics and Idempotency]]).

### Two-Layer Deduplication

1. **Ingestion deduplication:** Upstream callers supply a deterministic `idempotency_key` (for example, `order_84921:payment_confirmed:sms`). Before enqueueing, the Ingestion Service checks Redis (`SET key value NX EX 86400`) backed by a unique constraint on `(tenant_id, idempotency_key)` in the notifications store. Duplicate upstream retries return `200 OK` with the original `notification_id` instead of enqueueing a second message.
2. **Dispatch deduplication:** Workers check the notification's current status before calling an external provider, pass `notification_id` as the provider's idempotency token when supported, and record the provider message ID atomically on response.

### Delivery, Retry & DLQ Flow

```mermaid
sequenceDiagram
    participant Producer as Upstream Service
    participant API as Ingestion API
    participant Kafka as Channel Topic
    participant Worker as Channel Worker
    participant Provider as External Provider
    participant RetryQ as Retry Topic or Scheduler
    participant DLQ as Dead-Letter Queue

    Producer->>API: POST /notifications (idempotency_key)
    API->>API: Check dedup, preferences, rate limit
    API->>Kafka: Publish delivery task
    API-->>Producer: 202 Accepted (notification_id)
    Kafka->>Worker: Deliver task
    Worker->>Provider: Send message (attempt 1)
    Provider-->>Worker: 503 Service Unavailable (transient)
    Worker->>RetryQ: Schedule attempt 2 (backoff + full jitter)
    RetryQ->>Worker: Re-deliver after delay
    Worker->>Provider: Send message (attempt 2)
    alt Success
        Provider-->>Worker: 200 OK (provider_msg_id)
        Worker->>Worker: Mark SENT_TO_PROVIDER
    else Permanent 4xx (Invalid Token or Opt-out)
        Provider-->>Worker: 400 Invalid Device Token
        Worker->>DLQ: Route to DLQ and deactivate token
    else Max Retries Exhausted
        Provider-->>Worker: 503 Still Unavailable
        Worker->>DLQ: Route to DLQ and trigger alert
    end
```

### Exponential Backoff with Full Jitter

When a provider suffers a brief outage, deterministic exponential backoff causes every failed worker to retry in lockstep, creating synchronized load spikes (**thundering herd**) that knock the recovering provider offline again. Adding randomness (**jitter**) spreads retries evenly across the window.[^aws-backoff]

Let $b$ be the base delay, $c$ be the maximum cap, and $k \ge 0$ be the zero-indexed retry attempt number. Pure exponential backoff computes:

$$
t_{\text{exp}}(k) = \min\left(c,\; b \cdot 2^{k}\right)
$$

**Full Jitter** samples the actual sleep duration uniformly between $0$ and the exponential ceiling:[^aws-backoff]

$$
t_{\text{sleep}}(k) \sim \text{Uniform}\!\left(0,\; \min\left(c,\; b \cdot 2^{k}\right)\right)
$$

### Worked Example: Retry Backoff Schedule

**Inputs:** Base delay $b = 2\text{ s}$, cap $c = 60\text{ s}$, maximum retry attempts $K = 4$ (for a standard transactional email).

**Step 1: Attempt $k = 0$ (first retry).**

$$
t_{\text{exp}}(0) = \min(60,\; 2 \cdot 2^0) = 2\text{ s}, \quad t_{\text{sleep}}(0) \in [0,\; 2]\text{ s}
$$

**Step 2: Attempt $k = 1$ (second retry).**

$$
t_{\text{exp}}(1) = \min(60,\; 2 \cdot 2^1) = 4\text{ s}, \quad t_{\text{sleep}}(1) \in [0,\; 4]\text{ s}
$$

**Step 3: Attempt $k = 2$ (third retry).**

$$
t_{\text{exp}}(2) = \min(60,\; 2 \cdot 2^2) = 8\text{ s}, \quad t_{\text{sleep}}(2) \in [0,\; 8]\text{ s}
$$

**Step 4: Attempt $k = 3$ (fourth retry).**

$$
t_{\text{exp}}(3) = \min(60,\; 2 \cdot 2^3) = 16\text{ s}, \quad t_{\text{sleep}}(3) \in [0,\; 16]\text{ s}
$$

Even in the worst case where every random draw hits the upper bound, all four retries complete within $30\text{ s}$, while across thousands of concurrent failing workers the retry traffic is smoothed across each interval instead of arriving as synchronized bursts. For time-sensitive OTPs, use a much tighter cap (for example, $b = 0.5\text{ s}$, $c = 3\text{ s}$, and failover immediately to a secondary SMS provider after 1–2 failed attempts rather than waiting through long backoffs, because an OTP that arrives 2 minutes late is useless).

### Error Classification and Retry Mechanics

- **Retryable errors:** HTTP `429 Too Many Requests` (respecting `Retry-After` headers), `5xx` responses, DNS/TLS/socket timeouts.
- **Non-retryable errors:** HTTP `400` malformed payload, invalid phone number, unregistered push token, or unsubscribed recipient. Never retry these; transition directly to terminal failure and prune bad tokens.
- **Non-blocking retries:** Never `sleep()` inside a Kafka consumer thread, because sleeping blocks the entire partition and can violate `max.poll.interval.ms`[^kafka-configs]. Instead, route retries to tiered delay topics (e.g., `retry-5s`, `retry-30s`, `retry-5m`) or a [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]] that re-enqueues the task when due.

### Notification Delivery State Machine

```mermaid
stateDiagram-v2
    [*] --> ACCEPTED: valid request persisted
    ACCEPTED --> SUPPRESSED: opt-out or quiet hours or freq cap
    ACCEPTED --> QUEUED: routed to priority topic
    QUEUED --> DISPATCHING: worker claims task
    DISPATCHING --> SENT_TO_PROVIDER: provider 2xx accepted
    DISPATCHING --> RETRY_SCHEDULED: transient 5xx or 429 or timeout
    RETRY_SCHEDULED --> QUEUED: backoff timer elapsed
    DISPATCHING --> FAILED_DLQ: permanent 4xx or max retries exceeded
    SENT_TO_PROVIDER --> DELIVERED: provider delivery webhook
    SENT_TO_PROVIDER --> BOUNCED: provider bounce or invalid token
    SUPPRESSED --> [*]
    DELIVERED --> [*]
    BOUNCED --> [*]
    FAILED_DLQ --> [*]
```

## Priority Lanes & Traffic Isolation

Putting OTPs and a 10M-recipient promotional blast into the same queue causes severe **head-of-line blocking**: even if workers process $10{,}000\text{ msgs/sec}$, an OTP inserted behind $5\text{M}$ marketing messages waits over $8\text{ minutes}$, destroying [[Tail Latency]].

Isolate priority tiers across **four boundaries**, not just the queue:

| Boundary | Critical (OTP / Security) | Transactional (Orders / Billing) | Bulk (Marketing / Digests) |
|---|---|---|---|
| **Kafka Topics** | Dedicated topics (`notif.crit.*`) | Separate topics (`notif.tx.*`) | Separate topics (`notif.bulk.*`) |
| **Worker Fleet** | Over-provisioned, dedicated pods | Auto-scaled on lag | Rate-capped, lowest autoscale priority |
| **Provider Quotas** | Dedicated API keys / sender IDs | Shared transactional pool | Separate marketing sender / IP pool |
| **Degradation Policy** | Failover across backup vendors | Exponential retry + backoff | Shed or pause during incidents |

Using separate sender IP pools and provider sub-accounts for email and SMS is critical: if a marketing campaign triggers spam complaints or provider throttling, transactional OTPs and receipts must remain unaffected on a clean sending reputation.

## Coordinating Notifications with Upstream Transactions

A classic distributed-systems bug occurs when an upstream service (such as Checkout or Payments) writes to its database and then calls the Notification Service directly:

- **DB commits, notification call fails (crash or timeout):** The user paid, but never receives a confirmation receipt.
- **Notification fires, DB transaction rolls back:** The user receives "Order Confirmed" for an order that does not exist.

### Standard Solution: Transactional Outbox

Rather than making a remote HTTP call to the Notification Service inside a database transaction, the upstream service writes both the business entity update and an outbox row into its **same local database transaction** (see [[Delivery Semantics and Idempotency]]). A relay process or Change Data Capture (CDC) connector publishes committed outbox rows to Kafka, guaranteeing that notifications are emitted if and only if the local transaction committed.

### Multi-Service Workflows: Saga Pattern vs. Two-Phase Commit

When a business flow spans multiple services (for example, Reserve Inventory $\rightarrow$ Charge Payment $\rightarrow$ Confirm Order $\rightarrow$ Notify User), the system must decide how to coordinate state across services:

- **Why not [[Two-Phase Commit]] (2PC)?** External SMS/email providers do not implement XA prepare/commit protocols, and you cannot "un-send" an SMS once transmitted over a carrier network. Even internally, holding database locks across services while waiting for a notification call couples checkout availability to notification latency and creates coordinator blocking hazards.
- **Why [[Saga Pattern]]?** Execute the workflow as a sequence of local transactions. Emit the confirmation notification only **after the pivot transaction** (the point of no return, such as payment authorization/capture) succeeds. If an earlier step fails and triggers compensating transactions (such as releasing inventory or cancelling a payment hold, as in [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]]), the compensating step emits a separate, explicit notification (for example, "Payment declined — reservation released").

## Data Model

```mermaid
erDiagram
    USER_PREFERENCES {
        bigint user_id PK
        boolean push_enabled
        boolean sms_enabled
        boolean email_enabled
        boolean marketing_opt_in
        varchar timezone
        time quiet_start
        time quiet_end
        timestamp updated_at
    }
    DEVICE_TOKENS {
        uuid token_id PK
        bigint user_id FK
        varchar platform
        text push_token
        boolean is_active
        timestamp last_seen_at
    }
    TEMPLATES {
        varchar template_id PK
        varchar locale PK
        varchar channel PK
        int version
        text subject_tpl
        text body_tpl
    }
    NOTIFICATIONS {
        uuid notification_id PK
        varchar tenant_id
        varchar idempotency_key
        bigint user_id FK
        varchar channel
        varchar priority
        varchar template_id
        varchar status
        timestamp created_at
    }
    DELIVERY_ATTEMPTS {
        uuid attempt_id PK
        uuid notification_id FK
        int attempt_no
        varchar provider_name
        varchar provider_msg_id
        varchar result_status
        varchar error_code
        timestamp attempted_at
    }

    USER_PREFERENCES ||--o{ DEVICE_TOKENS : owns
    USER_PREFERENCES ||--o{ NOTIFICATIONS : receives
    TEMPLATES ||--o{ NOTIFICATIONS : renders
    NOTIFICATIONS ||--o{ DELIVERY_ATTEMPTS : tracks
```

### Storage Choices

- **Preferences, device tokens, and templates:** Relational database (PostgreSQL) with Redis cache-aside for low-latency reads. Enforce a unique index on `(tenant_id, idempotency_key)` (or keep hot deduplication keys in Redis with a durable fallback store for strict transactional idempotency).
- **Notifications and delivery attempts:** High write volume ($300\text{M}$ rows/day) with append-mostly access patterns. Use time-partitioned PostgreSQL (daily partitions dropped/archived after 90 days) or a wide-column store (Cassandra / DynamoDB) keyed by `(user_id, created_at)` for user history and `notification_id` for status lookups. Shard by `user_id` once single-cluster write capacity is exceeded (see [[Database Sharding]]).

## Failure Modes & Mitigations

| Failure Mode | Impact | Mitigation |
|---|---|---|
| **Third-party provider outage** | Rising error rates and queue lag on one channel | Circuit breaker per provider + automatic failover to secondary SMS/Email vendor for critical traffic |
| **Retry storm on provider recovery** | Retrying workers re-crash the recovering vendor | Exponential backoff with Full Jitter + per-worker retry budgets + outbound [[System_Design - HLD/Rate Limiter\|Rate Limiter]] |
| **Upstream duplicate event** | User receives repeated SMS/push alerts | Deterministic `idempotency_key` deduplication at ingestion + status check before dispatch |
| **Marketing blast saturates fleet** | Transactional OTPs miss $< 3\text{ s}$ SLA | Separate topics, dedicated worker pools, separate provider accounts, and bulk throttling |
| **Stale/revoked push tokens** | Wasted calls and provider throttling | Process APNs/FCM invalid-token feedback webhooks to mark `is_active = false` |
| **Consumer lag spikes during burst** | Delivery delays accumulate silently | Monitor per-partition lag and delivery latency; diagnose via [[System_Design - HLD/Kafka Consumer Lag Debugging\|Kafka Consumer Lag Debugging]] |

## Limitations & Common Pitfalls

- **Treating "200 OK from provider" as "user saw the notification":** Provider acceptance only means the provider enqueued the message; carrier drops, spam filters, or uninstalled apps require asynchronous delivery webhooks to confirm final delivery.
- **Blocking quiet hours for critical alerts:** Quiet-hours suppression must apply only to marketing and low-priority updates—never suppress OTPs, password resets, or fraud alerts.
- **Rendering templates at ingestion instead of worker time (for scheduled/delayed campaigns):** If a campaign is scheduled hours ahead, pre-rendering locks in stale user preferences or opt-outs. Re-check opt-out status right before dispatch.
- **Unbounded frequency-cap keys in Redis:** Always set TTLs aligned to the cap window (rolling 24h or calendar day in user timezone) so memory usage stays bounded by active users.

## Related Notes

- [[Delivery Semantics and Idempotency]] — at-least-once delivery, idempotency keys, transactional outbox, and DLQ design.
- [[Saga Pattern]] — coordinating multi-service workflows and emitting notifications after pivot transactions.
- [[Two-Phase Commit]] — why distributed locking across external notification providers is impractical.
- [[Kafka]] — topic partitioning, consumer groups, and durability fundamentals.
- [[System_Design - HLD/Rate Limiter|Rate Limiter]] — enforcing tenant ingestion quotas, per-user frequency caps, and vendor rate limits.
- [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler]] — powering scheduled campaigns, quiet-hour deferral, and delayed retries.
- [[System_Design - HLD/Kafka Consumer Lag Debugging|Kafka Consumer Lag Debugging]] — diagnosing queue backlogs in channel worker pools.
- [[Tail Latency]] — why head-of-line blocking destroys p99 OTP delivery times.

## References & Useful Links

[^aws-backoff]: [Marc Brooker, AWS Architecture Blog: Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/) — Analyzes synchronized retry storms and compares Full Jitter, Equal Jitter, and Decorrelated Jitter.
[^kafka-configs]: [Apache Kafka Documentation: Consumer Configs](https://kafka.apache.org/documentation/#consumerconfigs) — Documents `max.poll.interval.ms`, `max.poll.records`, and consumer group liveness constraints that forbid blocking sleeps in poll loops.
