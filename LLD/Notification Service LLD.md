---
tags:
  - lld
  - system-design
---

This note covers the object-oriented and relational **low-level design (LLD)** of a multi-channel Notification Service. It focuses on class responsibilities, design patterns, PostgreSQL schema design, and transactional delivery state tracking. For the distributed ingestion architecture, Kafka topic partitioning, and global scaling tradeoffs, see [[System_Design - HLD/Notification Service|Notification Service (HLD)]].

## Problem Statement & Scope

Design the core domain model, class hierarchy, and relational database schema for an extensible **Notification Service** that delivers transactional and promotional messages across **Email**, **SMS**, and **Push** channels.

The low-level design must handle:

- **Extensible channel dispatch:** Adding a new delivery channel (such as WhatsApp or in-app inbox) or swapping an external vendor adapter must not modify core dispatch orchestration.
- **Template management and rendering:** Versioned, localized templates with strict required-variable validation before dispatch.
- **User preferences and rate limits:** Per-user opt-in/opt-out controls, timezone-aware quiet hours, and rolling frequency caps, with an explicit override path for `CRITICAL` transactional notifications (such as login OTPs or fraud alerts).
- **Idempotent ingestion and retryable delivery:** Safe deduplication of upstream retries plus auditable, retryable per-attempt tracking with exponential backoff and dead-letter escalation.
- **Lifecycle observability:** Pluggable hooks for metrics emission, audit trails, and downstream webhook callbacks whenever a notification changes state.

Out of scope for this LLD note: distributed broker cluster sizing (see [[Kafka]] and [[RabbitMQ]]) and global multi-region API gateway rate limiting (see [[System_Design - HLD/Rate Limiter|Rate Limiter (HLD)]]).

## Requirements, Core Entities & Edge Cases

### Functional Requirements

1. Accept a notification request for one or more channels with a caller-supplied `idempotency_key`, `priority` (`CRITICAL`, `HIGH`, `BULK`), `category` (`SECURITY`, `TRANSACTIONAL`, `MARKETING`), `template_code`, `locale`, and `template_vars`.
2. Evaluate user preferences (channel opt-in, quiet hours) and per-user frequency caps before enqueuing delivery.
3. Render the active version of the requested template and validate that every required placeholder is supplied.
4. Dispatch each channel-specific notification via the appropriate provider strategy, recording every delivery attempt (`SENT`, `RETRYABLE_ERROR`, `PERMANENT_ERROR`).
5. Retry transient failures with capped exponential backoff and jitter up to `max_attempts`, transitioning exhausted or permanently rejected messages to `DEAD_LETTERED` or `FAILED_PERMANENT`.
6. Notify registered lifecycle observers on every state transition and reconcile asynchronous provider webhooks (`DELIVERED`, `BOUNCED`, `INVALID_TOKEN`).

### Core Domain Entities

- **Template:** Versioned, channel- and locale-specific message blueprint declaring `subject_template`, `body_template`, and `required_vars`.
- **UserPreference:** Per-user, per-channel, per-category opt-in flag, quiet-hours window in local wall-clock time + IANA timezone, and daily cap.
- **Notification:** One logical single-channel delivery unit tied to an `(tenant_id, idempotency_key)` pair, storing rendered payload snapshot, current lifecycle status, retry counters, and `next_retry_at`.
- **NotificationAttempt:** Append-only record of a single outbound vendor call, storing `attempt_no`, `provider_name`, `provider_message_id`, latency, outcome, and error diagnostics.
- **LifecycleEvent:** Immutable domain event emitted on every state transition (`ACCEPTED`, `SUPPRESSED`, `SENT`, `RETRY_SCHEDULED`, `DELIVERED`, `FAILED_PERMANENT`, `DEAD_LETTERED`).

### Critical Edge Cases

- **Duplicate upstream requests:** A caller retries an HTTP `POST /notifications` after a client timeout. The service must return the original `notification_id` without creating a second delivery row or sending a duplicate SMS (see [[Delivery Semantics and Idempotency]]).
- **Quiet hours crossing midnight:** A user configures quiet hours from `22:00` to `07:00` in `Asia/Kolkata`. Evaluating whether local time $t$ falls inside quiet hours must handle wrap-around ($t \ge \text{start} \lor t < \text{end}$ when $\text{start} > \text{end}$) rather than naive range comparison.
- **Critical bypass:** A user who opted out of `MARKETING` SMS and enabled quiet hours must still receive `SECURITY` OTPs immediately.
- **Missing template variables:** If `template_vars` omits a required key like `otp_code`, validation must fail fast at ingestion with a deterministic `400` error instead of sending literal `{{otp_code}}` text to a customer.
- **Partial multi-channel fan-out:** A caller requests both Email and Push. Email may succeed while the user has no active Push device token; each channel must track its own `Notification` row and status independently.
- **Permanent vs transient provider failures:** An HTTP `429` or `503` from an SMS aggregator is retryable, whereas an invalid phone number (`400`) or unregistered APNs/FCM token (`410`) is permanent and must never be retried (and should mark the device token inactive).

