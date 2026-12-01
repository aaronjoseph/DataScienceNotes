---
tags:
  - system-design
  - lld
---

## Problem Statement & Requirements

Design an extensible, thread-safe **multi-floor Parking Lot** system that manages 2D grids of parking spots across multiple floors for 2-wheelers and 4-wheelers, supports pluggable spot-assignment strategies, provides $O(1)$ vehicle lookup and free-spot counts, and prevents double-booking under concurrent entry and exit requests.

A robust Low-Level Design cleanly separates **floor/spot state** from **spot-selection algorithms** (Strategy pattern), protects shared spot state with fine-grained per-floor locking rather than a single coarse mutex, and maps naturally onto a relational database schema for durable ticketing.

### Functional Requirements

- **Multi-floor grid initialization:** Initialize the lot from a 3D matrix `parking[floor][row][col]` where `2` denotes a 2-wheeler spot, `4` denotes a 4-wheeler spot, and `0` denotes an inactive cell (pillar, ramp, or driveway). Identify every spot by `"{floor}-{row}-{col}"`.
- **Pluggable spot assignment:** Support selecting a spot using configurable strategies:
  - **Strategy `0` (`LowestIndexSpotStrategy`):** Assign the free matching spot with the lowest `floor`, then lowest `row`, then lowest `col`.
  - **Strategy `1` (`MostFreeSpotsFloorStrategy`):** Pick the floor with the maximum free spots for that `vehicle_type` (tie-break by lowest floor index), then assign its lowest `row`, lowest `col` free spot.
- **Core operations:**
  - `park_vehicle(vehicle_type, vehicle_number, ticket_id, parking_strategy) -> str` — assign a spot and return its `spot_id`, or `""` if no compatible spot is available.
  - `unpark_vehicle(spot_id) -> bool` — vacate the spot, update free-spot counts, and close the active assignment.
  - `search_vehicle(query) -> str` — look up a spot by either `vehicle_number` or `ticket_id` in $O(1)$ time.
  - `get_free_spot_count(floor, vehicle_type) -> int` — return the current count of available spots of `vehicle_type` on `floor` in $O(1)$ time.

### Non-Functional Requirements

- **Zero double-booking:** Concurrent arrivals at multiple entry gates must never assign the same spot to two vehicles or allow the same active vehicle/ticket to claim two spots.
- **High concurrency:** Use per-floor lock striping (`ParkingFloor.lock`) so vehicles parking on different floors do not block each other.
- **Extensibility:** Adding new vehicle types (e.g., EV or heavy truck) or new assignment strategies (e.g., nearest elevator) must not require rewriting `ParkingLot` or `ParkingFloor`.

## Interview Strategy: Core Methods to Write First

In an interview, avoid spending the first ten minutes writing getters, setters, or fee calculators. Put these four facade methods and one strategy interface on the board first:

1. **`SpotAssignmentStrategy.assign_and_occupy(...)`** — establishes the pluggable policy boundary before writing any grid-scanning loop.
2. **`park_vehicle()` & `unpark_vehicle()`** — proves your concurrency story (duplicate check, floor lock acquisition, counter maintenance, and registry updates).
3. **`search_vehicle()` & `get_free_spot_count()`** — proves $O(1)$ read performance via maintained hash maps and per-floor counters rather than full-lot scans.

## Class Design & Pluggable Spot Assignment (Strategy Pattern)

`ParkingLot` acts as the facade and owns the active-vehicle/ticket indexes and strategy registry. Each `ParkingFloor` owns its 2D spot grid, its $O(1)$ `_free_counts` dictionary, and its own `threading.RLock`. Concrete `SpotAssignmentStrategy` implementations decide *which* floor to inspect and in what order, acquiring each candidate floor's lock while finding and occupying a spot atomically.

