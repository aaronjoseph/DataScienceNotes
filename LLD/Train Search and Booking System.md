---
tags:
  - system-design
  - lld
---

This note covers the low-level design (LLD) and PostgreSQL database architecture for a **Railway Train Search and Seat Booking System**, focusing on directional intermediate-station search, segment-level seat allocation, special reserved passenger quotas, and an extensible coupon/discount engine.

## Problem Statement & Scope

Design the relational database schema, query patterns, and object-oriented domain classes for an online **Train Search and Seat Booking System** where passengers search trains between any two stations on a requested boarding date and reserve seats.

The design must explicitly solve three non-trivial domain requirements:

1. **Intermediate stations, stop ordering, and segment-level seat availability:** A train runs along an ordered route $S_1 \to S_2 \to \dots \to S_m$. Searching for $A \to B$ on date $D$ must return every train visiting $A$ strictly before $B$ (never falsely returning a reverse train running $B \to A$), correctly handle overnight trains that originated on date $D - 1$, and allow a single physical seat booked for segment $[1, 3)$ to remain bookable for non-overlapping segment $[3, 5)$.
2. **Special reserved quotas:** Support passenger-specific reserved seat pools — **Specially Abled**, **Senior Citizen (60+)**, and **Women** quotas alongside **General** — modeling quota pools, physical berth eligibility tags, passenger verification rules, and automatic release of unsold reserved seats before final chart preparation.
3. **Extensible discount / coupon system:** Support percentage discounts (with maximum cap) and flat discounts, minimum fare thresholds, validity windows, global and per-user redemption caps, class/quota eligibility rules, stackability policies, exact minor-unit monetary arithmetic (see [[Money and Currency Representation]]), and atomic redemption under high concurrency (see [[Transaction Boundaries]]).

## Requirements, Core Entities & Edge Cases

### Functional Requirements

1. **Directional train search:** Given `(origin_station_id, dest_station_id, travel_date, coach_class, quota_type)`, return matching scheduled `train_runs` with exact boarding/alighting timestamps, duration, base fare, and available seat count for the requested segment and quota.
2. **Segment-aware seat hold and booking:** Atomically reserve one or more seats across the half-open stop interval `[from_seq, to_seq)` with a short-lived hold TTL (for example, 10 minutes while payment completes), transitioning `HELD -> CONFIRMED` on payment success or `HELD -> EXPIRED` on timeout.
3. **Quota eligibility & fallback:** Verify passenger age/gender/accessibility credentials against the chosen quota, assign compatible physical berths (such as accessible or lower berths), and release unbooked reserved quota seats into the `GENERAL` pool when chart-preparation cutoff ($T - 4\text{ h}$) is reached.
4. **Coupon validation & atomic redemption:** Validate one or more coupon codes against fare, time window, eligibility, stackability, and usage limits; compute net fare in integer minor units; and atomically increment `redeemed_count` in the same database transaction as the booking hold.

### Core Domain Entities

- **Station, Train, Route, RouteStop:** Static topology separating a logical train schedule (`Route`) from its ordered sequence of `RouteStop` records (`stop_seq`, `arrival_offset_min`, `departure_offset_min`, `distance_km`).
- **TrainRun:** One concrete dated instance of a train departing its origin station on `service_date` (for example, Train `12045` originating on `2026-12-01`).
- **Coach & Seat:** Physical inventory layout (`coach_class`, `berth_type`, `default_quota`).
- **SeatAllocation:** A segment reservation `[from_seq, to_seq)` on a specific `(train_run_id, seat_id)` funded by a `quota_type`, guarded against overlapping segments.
- **TrainRunQuotaPool:** Tracks seat allocation and `released_to_general_at` status per `(train_run_id, coach_class, quota_type)`.
- **Booking & BookingPassenger:** Customer reservation header (with integer minor-unit `gross_fare_minor`, `discount_minor`, `net_fare_minor`, `currency`) and passenger manifest.
- **Coupon & CouponRedemption:** Discount rule definition and transactional redemption ledger.

### Critical Edge Cases

- **Reverse-direction false positives:** A naive `WHERE station_id IN (A, B)` query returns trains going $B \to A$. Enforcing `s_from.stop_seq < s_to.stop_seq` eliminates reverse matches completely.
- **Overnight intermediate boarding date:** Suppose Train `101` leaves origin $S_1$ on Dec 1 at `22:00` and departs intermediate station $S_3$ on Dec 2 at `02:30` (`departure_offset_min = 270`, day offset $+1$). A user searching $S_3 \to S_5$ on **Dec 2** must match the `train_run` whose origin `service_date` is **Dec 1**, NOT Dec 2.
- **Overlapping segment double-booking:** Seat `B1-04` is booked for stops `[1, 3)`. Passenger X attempts `[2, 4)` while Passenger Y attempts `[3, 5)`. Using PostgreSQL half-open integer ranges `int4range(from_seq, to_seq, '[)')`:
  - `[1, 3) && [2, 4)` evaluates to `TRUE` (overlap -> rejected).
  - `[1, 3) && [3, 5)` evaluates to `FALSE` (adjacent at stop 3 -> allowed, because Passenger 1 alights at stop 3 as Passenger Y boards).
- **Coupon last-slot race condition:** Coupon `WINTER20` has `max_total_uses = 100` and `redeemed_count = 99`. Two checkouts read `99` simultaneously. An atomic conditional `UPDATE ... WHERE redeemed_count < max_total_uses` ensures only one wins.
- **Zero/negative net fare & rounding:** A flat coupon of `5000` cents applied to a `3500`-cent ticket must clamp `discount_minor = min(discount, gross_fare)` so `net_fare_minor >= 0`. Percentage math uses integer minor units and deterministic truncation/rounding rather than binary floating point (see [[Money and Currency Representation]]).

## Database Schema & Storage Choices

### Storage Engine Choice

**PostgreSQL** is uniquely well-suited as the authoritative transactional store for railway seat inventory:

- **Native range types + GiST exclusion constraints:** PostgreSQL `int4range` combined with the `btree_gist` extension allows a single declarative `EXCLUDE USING GIST` constraint to make overlapping segment reservations on the same `(train_run_id, seat_id)` physically impossible at the database engine level.[^1][^2][^3]
- **ACID atomic checkouts:** Holding a seat segment, checking quota pool capacity, and claiming a coupon redemption execute inside one transaction without distributed two-phase commit overhead (see [[Transaction Boundaries]] and [[Two-Phase Commit]]).[^4]
- **Row-level locking (`FOR UPDATE SKIP LOCKED`):** Concurrent passengers searching for "any available Lower Berth in Senior Citizen quota" can lock candidate seats without blocking on seats currently being held by another checkout.[^5]