## Database Schema & Storage Choices

### Storage Engine Choice

**PostgreSQL** is the primary system of record for templates, user preferences, notifications, and attempt logs:

- **Strict uniqueness & idempotency:** A composite unique constraint on `(tenant_id, idempotency_key)` guarantees atomic deduplication under concurrent upstream retries.
- **Transactional state + queue handoff:** Inserting a `notifications` row and an optional `notification_outbox` record (or polling `notifications` directly with `SELECT ... FOR UPDATE SKIP LOCKED`) keeps database state and dispatch work atomically consistent (see [[Transaction Boundaries]]).[^1]
- **Partial indexes for hot operational queues:** Only a tiny fraction of rows are actively pending or awaiting retry at any instant; a partial index keeps the worker scheduling index small even when the audit table holds tens of millions of historical rows.[^2]

For high-throughput sliding-window frequency caps (for example, "at most 3 marketing pushes in 24 hours"), pair PostgreSQL with a fast **Redis** counter store (with PostgreSQL `user_preferences` as the source of truth for cap limits).

### Entity-Relationship Diagram

```mermaid
erDiagram
    TEMPLATES ||--o{ NOTIFICATIONS : "renders"
    USER_PREFERENCES ||--o{ NOTIFICATIONS : "governs"
    USER_DEVICES ||--o{ NOTIFICATIONS : "targets_push"
    NOTIFICATIONS ||--o{ NOTIFICATION_ATTEMPTS : "tracks"

    TEMPLATES {
        uuid template_id PK
        uuid tenant_id
        text template_code
        text channel
        text locale
        int version
        text subject_template
        text body_template
        jsonb required_vars
        boolean is_active
        timestamptz created_at
    }

    USER_PREFERENCES {
        uuid tenant_id PK
        uuid user_id PK
        text channel PK
        text category PK
        boolean is_opted_in
        time quiet_start_local
        time quiet_end_local
        text timezone
        int daily_cap
        timestamptz updated_at
    }

    USER_DEVICES {
        uuid device_id PK
        uuid tenant_id
        uuid user_id
        text platform
        text push_token
        boolean is_active
        timestamptz last_seen_at
    }

    NOTIFICATIONS {
        uuid notification_id PK
        uuid tenant_id
        uuid user_id
        text idempotency_key
        text channel
        text category
        text priority
        uuid template_id FK
        text recipient_address
        text rendered_subject
        text rendered_body
        text status
        text suppression_reason
        int attempt_count
        int max_attempts
        timestamptz next_retry_at
        timestamptz created_at
        timestamptz updated_at
    }

    NOTIFICATION_ATTEMPTS {
        bigint attempt_id PK
        uuid notification_id FK
        int attempt_no
        text provider_name
        text provider_message_id
        text outcome
        text error_code
        text error_message
        int latency_ms
        timestamptz attempted_at
    }
```

### PostgreSQL DDL

