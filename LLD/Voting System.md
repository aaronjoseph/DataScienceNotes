---
tags:
  - system-design
  - lld
---

This note covers the low-level design (LLD) and relational database architecture for a **multi-tenant Voting System** with strict per-question access control, single-select and multi-select ballots, explicit voting time windows, and creator-only post-expiry archival.

## Problem Statement & Scope

Design the database schema, storage strategy, and object-oriented domain model for a **multi-tenant Polling & Voting Service** used by multiple independent organizations (`tenants`).

The system must support:

- **Multi-tenant isolation:** Every question, option, ACL entry, and vote belongs to exactly one `tenant_id`. Cross-tenant data leakage or cross-tenant foreign-key references must be structurally impossible.
- **Single-select and multi-select questions:** Each question specifies whether a voter may pick exactly one option (`SINGLE`) or up to $k$ distinct options (`MULTI`, with `max_selections >= 2`), enforced at both the application layer and the database constraint layer.
- **Explicit voting time windows:** Each question defines `[starts_at, ends_at)`. Votes are accepted only while the question is `ACTIVE` and within its time window.
- **Per-question view and vote access control:** Each question independently configures who can **view** it (and its results) and who can **vote** on it — either anyone in the tenant (`TENANT_PUBLIC`) or an explicit list of users/roles (`ACL_ONLY`). See [[API Authorization Patterns]] for broader authorization models.
- **Post-expiry archival with creator-only visibility:** After `ends_at`, a question closes (`CLOSED`) and later transitions to `ARCHIVED`. Once `ARCHIVED`, **only the question's creator (`created_by`)** within the same tenant may view the question and its results; all other tenant users (including previously authorized ACL members) are denied access.

## Requirements, Core Entities & Edge Cases

### Functional Requirements

1. **Question authoring:** A tenant member creates a question in `DRAFT` or `ACTIVE` state with title, options, `selection_mode`, `max_selections`, `starts_at`, `ends_at`, `view_policy`, `vote_policy`, and optional ACL entries.
2. **Access control enforcement:** Every read (`get_question`, `get_results`) and write (`cast_vote`) validates tenant membership, question lifecycle state, and either `VIEW` or `VOTE` authorization.
3. **Ballot casting:** An authorized voter submits one option (`SINGLE`) or a non-empty deduplicated set of up to `max_selections` options (`MULTI`) while `starts_at <= now() < ends_at`.
4. **Result tallying:** Authorized viewers read per-option vote counts and total voter participation.
5. **Lifecycle & archival:** Expired questions stop accepting votes immediately at `ends_at` (even if a background sweeper has not updated `status` yet) and transition `ACTIVE -> CLOSED -> ARCHIVED`. Archived questions remain queryable solely by `created_by`.

### Core Domain Entities

- **Tenant & User:** Organization boundary (`tenant_id`) and principal (`user_id`, assigned `roles`) scoped to a tenant.
- **Question:** Owns metadata, `created_by`, `selection_mode`, `max_selections`, `[starts_at, ends_at)`, `view_policy`, `vote_policy`, and `status`.
- **QuestionOption:** One selectable answer belonging to a specific `(tenant_id, question_id)`.
- **QuestionAclEntry:** Explicit grant tying a `principal_type` (`USER` or `ROLE`) and `principal_id` to a `permission` (`VIEW` or `VOTE`) on a question.
- **Ballot & VoteSelection:** `Ballot` records that a `voter_id` participated in a question (one ballot per voter per question); `VoteSelection` stores each chosen option linked to that ballot.

### Critical Edge Cases

- **Concurrent single-select double-vote (TOCTOU race):** A voter sends two simultaneous HTTP requests choosing Option A and Option B on a `SINGLE`-select question. Application-level `SELECT COUNT(*) ...` checks can both read $0$ and allow both writes under `READ COMMITTED`. A database-level **partial unique index** must guarantee atomicity.[^1][^2]
- **Submitting an option from another question:** A malicious client submits `option_id` belonging to Question 2 inside a vote request for Question 1. A composite foreign key `(tenant_id, question_id, option_id)` rejects this at the database layer.
- **Cross-tenant IDOR (Insecure Direct Object Reference):** A user in Tenant B requests `GET /questions/{question_id_of_tenant_A}`. Queries scoped by `tenant_id` plus PostgreSQL Row-Level Security (RLS) ensure zero rows return (see [[API Authorization Patterns]]).[^3]
- **Asymmetric `VIEW` vs `VOTE` policies:** A tenant runs an executive feedback poll where all employees can `VOTE`, but only the `HR_ADMIN` role (plus `created_by`) can `VIEW` live tallies. Keeping `view_policy` and `vote_policy` independent handles this cleanly.
- **Archive cutoff vs cached ACLs:** A user granted `VIEW` ACL permission while the question was `ACTIVE` must immediately lose read visibility the moment the question becomes `ARCHIVED`, because the creator-only archive rule takes precedence over normal ACL grants.
- **Clock skew at `ends_at`:** Two application nodes disagree by 2 seconds around `ends_at`. Evaluating the time window against the database clock (`now()`) inside the vote transaction gives a single authoritative boundary.