### Entity-Relationship Diagram

```mermaid
erDiagram
    STATIONS ||--o{ ROUTE_STOPS : "visited_by"
    ROUTES ||--o{ ROUTE_STOPS : "orders"
    TRAINS ||--o{ ROUTES : "follows"
    TRAINS ||--o{ COACHES : "comprises"
    COACHES ||--o{ SEATS : "contains"
    ROUTES ||--o{ TRAIN_RUNS : "instantiates"
    TRAIN_RUNS ||--o{ TRAIN_RUN_QUOTA_POOLS : "allocates"
    TRAIN_RUNS ||--o{ SEAT_ALLOCATIONS : "books"
    SEATS ||--o{ SEAT_ALLOCATIONS : "reserved_in"
    BOOKINGS ||--o{ SEAT_ALLOCATIONS : "owns"
    BOOKINGS ||--o{ BOOKING_PASSENGERS : "lists"
    COUPONS ||--o{ COUPON_REDEMPTIONS : "tracks"
    BOOKINGS ||--o{ COUPON_REDEMPTIONS : "applies"

    STATIONS {
        int station_id PK
        text station_code
        text name
        text timezone
    }

    ROUTES {
        int route_id PK
        int train_id FK
        text direction
        boolean is_active
    }

    ROUTE_STOPS {
        int route_id PK
        int stop_seq PK
        int station_id FK
        int arrival_offset_min
        int departure_offset_min
        int distance_km
    }

    TRAIN_RUNS {
        bigint train_run_id PK
        int train_id FK
        int route_id FK
        date service_date
        timestamptz origin_departure_ts
        timestamptz chart_cutoff_ts
        text run_status
    }

    SEATS {
        bigint seat_id PK
        int coach_id FK
        text coach_class
        text seat_number
        text berth_type
        text default_quota
    }

    TRAIN_RUN_QUOTA_POOLS {
        bigint train_run_id PK
        text coach_class PK
        text quota_type PK
        int reserved_seat_count
        timestamptz released_to_general_at
    }

    SEAT_ALLOCATIONS {
        bigint allocation_id PK
        bigint train_run_id FK
        bigint seat_id FK
        uuid booking_id FK
        int4range segment
        text quota_type
        text allocation_status
        timestamptz hold_expires_at
    }

    BOOKINGS {
        uuid booking_id PK
        text pnr_code
        uuid user_id
        bigint train_run_id FK
        int from_seq
        int to_seq
        text coach_class
        text quota_type
        char currency
        bigint gross_fare_minor
        bigint discount_minor
        bigint net_fare_minor
        text booking_status
        timestamptz created_at
    }

    COUPONS {
        uuid coupon_id PK
        text code
        text discount_type
        bigint discount_value
        bigint max_discount_minor
        bigint min_fare_minor
        char currency
        timestamptz valid_from
        timestamptz valid_until
        int max_total_uses
        int redeemed_count
        int max_uses_per_user
        text_array eligible_classes
        text_array eligible_quotas
        boolean is_stackable
        boolean is_active
    }

    COUPON_REDEMPTIONS {
        uuid redemption_id PK
        uuid coupon_id FK
        uuid booking_id FK
        uuid user_id
        bigint discount_applied_minor
        text status
        timestamptz redeemed_at
    }
```

### PostgreSQL DDL