```mermaid
classDiagram
    class VehicleType {
        <<enumeration>>
        TWO_WHEELER = 2
        FOUR_WHEELER = 4
    }

    class ParkingSpot {
        +floor: int
        +row: int
        +col: int
        +spot_type: VehicleType
        +vehicle_number: str
        +ticket_id: str
        +spot_id() str
        +is_free() bool
    }

    class ParkingFloor {
        +floor_index: int
        +lock: RLock
        +spots: list
        -_free_counts: dict
        +free_count(vehicle_type: VehicleType) int
        +find_first_free_spot_unlocked(vehicle_type: VehicleType) ParkingSpot
        +occupy_unlocked(spot: ParkingSpot, vehicle_number: str, ticket_id: str) None
        +release_unlocked(row: int, col: int) tuple
    }

    class SpotAssignmentStrategy {
        <<abstract>>
        +assign_and_occupy(floors: list, vehicle_type: VehicleType, vehicle_number: str, ticket_id: str) ParkingSpot
    }

    class LowestIndexSpotStrategy {
        +assign_and_occupy(floors: list, vehicle_type: VehicleType, vehicle_number: str, ticket_id: str) ParkingSpot
    }

    class MostFreeSpotsFloorStrategy {
        +assign_and_occupy(floors: list, vehicle_type: VehicleType, vehicle_number: str, ticket_id: str) ParkingSpot
    }

    class ParkingLot {
        +floors: list
        -_strategies: dict
        -_registry_lock: RLock
        -_active_by_vehicle: dict
        -_active_by_ticket: dict
        -_last_spot_index: dict
        +park_vehicle(vehicle_type: int, vehicle_number: str, ticket_id: str, parking_strategy: int) str
        +unpark_vehicle(spot_id: str) bool
        +search_vehicle(query: str) str
        +get_free_spot_count(floor: int, vehicle_type: int) int
    }

    ParkingLot *-- ParkingFloor : owns
    ParkingFloor *-- ParkingSpot : contains
    ParkingSpot --> VehicleType : typed by
    ParkingLot o-- SpotAssignmentStrategy : delegates to
    SpotAssignmentStrategy <|-- LowestIndexSpotStrategy
    SpotAssignmentStrategy <|-- MostFreeSpotsFloorStrategy
```

## Core Workflows & Concurrency Control

### Preventing Double-Booking & Deadlocks

Three concurrency hazards arise when multiple entry and exit gates call `ParkingLot` concurrently:

1. **Two gates claiming the same spot:** Prevented by executing `find_first_free_spot_unlocked` and `occupy_unlocked` inside the same `with floor.lock:` critical section.
2. **Same vehicle or ticket parked twice simultaneously (TOCTOU):** Prevented by atomically reserving `vehicle_number` and `ticket_id` into `_pending_vehicles` and `_pending_tickets` under `_registry_lock` *before* searching floors, and clearing the reservation in a `finally` block.
3. **Lock-ordering deadlocks:** Never acquire `floor.lock` while holding `_registry_lock`. Every code path acquires at most one `floor.lock` at a time, and `unpark_vehicle` acquires `floor.lock` first and `_registry_lock` second.

```mermaid
sequenceDiagram
    participant Gate as Entry Gate Thread
    participant Lot as ParkingLot
    participant Reg as Registry Lock
    participant Strat as SpotAssignmentStrategy
    participant Floor as ParkingFloor (lock)

    Gate->>Lot: park_vehicle(4, "KA01AB1234", "TKT-1", strategy=1)
    Lot->>Reg: acquire _registry_lock
    Lot->>Lot: validate not active/pending & reserve pending
    Lot->>Reg: release _registry_lock
    Lot->>Strat: assign_and_occupy(floors, FOUR_WHEELER, ...)
    Strat->>Floor: acquire floor.lock (highest free count first)
    Floor->>Floor: find_first_free_spot_unlocked() & occupy_unlocked()
    Floor-->>Strat: ParkingSpot("1-0-0")
    Strat->>Floor: release floor.lock
    Strat-->>Lot: ParkingSpot("1-0-0")
    Lot->>Reg: acquire _registry_lock
    Lot->>Lot: promote pending -> active & update _last_spot_index
    Lot->>Reg: release _registry_lock
    Lot-->>Gate: "1-0-0"
```

### Spot & Ticket State Lifecycle

```mermaid
stateDiagram-v2
    [*] --> INACTIVE : "cell == 0 (pillar or ramp)"
    [*] --> FREE : "cell in {2, 4}"
    FREE --> OCCUPIED : "park_vehicle() under floor.lock"
    OCCUPIED --> FREE : "unpark_vehicle() under floor.lock"
    FREE --> MAINTENANCE : "disable_spot()"
    MAINTENANCE --> FREE : "enable_spot()"
```

## Persistent Relational Schema (PostgreSQL)

When backing the Parking Lot with a relational database for crash recovery, billing auditability, and multi-instance gate servers, persist floors, spots, and tickets across four normalized tables.