```sql
-- 1. Versioned, localized message templates
CREATE TABLE templates (
    template_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id        UUID        NOT NULL,
    template_code    TEXT        NOT NULL,
    channel          TEXT        NOT NULL CHECK (channel IN ('EMAIL', 'SMS', 'PUSH')),
    locale           TEXT        NOT NULL DEFAULT 'en-US',
    version          INT         NOT NULL CHECK (version > 0),
    subject_template TEXT,
    body_template    TEXT        NOT NULL,
    required_vars    JSONB       NOT NULL DEFAULT '[]'::jsonb,
    is_active        BOOLEAN     NOT NULL DEFAULT TRUE,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_templates_version
        UNIQUE (tenant_id, template_code, channel, locale, version),
    CONSTRAINT chk_email_requires_subject
        CHECK (channel <> 'EMAIL' OR subject_template IS NOT NULL)
);

-- Fast lookup for the single currently active version of a template
CREATE UNIQUE INDEX uq_templates_active_slot
    ON templates (tenant_id, template_code, channel, locale)
    WHERE is_active = TRUE;

-- 2. Per-user channel and category preferences
CREATE TABLE user_preferences (
    tenant_id         UUID        NOT NULL,
    user_id           UUID        NOT NULL,
    channel           TEXT        NOT NULL CHECK (channel IN ('EMAIL', 'SMS', 'PUSH')),
    category          TEXT        NOT NULL CHECK (category IN ('SECURITY', 'TRANSACTIONAL', 'MARKETING')),
    is_opted_in       BOOLEAN     NOT NULL DEFAULT TRUE,
    quiet_start_local TIME,
    quiet_end_local   TIME,
    timezone          TEXT        NOT NULL DEFAULT 'UTC',
    daily_cap         INT         CHECK (daily_cap IS NULL OR daily_cap >= 0),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (tenant_id, user_id, channel, category),
    CONSTRAINT chk_quiet_hours_paired
        CHECK ((quiet_start_local IS NULL) = (quiet_end_local IS NULL))
);

-- 3. Registered push device tokens
CREATE TABLE user_devices (
    device_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id    UUID        NOT NULL,
    user_id      UUID        NOT NULL,
    platform     TEXT        NOT NULL CHECK (platform IN ('IOS_APNS', 'ANDROID_FCM')),
    push_token   TEXT        NOT NULL,
    is_active    BOOLEAN     NOT NULL DEFAULT TRUE,
    last_seen_at TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_user_devices_token UNIQUE (tenant_id, platform, push_token)
);

CREATE INDEX idx_user_devices_active_lookup
    ON user_devices (tenant_id, user_id)
    WHERE is_active = TRUE;

-- 4. Core single-channel notification records
CREATE TABLE notifications (
    notification_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id          UUID        NOT NULL,
    user_id            UUID        NOT NULL,
    idempotency_key    TEXT        NOT NULL,
    channel            TEXT        NOT NULL CHECK (channel IN ('EMAIL', 'SMS', 'PUSH')),
    category           TEXT        NOT NULL CHECK (category IN ('SECURITY', 'TRANSACTIONAL', 'MARKETING')),
    priority           TEXT        NOT NULL CHECK (priority IN ('CRITICAL', 'HIGH', 'BULK')),
    template_id        UUID        NOT NULL REFERENCES templates (template_id),
    recipient_address  TEXT        NOT NULL,
    rendered_subject   TEXT,
    rendered_body      TEXT        NOT NULL,
    status             TEXT        NOT NULL CHECK (
                           status IN (
                               'PENDING',
                               'SUPPRESSED',
                               'DISPATCHING',
                               'SENT',
                               'RETRY_SCHEDULED',
                               'DELIVERED',
                               'BOUNCED',
                               'FAILED_PERMANENT',
                               'DEAD_LETTERED'
                           )
                       ),
    suppression_reason TEXT,
    attempt_count      INT         NOT NULL DEFAULT 0 CHECK (attempt_count >= 0),
    max_attempts       INT         NOT NULL DEFAULT 5 CHECK (max_attempts > 0),
    next_retry_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_notifications_idempotency
        UNIQUE (tenant_id, idempotency_key)
);

-- Partial index for worker polling with SELECT ... FOR UPDATE SKIP LOCKED
CREATE INDEX idx_notifications_dispatch_due
    ON notifications (priority, next_retry_at)
    WHERE status IN ('PENDING', 'RETRY_SCHEDULED');

-- User notification history and cap audit lookup
CREATE INDEX idx_notifications_user_history
    ON notifications (tenant_id, user_id, created_at DESC);

-- 5. Append-only delivery attempt audit log
CREATE TABLE notification_attempts (
    attempt_id          BIGSERIAL PRIMARY KEY,
    notification_id     UUID        NOT NULL REFERENCES notifications (notification_id),
    attempt_no          INT         NOT NULL CHECK (attempt_no > 0),
    provider_name       TEXT        NOT NULL,
    provider_message_id TEXT,
    outcome             TEXT        NOT NULL CHECK (
                            outcome IN ('SENT', 'RETRYABLE_ERROR', 'PERMANENT_ERROR')
                        ),
    error_code          TEXT,
    error_message       TEXT,
    latency_ms          INT         NOT NULL CHECK (latency_ms >= 0),
    attempted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_notification_attempts_seq
        UNIQUE (notification_id, attempt_no)
);

-- Fast webhook reconciliation from external provider callbacks
CREATE INDEX idx_attempts_provider_msg_id
    ON notification_attempts (provider_name, provider_message_id)
    WHERE provider_message_id IS NOT NULL;
```

### Constraint & Index Design Rationale

| Schema Element | Purpose |
| :--- | :--- |
| `uq_templates_active_slot` (partial unique) | Guarantees at most one `is_active = TRUE` version per `(tenant_id, template_code, channel, locale)` while retaining older versions for historical auditability.[^2][^3] |
| `uq_notifications_idempotency` | Turns concurrent duplicate ingestion requests into a clean `ON CONFLICT DO NOTHING` lookup returning the original `notification_id`. |
| `idx_notifications_dispatch_due` (partial index) | Keeps the dispatch polling index restricted strictly to actionable rows (`PENDING`, `RETRY_SCHEDULED`), preventing bloat from millions of completed rows (see [[Database Indexing]]).[^2] |
| `uq_notification_attempts_seq` | Prevents two competing workers from recording duplicate attempt numbers for the same notification. |
| `idx_attempts_provider_msg_id` (partial index) | Enables $O(\log N)$ lookup when asynchronous provider webhooks report `DELIVERED` or `BOUNCED` using only `(provider_name, provider_message_id)`. |

## Class Design & Design Patterns

### Pattern Selection

- **Strategy Pattern (`ChannelDeliveryStrategy`):** Encapsulates channel-specific payload construction, recipient validation, and provider error classification (`EmailDeliveryStrategy`, `SmsDeliveryStrategy`, `PushDeliveryStrategy`).[^4] The worker invokes `strategy.deliver(notification)` without branching on `if channel == "EMAIL"`.
- **Factory Pattern (`ChannelStrategyFactory`):** Resolves a `Channel` (and optional vendor override or failover tier) into the concrete `ChannelDeliveryStrategy` instance from a registry, keeping construction and provider credentials decoupled from dispatch orchestration.[^5]
- **Observer Pattern (`NotificationEventObserver` + `NotificationEventBus`):** Decouples core state transitions from side effects such as Prometheus metrics, audit trail persistence, invalid-token deactivation, and customer webhooks.[^6]
- **Guard / Policy Object (`PreferenceAndRateLimitGuard`):** Centralizes opt-in, quiet-hours, and per-user rate-limit evaluation in one testable unit, keeping `NotificationService` focused on orchestration.

