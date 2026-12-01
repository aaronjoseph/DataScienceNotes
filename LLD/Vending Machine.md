---
tags:
  - system-design
  - lld
---

## Problem Statement & Requirements

Design an extensible, thread-safe **Vending Machine with Exact Payment** using the **State pattern**. Unlike a change-dispensing machine, this vending machine does **not** issue change: after a customer selects an available item, any inserted coin or bill that would push the accumulated total above the item's price is immediately rejected and returned. Once the inserted sum equals the item price exactly, the machine dispenses the item and updates inventory and revenue.

Modeling the machine with explicit state objects eliminates sprawling `if/elif` state checks, guarantees that illegal operations (such as restocking mid-purchase or dispensing without full payment) are rejected consistently, and keeps every transition easy to reason about and test.

### Functional Requirements

- **Inventory & pricing management:** Track items by slot `code` (e.g., `"A1"`), `name`, `price_cents` (integer minor units), and `quantity`. Support `restock()` and `update_price()` when no customer transaction is in progress.
- **Item selection:** Allow selecting an item in `IDLE` state if the slot exists and `quantity > 0`, transitioning to `HAS_MONEY` (payment collection).
- **Exact-payment rule:**
  - Validate positive amounts (and optional accepted coin/bill denominations).
  - If `inserted_cents + amount_cents > price_cents`, **reject** that coin/bill and immediately refund `amount_cents` without modifying `inserted_cents`.
  - If `inserted_cents + amount_cents < price_cents`, accumulate `amount_cents` and remain in `HAS_MONEY`.
  - If `inserted_cents + amount_cents == price_cents`, transition to `DISPENSING`, dispense the item, decrement stock, record revenue, and transition to `OUT_OF_STOCK` (if total machine stock reaches 0) or `IDLE`.
- **Cancellation & refund:** Allow `cancel()` in `HAS_MONEY` state to refund all accumulated `inserted_cents`, clear the selected slot, and return to `IDLE`.

### Non-Functional Requirements

- **Exact monetary arithmetic:** Represent all prices, inserted amounts, and revenue in **integer minor units (cents)** to prevent IEEE-754 floating-point drift (see [[Data Engineering/Money and Currency Representation|Money and Currency Representation]]).
- **Thread safety:** Serialize hardware/kiosk events (keypad selection, coin acceptor interrupt, cancel button, admin restock) with a re-entrant lock (`threading.RLock`) so state transitions and inventory decrements are atomic.
- **Strict state invariants:** Never leave the machine in a partially transitioned state (e.g., money kept after a failed dispense, or `IDLE` state with zero total stock).

## Interview Strategy: Core Methods to Write First

In an interview, draw the 4-state transition diagram first, then write the two state methods that hold 90% of the business logic before adding admin helpers:

1. **`HasMoneyState.insert_money(machine, amount_cents)`** — encodes the exact-payment invariant (overpayment rejection with immediate refund, partial accumulation, and exact-sum transition to `DispensingState`).
2. **`DispensingState.dispense(machine)`** — encodes atomic inventory decrement, revenue accounting, and the conditional transition to `OutOfStockState` vs `IdleState`.

Once those two methods and the `VendingState` base class are solid, `IdleState`, `OutOfStockState`, `cancel()`, and `restock()` fall into place cleanly.

## State Machine & Class Design (State Pattern)

### State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> OUT_OF_STOCK : "initialized empty"
    OUT_OF_STOCK --> IDLE : "restock() with total_stock > 0"
    IDLE --> IDLE : "restock() or update_price() or invalid/sold-out select_item()"
    IDLE --> HAS_MONEY : "select_item(code) with stock > 0"
    HAS_MONEY --> HAS_MONEY : "insert_money() where total < price (accept) or total > price (reject & refund coin)"
    HAS_MONEY --> IDLE : "cancel() -> refund inserted_cents"
    HAS_MONEY --> DISPENSING : "insert_money() where total == price"
    DISPENSING --> IDLE : "dispense() -> total_stock > 0"
    DISPENSING --> OUT_OF_STOCK : "dispense() -> total_stock == 0"