```mermaid
erDiagram
    PARKING_LOT ||--o{ PARKING_FLOOR : "has"
    PARKING_FLOOR ||--o{ PARKING_SPOT : "contains"
    PARKING_SPOT ||--o{ PARKING_TICKET : "assigned in"

    PARKING_LOT {
        bigint lot_id PK
        varchar name
        timestamptz created_at
    }

    PARKING_FLOOR {
        bigint floor_id PK
        bigint lot_id FK
        int floor_index
    }

    PARKING_SPOT {
        bigint spot_id PK
        bigint floor_id FK
        int row_idx
        int col_idx
        smallint spot_type
        varchar status
    }

    PARKING_TICKET {
        varchar ticket_id PK
        bigint spot_id FK
        varchar vehicle_number
        smallint vehicle_type
        timestamptz entry_time
        timestamptz exit_time
    }
```

### PostgreSQL DDL & Lock-Free-Contention Allocation Query

A **partial unique index** on `parking_ticket(spot_id) WHERE exit_time IS NULL` guarantees at the database level that no spot can ever have two open tickets simultaneously, even across distributed gate services (see [[Data Engineering/Database Indexing|Database Indexing]] and [[Data Engineering/Transaction Boundaries|Transaction Boundaries]]).

```sql
CREATE TABLE parking_lot (
    lot_id      BIGSERIAL PRIMARY KEY,
    name        VARCHAR(120) NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE parking_floor (
    floor_id    BIGSERIAL PRIMARY KEY,
    lot_id      BIGINT NOT NULL REFERENCES parking_lot(lot_id),
    floor_index INT    NOT NULL CHECK (floor_index >= 0),
    UNIQUE (lot_id, floor_index)
);

CREATE TABLE parking_spot (
    spot_id     BIGSERIAL PRIMARY KEY,
    floor_id    BIGINT   NOT NULL REFERENCES parking_floor(floor_id),
    row_idx     INT      NOT NULL CHECK (row_idx >= 0),
    col_idx     INT      NOT NULL CHECK (col_idx >= 0),
    spot_type   SMALLINT NOT NULL CHECK (spot_type IN (2, 4)),
    status      VARCHAR(16) NOT NULL DEFAULT 'FREE'
                CHECK (status IN ('FREE', 'OCCUPIED', 'MAINTENANCE')),
    UNIQUE (floor_id, row_idx, col_idx)
);

CREATE TABLE parking_ticket (
    ticket_id      VARCHAR(64) PRIMARY KEY,
    spot_id        BIGINT      NOT NULL REFERENCES parking_spot(spot_id),
    vehicle_number VARCHAR(32) NOT NULL,
    vehicle_type   SMALLINT    NOT NULL CHECK (vehicle_type IN (2, 4)),
    entry_time     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    exit_time      TIMESTAMPTZ
);

-- Guarantees zero double-booking of a spot or active vehicle at the DB layer.
CREATE UNIQUE INDEX uq_active_spot_ticket
    ON parking_ticket (spot_id) WHERE exit_time IS NULL;

CREATE UNIQUE INDEX uq_active_vehicle_ticket
    ON parking_ticket (vehicle_number) WHERE exit_time IS NULL;

-- Fast lookup for Strategy 0 (lowest floor, row, col) on FREE spots.
CREATE INDEX idx_free_spots_lookup
    ON parking_spot (spot_type, floor_id, row_idx, col_idx)
    WHERE status = 'FREE';
```

To assign a spot without blocking concurrent entry gates on the same row, wrap the claim in a single transaction using `FOR UPDATE SKIP LOCKED`:

```sql
BEGIN;

SELECT s.spot_id
FROM parking_spot s
JOIN parking_floor f ON f.floor_id = s.floor_id
WHERE f.lot_id = $1
  AND s.spot_type = $2
  AND s.status = 'FREE'
ORDER BY f.floor_index ASC, s.row_idx ASC, s.col_idx ASC
LIMIT 1
FOR UPDATE OF s SKIP LOCKED;

UPDATE parking_spot SET status = 'OCCUPIED' WHERE spot_id = $3;

INSERT INTO parking_ticket (ticket_id, spot_id, vehicle_number, vehicle_type)
VALUES ($4, $3, $5, $2);

COMMIT;
```

## Complete Python 3 Implementation & Concurrency Tests

The in-memory implementation below uses per-floor `RLock` striping and atomic pending-vehicle reservation, and includes a multi-threaded stress test verifying zero double-bookings under contention.