### Class Diagram

```mermaid
classDiagram
    class NotificationService {
        -template_repo: TemplateRepository
        -renderer: TemplateRenderer
        -guard: PreferenceAndRateLimitGuard
        -notification_repo: NotificationRepository
        -event_bus: NotificationEventBus
        +enqueue(request: NotificationRequest) NotificationResult
    }

    class DeliveryWorker {
        -notification_repo: NotificationRepository
        -strategy_factory: ChannelStrategyFactory
        -retry_policy: BackoffPolicy
        -event_bus: NotificationEventBus
        +process_batch(limit: int) int
        +dispatch_one(notification: Notification) void
    }

    class TemplateRenderer {
        +render(template: Template, variables: dict) RenderedMessage
    }

    class PreferenceAndRateLimitGuard {
        -pref_repo: PreferenceRepository
        -rate_limiter: UserRateLimiter
        +evaluate(request: NotificationRequest, now_utc: datetime) GuardDecision
    }

    class ChannelStrategyFactory {
        -registry: dict
        +register(channel: Channel, strategy: ChannelDeliveryStrategy) void
        +get_strategy(channel: Channel) ChannelDeliveryStrategy
    }

    class ChannelDeliveryStrategy {
        <<interface>>
        +provider_name() str
        +deliver(notification: Notification) DeliveryOutcome
    }

    class EmailDeliveryStrategy {
        +provider_name() str
        +deliver(notification: Notification) DeliveryOutcome
    }

    class SmsDeliveryStrategy {
        +provider_name() str
        +deliver(notification: Notification) DeliveryOutcome
    }

    class PushDeliveryStrategy {
        +provider_name() str
        +deliver(notification: Notification) DeliveryOutcome
    }

    class NotificationEventBus {
        -observers: list
        +subscribe(observer: NotificationEventObserver) void
        +publish(event: LifecycleEvent) void
    }

    class NotificationEventObserver {
        <<interface>>
        +on_event(event: LifecycleEvent) void
    }

    class MetricsObserver {
        +on_event(event: LifecycleEvent) void
    }

    class AuditLogObserver {
        +on_event(event: LifecycleEvent) void
    }

    class WebhookCallbackObserver {
        +on_event(event: LifecycleEvent) void
    }

    NotificationService --> TemplateRenderer
    NotificationService --> PreferenceAndRateLimitGuard
    NotificationService --> NotificationEventBus
    DeliveryWorker --> ChannelStrategyFactory
    DeliveryWorker --> NotificationEventBus
    ChannelStrategyFactory --> ChannelDeliveryStrategy : "resolves"
    ChannelDeliveryStrategy <|.. EmailDeliveryStrategy
    ChannelDeliveryStrategy <|.. SmsDeliveryStrategy
    ChannelDeliveryStrategy <|.. PushDeliveryStrategy
    NotificationEventBus o-- NotificationEventObserver : "notifies"
    NotificationEventObserver <|.. MetricsObserver
    NotificationEventObserver <|.. AuditLogObserver
    NotificationEventObserver <|.. WebhookCallbackObserver
```

### Modular Python 3 Implementation Sketch

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from datetime import datetime, time, timedelta, timezone
from enum import Enum
import random
import re
from typing import Any, Protocol
from zoneinfo import ZoneInfo


class Channel(str, Enum):
    EMAIL = "EMAIL"
    SMS = "SMS"
    PUSH = "PUSH"


class Category(str, Enum):
    SECURITY = "SECURITY"
    TRANSACTIONAL = "TRANSACTIONAL"
    MARKETING = "MARKETING"


class Priority(str, Enum):
    CRITICAL = "CRITICAL"
    HIGH = "HIGH"
    BULK = "BULK"


class NotificationStatus(str, Enum):
    PENDING = "PENDING"
    SUPPRESSED = "SUPPRESSED"
    DISPATCHING = "DISPATCHING"
    SENT = "SENT"
    RETRY_SCHEDULED = "RETRY_SCHEDULED"
    DELIVERED = "DELIVERED"
    BOUNCED = "BOUNCED"
    FAILED_PERMANENT = "FAILED_PERMANENT"
    DEAD_LETTERED = "DEAD_LETTERED"


class AttemptOutcome(str, Enum):
    SENT = "SENT"
    RETRYABLE_ERROR = "RETRYABLE_ERROR"
    PERMANENT_ERROR = "PERMANENT_ERROR"


@dataclass(frozen=True)
class NotificationRequest:
    tenant_id: str
    user_id: str
    idempotency_key: str
    channel: Channel
    category: Category
    priority: Priority
    template_code: str
    locale: str
    recipient_address: str
    variables: dict[str, Any]
    max_attempts: int = 5