```

### Class Diagram

`VendingMachine` is the **Context** facade that holds the inventory map, current transaction fields (`_selected_code`, `_inserted_cents`), total revenue, synchronization lock, and singleton state instances. Every public action delegates to `self._state.<action>(self, ...)`.

```mermaid
classDiagram
    class ItemSlot {
        +code: str
        +name: str
        +price_cents: int
        +quantity: int
    }

    class ActionResult {
        +success: bool
        +message: str
        +dispensed_item: str
        +refunded_cents: int
    }

    class VendingState {
        <<abstract>>
        +name() str
        +select_item(machine: VendingMachine, code: str) ActionResult
        +insert_money(machine: VendingMachine, amount_cents: int) ActionResult
        +dispense(machine: VendingMachine) ActionResult
        +cancel(machine: VendingMachine) ActionResult
        +restock(machine: VendingMachine, code: str, name: str, price_cents: int, quantity: int) ActionResult
    }

    class IdleState {
        +name() str
        +select_item(machine: VendingMachine, code: str) ActionResult
        +restock(machine: VendingMachine, code: str, name: str, price_cents: int, quantity: int) ActionResult
    }

    class HasMoneyState {
        +name() str
        +insert_money(machine: VendingMachine, amount_cents: int) ActionResult
        +cancel(machine: VendingMachine) ActionResult
    }

    class DispensingState {
        +name() str
        +dispense(machine: VendingMachine) ActionResult
    }

    class OutOfStockState {
        +name() str
        +restock(machine: VendingMachine, code: str, name: str, price_cents: int, quantity: int) ActionResult
    }

    class VendingMachine {
        -_lock: RLock
        -_inventory: dict
        -_accepted_denominations: set
        -_selected_code: str
        -_inserted_cents: int
        -_total_revenue_cents: int
        -_state: VendingState
        +select_item(code: str) ActionResult
        +insert_money(amount_cents: int) ActionResult
        +cancel() ActionResult
        +restock(code: str, name: str, price_cents: int, quantity: int) ActionResult
        +update_price(code: str, new_price_cents: int) ActionResult
        +get_stock(code: str) int
    }

    VendingMachine *-- ItemSlot : tracks
    VendingMachine o-- VendingState : delegates to
    VendingMachine ..> ActionResult : returns
    VendingState <|-- IdleState
    VendingState <|-- HasMoneyState
    VendingState <|-- DispensingState
    VendingState <|-- OutOfStockState
```

> [!note] Why Concrete States Are Stateless Singletons
> All mutable transaction data (`_selected_code`, `_inserted_cents`, `_inventory`) lives on `VendingMachine`. Keeping `IdleState`, `HasMoneyState`, `DispensingState`, and `OutOfStockState` stateless lets `VendingMachine` instantiate each state once and reuse it across every transition with zero per-transaction allocations.

## Exact-Payment Flow & Thread Safety

The sequence below traces a customer buying a 75-cent item (`A1`), inserting 50 cents, attempting to insert another 50 cents (which would total 100 cents > 75 cents and is therefore rejected and refunded immediately), and finally inserting 25 cents to trigger automatic dispensing.

```mermaid
sequenceDiagram
    participant User
    participant VM as VendingMachine (RLock)
    participant Idle as IdleState
    participant Pay as HasMoneyState
    participant Disp as DispensingState

    User->>VM: select_item("A1")
    VM->>Idle: select_item(VM, "A1")
    Idle->>VM: _selected_code = "A1", _set_state(HasMoneyState)
    Idle-->>User: OK (Insert exact 75 cents)

    User->>VM: insert_money(50)
    VM->>Pay: insert_money(VM, 50)
    Pay->>VM: _inserted_cents = 50 (remaining: 25)
    Pay-->>User: OK (Accepted 50, remaining 25)

    User->>VM: insert_money(50)
    VM->>Pay: insert_money(VM, 50)
    Note over Pay: 50 + 50 = 100 > 75 -> Reject coin!
    Pay-->>User: Rejected (refunded_cents=50, remaining 25)

    User->>VM: insert_money(25)
    VM->>Pay: insert_money(VM, 25)
    Pay->>VM: _inserted_cents = 75, _set_state(DispensingState)
    Pay->>Disp: dispense(VM)
    Disp->>VM: stock -= 1, revenue += 75, reset tx, _set_state(IdleState)
    Disp-->>User: Dispensed "Sparkling Water"
```

### Thread-Safety Design

Physical vending machines and kiosk APIs receive asynchronous signals from multiple sources (keypad, coin/bill validator, admin maintenance panel). Wrapping every public method on `VendingMachine` with a single `threading.RLock`:

- Prevents an admin `restock()` or `update_price()` from mutating a slot's price while a customer is halfway through inserting coins (`HAS_MONEY` state rejects both).
- Guarantees that `HasMoneyState` -> `DispensingState` -> `IdleState` executes atomically without another caller sneaking in a `cancel()` or `select_item()` between payment completion and item dispense.
- Uses a *re-entrant* lock (`RLock`) so internal helper transitions (such as `HasMoneyState` invoking `self._state.dispense(self)`) never deadlock on the same thread.

## Complete Python 3 Implementation & Unit Tests

The implementation below is self-contained, type-annotated, and verified with `python3`.

```python
from __future__ import annotations