```sql
-- Required for scalar equality (=) inside GiST exclusion constraints
CREATE EXTENSION IF NOT EXISTS btree_gist;

-- 1. Stations, trains, routes, and ordered intermediate stops
CREATE TABLE stations (
    station_id   SERIAL PRIMARY KEY,
    station_code TEXT NOT NULL UNIQUE,
    name         TEXT NOT NULL,
    timezone     TEXT NOT NULL DEFAULT 'UTC'
);

CREATE TABLE trains (
    train_id     SERIAL PRIMARY KEY,
    train_number TEXT NOT NULL UNIQUE,
    name         TEXT NOT NULL
);

CREATE TABLE routes (
    route_id  SERIAL PRIMARY KEY,
    train_id  INT     NOT NULL REFERENCES trains (train_id),
    direction TEXT    NOT NULL CHECK (direction IN ('OUTBOUND', 'RETURN')),
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE route_stops (
    route_id             INT NOT NULL REFERENCES routes (route_id),
    stop_seq             INT NOT NULL CHECK (stop_seq > 0),
    station_id           INT NOT NULL REFERENCES stations (station_id),
    arrival_offset_min   INT NOT NULL CHECK (arrival_offset_min >= 0),
    departure_offset_min INT NOT NULL CHECK (departure_offset_min >= arrival_offset_min),
    distance_km          INT NOT NULL CHECK (distance_km >= 0),

    PRIMARY KEY (route_id, stop_seq),
    CONSTRAINT uq_route_stops_station UNIQUE (route_id, station_id)
);

-- Covering index for fast directional A -> B self-join search
CREATE INDEX idx_route_stops_station_route_seq
    ON route_stops (station_id, route_id, stop_seq)
    INCLUDE (departure_offset_min, arrival_offset_min, distance_km);

-- 2. Dated train runs and physical coach/seat inventory
CREATE TABLE train_runs (
    train_run_id        BIGSERIAL PRIMARY KEY,
    train_id            INT         NOT NULL REFERENCES trains (train_id),
    route_id            INT         NOT NULL REFERENCES routes (route_id),
    service_date        DATE        NOT NULL,
    origin_departure_ts TIMESTAMPTZ NOT NULL,
    chart_cutoff_ts     TIMESTAMPTZ NOT NULL,
    run_status          TEXT        NOT NULL DEFAULT 'SCHEDULED'
                                    CHECK (run_status IN ('SCHEDULED', 'CHARTED', 'DEPARTED', 'CANCELLED')),

    CONSTRAINT uq_train_runs_route_date UNIQUE (route_id, service_date),
    CONSTRAINT chk_train_runs_cutoff CHECK (chart_cutoff_ts < origin_departure_ts)
);

CREATE INDEX idx_train_runs_route_departure
    ON train_runs (route_id, origin_departure_ts)
    WHERE run_status = 'SCHEDULED';

CREATE TABLE coaches (
    coach_id    SERIAL PRIMARY KEY,
    train_id    INT  NOT NULL REFERENCES trains (train_id),
    coach_code  TEXT NOT NULL,
    coach_class TEXT NOT NULL CHECK (coach_class IN ('SLEEPER', 'AC_3', 'AC_2', 'CHAIR_CAR')),

    CONSTRAINT uq_coaches_train_code UNIQUE (train_id, coach_code)
);

CREATE TABLE seats (
    seat_id       BIGSERIAL PRIMARY KEY,
    coach_id      INT  NOT NULL REFERENCES coaches (coach_id),
    coach_class   TEXT NOT NULL CHECK (coach_class IN ('SLEEPER', 'AC_3', 'AC_2', 'CHAIR_CAR')),
    seat_number   TEXT NOT NULL,
    berth_type    TEXT NOT NULL CHECK (
                      berth_type IN ('LOWER', 'MIDDLE', 'UPPER', 'SIDE_LOWER', 'WHEELCHAIR_ACCESSIBLE')
                  ),
    default_quota TEXT NOT NULL DEFAULT 'GENERAL' CHECK (
                      default_quota IN ('GENERAL', 'SENIOR_CITIZEN', 'WOMEN', 'SPECIALLY_ABLED')
                  ),

    CONSTRAINT uq_seats_coach_number UNIQUE (coach_id, seat_number)
);

CREATE INDEX idx_seats_quota_lookup
    ON seats (coach_id, coach_class, default_quota, berth_type);

-- 3. Per-run quota pools and release tracking (chart preparation fallback)
CREATE TABLE train_run_quota_pools (
    train_run_id           BIGINT      NOT NULL REFERENCES train_runs (train_run_id),
    coach_class            TEXT        NOT NULL,
    quota_type             TEXT        NOT NULL CHECK (
                               quota_type IN ('GENERAL', 'SENIOR_CITIZEN', 'WOMEN', 'SPECIALLY_ABLED')
                           ),
    reserved_seat_count    INT         NOT NULL CHECK (reserved_seat_count >= 0),
    released_to_general_at TIMESTAMPTZ,

    PRIMARY KEY (train_run_id, coach_class, quota_type)
);

-- 4. Bookings, passengers, and segment-level seat allocations
CREATE TABLE bookings (
    booking_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pnr_code         TEXT        NOT NULL UNIQUE,
    user_id          UUID        NOT NULL,
    train_run_id     BIGINT      NOT NULL REFERENCES train_runs (train_run_id),
    from_seq         INT         NOT NULL CHECK (from_seq > 0),
    to_seq           INT         NOT NULL CHECK (to_seq > from_seq),
    coach_class      TEXT        NOT NULL,
    quota_type       TEXT        NOT NULL CHECK (
                         quota_type IN ('GENERAL', 'SENIOR_CITIZEN', 'WOMEN', 'SPECIALLY_ABLED')
                     ),
    currency         CHAR(3)     NOT NULL DEFAULT 'USD',
    gross_fare_minor BIGINT      NOT NULL CHECK (gross_fare_minor >= 0),
    discount_minor   BIGINT      NOT NULL DEFAULT 0 CHECK (discount_minor >= 0),
    net_fare_minor   BIGINT      NOT NULL CHECK (net_fare_minor >= 0),
    booking_status   TEXT        NOT NULL CHECK (
                         booking_status IN ('HELD', 'CONFIRMED', 'CANCELLED', 'EXPIRED')
                     ),
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT chk_bookings_fare_balance
        CHECK (net_fare_minor = gross_fare_minor - discount_minor)
);

CREATE TABLE booking_passengers (
    passenger_id         BIGSERIAL PRIMARY KEY,
    booking_id           UUID    NOT NULL REFERENCES bookings (booking_id) ON DELETE CASCADE,
    full_name            TEXT    NOT NULL,
    age                  INT     NOT NULL CHECK (age >= 0 AND age <= 130),
    gender               TEXT    NOT NULL CHECK (gender IN ('FEMALE', 'MALE', 'OTHER')),
    disability_cert_ref  TEXT,
    companion_of_id      BIGINT  REFERENCES booking_passengers (passenger_id)
);

CREATE TABLE seat_allocations (
    allocation_id     BIGSERIAL PRIMARY KEY,
    train_run_id      BIGINT      NOT NULL REFERENCES train_runs (train_run_id),
    seat_id           BIGINT      NOT NULL REFERENCES seats (seat_id),
    booking_id        UUID        NOT NULL REFERENCES bookings (booking_id),
    segment           INT4RANGE   NOT NULL,
    quota_type        TEXT        NOT NULL CHECK (
                          quota_type IN ('GENERAL', 'SENIOR_CITIZEN', 'WOMEN', 'SPECIALLY_ABLED')
                      ),
    allocation_status TEXT        NOT NULL CHECK (
                          allocation_status IN ('HELD', 'CONFIRMED', 'CANCELLED', 'EXPIRED')
                      ),
    hold_expires_at   TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT chk_segment_non_empty
        CHECK (NOT isempty(segment) AND lower_inc(segment) AND NOT upper_inc(segment)),

    -- CRITICAL: Guarantees zero overlapping active holds/bookings for the same seat!
    CONSTRAINT excl_seat_segment_overlap
        EXCLUDE USING GIST (
            train_run_id WITH =,
            seat_id WITH =,
            segment WITH &&
        )
        WHERE (allocation_status IN ('HELD', 'CONFIRMED'))
);

CREATE INDEX idx_seat_allocations_expired_holds
    ON seat_allocations (hold_expires_at)
    WHERE allocation_status = 'HELD';

-- 5. Extensible coupons and atomic redemption ledger
CREATE TABLE coupons (
    coupon_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code               TEXT        NOT NULL UNIQUE,
    discount_type      TEXT        NOT NULL CHECK (discount_type IN ('PERCENTAGE', 'FLAT')),
    -- For PERCENTAGE: basis points (e.g., 1500 = 15.00%). For FLAT: minor currency units.
    discount_value     BIGINT      NOT NULL CHECK (discount_value > 0),
    max_discount_minor BIGINT      CHECK (max_discount_minor IS NULL OR max_discount_minor > 0),
    min_fare_minor     BIGINT      NOT NULL DEFAULT 0 CHECK (min_fare_minor >= 0),
    currency           CHAR(3)     NOT NULL DEFAULT 'USD',
    valid_from         TIMESTAMPTZ NOT NULL,
    valid_until        TIMESTAMPTZ NOT NULL,
    max_total_uses     INT         CHECK (max_total_uses IS NULL OR max_total_uses > 0),
    redeemed_count     INT         NOT NULL DEFAULT 0 CHECK (redeemed_count >= 0),
    max_uses_per_user  INT         NOT NULL DEFAULT 1 CHECK (max_uses_per_user > 0),
    eligible_classes   TEXT[],
    eligible_quotas    TEXT[],
    is_stackable       BOOLEAN     NOT NULL DEFAULT FALSE,
    is_active          BOOLEAN     NOT NULL DEFAULT TRUE,

    CONSTRAINT chk_coupons_window CHECK (valid_until > valid_from),
    CONSTRAINT chk_coupons_pct_range
        CHECK (discount_type <> 'PERCENTAGE' OR discount_value <= 10000),
    CONSTRAINT chk_coupons_total_cap
        CHECK (max_total_uses IS NULL OR redeemed_count <= max_total_uses)
);

CREATE TABLE coupon_redemptions (
    redemption_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    coupon_id              UUID        NOT NULL REFERENCES coupons (coupon_id),
    booking_id             UUID        NOT NULL REFERENCES bookings (booking_id),
    user_id                UUID        NOT NULL,
    discount_applied_minor BIGINT      NOT NULL CHECK (discount_applied_minor >= 0),
    status                 TEXT        NOT NULL CHECK (status IN ('RESERVED', 'CONFIRMED', 'RELEASED')),
    redeemed_at            TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_coupon_redemptions_booking UNIQUE (coupon_id, booking_id)
);

CREATE INDEX idx_coupon_redemptions_user_cap
    ON coupon_redemptions (coupon_id, user_id)
    WHERE status IN ('RESERVED', 'CONFIRMED');
```