@dataclass(frozen=True)
class Template:
    template_id: str
    channel: Channel
    subject_template: str | None
    body_template: str
    required_vars: tuple[str, ...]


@dataclass(frozen=True)
class RenderedMessage:
    subject: str | None
    body: str


@dataclass(frozen=True)
class UserPreference:
    is_opted_in: bool
    quiet_start_local: time | None
    quiet_end_local: time | None
    timezone_name: str
    daily_cap: int | None


@dataclass(frozen=True)
class GuardDecision:
    allowed: bool
    reason: str | None = None
    defer_until: datetime | None = None


@dataclass
class Notification:
    notification_id: str
    tenant_id: str
    user_id: str
    idempotency_key: str
    channel: Channel
    category: Category
    priority: Priority
    template_id: str
    recipient_address: str
    rendered_subject: str | None
    rendered_body: str
    status: NotificationStatus
    attempt_count: int = 0
    max_attempts: int = 5
    next_retry_at: datetime = field(default_factory=lambda: datetime.now(timezone.utc))
    suppression_reason: str | None = None


@dataclass(frozen=True)
class DeliveryOutcome:
    outcome: AttemptOutcome
    provider_name: str
    provider_message_id: str | None
    latency_ms: int
    error_code: str | None = None
    error_message: str | None = None


@dataclass(frozen=True)
class LifecycleEvent:
    notification_id: str
    tenant_id: str
    channel: Channel
    status: NotificationStatus
    occurred_at: datetime
    metadata: dict[str, Any] = field(default_factory=dict)


# --- Template Renderer ---

class TemplateRenderError(ValueError):
    """Raised when required template variables are missing."""


class TemplateRenderer:
    _PLACEHOLDER_RE = re.compile(r"\{\{\s*([a-zA-Z0-9_]+)\s*\}\}")

    def render(self, template: Template, variables: dict[str, Any]) -> RenderedMessage:
        missing = [k for k in template.required_vars if k not in variables or variables[k] is None]
        if missing:
            raise TemplateRenderError(f"Missing required template variables: {', '.join(missing)}")

        def _replace(match: re.Match[str]) -> str:
            key = match.group(1)
            if key not in variables:
                raise TemplateRenderError(f"Unbound placeholder in template: {key}")
            return str(variables[key])

        rendered_subject = (
            self._PLACEHOLDER_RE.sub(_replace, template.subject_template)
            if template.subject_template is not None
            else None
        )
        rendered_body = self._PLACEHOLDER_RE.sub(_replace, template.body_template)
        return RenderedMessage(subject=rendered_subject, body=rendered_body)


# --- Preference & Rate-Limit Guard ---

class PreferenceRepository(Protocol):
    def get_preference(
        self, tenant_id: str, user_id: str, channel: Channel, category: Category
    ) -> UserPreference | None: ...


class UserRateLimiter(Protocol):
    def try_acquire(
        self, tenant_id: str, user_id: str, channel: Channel, category: Category, daily_cap: int
    ) -> bool: ...


class PreferenceAndRateLimitGuard:
    def __init__(self, pref_repo: PreferenceRepository, rate_limiter: UserRateLimiter) -> None:
        self._pref_repo = pref_repo
        self._rate_limiter = rate_limiter

    def evaluate(self, request: NotificationRequest, now_utc: datetime) -> GuardDecision:
        # Critical security alerts (OTP, fraud) bypass opt-out, quiet hours, and caps.
        if request.priority == Priority.CRITICAL and request.category == Category.SECURITY:
            return GuardDecision(allowed=True)

        pref = self._pref_repo.get_preference(
            request.tenant_id, request.user_id, request.channel, request.category
        )
        if pref is None:
            return GuardDecision(allowed=True)

        if not pref.is_opted_in:
            return GuardDecision(allowed=False, reason="USER_OPTED_OUT")

        if pref.quiet_start_local and pref.quiet_end_local:
            local_dt = now_utc.astimezone(ZoneInfo(pref.timezone_name))
            if self._in_quiet_window(local_dt.time(), pref.quiet_start_local, pref.quiet_end_local):
                resume_at = self._next_quiet_end_utc(local_dt, pref.quiet_end_local)
                return GuardDecision(allowed=True, reason="DEFERRED_QUIET_HOURS", defer_until=resume_at)

        if pref.daily_cap is not None:
            acquired = self._rate_limiter.try_acquire(
                request.tenant_id, request.user_id, request.channel, request.category, pref.daily_cap
            )
            if not acquired:
                return GuardDecision(allowed=False, reason="FREQUENCY_CAP_EXCEEDED")

        return GuardDecision(allowed=True)

    @staticmethod
    def _in_quiet_window(current: time, start: time, end: time) -> bool:
        if start < end:
            return start <= current < end
        # Midnight wrap-around (e.g., 22:00 to 07:00)
        return current >= start or current < end

    @staticmethod
    def _next_quiet_end_utc(local_dt: datetime, quiet_end: time) -> datetime:
        candidate = local_dt.replace(
            hour=quiet_end.hour, minute=quiet_end.minute, second=quiet_end.second, microsecond=0
        )
        if candidate <= local_dt:
            candidate += timedelta(days=1)
        return candidate.astimezone(timezone.utc)