import threading
from abc import ABC, abstractmethod
from dataclasses import dataclass


@dataclass
class ItemSlot:
    code: str
    name: str
    price_cents: int
    quantity: int


@dataclass(frozen=True)
class ActionResult:
    success: bool
    message: str
    dispensed_item: str | None = None
    refunded_cents: int = 0


# --- State Pattern ---


class VendingState(ABC):
    @property
    @abstractmethod
    def name(self) -> str:
        ...

    def select_item(self, machine: VendingMachine, code: str) -> ActionResult:
        return ActionResult(False, f"Cannot select item in {self.name} state")

    def insert_money(self, machine: VendingMachine, amount_cents: int) -> ActionResult:
        return ActionResult(
            False,
            f"Cannot accept money in {self.name} state",
            refunded_cents=amount_cents,
        )

    def dispense(self, machine: VendingMachine) -> ActionResult:
        return ActionResult(False, f"Cannot dispense in {self.name} state")

    def cancel(self, machine: VendingMachine) -> ActionResult:
        return ActionResult(False, f"Nothing to cancel in {self.name} state")

    def restock(
        self,
        machine: VendingMachine,
        code: str,
        name: str,
        price_cents: int,
        quantity: int,
    ) -> ActionResult:
        return ActionResult(False, f"Cannot restock during {self.name} state")


class IdleState(VendingState):
    @property
    def name(self) -> str:
        return "IDLE"

    def select_item(self, machine: VendingMachine, code: str) -> ActionResult:
        slot = machine._inventory.get(code)
        if slot is None:
            return ActionResult(False, f"Invalid item code '{code}'")
        if slot.quantity <= 0:
            return ActionResult(False, f"Item '{slot.name}' ({code}) is out of stock")
        machine._selected_code = code
        machine._inserted_cents = 0
        machine._set_state(machine._has_money_state)
        return ActionResult(
            True,
            f"Selected '{slot.name}' ({code}). Insert exact amount: {slot.price_cents} cents",
        )

    def restock(
        self,
        machine: VendingMachine,
        code: str,
        name: str,
        price_cents: int,
        quantity: int,
    ) -> ActionResult:
        return machine._apply_restock(code, name, price_cents, quantity)


class HasMoneyState(VendingState):
    """Item is selected and machine is collecting exact payment (no change given)."""

    @property
    def name(self) -> str:
        return "HAS_MONEY"

    def insert_money(self, machine: VendingMachine, amount_cents: int) -> ActionResult:
        if amount_cents <= 0:
            return ActionResult(False, "Inserted amount must be positive")
        if machine._accepted_denominations and amount_cents not in machine._accepted_denominations:
            return ActionResult(
                False,
                f"Denomination {amount_cents} cents is not accepted",
                refunded_cents=amount_cents,
            )

        assert machine._selected_code is not None
        slot = machine._inventory[machine._selected_code]
        new_total = machine._inserted_cents + amount_cents

        # Exact-payment invariant: reject any coin/bill that would exceed price.
        if new_total > slot.price_cents:
            remaining = slot.price_cents - machine._inserted_cents
            return ActionResult(
                False,
                f"Overpayment rejected (no change given). Remaining required: {remaining} cents",
                refunded_cents=amount_cents,
            )

        machine._inserted_cents = new_total
        if new_total == slot.price_cents:
            machine._set_state(machine._dispensing_state)
            return machine._state.dispense(machine)

        remaining = slot.price_cents - new_total
        return ActionResult(
            True,
            f"Accepted {amount_cents} cents. Remaining required: {remaining} cents",
        )

    def cancel(self, machine: VendingMachine) -> ActionResult:
        refund = machine._inserted_cents
        machine._inserted_cents = 0
        machine._selected_code = None
        machine._set_state(machine._idle_state)
        return ActionResult(
            True,
            f"Transaction cancelled. Refunded {refund} cents",
            refunded_cents=refund,
        )


class DispensingState(VendingState):
    @property
    def name(self) -> str:
        return "DISPENSING"

    def dispense(self, machine: VendingMachine) -> ActionResult:
        assert machine._selected_code is not None
        slot = machine._inventory[machine._selected_code]
        slot.quantity -= 1
        machine._total_revenue_cents += machine._inserted_cents

        dispensed_name = slot.name
        machine._inserted_cents = 0
        machine._selected_code = None

        if machine._total_stock() == 0:
            machine._set_state(machine._out_of_stock_state)
        else:
            machine._set_state(machine._idle_state)

        return ActionResult(
            True,
            f"Dispensed '{dispensed_name}'",
            dispensed_item=dispensed_name,
        )