```python
from __future__ import annotations

import threading
from abc import ABC, abstractmethod
from concurrent.futures import ThreadPoolExecutor
from dataclasses import dataclass
from enum import IntEnum


class VehicleType(IntEnum):
    TWO_WHEELER = 2
    FOUR_WHEELER = 4


@dataclass
class ParkingSpot:
    floor: int
    row: int
    col: int
    spot_type: VehicleType
    vehicle_number: str | None = None
    ticket_id: str | None = None

    @property
    def spot_id(self) -> str:
        return f"{self.floor}-{self.row}-{self.col}"

    @property
    def is_free(self) -> bool:
        return self.vehicle_number is None


class ParkingFloor:
    """Owns a 2D grid of spots, O(1) per-type free counters, and a floor-level lock."""

    def __init__(self, floor_index: int, grid: list[list[int]]) -> None:
        self.floor_index = floor_index
        self.lock = threading.RLock()
        self.rows = len(grid)
        self.cols = len(grid[0]) if grid else 0
        self.spots: list[list[ParkingSpot | None]] = []
        self._free_counts: dict[VehicleType, int] = {
            VehicleType.TWO_WHEELER: 0,
            VehicleType.FOUR_WHEELER: 0,
        }

        for r, row in enumerate(grid):
            spot_row: list[ParkingSpot | None] = []
            for c, cell in enumerate(row):
                if cell in (VehicleType.TWO_WHEELER, VehicleType.FOUR_WHEELER):
                    vtype = VehicleType(cell)
                    spot_row.append(ParkingSpot(floor_index, r, c, vtype))
                    self._free_counts[vtype] += 1
                else:
                    spot_row.append(None)  # 0 = pillar / driveway / inactive cell
            self.spots.append(spot_row)

    def free_count(self, vehicle_type: VehicleType) -> int:
        with self.lock:
            return self._free_counts[vehicle_type]

    def find_first_free_spot_unlocked(self, vehicle_type: VehicleType) -> ParkingSpot | None:
        if self._free_counts[vehicle_type] == 0:
            return None
        for row in self.spots:
            for spot in row:
                if spot is not None and spot.spot_type == vehicle_type and spot.is_free:
                    return spot
        return None

    def occupy_unlocked(self, spot: ParkingSpot, vehicle_number: str, ticket_id: str) -> None:
        spot.vehicle_number = vehicle_number
        spot.ticket_id = ticket_id
        self._free_counts[spot.spot_type] -= 1

    def release_unlocked(self, row: int, col: int) -> tuple[bool, str | None, str | None]:
        if not (0 <= row < self.rows and 0 <= col < self.cols):
            return False, None, None
        spot = self.spots[row][col]
        if spot is None or spot.is_free:
            return False, None, None
        vehicle_number, ticket_id = spot.vehicle_number, spot.ticket_id
        spot.vehicle_number = None
        spot.ticket_id = None
        self._free_counts[spot.spot_type] += 1
        return True, vehicle_number, ticket_id


# --- Strategy Pattern: Pluggable Spot Assignment ---


class SpotAssignmentStrategy(ABC):
    @abstractmethod
    def assign_and_occupy(
        self,
        floors: list[ParkingFloor],
        vehicle_type: VehicleType,
        vehicle_number: str,
        ticket_id: str,
    ) -> ParkingSpot | None:
        ...


class LowestIndexSpotStrategy(SpotAssignmentStrategy):
    """Picks the lowest floor -> lowest row -> lowest col free spot."""

    def assign_and_occupy(
        self,
        floors: list[ParkingFloor],
        vehicle_type: VehicleType,
        vehicle_number: str,
        ticket_id: str,
    ) -> ParkingSpot | None:
        for floor in floors:
            with floor.lock:
                spot = floor.find_first_free_spot_unlocked(vehicle_type)
                if spot is not None:
                    floor.occupy_unlocked(spot, vehicle_number, ticket_id)
                    return spot
        return None


class MostFreeSpotsFloorStrategy(SpotAssignmentStrategy):
    """Picks the floor with the most free spots of vehicle_type (tie-break: lowest floor)."""

    def assign_and_occupy(
        self,
        floors: list[ParkingFloor],
        vehicle_type: VehicleType,
        vehicle_number: str,
        ticket_id: str,
    ) -> ParkingSpot | None:
        ranked = sorted(
            floors,
            key=lambda f: (-f.free_count(vehicle_type), f.floor_index),
        )
        for floor in ranked:
            with floor.lock:
                spot = floor.find_first_free_spot_unlocked(vehicle_type)
                if spot is not None:
                    floor.occupy_unlocked(spot, vehicle_number, ticket_id)
                    return spot
        return None


# --- Core Facade ---


class ParkingLot:
    def __init__(self, parking_layout: list[list[list[int]]]) -> None:
        self.floors = [
            ParkingFloor(idx, grid) for idx, grid in enumerate(parking_layout)
        ]
        self._strategies: dict[int, SpotAssignmentStrategy] = {
            0: LowestIndexSpotStrategy(),
            1: MostFreeSpotsFloorStrategy(),
        }
        self._registry_lock = threading.RLock()
        self._pending_vehicles: set[str] = set()
        self._pending_tickets: set[str] = set()
        self._active_by_vehicle: dict[str, str] = {}
        self._active_by_ticket: dict[str, str] = {}
        self._last_spot_index: dict[str, str] = {}

    def register_strategy(self, strategy_id: int, strategy: SpotAssignmentStrategy) -> None:
        self._strategies[strategy_id] = strategy

    def park_vehicle(
        self,
        vehicle_type: int,
        vehicle_number: str,
        ticket_id: str,
        parking_strategy: int = 0,
    ) -> str:
        vtype = VehicleType(vehicle_type)
        strategy = self._strategies.get(parking_strategy)
        if strategy is None:
            raise ValueError(f"Unknown parking strategy: {parking_strategy}")

        with self._registry_lock:
            if vehicle_number in self._active_by_vehicle or vehicle_number in self._pending_vehicles:
                raise ValueError(f"Vehicle '{vehicle_number}' is already parked")
            if ticket_id in self._active_by_ticket or ticket_id in self._pending_tickets:
                raise ValueError(f"Ticket '{ticket_id}' is already active")
            self._pending_vehicles.add(vehicle_number)
            self._pending_tickets.add(ticket_id)

        try:
            spot = strategy.assign_and_occupy(self.floors, vtype, vehicle_number, ticket_id)
            if spot is None:
                return ""
            with self._registry_lock:
                self._active_by_vehicle[vehicle_number] = spot.spot_id
                self._active_by_ticket[ticket_id] = spot.spot_id
                self._last_spot_index[vehicle_number] = spot.spot_id
                self._last_spot_index[ticket_id] = spot.spot_id
            return spot.spot_id
        finally:
            with self._registry_lock:
                self._pending_vehicles.discard(vehicle_number)
                self._pending_tickets.discard(ticket_id)

    def unpark_vehicle(self, spot_id: str) -> bool:
        try:
            floor_idx, row, col = (int(part) for part in spot_id.split("-"))
        except ValueError:
            return False
        if not (0 <= floor_idx < len(self.floors)):
            return False

        floor = self.floors[floor_idx]
        with floor.lock:
            released, vehicle_number, ticket_id = floor.release_unlocked(row, col)
            if not released:
                return False
            with self._registry_lock:
                if vehicle_number is not None:
                    self._active_by_vehicle.pop(vehicle_number, None)
                if ticket_id is not None:
                    self._active_by_ticket.pop(ticket_id, None)
            return True

    def search_vehicle(self, query: str) -> str:
        """O(1) lookup by vehicle_number or ticket_id; returns last known spot_id or ''."""
        with self._registry_lock:
            return self._last_spot_index.get(query, "")

    def get_free_spot_count(self, floor: int, vehicle_type: int) -> int:
        if not (0 <= floor < len(self.floors)):
            return 0
        return self.floors[floor].free_count(VehicleType(vehicle_type))


# --- Unit & Concurrency Tests ---


def run_tests() -> None:
    layout = [
        [
            [4, 4, 2, 2],
            [2, 4, 2, 0],
            [0, 2, 2, 2],
            [4, 4, 4, 0],
        ],
        [
            [4, 4, 4, 4],
            [4, 4, 2, 2],
            [2, 2, 0, 0],
            [4, 4, 4, 4],
        ],
    ]
    lot = ParkingLot(layout)

    # 1. Initial free counts
    assert lot.get_free_spot_count(0, 4) == 6
    assert lot.get_free_spot_count(1, 4) == 10
    assert lot.get_free_spot_count(0, 2) == 7

    # 2. Strategy 0: lowest index -> floor 0, (0, 0)
    assert lot.park_vehicle(4, "KA01AB1234", "TKT-1", parking_strategy=0) == "0-0-0"
    assert lot.get_free_spot_count(0, 4) == 5

    # 3. Strategy 1: most free spots -> floor 1 (10 free) beats floor 0 (5 free)
    assert lot.park_vehicle(4, "KA01CD5678", "TKT-2", parking_strategy=1) == "1-0-0"
    assert lot.get_free_spot_count(1, 4) == 9

    # 4. O(1) search by vehicle number or ticket ID
    assert lot.search_vehicle("KA01AB1234") == "0-0-0"
    assert lot.search_vehicle("TKT-2") == "1-0-0"

    # 5. Unpark frees spot and restores free count
    assert lot.unpark_vehicle("0-0-0") is True
    assert lot.unpark_vehicle("0-0-0") is False
    assert lot.get_free_spot_count(0, 4) == 6

    # 6. Concurrency stress test: 20 threads racing for 5 spots -> zero double-booking
    small_lot = ParkingLot([[[4, 4, 4, 4, 4]]])

    def worker(i: int) -> str:
        return small_lot.park_vehicle(4, f"CAR-{i}", f"T-{i}", parking_strategy=0)

    with ThreadPoolExecutor(max_workers=20) as pool:
        results = list(pool.map(worker, range(20)))

    assigned = [r for r in results if r != ""]
    assert len(assigned) == 5
    assert len(set(assigned)) == 5
    assert small_lot.get_free_spot_count(0, 4) == 0

    print("All Parking Lot tests passed!")


if __name__ == "__main__":
    run_tests()
```