### Core SQL Query Solutions

#### 1. Directional Search Between Intermediate Stations (Overnight-Safe)

```sql
-- Find trains running origin ($1) -> destination ($2) departing origin on local date ($3),
-- with available seats for coach_class ($4) and quota_type ($5).
WITH matching_runs AS (
    SELECT
        tr.train_run_id,
        tr.train_id,
        t.train_number,
        t.name AS train_name,
        s_from.stop_seq AS from_seq,
        s_to.stop_seq   AS to_seq,
        tr.origin_departure_ts + make_interval(mins => s_from.departure_offset_min) AS boarding_ts,
        tr.origin_departure_ts + make_interval(mins => s_to.arrival_offset_min)     AS alighting_ts,
        (s_to.distance_km - s_from.distance_km)                                     AS segment_km,
        tr.chart_cutoff_ts
    FROM route_stops s_from
    JOIN route_stops s_to
      ON s_from.route_id = s_to.route_id
     AND s_from.stop_seq < s_to.stop_seq              -- Guarantees A -> B only, never B -> A
    JOIN train_runs tr
      ON tr.route_id = s_from.route_id
     AND tr.run_status = 'SCHEDULED'
    JOIN stations st_from
      ON st_from.station_id = s_from.station_id
    JOIN trains t
      ON t.train_id = tr.train_id
    WHERE s_from.station_id = $1
      AND s_to.station_id   = $2
      -- Handles overnight runs that originated on service_date = $3 - 1 day
      AND ((tr.origin_departure_ts + make_interval(mins => s_from.departure_offset_min))
           AT TIME ZONE st_from.timezone)::date = $3
)
SELECT
    mr.train_run_id,
    mr.train_number,
    mr.train_name,
    mr.from_seq,
    mr.to_seq,
    mr.boarding_ts,
    mr.alighting_ts,
    mr.segment_km,
    COUNT(s.seat_id) AS available_seats
FROM matching_runs mr
JOIN coaches c
  ON c.train_id = mr.train_id
 AND c.coach_class = $4
JOIN seats s
  ON s.coach_id = c.coach_id
LEFT JOIN train_run_quota_pools qp
  ON qp.train_run_id = mr.train_run_id
 AND qp.coach_class  = $4
 AND qp.quota_type   = s.default_quota
WHERE (
        -- Direct quota match OR released reserved quota seat after chart cutoff
        s.default_quota = $5
        OR ($5 = 'GENERAL' AND qp.released_to_general_at IS NOT NULL)
      )
  AND NOT EXISTS (
      SELECT 1
      FROM seat_allocations sa
      WHERE sa.train_run_id = mr.train_run_id
        AND sa.seat_id = s.seat_id
        AND sa.allocation_status IN ('HELD', 'CONFIRMED')
        AND sa.segment && int4range(mr.from_seq, mr.to_seq, '[)')
  )
GROUP BY
    mr.train_run_id, mr.train_number, mr.train_name,
    mr.from_seq, mr.to_seq, mr.boarding_ts, mr.alighting_ts, mr.segment_km
ORDER BY mr.boarding_ts;
```

#### 2. Atomic Coupon Redemption Inside the Booking Transaction

```sql
-- Atomically claim 1 global redemption slot without race conditions
UPDATE coupons
SET redeemed_count = redeemed_count + 1
WHERE coupon_id = $1
  AND is_active = TRUE
  AND now() >= valid_from
  AND now() < valid_until
  AND (max_total_uses IS NULL OR redeemed_count < max_total_uses)
RETURNING coupon_id, redeemed_count;
-- If 0 rows returned -> raise CouponExhaustedOrExpiredError and ROLLBACK booking transaction.
```

## Class Design & Design Patterns

### Pattern Selection

- **Strategy Pattern for Quotas (`QuotaEligibilityStrategy`):** Each quota (`GeneralQuotaStrategy`, `SeniorCitizenQuotaStrategy`, `WomenQuotaStrategy`, `SpeciallyAbledQuotaStrategy`) encapsulates passenger verification rules and preferred berth ranking (for example, `LOWER` berths for seniors, `WHEELCHAIR_ACCESSIBLE` for specially abled).[^6]
- **Specification / Chain of Rules for Coupons (`CouponRule`):** Validates validity window, minimum fare, eligibility arrays, per-user limits, and stackability as composable rules before invoking the discount calculation strategy (`FlatDiscountStrategy` vs `PercentageCappedDiscountStrategy`).[^7]
- **Value Object (`Money`):** Encapsulates `(amount_minor: int, currency: str)` to prevent cross-currency arithmetic and floating-point drift (see [[Money and Currency Representation]]).
- **Facade / Transaction Orchestrator (`BookingService`):** Coordinates quota verification, seat selection, coupon evaluation, atomic DB reservation, and payment handoff.