## Database Schema & Storage Choices

### Database Selection: Why PostgreSQL?

A Voting System is fundamentally **relational and constraint-heavy**:

| Requirement | PostgreSQL Advantage | Risk in Document / Key-Value NoSQL |
| :--- | :--- | :--- |
| **Single-select uniqueness under concurrency** | Partial unique index on `(tenant_id, question_id, voter_id) WHERE selection_mode = 'SINGLE'` enforces one vote atomically.[^2] | Requires application-managed locks or single-document contention bottlenecks. |
| **Multi-tenant structural isolation** | Composite primary/foreign keys including `tenant_id` plus native Row-Level Security (`CREATE POLICY`).[^3] | Cross-tenant reference errors rely entirely on application discipline. |
| **Option-to-question integrity** | Composite FK `(tenant_id, question_id, option_id)` prevents voting for foreign options. | Must duplicate and manually verify references in application code. |
| **Transactional ballot + tally consistency** | Atomic multi-row inserts (`ballots` + `vote_selections` + optional `option_tallies`) under ACID isolation (see [[Transaction Boundaries]]).[^4] | Partial writes can leave ballot participation and option counts out of sync. |

### Entity-Relationship Diagram

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "contains"
    TENANTS ||--o{ QUESTIONS : "owns"
    USERS ||--o{ QUESTIONS : "creates"
    QUESTIONS ||--o{ QUESTION_OPTIONS : "has"
    QUESTIONS ||--o{ QUESTION_ACL : "authorizes"
    QUESTIONS ||--o{ BALLOTS : "receives"
    USERS ||--o{ BALLOTS : "submits"
    BALLOTS ||--o{ VOTE_SELECTIONS : "records"
    QUESTION_OPTIONS ||--o{ VOTE_SELECTIONS : "chosen_in"

    TENANTS {
        uuid tenant_id PK
        text slug
        timestamptz created_at
    }

    USERS {
        uuid tenant_id PK
        uuid user_id PK
        text email
        text_array roles
        boolean is_active
    }

    QUESTIONS {
        uuid tenant_id PK
        uuid question_id PK
        uuid created_by FK
        text title
        text selection_mode
        int max_selections
        text view_policy
        text vote_policy
        timestamptz starts_at
        timestamptz ends_at
        text status
        timestamptz archived_at
        timestamptz created_at
    }

    QUESTION_OPTIONS {
        uuid tenant_id PK
        uuid question_id PK
        uuid option_id PK
        int display_order
        text label
    }

    QUESTION_ACL {
        uuid tenant_id PK
        uuid question_id PK
        text principal_type PK
        text principal_id PK
        text permission PK
    }

    BALLOTS {
        uuid tenant_id PK
        uuid question_id PK
        uuid voter_id PK
        text selection_mode
        int selection_count
        timestamptz submitted_at
    }

    VOTE_SELECTIONS {
        uuid tenant_id PK
        uuid question_id PK
        uuid voter_id PK
        uuid option_id PK
        text selection_mode
        timestamptz created_at
    }
```

### PostgreSQL DDL

```sql
-- 1. Tenants & tenant-scoped users
CREATE TABLE tenants (
    tenant_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug       TEXT        NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    tenant_id UUID        NOT NULL REFERENCES tenants (tenant_id),
    user_id   UUID        NOT NULL DEFAULT gen_random_uuid(),
    email     TEXT        NOT NULL,
    roles     TEXT[]      NOT NULL DEFAULT '{}',
    is_active BOOLEAN     NOT NULL DEFAULT TRUE,

    PRIMARY KEY (tenant_id, user_id),
    CONSTRAINT uq_users_tenant_email UNIQUE (tenant_id, email)
);

-- 2. Questions with mode, time window, access policy, and lifecycle state
CREATE TABLE questions (
    tenant_id      UUID        NOT NULL REFERENCES tenants (tenant_id),
    question_id    UUID        NOT NULL DEFAULT gen_random_uuid(),
    created_by     UUID        NOT NULL,
    title          TEXT        NOT NULL,
    description    TEXT,
    selection_mode TEXT        NOT NULL CHECK (selection_mode IN ('SINGLE', 'MULTI')),
    max_selections INT         NOT NULL DEFAULT 1,
    view_policy    TEXT        NOT NULL CHECK (view_policy IN ('TENANT_PUBLIC', 'ACL_ONLY')),
    vote_policy    TEXT        NOT NULL CHECK (vote_policy IN ('TENANT_PUBLIC', 'ACL_ONLY')),
    starts_at      TIMESTAMPTZ NOT NULL,
    ends_at        TIMESTAMPTZ NOT NULL,
    status         TEXT        NOT NULL DEFAULT 'DRAFT'
                               CHECK (status IN ('DRAFT', 'ACTIVE', 'CLOSED', 'ARCHIVED')),
    archived_at    TIMESTAMPTZ,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (tenant_id, question_id),
    FOREIGN KEY (tenant_id, created_by) REFERENCES users (tenant_id, user_id),

    -- Supporting unique constraint so child tables can FK-pin selection_mode immutably
    CONSTRAINT uq_questions_mode_pin
        UNIQUE (tenant_id, question_id, selection_mode),

    -- Enforce valid single vs multi selection bounds
    CONSTRAINT chk_questions_selection_bounds
        CHECK (
            (selection_mode = 'SINGLE' AND max_selections = 1)
            OR (selection_mode = 'MULTI' AND max_selections >= 2)
        ),

    -- Enforce valid voting window
    CONSTRAINT chk_questions_time_window
        CHECK (ends_at > starts_at),

    -- Archived timestamp must match ARCHIVED state
    CONSTRAINT chk_questions_archived_ts
        CHECK ((status = 'ARCHIVED') = (archived_at IS NOT NULL))
);

-- Fast listing of active/closed questions per tenant and creator's archived questions
CREATE INDEX idx_questions_tenant_status_window
    ON questions (tenant_id, status, ends_at);

CREATE INDEX idx_questions_creator_archived
    ON questions (tenant_id, created_by, archived_at DESC)
    WHERE status = 'ARCHIVED';

-- 3. Options scoped to (tenant_id, question_id)
CREATE TABLE question_options (
    tenant_id     UUID NOT NULL,
    question_id   UUID NOT NULL,
    option_id     UUID NOT NULL DEFAULT gen_random_uuid(),
    display_order INT  NOT NULL CHECK (display_order >= 0),
    label         TEXT NOT NULL,

    PRIMARY KEY (tenant_id, question_id, option_id),
    FOREIGN KEY (tenant_id, question_id)
        REFERENCES questions (tenant_id, question_id) ON DELETE CASCADE,
    CONSTRAINT uq_question_options_order
        UNIQUE (tenant_id, question_id, display_order)
);

-- 4. Per-question ACL entries (supports USER or ROLE principals for VIEW or VOTE)
CREATE TABLE question_acl (
    tenant_id      UUID NOT NULL,
    question_id    UUID NOT NULL,
    principal_type TEXT NOT NULL CHECK (principal_type IN ('USER', 'ROLE')),
    principal_id   TEXT NOT NULL,
    permission     TEXT NOT NULL CHECK (permission IN ('VIEW', 'VOTE')),

    PRIMARY KEY (tenant_id, question_id, principal_type, principal_id, permission),
    FOREIGN KEY (tenant_id, question_id)
        REFERENCES questions (tenant_id, question_id) ON DELETE CASCADE
);

-- Lookup questions accessible to a specific principal
CREATE INDEX idx_question_acl_principal
    ON question_acl (tenant_id, principal_type, principal_id, permission);

-- 5. One ballot per voter per question
CREATE TABLE ballots (
    tenant_id       UUID        NOT NULL,
    question_id     UUID        NOT NULL,
    voter_id        UUID        NOT NULL,
    selection_mode  TEXT        NOT NULL,
    selection_count INT         NOT NULL CHECK (selection_count >= 1),
    submitted_at    TIMESTAMPTZ NOT NULL DEFAULT now(),

    PRIMARY KEY (tenant_id, question_id, voter_id),
    FOREIGN KEY (tenant_id, voter_id)
        REFERENCES users (tenant_id, user_id),
    FOREIGN KEY (tenant_id, question_id, selection_mode)
        REFERENCES questions (tenant_id, question_id, selection_mode),
    CONSTRAINT uq_ballots_mode_pin
        UNIQUE (tenant_id, question_id, voter_id, selection_mode)
);

-- 6. Individual option selections belonging to a ballot
CREATE TABLE vote_selections (
    tenant_id      UUID        NOT NULL,
    question_id    UUID        NOT NULL,
    voter_id       UUID        NOT NULL,
    option_id      UUID        NOT NULL,
    selection_mode TEXT        NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),

    -- Prevents duplicate selection of the same option in MULTI mode
    PRIMARY KEY (tenant_id, question_id, voter_id, option_id),

    -- Guarantees voter submitted a valid ballot with matching selection_mode
    FOREIGN KEY (tenant_id, question_id, voter_id, selection_mode)
        REFERENCES ballots (tenant_id, question_id, voter_id, selection_mode) ON DELETE CASCADE,

    -- Guarantees option belongs to THIS exact tenant and question
    FOREIGN KEY (tenant_id, question_id, option_id)
        REFERENCES question_options (tenant_id, question_id, option_id)
);

-- CRITICAL: Database-level enforcement of single-select uniqueness under concurrency!
CREATE UNIQUE INDEX uq_single_select_one_vote
    ON vote_selections (tenant_id, question_id, voter_id)
    WHERE selection_mode = 'SINGLE';

-- Fast tally aggregation: COUNT(*) GROUP BY option_id for a question
CREATE INDEX idx_vote_selections_tally
    ON vote_selections (tenant_id, question_id, option_id);
```

### Defense-in-Depth Multi-Tenant Isolation with Row-Level Security (RLS)

Even with explicit `WHERE tenant_id = $1` predicates in every repository query, a single missing `WHERE` clause in future application code could leak another tenant's data. Enabling PostgreSQL Row-Level Security adds engine-enforced tenant and archival isolation:[^3]

```sql
ALTER TABLE questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE questions FORCE ROW LEVEL SECURITY;

-- Application connects with non-owner role `voting_app` and sets transaction-local context:
--   SET LOCAL app.current_tenant_id = '<tenant_uuid>';
--   SET LOCAL app.current_user_id   = '<user_uuid>';

CREATE POLICY questions_tenant_and_archive_isolation ON questions
    AS PERMISSIVE
    FOR SELECT
    TO voting_app
    USING (
        tenant_id = nullif(current_setting('app.current_tenant_id', true), '')::uuid
        AND (
            status <> 'ARCHIVED'
            OR created_by = nullif(current_setting('app.current_user_id', true), '')::uuid
        )
    );
```

> [!warning] Always connect with a non-owner role and use `SET LOCAL`
> Table owners bypass RLS by default unless `FORCE ROW LEVEL SECURITY` is set, and superusers always bypass RLS.[^3] When running behind a connection pooler such as PgBouncer, always set `app.current_tenant_id` and `app.current_user_id` with `SET LOCAL` inside an explicit transaction so settings never bleed across pooled sessions.

### How Single-Select vs Multi-Select Enforcement Works at the DB Layer

1. **Foreign-key mode pinning:** `questions` defines `UNIQUE (tenant_id, question_id, selection_mode)`. Both `ballots` and `vote_selections` reference `(tenant_id, question_id, selection_mode)`. Therefore, a `vote_selections` row can never lie about its parent question's `selection_mode`.
2. **Single-select race immunity:** The partial unique index `uq_single_select_one_vote` indexes `(tenant_id, question_id, voter_id)` strictly when `selection_mode = 'SINGLE'`.[^2] Even if two concurrent transactions try to insert two different options for the same voter, PostgreSQL rejects the second insert with SQLSTATE `23505` (`unique_violation`).
3. **Multi-select deduplication & cap:** The primary key `(tenant_id, question_id, voter_id, option_id)` prevents selecting the same option twice. Because `ballots` has primary key `(tenant_id, question_id, voter_id)`, all options in a voter's ballot are submitted in a single atomic transaction after validating `1 <= len(option_ids) <= question.max_selections`; a second concurrent submission for the same voter immediately collides on `ballots`'s primary key.

## Class Design & Design Patterns

### Pattern Selection

- **Policy / Authorization Evaluator (`AccessPolicyEvaluator`):** Encapsulates tenant checks, the creator-only archive override, and `TENANT_PUBLIC` vs `ACL_ONLY` evaluation for both `VIEW` and `VOTE` actions, cleanly separating security rules from persistence (see [[API Authorization Patterns]]).
- **Strategy Pattern (`SelectionValidator`):** Separates `SingleSelectValidator` and `MultiSelectValidator` validation rules behind a uniform interface so future ballot modes (such as ranked-choice voting) plug in cleanly.[^5]
- **Lifecycle / Effective-Status Resolver (`QuestionLifecyclePolicy`):** Computes the effective status of a question at timestamp `now_utc` (`ACTIVE` becomes effectively `CLOSED` once `now_utc >= ends_at`, regardless of sweeper lag) and enforces valid transitions (`DRAFT -> ACTIVE -> CLOSED -> ARCHIVED`).

### Class Diagram

```mermaid
classDiagram
    class VotingService {
        -question_repo: QuestionRepository
        -ballot_repo: BallotRepository
        -access_evaluator: AccessPolicyEvaluator
        -validator_factory: SelectionValidatorFactory
        -lifecycle: QuestionLifecyclePolicy
        +get_question(ctx: RequestContext, question_id: str) QuestionDetail
        +cast_vote(ctx: RequestContext, cmd: CastVoteCommand) BallotReceipt
        +get_results(ctx: RequestContext, question_id: str) QuestionTally
        +archive_question(ctx: RequestContext, question_id: str) void
    }

    class AccessPolicyEvaluator {
        -acl_repo: QuestionAclRepository
        +can_view(ctx: RequestContext, question: Question) bool
        +can_vote(ctx: RequestContext, question: Question) bool
    }

    class QuestionLifecyclePolicy {
        +effective_status(question: Question, now_utc: datetime) QuestionStatus
        +assert_votable(question: Question, now_utc: datetime) void
        +assert_can_archive(question: Question, now_utc: datetime) void
    }

    class SelectionValidatorFactory {
        +for_mode(mode: SelectionMode) SelectionValidator
    }

    class SelectionValidator {
        <<interface>>
        +validate(question: Question, option_ids: list) list
    }

    class SingleSelectValidator {
        +validate(question: Question, option_ids: list) list
    }

    class MultiSelectValidator {
        +validate(question: Question, option_ids: list) list
    }

    class RequestContext {
        +tenant_id: str
        +user_id: str
        +roles: frozenset
    }

    class Question {
        +tenant_id: str
        +question_id: str
        +created_by: str
        +selection_mode: SelectionMode
        +max_selections: int
        +view_policy: AccessPolicy
        +vote_policy: AccessPolicy
        +starts_at: datetime
        +ends_at: datetime
        +status: QuestionStatus
        +valid_option_ids: frozenset
    }

    VotingService --> AccessPolicyEvaluator
    VotingService --> QuestionLifecyclePolicy
    VotingService --> SelectionValidatorFactory
    SelectionValidatorFactory --> SelectionValidator : "creates"
    SelectionValidator <|.. SingleSelectValidator
    SelectionValidator <|.. MultiSelectValidator
    AccessPolicyEvaluator --> RequestContext
    AccessPolicyEvaluator --> Question
```

### Modular Python 3 Implementation Sketch

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime, timezone
from enum import Enum
from typing import Protocol


class SelectionMode(str, Enum):
    SINGLE = "SINGLE"
    MULTI = "MULTI"


class AccessPolicy(str, Enum):
    TENANT_PUBLIC = "TENANT_PUBLIC"
    ACL_ONLY = "ACL_ONLY"


class QuestionStatus(str, Enum):
    DRAFT = "DRAFT"
    ACTIVE = "ACTIVE"
    CLOSED = "CLOSED"
    ARCHIVED = "ARCHIVED"


class Permission(str, Enum):
    VIEW = "VIEW"
    VOTE = "VOTE"


class AuthorizationError(PermissionError):
    """Raised when the caller lacks access to view, vote, or archive."""


class VotingWindowError(ValueError):
    """Raised when a vote is attempted outside the active voting window."""


class InvalidSelectionError(ValueError):
    """Raised when selected options violate selection_mode or question membership."""


@dataclass(frozen=True)
class RequestContext:
    tenant_id: str
    user_id: str
    roles: frozenset[str]


@dataclass(frozen=True)
class Question:
    tenant_id: str
    question_id: str
    created_by: str
    title: str
    selection_mode: SelectionMode
    max_selections: int
    view_policy: AccessPolicy
    vote_policy: AccessPolicy
    starts_at: datetime
    ends_at: datetime
    status: QuestionStatus
    valid_option_ids: frozenset[str]


@dataclass(frozen=True)
class CastVoteCommand:
    question_id: str
    option_ids: tuple[str, ...]


# --- Access Control Policy Evaluator ---

class QuestionAclRepository(Protocol):
    def has_grant(
        self,
        tenant_id: str,
        question_id: str,
        user_id: str,
        roles: frozenset[str],
        permission: Permission,
    ) -> bool: ...


class AccessPolicyEvaluator:
    def __init__(self, acl_repo: QuestionAclRepository) -> None:
        self._acl_repo = acl_repo

    def can_view(self, ctx: RequestContext, question: Question) -> bool:
        if ctx.tenant_id != question.tenant_id:
            return False

        # Creator always retains view access; archived questions are creator-only.
        if question.status == QuestionStatus.ARCHIVED:
            return ctx.user_id == question.created_by

        if ctx.user_id == question.created_by:
            return True

        if question.status == QuestionStatus.DRAFT:
            return False

        if question.view_policy == AccessPolicy.TENANT_PUBLIC:
            return True

        return self._acl_repo.has_grant(
            ctx.tenant_id, question.question_id, ctx.user_id, ctx.roles, Permission.VIEW
        )

    def can_vote(self, ctx: RequestContext, question: Question) -> bool:
        if ctx.tenant_id != question.tenant_id:
            return False

        if question.status != QuestionStatus.ACTIVE:
            return False

        if question.vote_policy == AccessPolicy.TENANT_PUBLIC:
            return True

        return self._acl_repo.has_grant(
            ctx.tenant_id, question.question_id, ctx.user_id, ctx.roles, Permission.VOTE
        )


# --- Lifecycle Policy ---

class QuestionLifecyclePolicy:
    def effective_status(self, question: Question, now_utc: datetime) -> QuestionStatus:
        if question.status == QuestionStatus.ACTIVE and now_utc >= question.ends_at:
            return QuestionStatus.CLOSED
        return question.status

    def assert_votable(self, question: Question, now_utc: datetime) -> None:
        if question.status != QuestionStatus.ACTIVE:
            raise VotingWindowError(f"Question is not active (status={question.status.value})")
        if now_utc < question.starts_at:
            raise VotingWindowError("Voting window has not started yet")
        if now_utc >= question.ends_at:
            raise VotingWindowError("Voting window has expired")

    def assert_can_archive(self, question: Question, now_utc: datetime) -> None:
        status = self.effective_status(question, now_utc)
        if status != QuestionStatus.CLOSED:
            raise VotingWindowError(f"Only CLOSED questions can be archived (effective={status.value})")


# --- Strategy Pattern for Single-Select vs Multi-Select Validation ---

class SelectionValidator(ABC):
    @abstractmethod
    def validate(self, question: Question, option_ids: tuple[str, ...]) -> tuple[str, ...]: ...


class SingleSelectValidator(SelectionValidator):
    def validate(self, question: Question, option_ids: tuple[str, ...]) -> tuple[str, ...]:
        if len(option_ids) != 1:
            raise InvalidSelectionError("Single-select question requires exactly 1 option")
        option_id = option_ids[0]
        if option_id not in question.valid_option_ids:
            raise InvalidSelectionError(f"Option {option_id} does not belong to this question")
        return (option_id,)


class MultiSelectValidator(SelectionValidator):
    def validate(self, question: Question, option_ids: tuple[str, ...]) -> tuple[str, ...]:
        if not option_ids:
            raise InvalidSelectionError("Multi-select question requires at least 1 option")
        unique_options = tuple(dict.fromkeys(option_ids))
        if len(unique_options) != len(option_ids):
            raise InvalidSelectionError("Duplicate option IDs are not permitted in a ballot")
        if len(unique_options) > question.max_selections:
            raise InvalidSelectionError(
                f"At most {question.max_selections} options may be selected"
            )
        invalid = [oid for oid in unique_options if oid not in question.valid_option_ids]
        if invalid:
            raise InvalidSelectionError(f"Invalid option IDs for question: {', '.join(invalid)}")
        return unique_options


class SelectionValidatorFactory:
    _VALIDATORS: dict[SelectionMode, SelectionValidator] = {
        SelectionMode.SINGLE: SingleSelectValidator(),
        SelectionMode.MULTI: MultiSelectValidator(),
    }

    def for_mode(self, mode: SelectionMode) -> SelectionValidator:
        return self._VALIDATORS[mode]


# --- Application Service Orchestrator ---

class QuestionRepository(Protocol):
    def get_by_id(self, tenant_id: str, question_id: str) -> Question | None: ...
    def mark_archived(self, tenant_id: str, question_id: str, archived_at: datetime) -> None: ...


class BallotRepository(Protocol):
    def record_ballot_atomic(
        self,
        tenant_id: str,
        question_id: str,
        voter_id: str,
        selection_mode: SelectionMode,
        option_ids: tuple[str, ...],
        now_utc: datetime,
    ) -> None: ...


class VotingService:
    def __init__(
        self,
        question_repo: QuestionRepository,
        ballot_repo: BallotRepository,
        access_evaluator: AccessPolicyEvaluator,
        validator_factory: SelectionValidatorFactory,
        lifecycle: QuestionLifecyclePolicy,
    ) -> None:
        self._question_repo = question_repo
        self._ballot_repo = ballot_repo
        self._access = access_evaluator
        self._validators = validator_factory
        self._lifecycle = lifecycle

    def cast_vote(self, ctx: RequestContext, cmd: CastVoteCommand) -> None:
        now_utc = datetime.now(timezone.utc)
        question = self._question_repo.get_by_id(ctx.tenant_id, cmd.question_id)
        if question is None:
            raise AuthorizationError("Question not found")

        if not self._access.can_vote(ctx, question):
            raise AuthorizationError("Caller is not authorized to vote on this question")

        self._lifecycle.assert_votable(question, now_utc)
        validator = self._validators.for_mode(question.selection_mode)
        clean_options = validator.validate(question, cmd.option_ids)

        # Executes inside one DB transaction with SET LOCAL tenant context;
        # DB verifies now() < ends_at, ballots PK, and uq_single_select_one_vote.
        self._ballot_repo.record_ballot_atomic(
            tenant_id=ctx.tenant_id,
            question_id=question.question_id,
            voter_id=ctx.user_id,
            selection_mode=question.selection_mode,
            option_ids=clean_options,
            now_utc=now_utc,
        )

    def archive_question(self, ctx: RequestContext, question_id: str) -> None:
        now_utc = datetime.now(timezone.utc)
        question = self._question_repo.get_by_id(ctx.tenant_id, question_id)
        if question is None or question.created_by != ctx.user_id:
            raise AuthorizationError("Only the question creator can archive this question")
        self._lifecycle.assert_can_archive(question, now_utc)
        self._question_repo.mark_archived(ctx.tenant_id, question_id, now_utc)
```

## Key Flows & Lifecycle Interactions

### Question Lifecycle & Visibility State Machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT : "Creator saves question"
    DRAFT --> ACTIVE : "Creator publishes"
    ACTIVE --> CLOSED : "Voting window ends or manual close"
    CLOSED --> ARCHIVED : "Creator or retention sweeper archives"
    ARCHIVED --> [*]

    note right of DRAFT
        Visible only to created_by.
        Voting disabled.
    end note

    note right of ACTIVE
        Viewable per view_policy.
        Votable per vote_policy within the active time window.
    end note

    note right of CLOSED
        Viewable per view_policy (final results).
        Voting permanently disabled.
    end note

    note right of ARCHIVED
        Visible ONLY to created_by (same tenant).
        All other tenant users and ACL grants denied.
    end note
```

### Vote Casting & Post-Archival Read Sequence

```mermaid
sequenceDiagram
    participant Voter as "Voter (Tenant A)"
    participant Svc as "VotingService"
    participant Policy as "AccessPolicyEvaluator"
    participant Val as "SelectionValidator"
    participant DB as "PostgreSQL (RLS Active)"

    Voter->>Svc: cast_vote(question_id, [opt_1])
    Svc->>DB: SET LOCAL tenant_id + SELECT question
    DB-->>Svc: Question(SINGLE, ACL_ONLY, ACTIVE)
    Svc->>Policy: can_vote(ctx, question)
    Policy->>DB: check question_acl (USER or ROLE grant)
    DB-->>Policy: grant found
    Policy-->>Svc: true
    Svc->>Val: validate(question, [opt_1])
    Val-->>Svc: valid
    Svc->>DB: BEGIN; verify now() < ends_at; INSERT ballots + vote_selections; COMMIT
    alt First submission
        DB-->>Svc: COMMIT OK
        Svc-->>Voter: 201 Created
    else Concurrent duplicate vote
        DB-->>Svc: ERROR 23505 (uq_single_select_one_vote)
        Svc-->>Voter: 409 Conflict (already voted)
    end

    Note over Voter,DB: Later, after ends_at and archival (status = ARCHIVED)
    Voter->>Svc: get_question(question_id)
    Svc->>DB: SET LOCAL tenant_id, user_id + SELECT question
    DB-->>Svc: 0 rows (filtered by RLS archived policy)
    Svc-->>Voter: 404 Not Found
```

## Deep-Dive Follow-Ups & Tradeoffs

### 1. Lazy vs Eager Question Expiry and Archival

Relying purely on a cron job to transition `ACTIVE -> CLOSED` creates a race window where votes arrive 5 seconds after `ends_at` before the sweeper runs.

- **Best practice:** Combine **lazy enforcement** (every write verifies `starts_at <= now() AND now() < ends_at` inside SQL; reads compute `effective_status`) with an **eager background sweeper** (scheduled via a job runner like [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler (HLD)]]) that updates expired rows to `CLOSED` and transitions questions older than the tenant's archival policy (for example, 30 days after `ends_at`) to `ARCHIVED`.

### 2. Tallying Strategy: On-Demand Aggregation vs Counter Table

- **Small-to-medium polls ($\le 50{,}000$ votes per question):** `SELECT option_id, COUNT(*) FROM vote_selections WHERE tenant_id = $1 AND question_id = $2 GROUP BY option_id` hits an **index-only scan** on `idx_vote_selections_tally` and finishes in a few milliseconds without write amplification (see [[Database Indexing]]).
- **High-concurrency polls (town halls, live broadcasts):** Updating a single `option_tallies` row per vote creates hot-row lock contention. Instead, keep `vote_selections` append-only and either cache results in Redis for 2-5 seconds or stream committed vote events via [[Kafka]] to an asynchronous tally aggregator.

### 3. Multi-Tenancy Isolation Models

| Model | Isolation Strength | Operational Overhead | Best Fit |
| :--- | :--- | :--- | :--- |
| **Shared tables + `tenant_id` + RLS (chosen)** | High (composite FKs + PostgreSQL RLS).[^3] | Low — single schema migration path and shared connection pool. | SaaS with hundreds to tens of thousands of tenants. |
| **Schema-per-tenant** | High (separate namespaces). | Medium-high — thousands of schemas bloat `pg_catalog` and complicate migrations. | Small number of mid-size enterprise tenants. |
| **Database-per-tenant** | Highest (physical/instance separation). | High — independent backups, pools, and upgrades. | Regulated enterprise tenants requiring dedicated encryption keys or data residency. |

### 4. Secret Ballot vs Auditable Ballot

The schema above ties `voter_id` directly to `vote_selections`, which enables auditability and "show me what I voted for." If a tenant requires **anonymous (secret) ballots**, split participation tracking from option choices:

- Keep `ballots(tenant_id, question_id, voter_id)` solely to enforce one-submission-per-voter.
- Insert the chosen option(s) into `anonymous_votes(tenant_id, question_id, option_id, ballot_bucket_id)` **without** `voter_id` in the same transaction, optionally delaying visibility or shuffling timestamps to prevent timing correlation.

### 5. Allowing Vote Changes Before `ends_at`

If a question has `allow_vote_change = TRUE`, wrap the update in a transaction that locks the voter's `ballots` row (`SELECT ... FOR UPDATE`), deletes existing `vote_selections` for `(tenant_id, question_id, voter_id)`, re-validates `now() < ends_at`, inserts the new selections, and updates `ballots.selection_count` and `submitted_at`.

## Worked Example

Trace two tenants (`tenant_alpha`, `tenant_beta`) interacting with a restricted single-select poll and a tenant-public multi-select poll.

**Setup:**

- `tenant_alpha` has users `alice` (creator, role `ENG_LEAD`), `bob` (role `ENG`), and `carol` (role `SALES`).
- `tenant_beta` has user `dave`.
- Question `q_101` (`tenant_alpha`, `created_by = alice`): `selection_mode = 'SINGLE'`, `max_selections = 1`, `view_policy = 'ACL_ONLY'`, `vote_policy = 'ACL_ONLY'`, window `[2026-11-28T09:00Z, 2026-11-28T17:00Z)`, `status = 'ACTIVE'`, options `opt_rust`, `opt_go`.
- `question_acl` grants `(ROLE, 'ENG', 'VIEW')` and `(ROLE, 'ENG', 'VOTE')` on `q_101`.

**Step 1: Cross-tenant read attempt (`dave` in `tenant_beta` calls `get_question(q_101)`).**

PostgreSQL sets `app.current_tenant_id = tenant_beta`. Both the explicit `WHERE tenant_id = $1` clause and the RLS policy return $0$ rows. `VotingService` returns `404 Not Found` (avoiding existence leakage).

**Step 2: Unauthorized intra-tenant vote attempt (`carol`, role `SALES`).**

`AccessPolicyEvaluator.can_vote()` finds `vote_policy = ACL_ONLY` and queries `question_acl` for `user_id = carol` or `role IN ('SALES')` with `permission = 'VOTE'`. No row matches -> raises `AuthorizationError` (`403 Forbidden`).

**Step 3: Concurrent double-vote race (`bob`, role `ENG`).**

At `10:15Z`, `bob` sends two parallel requests: `cast_vote(q_101, [opt_rust])` (Tx 1) and `cast_vote(q_101, [opt_go])` (Tx 2).

1. Both pass `AccessPolicyEvaluator`, `QuestionLifecyclePolicy`, and `SingleSelectValidator`.
2. Tx 1 inserts `(tenant_alpha, q_101, bob, 'SINGLE', 1)` into `ballots` and `(tenant_alpha, q_101, bob, opt_rust, 'SINGLE')` into `vote_selections`, then commits.
3. Tx 2 attempts the same `ballots` PK (and even if `ballots` were omitted, `uq_single_select_one_vote` on `vote_selections` blocks a second row where `selection_mode = 'SINGLE'`). PostgreSQL aborts Tx 2 with `23505` -> translated cleanly to `409 Conflict`.

**Step 4: Expiry, archival, and creator-only visibility (`18:00Z`).**

1. At `17:05Z`, `now() >= ends_at`, so `effective_status(q_101)` is `CLOSED`. Any late vote fails `assert_votable()`.
2. At `18:00Z`, `alice` calls `archive_question(q_101)`. `status` updates to `'ARCHIVED'` and `archived_at = '2026-11-28T18:00Z'`.
3. `bob` (who previously held `VIEW` via `ROLE = 'ENG'`) calls `get_results(q_101)`: both `AccessPolicyEvaluator.can_view()` and the PostgreSQL RLS policy check `status <> 'ARCHIVED' OR created_by = current_user_id` -> denied (`404`/`403`).
4. `alice` calls `get_results(q_101)`: `created_by == alice` passes both RLS and `AccessPolicyEvaluator`, returning the archived tally (`opt_rust: 1`, `opt_go: 0`).

## Related Notes

- [[API Authorization Patterns]] — RBAC, ABAC, ACL, and tenant-isolation patterns for backend APIs.
- [[Transaction Boundaries]] — Atomic multi-table writes and race-condition prevention.
- [[Database Indexing]] — Composite key ordering, partial unique indexes, and index-only scans for tallies.
- [[System_Design - HLD/Distributed Job Scheduler|Distributed Job Scheduler (HLD)]] — Reliable scheduling for post-expiry closure and archival sweepers.
- [[Kafka]] — Asynchronous vote-event streaming for high-traffic live tally aggregation.

## References & Useful Links

[^1]: [PostgreSQL Documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — Composite primary keys, foreign keys, check constraints, and unique guarantees.
[^2]: [PostgreSQL Documentation: Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) — Enforcing conditional uniqueness such as single-select one-vote-per-voter constraints.
[^3]: [PostgreSQL Documentation: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — Engine-level multi-tenant and visibility isolation with `CREATE POLICY` and `FORCE ROW LEVEL SECURITY`.
[^4]: [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — Concurrency behavior and avoiding TOCTOU anomalies under `READ COMMITTED` and stricter isolation levels.
[^5]: [Refactoring.Guru: Strategy Pattern](https://refactoring.guru/design-patterns/strategy) — Swappable single-select and multi-select ballot validation strategies.