# --- Strategy + Factory for Delivery Channels ---

class ChannelDeliveryStrategy(ABC):
    @abstractmethod
    def provider_name(self) -> str: ...

    @abstractmethod
    def deliver(self, notification: Notification) -> DeliveryOutcome: ...


class EmailDeliveryStrategy(ChannelDeliveryStrategy):
    def __init__(self, smtp_client: Any, provider: str = "ses-primary") -> None:
        self._client = smtp_client
        self._provider = provider

    def provider_name(self) -> str:
        return self._provider

    def deliver(self, notification: Notification) -> DeliveryOutcome:
        return self._client.send_email(
            to=notification.recipient_address,
            subject=notification.rendered_subject or "",
            body=notification.rendered_body,
            idempotency_key=notification.idempotency_key,
        )


class SmsDeliveryStrategy(ChannelDeliveryStrategy):
    def __init__(self, sms_gateway: Any, provider: str = "sms-aggregator-a") -> None:
        self._gateway = sms_gateway
        self._provider = provider

    def provider_name(self) -> str:
        return self._provider

    def deliver(self, notification: Notification) -> DeliveryOutcome:
        return self._gateway.send_sms(
            phone_e164=notification.recipient_address,
            text=notification.rendered_body,
            idempotency_key=notification.idempotency_key,
        )


class PushDeliveryStrategy(ChannelDeliveryStrategy):
    def __init__(self, push_client: Any, provider: str = "fcm-apns-router") -> None:
        self._client = push_client
        self._provider = provider

    def provider_name(self) -> str:
        return self._provider

    def deliver(self, notification: Notification) -> DeliveryOutcome:
        return self._client.send_push(
            device_token=notification.recipient_address,
            title=notification.rendered_subject,
            body=notification.rendered_body,
        )


class ChannelStrategyFactory:
    def __init__(self) -> None:
        self._registry: dict[Channel, ChannelDeliveryStrategy] = {}

    def register(self, channel: Channel, strategy: ChannelDeliveryStrategy) -> None:
        self._registry[channel] = strategy

    def get_strategy(self, channel: Channel) -> ChannelDeliveryStrategy:
        try:
            return self._registry[channel]
        except KeyError as exc:
            raise ValueError(f"No delivery strategy registered for channel: {channel.value}") from exc


# --- Observer Pattern for Lifecycle Hooks ---

class NotificationEventObserver(ABC):
    @abstractmethod
    def on_event(self, event: LifecycleEvent) -> None: ...


class NotificationEventBus:
    def __init__(self) -> None:
        self._observers: list[NotificationEventObserver] = []

    def subscribe(self, observer: NotificationEventObserver) -> None:
        self._observers.append(observer)

    def publish(self, event: LifecycleEvent) -> None:
        for observer in self._observers:
            try:
                observer.on_event(event)
            except Exception:
                # Isolate observer failures so metrics/webhook bugs never fail delivery.
                continue


# --- Exponential Backoff Policy & Worker ---

@dataclass(frozen=True)
class ExponentialBackoffPolicy:
    base_delay_sec: float = 5.0
    max_delay_sec: float = 900.0
    jitter_ratio: float = 0.25

    def next_delay(self, attempt_no: int) -> timedelta:
        raw = min(self.base_delay_sec * (2 ** (attempt_no - 1)), self.max_delay_sec)
        jitter = random.uniform(-self.jitter_ratio * raw, self.jitter_ratio * raw)
        return timedelta(seconds=max(1.0, raw + jitter))
```

## Key Flows & Lifecycle Interactions

### End-to-End Ingestion, Retry & Observer Sequence

```mermaid
sequenceDiagram
    participant Caller as "Upstream Service"
    participant Svc as "NotificationService"
    participant Guard as "PreferenceAndRateLimitGuard"
    participant DB as "PostgreSQL"
    participant Worker as "DeliveryWorker"
    participant Factory as "ChannelStrategyFactory"
    participant Strategy as "SmsDeliveryStrategy"
    participant Bus as "NotificationEventBus"

    Caller->>Svc: enqueue(request, idempotency_key)
    Svc->>DB: lookup(tenant_id, idempotency_key)
    alt Already exists
        DB-->>Svc: existing notification_id
        Svc-->>Caller: 200 OK (deduplicated)
    else New request
        Svc->>Guard: evaluate(request, now_utc)
        Guard-->>Svc: GuardDecision(allowed=true)
        Svc->>DB: INSERT notifications (status=PENDING)
        Svc->>Bus: publish(PENDING)
        Svc-->>Caller: 202 Accepted (notification_id)
    end

    Worker->>DB: SELECT ... FOR UPDATE SKIP LOCKED (due batch)
    Worker->>Factory: get_strategy(SMS)
    Factory-->>Worker: SmsDeliveryStrategy
    Worker->>Strategy: deliver(notification)
    Strategy-->>Worker: RETRYABLE_ERROR (HTTP 429)
    Worker->>DB: INSERT attempt #1 + UPDATE status=RETRY_SCHEDULED, next_retry_at
    Worker->>Bus: publish(RETRY_SCHEDULED)

    Note over Worker,DB: After backoff expires
    Worker->>DB: SELECT ... FOR UPDATE SKIP LOCKED
    Worker->>Strategy: deliver(notification)
    Strategy-->>Worker: SENT (provider_msg_id)
    Worker->>DB: INSERT attempt #2 + UPDATE status=SENT
    Worker->>Bus: publish(SENT)