### Class Diagram

```mermaid
classDiagram
    class TrainSearchService {
        -search_repo: TrainSearchRepository
        -fare_engine: FareCalculator
        +search(query: SearchQuery) list
    }

    class BookingService {
        -quota_factory: QuotaStrategyFactory
        -coupon_engine: CouponEngine
        -booking_repo: BookingRepository
        -seat_allocator: SegmentSeatAllocator
        +create_hold(cmd: BookingCommand) BookingHold
        +confirm_booking(booking_id: str, payment_ref: str) Booking
        +release_expired_holds() int
        +release_unbooked_quotas(train_run_id: int) int
    }

    class QuotaStrategyFactory {
        +get_strategy(quota: QuotaType) QuotaEligibilityStrategy
    }

    class QuotaEligibilityStrategy {
        <<interface>>
        +validate_passengers(passengers: list) void
        +preferred_berths() tuple
    }

    class SeniorCitizenQuotaStrategy {
        +validate_passengers(passengers: list) void
        +preferred_berths() tuple
    }

    class WomenQuotaStrategy {
        +validate_passengers(passengers: list) void
        +preferred_berths() tuple
    }

    class SpeciallyAbledQuotaStrategy {
        +validate_passengers(passengers: list) void
        +preferred_berths() tuple
    }

    class CouponEngine {
        -rules: list
        -calculators: dict
        +evaluate(coupons: list, ctx: PricingContext) DiscountSummary
    }

    class DiscountCalculator {
        <<interface>>
        +compute_discount(coupon: Coupon, gross_fare: Money) Money
    }

    class FlatDiscountCalculator {
        +compute_discount(coupon: Coupon, gross_fare: Money) Money
    }

    class PercentageCappedDiscountCalculator {
        +compute_discount(coupon: Coupon, gross_fare: Money) Money
    }

    class Money {
        +amount_minor: int
        +currency: str
        +subtract(other: Money) Money
        +min(other: Money) Money
    }

    BookingService --> QuotaStrategyFactory
    BookingService --> CouponEngine
    QuotaStrategyFactory --> QuotaEligibilityStrategy : "resolves"
    QuotaEligibilityStrategy <|.. SeniorCitizenQuotaStrategy
    QuotaEligibilityStrategy <|.. WomenQuotaStrategy
    QuotaEligibilityStrategy <|.. SpeciallyAbledQuotaStrategy
    CouponEngine --> DiscountCalculator : "delegates"
    DiscountCalculator <|.. FlatDiscountCalculator
    DiscountCalculator <|.. PercentageCappedDiscountCalculator
    CouponEngine --> Money
```

### Modular Python 3 Implementation Sketch

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from dataclasses import dataclass
from datetime import datetime
from enum import Enum


class QuotaType(str, Enum):
    GENERAL = "GENERAL"
    SENIOR_CITIZEN = "SENIOR_CITIZEN"
    WOMEN = "WOMEN"
    SPECIALLY_ABLED = "SPECIALLY_ABLED"


class BerthType(str, Enum):
    LOWER = "LOWER"
    MIDDLE = "MIDDLE"
    UPPER = "UPPER"
    SIDE_LOWER = "SIDE_LOWER"
    WHEELCHAIR_ACCESSIBLE = "WHEELCHAIR_ACCESSIBLE"


class DiscountType(str, Enum):
    PERCENTAGE = "PERCENTAGE"
    FLAT = "FLAT"


class QuotaEligibilityError(ValueError):
    """Raised when a passenger manifest does not qualify for the selected quota."""


class CouponValidationError(ValueError):
    """Raised when a coupon violates eligibility, window, cap, or stacking rules."""


@dataclass(frozen=True)
class Money:
    amount_minor: int
    currency: str

    def __post_init__(self) -> None:
        if self.amount_minor < 0:
            raise ValueError("Money amount_minor cannot be negative")

    def subtract(self, other: Money) -> Money:
        self._assert_same_currency(other)
        return Money(max(0, self.amount_minor - other.amount_minor), self.currency)

    def add(self, other: Money) -> Money:
        self._assert_same_currency(other)
        return Money(self.amount_minor + other.amount_minor, self.currency)

    def min_with(self, other: Money) -> Money:
        self._assert_same_currency(other)
        return Money(min(self.amount_minor, other.amount_minor), self.currency)

    def _assert_same_currency(self, other: Money) -> None:
        if self.currency != other.currency:
            raise ValueError(f"Currency mismatch: {self.currency} vs {other.currency}")


@dataclass(frozen=True)
class PassengerInput:
    full_name: str
    age: int
    gender: str  # "FEMALE" | "MALE" | "OTHER"
    disability_cert_ref: str | None = None
    is_companion: bool = False


# --- Quota Eligibility Strategies ---

class QuotaEligibilityStrategy(ABC):
    @abstractmethod
    def validate_passengers(self, passengers: tuple[PassengerInput, ...]) -> None: ...

    @abstractmethod
    def preferred_berths(self) -> tuple[BerthType, ...]: ...


class GeneralQuotaStrategy(QuotaEligibilityStrategy):
    def validate_passengers(self, passengers: tuple[PassengerInput, ...]) -> None:
        if not passengers:
            raise QuotaEligibilityError("At least one passenger is required")

    def preferred_berths(self) -> tuple[BerthType, ...]:
        return (BerthType.LOWER, BerthType.MIDDLE, BerthType.UPPER, BerthType.SIDE_LOWER)


class SeniorCitizenQuotaStrategy(QuotaEligibilityStrategy):
    MIN_AGE = 60

    def validate_passengers(self, passengers: tuple[PassengerInput, ...]) -> None:
        if not passengers or len(passengers) > 2:
            raise QuotaEligibilityError("Senior citizen quota allows 1 to 2 passengers per booking")
        for p in passengers:
            if p.age < self.MIN_AGE:
                raise QuotaEligibilityError(
                    f"Passenger {p.full_name} (age {p.age}) does not meet senior age >= {self.MIN_AGE}"
                )

    def preferred_berths(self) -> tuple[BerthType, ...]:
        return (BerthType.LOWER, BerthType.SIDE_LOWER)