class OutOfStockState(VendingState):
    @property
    def name(self) -> str:
        return "OUT_OF_STOCK"

    def restock(
        self,
        machine: VendingMachine,
        code: str,
        name: str,
        price_cents: int,
        quantity: int,
    ) -> ActionResult:
        result = machine._apply_restock(code, name, price_cents, quantity)
        if result.success and machine._total_stock() > 0:
            machine._set_state(machine._idle_state)
        return result


# --- Context / Facade ---


class VendingMachine:
    def __init__(self, accepted_denominations: set[int] | None = None) -> None:
        self._lock = threading.RLock()
        self._inventory: dict[str, ItemSlot] = {}
        self._accepted_denominations = accepted_denominations
        self._selected_code: str | None = None
        self._inserted_cents: int = 0
        self._total_revenue_cents: int = 0

        self._idle_state = IdleState()
        self._has_money_state = HasMoneyState()
        self._dispensing_state = DispensingState()
        self._out_of_stock_state = OutOfStockState()
        self._state: VendingState = self._out_of_stock_state

    @property
    def state_name(self) -> str:
        with self._lock:
            return self._state.name

    @property
    def total_revenue_cents(self) -> int:
        with self._lock:
            return self._total_revenue_cents

    def _set_state(self, state: VendingState) -> None:
        self._state = state

    def _total_stock(self) -> int:
        return sum(slot.quantity for slot in self._inventory.values())

    def _apply_restock(
        self,
        code: str,
        name: str,
        price_cents: int,
        quantity: int,
    ) -> ActionResult:
        if price_cents <= 0:
            return ActionResult(False, "Price must be positive")
        if quantity < 0:
            return ActionResult(False, "Restock quantity must be non-negative")
        slot = self._inventory.get(code)
        if slot is None:
            self._inventory[code] = ItemSlot(code, name, price_cents, quantity)
        else:
            slot.name = name
            slot.price_cents = price_cents
            slot.quantity += quantity
        return ActionResult(
            True,
            f"Restocked '{code}' ({name}): qty={self._inventory[code].quantity}, price={price_cents} cents",
        )

    def select_item(self, code: str) -> ActionResult:
        with self._lock:
            return self._state.select_item(self, code)

    def insert_money(self, amount_cents: int) -> ActionResult:
        with self._lock:
            return self._state.insert_money(self, amount_cents)

    def cancel(self) -> ActionResult:
        with self._lock:
            return self._state.cancel(self)

    def restock(
        self,
        code: str,
        name: str,
        price_cents: int,
        quantity: int,
    ) -> ActionResult:
        with self._lock:
            return self._state.restock(self, code, name, price_cents, quantity)

    def update_price(self, code: str, new_price_cents: int) -> ActionResult:
        with self._lock:
            if self._state not in (self._idle_state, self._out_of_stock_state):
                return ActionResult(False, f"Cannot update price in {self._state.name} state")
            if new_price_cents <= 0:
                return ActionResult(False, "Price must be positive")
            slot = self._inventory.get(code)
            if slot is None:
                return ActionResult(False, f"Unknown item code '{code}'")
            slot.price_cents = new_price_cents
            return ActionResult(True, f"Updated '{code}' price to {new_price_cents} cents")

    def get_stock(self, code: str) -> int:
        with self._lock:
            slot = self._inventory.get(code)
            return slot.quantity if slot else 0


# --- Unit Tests ---