```

### Notification Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING : "Accepted & Guard Allowed"
    [*] --> SUPPRESSED : "Opted Out or Cap Exceeded"
    PENDING --> DISPATCHING : "Worker Claims Row"
    DISPATCHING --> SENT : "Provider 2xx Accepted"
    DISPATCHING --> RETRY_SCHEDULED : "Transient Error below max attempts"
    DISPATCHING --> DEAD_LETTERED : "Transient Error at max attempts"
    DISPATCHING --> FAILED_PERMANENT : "4xx Invalid Address or Token"
    RETRY_SCHEDULED --> DISPATCHING : "next_retry_at Reached"
    SENT --> DELIVERED : "Provider Delivery Webhook"
    SENT --> BOUNCED : "Provider Hard-Bounce Webhook"
    SUPPRESSED --> [*]
    DELIVERED --> [*]
    BOUNCED --> [*]
    FAILED_PERMANENT --> [*]
    DEAD_LETTERED --> [*]
```

## Deep-Dive Follow-Ups & Tradeoffs

### 1. Multi-Vendor Failover Within a Single Channel

Using `ChannelStrategyFactory` resolves a channel to one strategy, but production SMS and Email systems often require automatic failover between vendors (for example, Provider A primary, Provider B fallback when Provider A's circuit breaker opens).

- **Design:** Wrap vendor-specific strategies in a `FailoverChannelStrategy(primary, secondary, circuit_breaker)` implementing the same `ChannelDeliveryStrategy` interface (Decorator / Composite pattern). `DeliveryWorker` stays completely unaware of failover mechanics, while `notification_attempts.provider_name` records exactly which vendor handled each attempt.

### 2. Rendering Templates at Ingestion vs Dispatch Time

| Approach | Pros | Cons |
| :--- | :--- | :--- |
| **Render at ingestion (chosen here)** | Immutable audit snapshot of exact text sent; fails fast on missing variables before returning `202 Accepted`; workers stay stateless. | Higher storage footprint in `notifications.rendered_body`; template edits do not retroactively apply to queued quiet-hours messages. |
| **Render at dispatch time** | Smaller `notifications` rows (store `template_id` + `variables JSONB`); late template fixes apply to queued messages. | Missing variable bugs surface asynchronously in workers; requires pinning `template_id` (not `template_code`) so audits remain reproducible. |

### 3. Worker Polling (`SKIP LOCKED`) vs Message Broker

For moderate throughput (thousands of messages per minute), polling PostgreSQL via `SELECT ... FOR UPDATE SKIP LOCKED` over the partial index `idx_notifications_dispatch_due` eliminates dual-write inconsistency and handles delayed retries natively via `next_retry_at`.[^1] At high scale (tens of thousands of messages per second across priority tiers), keep PostgreSQL as the state store and pair it with a transactional outbox feeding priority-isolated [[Kafka]] topics or [[RabbitMQ]] queues as described in [[System_Design - HLD/Notification Service|Notification Service (HLD)]].

### 4. Synchronous vs Asynchronous Observers

Calling `MetricsObserver` in-process takes microseconds and is safe to run synchronously. Calling an external `WebhookCallbackObserver` synchronously inside `DeliveryWorker` would couple worker throughput to external HTTP latency. In production, `WebhookCallbackObserver` should only enqueue a lightweight callback event (or write to an outbox table) rather than performing blocking network I/O on the worker thread.

## Worked Example

Trace an order-shipped SMS notification where the upstream service retries once due to a network timeout, and the SMS aggregator initially rate-limits attempt 1 before accepting attempt 2.

**Inputs:**

- `tenant_id = t_100`, `user_id = u_42`, `idempotency_key = "order_9001:shipped:sms"`
- `channel = SMS`, `category = TRANSACTIONAL`, `priority = HIGH`, `max_attempts = 5`
- Template `order_shipped` (`v2`, `en-US`): `"Order {{order_id}} shipped via {{carrier}}."`, `required_vars = ["order_id", "carrier"]`
- Variables: `{"order_id": "9001", "carrier": "FastShip"}`
- Backoff parameters: $d_0 = 5\text{ s}$, $d_{\max} = 900\text{ s}$, jitter factor $\pm 25\%$ (suppose random draw produces $+10\%$).

**Step 1: First ingestion call (`10:00:00Z`).**

1. `NotificationService.enqueue()` checks `(t_100, "order_9001:shipped:sms")` — not found.
2. `PreferenceAndRateLimitGuard.evaluate()` confirms `u_42` is opted in to `TRANSACTIONAL` SMS, outside quiet hours, and under `daily_cap = 10`.
3. `TemplateRenderer.render()` substitutes both required keys to produce `"Order 9001 shipped via FastShip."`.
4. PostgreSQL inserts row `n_777` into `notifications` with `status = 'PENDING'`, `attempt_count = 0`, `next_retry_at = '10:00:00Z'`.
5. `NotificationEventBus.publish()` emits `LifecycleEvent(n_777, PENDING)` to `MetricsObserver` and `AuditLogObserver`.

**Step 2: Duplicate upstream retry (`10:00:02Z`).**

The caller timed out waiting for the HTTP response and resends the exact same payload with `idempotency_key = "order_9001:shipped:sms"`. The `UNIQUE (tenant_id, idempotency_key)` constraint detects the existing row `n_777` and returns `200 OK` with `notification_id = n_777`. No duplicate row or SMS is created.

**Step 3: Attempt 1 hits transient provider `429` (`10:00:03Z`).**

`DeliveryWorker` locks `n_777` using `FOR UPDATE SKIP LOCKED`, resolves `SmsDeliveryStrategy` from `ChannelStrategyFactory`, and calls `deliver(n_777)`. The SMS gateway responds with `HTTP 429` (`RETRYABLE_ERROR`) after $180\text{ ms}$.

Compute the backoff delay for attempt $k = 1$ with base delay $d_0 = 5\text{ s}$ and $+10\%$ jitter:

$$
d_{\text{raw}}(1) = \min\!\left(d_0 \cdot 2^{1 - 1},\; d_{\max}\right) = \min(5 \cdot 1,\; 900) = 5\text{ s}
$$

$$
d_{\text{actual}}(1) = 5 \times (1 + 0.10) = 5.5\text{ s}
$$

Inside one transaction, `DeliveryWorker` inserts `(notification_id = n_777, attempt_no = 1, provider_name = 'sms-aggregator-a', outcome = 'RETRYABLE_ERROR', error_code = 'HTTP_429', latency_ms = 180)` into `notification_attempts` and updates `notifications` to `status = 'RETRY_SCHEDULED'`, `attempt_count = 1`, `next_retry_at = '10:00:08.5Z'`. `NotificationEventBus` emits `RETRY_SCHEDULED`.

**Step 4: Attempt 2 succeeds (`10:00:09Z`).**

Once `now() >= next_retry_at`, a worker claims `n_777` again and calls `SmsDeliveryStrategy.deliver()`. The provider returns `200 OK` with `provider_message_id = "msg_ext_5512"` in $120\text{ ms}$. PostgreSQL records `attempt_no = 2` with `outcome = 'SENT'`, updates `n_777` to `status = 'SENT'`, `attempt_count = 2`, and the event bus notifies all observers.

**Step 5: Asynchronous delivery webhook (`10:00:14Z`).**

The SMS provider posts a webhook for `provider_message_id = "msg_ext_5512"`. The webhook handler resolves `n_777` in $O(\log N)$ via `idx_attempts_provider_msg_id`, transitions `n_777.status` from `SENT` to `DELIVERED`, and publishes `LifecycleEvent(n_777, DELIVERED)`.

## Related Notes

- [[System_Design - HLD/Notification Service|Notification Service (HLD)]] — High-level distributed architecture, priority Kafka topics, and throughput sizing.
- [[Delivery Semantics and Idempotency]] — Idempotency keys, transactional outbox, and retry/DLQ patterns.
- [[Transaction Boundaries]] — Atomic state updates and `FOR UPDATE SKIP LOCKED` worker queues.
- [[Database Indexing]] — Partial B-tree indexes and composite index column ordering.
- [[System_Design - HLD/Rate Limiter|Rate Limiter (HLD)]] — Sliding-window and token-bucket rate limiters for per-user frequency caps.
- [[Kafka]] and [[RabbitMQ]] — Asynchronous broker options when moving beyond database-backed polling.

## References & Useful Links

[^1]: [PostgreSQL Documentation: Explicit Locking (`FOR UPDATE SKIP LOCKED`)](https://www.postgresql.org/docs/current/explicit-locking.html) — Row-level locking modes and skipping locked rows for concurrent worker queues.
[^2]: [PostgreSQL Documentation: Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) — Indexing subsets of rows (`WHERE` predicates) for active templates, queues, and webhook keys.
[^3]: [PostgreSQL Documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — Unique constraints, check constraints, and foreign-key enforcement.
[^4]: [Refactoring.Guru: Strategy Pattern](https://refactoring.guru/design-patterns/strategy) — Encapsulating interchangeable channel delivery behaviors behind a common interface.
[^5]: [Refactoring.Guru: Factory Method Pattern](https://refactoring.guru/design-patterns/factory-method) — Decoupling delivery strategy creation from dispatch orchestration.
[^6]: [Refactoring.Guru: Observer Pattern](https://refactoring.guru/design-patterns/observer) — Decoupling notification lifecycle events from metrics, audit, and webhook subscribers.