class WomenQuotaStrategy(QuotaEligibilityStrategy):
    MAX_CHILD_AGE = 12

    def validate_passengers(self, passengers: tuple[PassengerInput, ...]) -> None:
        if not passengers:
            raise QuotaEligibilityError("At least one passenger is required")
        has_adult_woman = any(p.gender == "FEMALE" and p.age >= self.MAX_CHILD_AGE for p in passengers)
        if not has_adult_woman:
            raise QuotaEligibilityError("Women quota requires at least one female passenger")
        for p in passengers:
            if p.gender != "FEMALE" and p.age >= self.MAX_CHILD_AGE:
                raise QuotaEligibilityError(
                    f"Male passenger aged {p.age} is ineligible for Women quota"
                )

    def preferred_berths(self) -> tuple[BerthType, ...]:
        return (BerthType.LOWER, BerthType.MIDDLE, BerthType.SIDE_LOWER)


class SpeciallyAbledQuotaStrategy(QuotaEligibilityStrategy):
    def validate_passengers(self, passengers: tuple[PassengerInput, ...]) -> None:
        if not passengers or len(passengers) > 2:
            raise QuotaEligibilityError(
                "Specially abled quota allows 1 verified passenger plus at most 1 companion"
            )
        verified = [p for p in passengers if p.disability_cert_ref and not p.is_companion]
        if len(verified) != 1:
            raise QuotaEligibilityError(
                "Exactly one passenger with a verified disability credential is required"
            )

    def preferred_berths(self) -> tuple[BerthType, ...]:
        return (BerthType.WHEELCHAIR_ACCESSIBLE, BerthType.LOWER)


class QuotaStrategyFactory:
    _STRATEGIES: dict[QuotaType, QuotaEligibilityStrategy] = {
        QuotaType.GENERAL: GeneralQuotaStrategy(),
        QuotaType.SENIOR_CITIZEN: SeniorCitizenQuotaStrategy(),
        QuotaType.WOMEN: WomenQuotaStrategy(),
        QuotaType.SPECIALLY_ABLED: SpeciallyAbledQuotaStrategy(),
    }

    def get_strategy(self, quota: QuotaType) -> QuotaEligibilityStrategy:
        return self._STRATEGIES[quota]


# --- Extensible Coupon & Discount Engine ---

@dataclass(frozen=True)
class Coupon:
    coupon_id: str
    code: str
    discount_type: DiscountType
    discount_value: int           # basis points for PERCENTAGE (1500 = 15%), minor units for FLAT
    max_discount_minor: int | None
    min_fare_minor: int
    currency: str
    valid_from: datetime
    valid_until: datetime
    max_total_uses: int | None
    redeemed_count: int
    max_uses_per_user: int
    eligible_classes: frozenset[str] | None
    eligible_quotas: frozenset[QuotaType] | None
    is_stackable: bool
    is_active: bool


@dataclass(frozen=True)
class PricingContext:
    user_id: str
    coach_class: str
    quota_type: QuotaType
    gross_fare: Money
    now_utc: datetime
    user_prior_redemptions: dict[str, int]  # coupon_id -> prior uses by user


class DiscountCalculator(ABC):
    @abstractmethod
    def compute_discount(self, coupon: Coupon, base_fare: Money) -> Money: ...


class FlatDiscountCalculator(DiscountCalculator):
    def compute_discount(self, coupon: Coupon, base_fare: Money) -> Money:
        raw = Money(coupon.discount_value, coupon.currency)
        return raw.min_with(base_fare)


class PercentageCappedDiscountCalculator(DiscountCalculator):
    BASIS_POINT_DENOMINATOR = 10_000

    def compute_discount(self, coupon: Coupon, base_fare: Money) -> Money:
        # Exact integer arithmetic: floor((gross_minor * bps) / 10_000)
        raw_minor = (base_fare.amount_minor * coupon.discount_value) // self.BASIS_POINT_DENOMINATOR
        if coupon.max_discount_minor is not None:
            raw_minor = min(raw_minor, coupon.max_discount_minor)
        return Money(min(raw_minor, base_fare.amount_minor), base_fare.currency)


class CouponEngine:
    def __init__(self) -> None:
        self._calculators: dict[DiscountType, DiscountCalculator] = {
            DiscountType.FLAT: FlatDiscountCalculator(),
            DiscountType.PERCENTAGE: PercentageCappedDiscountCalculator(),
        }

    def evaluate(
        self, coupons: tuple[Coupon, ...], ctx: PricingContext
    ) -> tuple[Money, dict[str, Money]]:
        if len(coupons) > 1 and any(not c.is_stackable for c in coupons):
            raise CouponValidationError("Non-stackable coupon cannot be combined with other coupons")

        remaining_fare = ctx.gross_fare
        total_discount = Money(0, ctx.gross_fare.currency)
        breakdown: dict[str, Money] = {}

        for coupon in coupons:
            self._validate_single(coupon, ctx)
            calculator = self._calculators[coupon.discount_type]
            # Sequential discount against remaining fare prevents stacking > 100%
            applied = calculator.compute_discount(coupon, remaining_fare)
            breakdown[coupon.coupon_id] = applied
            total_discount = total_discount.add(applied)
            remaining_fare = remaining_fare.subtract(applied)

        return total_discount, breakdown

    @staticmethod
    def _validate_single(coupon: Coupon, ctx: PricingContext) -> None:
        if not coupon.is_active:
            raise CouponValidationError(f"Coupon {coupon.code} is inactive")
        if not (coupon.valid_from <= ctx.now_utc < coupon.valid_until):
            raise CouponValidationError(f"Coupon {coupon.code} is outside its validity window")
        if coupon.currency != ctx.gross_fare.currency:
            raise CouponValidationError(f"Coupon {coupon.code} currency mismatch")
        if ctx.gross_fare.amount_minor < coupon.min_fare_minor:
            raise CouponValidationError(f"Gross fare below minimum required for {coupon.code}")
        if coupon.max_total_uses is not None and coupon.redeemed_count >= coupon.max_total_uses:
            raise CouponValidationError(f"Coupon {coupon.code} global usage limit reached")
        prior = ctx.user_prior_redemptions.get(coupon.coupon_id, 0)
        if prior >= coupon.max_uses_per_user:
            raise CouponValidationError(f"User usage limit reached for {coupon.code}")
        if coupon.eligible_classes and ctx.coach_class not in coupon.eligible_classes:
            raise CouponValidationError(f"Coach class {ctx.coach_class} ineligible for {coupon.code}")
        if coupon.eligible_quotas and ctx.quota_type not in coupon.eligible_quotas:
            raise CouponValidationError(f"Quota {ctx.quota_type.value} ineligible for {coupon.code}")