def run_tests() -> None:
    vm = VendingMachine(accepted_denominations={5, 10, 25, 50, 100})

    # 1. Machine starts OUT_OF_STOCK until restocked
    assert vm.state_name == "OUT_OF_STOCK"
    assert not vm.select_item("A1").success

    # 2. Restocking transitions OUT_OF_STOCK -> IDLE
    assert vm.restock("A1", "Sparkling Water", price_cents=75, quantity=1).success
    assert vm.restock("B2", "Trail Mix", price_cents=125, quantity=2).success
    assert vm.state_name == "IDLE"

    # 3. Exact payment with overpayment rejection
    assert vm.select_item("A1").success
    assert vm.state_name == "HAS_MONEY"

    res = vm.insert_money(50)
    assert res.success and res.dispensed_item is None

    # 50 + 50 = 100 > 75 -> rejected and refunded immediately
    res = vm.insert_money(50)
    assert not res.success and res.refunded_cents == 50

    # 50 + 25 = 75 == 75 -> exact match, auto-dispenses
    res = vm.insert_money(25)
    assert res.success and res.dispensed_item == "Sparkling Water"
    assert vm.state_name == "IDLE"
    assert vm.get_stock("A1") == 0
    assert vm.total_revenue_cents == 75

    # 4. Sold-out item cannot be selected; machine stays IDLE for other items
    assert not vm.select_item("A1").success
    assert vm.state_name == "IDLE"

    # 5. Cancel refunds accumulated cash
    assert vm.select_item("B2").success
    assert vm.insert_money(100).success
    cancel_res = vm.cancel()
    assert cancel_res.success and cancel_res.refunded_cents == 100
    assert vm.state_name == "IDLE"

    # 6. Price update while IDLE and machine-wide stock depletion -> OUT_OF_STOCK
    assert vm.update_price("B2", 100).success
    for _ in range(2):
        assert vm.select_item("B2").success
        disp = vm.insert_money(100)
        assert disp.success and disp.dispensed_item == "Trail Mix"

    assert vm.state_name == "OUT_OF_STOCK"
    assert vm.total_revenue_cents == 275

    # 7. Restock recovers OUT_OF_STOCK -> IDLE
    assert vm.restock("A1", "Sparkling Water", price_cents=75, quantity=5).success
    assert vm.state_name == "IDLE"

    print("All Vending Machine tests passed!")


if __name__ == "__main__":
    run_tests()
```

## Worked Example

Starting with `A1` (`Sparkling Water`, 75 cents, qty 1) and `B2` (`Trail Mix`, 125 cents, qty 2) in `IDLE` state:

1. **`select_item("A1")`:** Validates stock (`1 > 0`), sets `_selected_code = "A1"`, transitions `IDLE` -> `HAS_MONEY`.
2. **`insert_money(50)`:** `0 + 50 < 75`, updates `_inserted_cents = 50`, stays in `HAS_MONEY` (25 cents remaining).
3. **`insert_money(50)`:** `50 + 50 = 100 > 75`, rejects coin and returns `refunded_cents = 50`. `_inserted_cents` remains `50`.
4. **`insert_money(25)`:** `50 + 25 == 75`, transitions `HAS_MONEY` -> `DISPENSING`, decrements `A1` quantity to `0`, adds `75` to `_total_revenue_cents`, sees total remaining stock is `2 > 0`, and transitions to `IDLE`.
5. **`select_item("B2")` -> `insert_money(100)` -> `cancel()`:** Refunds `100` cents, clears selection, and returns to `IDLE`.
6. **Depletion & recovery:** After both remaining `B2` units are purchased, `_total_stock() == 0` transitions the machine to `OUT_OF_STOCK`; a subsequent `restock()` restores `IDLE`.

## Limitations, Edge Cases & Follow-Up Extensions

- **Supporting change-making later:** To extend this machine to give change, keep the same 4-state skeleton and inject a `ChangeDispenser` (Strategy pattern: greedy for canonical US/EU denominations, or bounded-knapsack DP for arbitrary coin sets) backed by a `CashInventory` tracker. Verify change can be made *before* dispensing.
- **Hardware dispense jam recovery:** In a physical machine, optical drop sensors confirm whether the item fell into the tray. If the motor jams, `DispensingState` should **not** decrement stock or keep revenue; instead it refunds `_inserted_cents`, marks the slot jammed/disabled, and returns to `IDLE`.
- **Card / NFC payments:** Introduce a `PaymentProcessor` Strategy alongside cash acceptance so tap-to-pay authorizes the exact `price_cents` directly and skips denomination validation.
- **Inactivity timeout:** In a real kiosk, a customer who selects an item and walks away would leave the machine stuck in `HAS_MONEY`. A background timer (e.g., 60 seconds of inactivity) should invoke `cancel()` automatically to refund any inserted cash and return to `IDLE`.

## Related Notes

- [[Data Engineering/Money and Currency Representation|Money and Currency Representation]] — Why prices and balances use integer minor units (`price_cents`) instead of floats.
- [[Data Engineering/Transaction Boundaries|Transaction Boundaries]] — Atomic state-and-inventory updates when backed by a database.
- [[LLD/Parking Lot|Parking Lot]] — Complementary LLD combining Strategy pattern with fine-grained locking.
- [[LLD/Thread-Safe Cache|Thread-Safe Cache]] — Python `RLock` synchronization patterns.

## References & Useful Links

- [Vending Machine with Exact Payment (CodeZym #335)](https://codezym.com/question/335-vending-machine-with-exact-payment) — Problem specification for an exact-payment vending machine with no change dispensing, cancellation refunds, and inventory management.