## Worked Example

Using the 2-floor layout from the test suite:

- **Floor 0:** 6 four-wheeler spots, 7 two-wheeler spots, 3 inactive cells (`0`).
- **Floor 1:** 10 four-wheeler spots, 4 two-wheeler spots, 2 inactive cells (`0`).

1. **`park_vehicle(4, "KA01AB1234", "TKT-1", parking_strategy=0)`:** `LowestIndexSpotStrategy` acquires `floor[0].lock`, finds the first free type-4 spot at `(0, 0)`, marks it occupied, decrements Floor 0's type-4 count from 6 to 5, and returns `"0-0-0"`.
2. **`park_vehicle(4, "KA01CD5678", "TKT-2", parking_strategy=1)`:** `MostFreeSpotsFloorStrategy` ranks Floor 1 (10 free) ahead of Floor 0 (5 free), acquires `floor[1].lock`, occupies `(0, 0)` on Floor 1, decrements Floor 1's type-4 count to 9, and returns `"1-0-0"`.
3. **`unpark_vehicle("0-0-0")`:** Acquires `floor[0].lock`, clears `(0, 0)`, increments Floor 0's type-4 count back to 6, removes `"KA01AB1234"` and `"TKT-1"` from the active maps (while keeping `_last_spot_index` for historical lookup), and returns `True`.