```

## Key Flows & Lifecycle Interactions

### Search, Segment Seat Hold, Quota Check & Coupon Checkout Sequence

```mermaid
sequenceDiagram
    participant User as "Passenger Client"
    participant Search as "TrainSearchService"
    participant Book as "BookingService"
    participant Quota as "QuotaEligibilityStrategy"
    participant Coupon as "CouponEngine"
    participant DB as "PostgreSQL"

    User->>Search: search(S1, S3, 2026-12-01, AC_3, SENIOR_CITIZEN)
    Search->>DB: Self-join route_stops (from_seq before to_seq) and check non-overlapping segment
    DB-->>Search: TrainRun 5001 (available_seats=6)
    Search-->>User: SearchResults

    User->>Book: create_hold(run=5001, [1,3), passenger(age=64), coupon="SENIOR15")
    Book->>Quota: validate_passengers([age=64])
    Quota-->>Book: OK (preferred=[LOWER, SIDE_LOWER])
    Book->>Coupon: evaluate([SENIOR15], pricing_ctx)
    Coupon-->>Book: discount=1500 minor units

    Book->>DB: BEGIN TRANSACTION
    Book->>DB: SELECT free seat ... FOR UPDATE SKIP LOCKED
    Book->>DB: UPDATE coupons SET redeemed_count = redeemed_count + 1 WHERE redeemed_count < max_total_uses
    Book->>DB: INSERT bookings (HELD) + seat_allocations (segment='[1,3)') + coupon_redemptions (RESERVED)
    alt No overlap & coupon slot won
        Book->>DB: COMMIT
        Book-->>User: 201 Hold Created (PNR, TTL=10m)
    else Seat overlap (23P01) or coupon exhausted
        Book->>DB: ROLLBACK
        Book-->>User: 409 Conflict (retry or pick alternate seat)
    end
```

### Booking & Quota Release State Machine

```mermaid
stateDiagram-v2
    [*] --> HELD : "Seat segment & coupon atomically reserved"
    HELD --> CONFIRMED : "Payment webhook succeeds"
    HELD --> EXPIRED : "Hold TTL (10m) elapses"
    CONFIRMED --> CANCELLED : "Passenger cancels before departure"
    EXPIRED --> [*]
    CANCELLED --> [*]

    note right of HELD
        Seat segment is excluded by GiST constraint.
        Coupon redemption is RESERVED.
    end note

    note right of EXPIRED
        Partial index ignores EXPIRED rows,
        immediately freeing the seat segment
        and releasing the coupon slot.
    end note
```

## Deep-Dive Follow-Ups & Tradeoffs

### 1. Segment Fragmentation & Smart Seat Packing

Suppose a 5-stop train has two seats (`Seat 1`, `Seat 2`): `Seat 1` is already booked for `[1, 3)`, and `Seat 2` is completely empty `[1, 5)`. When a new passenger requests `[3, 5)`:

- **Naive allocation** might assign `Seat 2`, leaving both seats half-fragmented so a later end-to-end passenger requesting `[1, 5)` sees zero available seats!
- **Best-fit packing heuristic:** Rank candidate free seats by **most adjacent occupied segments first** (assign `Seat 1` for `[3, 5)` so `Seat 2` remains unbroken for `[1, 5)` full-route travelers). This mirrors bin-packing heuristics used in hotel room and train berth allocation (see [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System (HLD)]]).

### 2. High-Read Search Performance (Availability Cache vs Authoritative Write)

During ticket-release windows, search QPS can be $50\times$ to $100\times$ higher than booking QPS. Running `NOT EXISTS` over `seat_allocations` on every search hits PostgreSQL unnecessarily:

- **Read optimization:** Maintain a precomputed **segment availability summary** per `(train_run_id, coach_class, quota_type, segment_leg)` (where a route of $m$ stops has only $m - 1$ elementary legs: $1\to 2$, $2\to 3$, ..., $(m-1)\to m$). An elementary-leg counter gives a fast upper bound on availability, or a per-seat bitmask of $m - 1$ bits cached in Redis lets a bitwise AND compute exact available seat counts in microseconds.
- **Write authority:** Never trust the cache to prevent double-booking; the final hold MUST still commit against PostgreSQL's `excl_seat_segment_overlap` constraint.

### 3. Quota Fallback & Chart Preparation Workflow

Reserved quotas (`SPECIALLY_ABLED`, `SENIOR_CITIZEN`, `WOMEN`) protect vulnerable travelers, but leaving reserved seats empty after departure wastes capacity.

- At `chart_cutoff_ts` (typically $4\text{ hours}$ before origin departure), a scheduled chart-preparation job sets `train_run_quota_pools.released_to_general_at = now()` inside a transaction.
- From that moment on, the search query and waitlist-clearing worker treat any unallocated seat whose `default_quota` pool has `released_to_general_at IS NOT NULL` as eligible for `GENERAL` allocation — without mutating the static `seats.default_quota` catalog.

### 4. External Payment & Hold Expiry Recovery

Payment gateways should never be called *inside* an open PostgreSQL transaction (holding locks across external network RTTs starves the database connection pool; see [[Transaction Boundaries]]). Instead:

1. Commit `bookings(status='HELD')` + `seat_allocations(status='HELD', hold_expires_at=now()+10m)` + `coupon_redemptions(status='RESERVED')`.
2. Call the payment gateway asynchronously (see [[Saga Pattern]]).
3. On payment confirmation webhook, transition `HELD -> CONFIRMED` and `RESERVED -> CONFIRMED` idempotently.
4. On timeout or payment failure, a sweeper transitions `HELD -> EXPIRED`, transitions `coupon_redemptions.status = 'RELEASED'`, and decrements `coupons.redeemed_count` in one transaction.

## Worked Example

Trace a 5-station route (`S1 -> S2 -> S3 -> S4 -> S5`) with an overnight crossing, directional search check, senior-citizen quota booking with a capped percentage coupon, and segment-level seat reuse.

**Inputs:**

- Route `R10` (`Train 12045`):
  - `stop_seq = 1`: `S1` (origin), `departure_offset_min = 0`
  - `stop_seq = 2`: `S2`, `arrival_offset_min = 120`, `departure_offset_min = 125`
  - `stop_seq = 3`: `S3`, `arrival_offset_min = 265`, `departure_offset_min = 270`
  - `stop_seq = 4`: `S4`, `arrival_offset_min = 420`, `departure_offset_min = 425`
  - `stop_seq = 5`: `S5`, `arrival_offset_min = 540`, `departure_offset_min = 540`
- `train_run_id = 5001`: `service_date = 2026-12-01`, `origin_departure_ts = 2026-12-01T22:00Z` (all stations in UTC for simplicity).
- Seat `B1-04` (`seat_id = 404`): `coach_class = 'AC_3'`, `berth_type = 'LOWER'`, `default_quota = 'SENIOR_CITIZEN'`.
- Coupon `SENIOR15`: `discount_type = 'PERCENTAGE'`, `discount_value = 1500` ($15.00\%$), `max_discount_minor = 1500` cents ($\$15.00$), `min_fare_minor = 5000` cents ($\$50.00$), `eligible_quotas = {'SENIOR_CITIZEN'}`, `max_total_uses = 100`, `redeemed_count = 41`.
- Base fare for `S1 -> S3` (`AC_3`): $12{,}000$ minor units ($\$120.00$).

**Step 1: Directional search check (`S1 -> S3` vs `S3 -> S1`).**

- Searching `S1 -> S3` joins `s_from (stop_seq = 1)` and `s_to (stop_seq = 3)`. Since $1 < 3$, `train_run_id = 5001` matches with boarding time `2026-12-01T22:00Z`.
- Searching `S3 -> S1` evaluates `s_from.stop_seq < s_to.stop_seq` ($3 < 1$, `FALSE`) -> `train_run_id = 5001` is excluded.

**Step 2: Overnight intermediate boarding date (`S3 -> S5` on `2026-12-02`).**

Compute the boarding timestamp at `S3` (`departure_offset_min = 270` minutes $= 4\text{ h } 30\text{ min}$):

$$
t_{\text{board}}(S_3) = \text{2026-12-01 22:00Z} + 270\text{ min} = \text{2026-12-02 02:30Z}
$$

Because the search predicate filters on the *computed boarding date* (`2026-12-02`) rather than `train_runs.service_date` (`2026-12-01`), searching `S3 -> S5` on `2026-12-02` accurately finds `train_run_id = 5001`.

**Step 3: Passenger 1 (age 64, `SENIOR_CITIZEN`) books `S1 -> S3` with `SENIOR15`.**

1. `SeniorCitizenQuotaStrategy.validate_passengers()` verifies $64 \ge 60$ and prioritizes `LOWER` berths -> selects `seat_id = 404` (`B1-04`).
2. `PercentageCappedDiscountCalculator` computes the exact minor-unit discount and net payable fare:

$$
\text{discount}_{\text{raw}} = \left\lfloor \frac{12{,}000 \times 1{,}500}{10{,}000} \right\rfloor = 1{,}800\text{ cents}
$$

$$
\text{discount}_{\text{applied}} = \min(1{,}800,\; 1{,}500) = 1{,}500\text{ cents}
$$

$$
\text{fare}_{\text{net}} = 12{,}000 - 1{,}500 = 10{,}500\text{ cents} \quad (\$105.00)
$$

3. Inside one transaction, PostgreSQL atomically updates `coupons.redeemed_count` from `41` to `42`, inserts the `bookings` row (`gross = 12000`, `discount = 1500`, `net = 10500`), inserts `seat_allocations(train_run_id = 5001, seat_id = 404, segment = '[1,3)', allocation_status = 'HELD')`, and inserts `coupon_redemptions(status = 'RESERVED')`. Payment confirmation transitions both to `CONFIRMED`.

**Step 4: Concurrent segment booking tests on the same seat `B1-04`.**

- **Passenger 2 requests `S2 -> S4` (`[2, 4)`):** PostgreSQL evaluates `[1, 3) && [2, 4)` -> `TRUE`. Constraint `excl_seat_segment_overlap` rejects the insert with SQLSTATE `23P01` (`exclusion_violation`), protecting stop segment `S2 -> S3` from double-booking.
- **Passenger 3 (age 67, `SENIOR_CITIZEN`) requests `S3 -> S5` (`[3, 5)`):** PostgreSQL evaluates `[1, 3) && [3, 5)` -> `FALSE` (half-open ranges touch at stop 3 without overlapping). The insert succeeds, reusing the exact same physical berth `B1-04` for the second half of the journey and maximizing train occupancy.

## Related Notes

- [[Money and Currency Representation]] — Exact integer minor-unit representation, basis points, and rounding rules for fares and coupons.
- [[Transaction Boundaries]] — Keeping external payment calls outside DB transactions and atomic counter updates.
- [[Database Indexing]] — Covering B-tree indexes (`INCLUDE`), partial indexes, and GiST indexes for range overlap checks.
- [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System (HLD)]] — High-level inventory locking, hold TTLs, and booking concurrency tradeoffs.
- [[Saga Pattern]] — Coordinating seat holds, payment capture, and compensating cancellations across services.
- [[Two-Phase Commit]] — Why booking checkouts prefer local ACID transactions + sagas over distributed 2PC.

## References & Useful Links

[^1]: [PostgreSQL Documentation: Range Types](https://www.postgresql.org/docs/current/rangetypes.html) — Half-open integer range semantics (`int4range('[1,3)')`) and the overlap operator (`&&`).
[^2]: [PostgreSQL Documentation: `btree_gist`](https://www.postgresql.org/docs/current/btree-gist.html) — GiST operator classes enabling scalar equality (`=`) alongside range overlap (`&&`) in exclusion constraints.
[^3]: [PostgreSQL Documentation: Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — `EXCLUDE USING GIST` exclusion constraints with partial `WHERE` predicates.
[^4]: [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — Atomic multi-statement commits for seat reservation and coupon redemption.
[^5]: [PostgreSQL Documentation: Explicit Locking (`FOR UPDATE SKIP LOCKED`)](https://www.postgresql.org/docs/current/explicit-locking.html) — Non-blocking candidate seat locking under concurrent checkout traffic.
[^6]: [Refactoring.Guru: Strategy Pattern](https://refactoring.guru/design-patterns/strategy) — Encapsulating quota eligibility rules and discount calculation strategies behind swappable interfaces.
[^7]: [Refactoring.Guru: Chain of Responsibility Pattern](https://refactoring.guru/design-patterns/chain-of-responsibility) — Structuring extensible multi-rule coupon validation pipelines.