## Limitations, Edge Cases & Follow-Up Extensions

- **Faster per-floor spot selection ($O(\log(R \cdot C))$):** `find_first_free_spot_unlocked` scans the floor's 2D grid in $O(R \cdot C)$ time. For very large floors (thousands of spots per floor), store each floor's free `(row, col)` tuples in a min-heap (or `SortedSet`) per `VehicleType` so finding the lowest-index free spot drops to $O(\log(R \cdot C))$.
- **Snapshot staleness in `MostFreeSpotsFloorStrategy`:** Because floor free counts are read without holding all floor locks simultaneously, another thread may take the last spot on the top-ranked floor before this thread acquires its lock. The strategy handles this gracefully by iterating through the ranked candidate list until it locks a floor that still has a free spot.
- **Pricing & Billing:** Add a `PricingStrategy` (`HourlyPricing`, `FlatRatePricing`, `WeekendPricing`) invoked on `unpark_vehicle()` using integer minor currency units (see [[Data Engineering/Money and Currency Representation|Money and Currency Representation]]).
- **Multi-spot vehicles:** Supporting buses or trucks that require $k$ contiguous spots in a single row can be added as a new `SpotAssignmentStrategy` without changing the floor locking protocol.

## Related Notes

- [[Data Engineering/Transaction Boundaries|Transaction Boundaries]] — Atomic reservation patterns and `FOR UPDATE SKIP LOCKED` in PostgreSQL.
- [[Data Engineering/Database Indexing|Database Indexing]] — Partial unique indexes for enforcing single-active-assignment invariants.
- [[LLD/Train Search and Booking System|Train Search and Booking System]] — Seat/segment inventory locking under concurrent booking requests.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — Lock-striping concurrency patterns in Python.

## References & Useful Links

- [Design a Parking Lot (CodeZym #7)](https://codezym.com/question/7-design-a-parking-lot) — Problem specification for multi-floor 2D parking grids, pluggable strategies (`0` and `1`), vehicle/ticket search, and free-spot counts.
