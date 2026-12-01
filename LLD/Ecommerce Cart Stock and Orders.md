---
tags:
  - lld
  - system-design
---

## Problem Statement & Requirements

Design an extensible, **thread-safe e-commerce cart, inventory stock, and order management service** that maintains per-user shopping carts against live product stock, calculates exact cart totals in integer minor currency units, executes **atomic all-or-nothing order placement** under concurrent checkouts, and supports **idempotent order cancellation** with safe stock restoration.

In a multi-user storefront, two distinct invariants must hold simultaneously: a user's cart must not hold more units of a product than are currently in stock when mutated, and when multiple users race to check out overlapping items, inventory must never go negative and no partial order may be committed if even one line item runs short.

### Functional Requirements

- **Product catalog:** Register and inspect products with unique `product_id`, `name`, `unit_price_minor` (stored as an integer in minor currency units such as cents; see [[Money and Currency Representation]]), `currency`, and non-negative `stock`.
- **Per-user cart with stock invariant and live total:**
  - `add_to_cart(user_id, product_id, quantity)` and `update_cart_quantity(user_id, product_id, new_quantity)` enforce that the resulting cart quantity never exceeds available `product.stock` at mutation time ($0 \le q_i \le \text{stock}_i$). Setting `new_quantity == 0` removes the item.
  - Every cart mutation and `get_cart(user_id)` returns a `CartSnapshot` containing the live total computed in integer minor units:

$$
\text{cart\_total\_minor} = \sum_{i \in \text{cart}} q_i \cdot p_i
$$

  where $q_i$ is the cart quantity of product $i$ and $p_i$ is its current `unit_price_minor`.
- **Atomic order placement:** `place_order(user_id, idempotency_key=None) -> Order` validates that the cart is non-empty and that **every** line item has sufficient stock, deducts stock for all items atomically, snapshots each product's `unit_price_minor` onto immutable `OrderItem` records, clears the user's cart, and returns a `CONFIRMED` order. If any item has insufficient stock, zero stock is deducted and the cart remains intact.
- **Idempotent order cancellation:** `cancel_order(order_id) -> Order` transitions a `CONFIRMED` order to `CANCELLED` and restores `product.stock += item.quantity` for every line item. Calling `cancel_order` repeatedly on an already-cancelled order must be a safe **no-op** so stock is never double-restored.

### Non-Functional Requirements

- **Exact monetary arithmetic:** Zero floating-point representation (`float`) for prices or totals, avoiding binary rounding drift (for example, `0.1 + 0.2 != 0.3`).
- **No overselling under concurrency:** Concurrent `place_order` calls competing for the last $k$ units of a product must yield at most $k$ confirmed orders; `stock` must never drop below `0`.
- **Deadlock freedom across multi-item carts:** Two users checking out `{P1, P2}` and `{P2, P1}` simultaneously must never deadlock.
- **Retry safety:** Supporting an optional `idempotency_key` on `place_order` and idempotent `cancel_order` protects against network retries (see [[Delivery Semantics and Idempotency]]).

> [!tip] Interview Priority: Code These Two Methods First
> In an interview, implement `place_order(user_id, idempotency_key)` (canonical sorted product-lock acquisition + two-phase validate-all-then-deduct + price snapshot) and `cancel_order(order_id)` (idempotent state guard + atomic stock restoration) first. They cover the hardest parts of the problem: deadlock prevention, all-or-nothing atomicity, and retry safety.

## Class Design & Locking Strategy

`EcommerceService` coordinates three entities: `Product` (each carrying its own `RLock` and optimistic `version` counter), per-user cart maps (each protected by a per-user `RLock`), and `Order` records (protected by `_order_lock`).

```mermaid
classDiagram
    class OrderStatus {
        <<enumeration>>
        CONFIRMED
        CANCELLED
        SHIPPED
        DELIVERED
    }

    class Product {
        +product_id: str
        +name: str
        +unit_price_minor: int
        +currency: str
        +stock: int
        +version: int
        +lock: RLock
    }

    class OrderItem {
        +product_id: str
        +quantity: int
        +unit_price_minor: int
        +line_total_minor() int
    }

    class Order {
        +order_id: str
        +user_id: str
        +currency: str
        +items: tuple~OrderItem~
        +total_minor: int
        +status: OrderStatus
    }

    class CartSnapshot {
        +user_id: str
        +items: dict~str, int~
        +total_minor: int
    }

    class EcommerceService {
        -_currency: str
        -_products: dict~str, Product~
        -_carts: dict~str, dict~
        -_orders: dict~str, Order~
        -_idempotency_keys: dict~str, str~
        +add_product(product_id: str, name: str, unit_price_minor: int, stock: int) Product
        +add_to_cart(user_id: str, product_id: str, quantity: int) CartSnapshot
        +update_cart_quantity(user_id: str, product_id: str, new_quantity: int) CartSnapshot
        +get_cart(user_id: str) CartSnapshot
        +place_order(user_id: str, idempotency_key: str | None) Order
        +cancel_order(order_id: str) Order
    }

    EcommerceService *-- Product
    EcommerceService *-- Order
    EcommerceService ..> CartSnapshot
    Order *-- OrderItem
    Order --> OrderStatus
```

### Deadlock-Free Lock Hierarchy

Every multi-lock operation follows one strict global acquisition order:

1. **User cart lock** (`_cart_locks[user_id]`), if the operation touches a cart.
2. **Product locks** (`product.lock`), acquired in **ascending lexicographical order of `product_id`**.
3. **Order registry lock** (`_order_lock`).

Because `place_order` and `cancel_order` both acquire product locks in sorted `product_id` order and only acquire `_order_lock` *after* holding the product locks (never vice versa), a circular wait between two checkouts or between a checkout and a cancellation is impossible.

### Price Snapshotting vs Live Cart Totals

- **Carts** store only `(product_id, quantity)` and compute totals dynamically from `Product.unit_price_minor` so shoppers always see current catalog prices before checkout.
- **Orders** copy `unit_price_minor` into immutable `OrderItem` records at `place_order` time so later catalog price updates never mutate historical order totals or refund amounts.

## Core Workflows & State Machine

### Concurrent `place_order` with Canonical Lock Ordering

```mermaid
sequenceDiagram
    participant UserA as "User A (P2, P1)"
    participant UserB as "User B (P1, P2)"
    participant Svc as "EcommerceService"
    participant P1 as "Product P1 (Lock)"
    participant P2 as "Product P2 (Lock)"

    UserA->>Svc: place_order(UserA)
    UserB->>Svc: place_order(UserB)
    Svc->>Svc: Sort product IDs -> [P1, P2] for both users
    Svc->>P1: UserA acquires P1.lock
    Svc->>P1: UserB waits on P1.lock
    Svc->>P2: UserA acquires P2.lock
    Svc->>Svc: Phase 1 - Verify stock(P1) & stock(P2)
    alt All items sufficient
        Svc->>P1: Deduct P1.stock, increment version
        Svc->>P2: Deduct P2.stock, increment version
        Svc->>Svc: Create CONFIRMED Order & clear UserA cart
    else Any item short
        Svc->>Svc: Abort with InsufficientStockError (0 deducted)
    end
    Svc->>P2: Release P2.lock
    Svc->>P1: Release P1.lock
    Svc->>P1: UserB acquires P1.lock, then P2.lock & validates remaining stock
```

### Order Lifecycle

```mermaid
stateDiagram-v2
    [*] --> CONFIRMED: place_order (atomic stock deduction)
    CONFIRMED --> CANCELLED: cancel_order (restore stock once)
    CANCELLED --> CANCELLED: cancel_order (idempotent no-op)
    CONFIRMED --> SHIPPED: dispatch_order
    SHIPPED --> DELIVERED: confirm_delivery
    CANCELLED --> [*]
    DELIVERED --> [*]
```

## Relational Database Schema (PostgreSQL)

In a relational database, wrap `place_order` and `cancel_order` inside explicit ACID transactions (see [[Transaction Boundaries]]). Use `CHECK (stock >= 0)` as a hard database safety net even if an application bug slips through.

```mermaid
erDiagram
    PRODUCTS ||--o{ CART_ITEMS : "added_to"
    PRODUCTS ||--o{ ORDER_ITEMS : "purchased_as"
    ORDERS ||--|{ ORDER_ITEMS : "contains"

    PRODUCTS {
        varchar product_id PK
        varchar name
        bigint unit_price_minor
        char currency
        int stock
        int version
        timestamptz updated_at
    }

    CART_ITEMS {
        varchar user_id PK
        varchar product_id PK,FK
        int quantity
        timestamptz updated_at
    }

    ORDERS {
        uuid order_id PK
        varchar user_id
        char currency
        bigint total_minor
        varchar status
        varchar idempotency_key UK
        timestamptz created_at
    }

    ORDER_ITEMS {
        uuid order_id PK,FK
        varchar product_id PK,FK
        int quantity
        bigint unit_price_minor
    }
```

```sql
CREATE TABLE products (
    product_id       VARCHAR(64) PRIMARY KEY,
    name             VARCHAR(256) NOT NULL,
    unit_price_minor BIGINT NOT NULL CHECK (unit_price_minor >= 0),
    currency         CHAR(3) NOT NULL,
    stock            INT NOT NULL CHECK (stock >= 0),
    version          INT NOT NULL DEFAULT 0,
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE cart_items (
    user_id    VARCHAR(64) NOT NULL,
    product_id VARCHAR(64) NOT NULL REFERENCES products(product_id),
    quantity   INT NOT NULL CHECK (quantity > 0),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, product_id)
);

CREATE TABLE orders (
    order_id        UUID PRIMARY KEY,
    user_id         VARCHAR(64) NOT NULL,
    currency        CHAR(3) NOT NULL,
    total_minor     BIGINT NOT NULL CHECK (total_minor >= 0),
    status          VARCHAR(16) NOT NULL
                    CHECK (status IN ('CONFIRMED', 'CANCELLED', 'SHIPPED', 'DELIVERED')),
    idempotency_key VARCHAR(128) UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    order_id         UUID NOT NULL REFERENCES orders(order_id),
    product_id       VARCHAR(64) NOT NULL REFERENCES products(product_id),
    quantity         INT NOT NULL CHECK (quantity > 0),
    unit_price_minor BIGINT NOT NULL CHECK (unit_price_minor >= 0),
    PRIMARY KEY (order_id, product_id)
);

CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
```

### Pessimistic vs Optimistic Stock Deduction in SQL

- **Pessimistic row locking (preferred for hot SKUs / flash sales):** Lock all products in the cart in deterministic `ORDER BY product_id` inside one transaction before checking and updating:

```sql
BEGIN;

SELECT product_id, stock, unit_price_minor
FROM products
WHERE product_id = ANY($1::varchar[])
ORDER BY product_id
FOR UPDATE;

-- Application verifies stock >= cart_qty for every row; if any fails, ROLLBACK.
UPDATE products
SET stock = stock - $2, version = version + 1, updated_at = NOW()
WHERE product_id = $3 AND stock >= $2;

-- Insert orders + order_items, delete user's cart_items
COMMIT;
```

- **Optimistic concurrency control (preferred for low-contention catalogs):** Read `(stock, version)` without `FOR UPDATE`, then issue a conditional update per item inside the transaction and retry if `ROW_COUNT = 0`:

```sql
UPDATE products
SET stock = stock - $qty, version = version + 1, updated_at = NOW()
WHERE product_id = $pid
  AND stock >= $qty
  AND version = $expected_version;
```

## Runnable Python 3 Implementation

The implementation below is self-contained (standard library only) and includes unit, idempotency, and multithreaded race-condition tests.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from threading import RLock
import threading
import uuid


class OrderStatus(Enum):
    CONFIRMED = "CONFIRMED"
    CANCELLED = "CANCELLED"
    SHIPPED = "SHIPPED"
    DELIVERED = "DELIVERED"


class EcommerceError(Exception):
    """Base domain error for catalog, cart, and order operations."""


class ProductNotFoundError(EcommerceError):
    pass


class InsufficientStockError(EcommerceError):
    pass


class EmptyCartError(EcommerceError):
    pass


class OrderNotFoundError(EcommerceError):
    pass


class InvalidOrderTransitionError(EcommerceError):
    pass


@dataclass
class Product:
    product_id: str
    name: str
    unit_price_minor: int  # Integer minor units (e.g., USD cents)
    currency: str
    stock: int
    version: int = 0
    lock: RLock = field(default_factory=RLock, repr=False, compare=False)

    def __post_init__(self) -> None:
        if self.unit_price_minor < 0:
            raise ValueError("unit_price_minor must be >= 0")
        if self.stock < 0:
            raise ValueError("stock must be >= 0")


@dataclass(frozen=True)
class OrderItem:
    product_id: str
    quantity: int
    unit_price_minor: int  # Price snapshot at order placement time

    @property
    def line_total_minor(self) -> int:
        return self.quantity * self.unit_price_minor


@dataclass
class Order:
    order_id: str
    user_id: str
    currency: str
    items: tuple[OrderItem, ...]
    total_minor: int
    status: OrderStatus = OrderStatus.CONFIRMED


@dataclass
class CartSnapshot:
    user_id: str
    items: dict[str, int]
    total_minor: int


class EcommerceService:
    """Thread-safe product catalog, per-user cart, and atomic order service."""

    def __init__(self, currency: str = "USD") -> None:
        self._currency = currency
        self._catalog_lock = RLock()
        self._products: dict[str, Product] = {}

        # Strict lock hierarchy:
        # 1. user cart lock -> 2. product locks (sorted by product_id) -> 3. _order_lock
        self._cart_registry_lock = RLock()
        self._cart_locks: dict[str, RLock] = {}
        self._carts: dict[str, dict[str, int]] = {}

        self._order_lock = RLock()
        self._orders: dict[str, Order] = {}
        self._idempotency_keys: dict[str, str] = {}

    def add_product(
        self, product_id: str, name: str, unit_price_minor: int, stock: int
    ) -> Product:
        with self._catalog_lock:
            if product_id in self._products:
                raise EcommerceError(f"Product {product_id} already exists")
            product = Product(
                product_id=product_id,
                name=name,
                unit_price_minor=unit_price_minor,
                currency=self._currency,
                stock=stock,
            )
            self._products[product_id] = product
            return product

    def get_product(self, product_id: str) -> Product:
        with self._catalog_lock:
            product = self._products.get(product_id)
        if product is None:
            raise ProductNotFoundError(f"Unknown product: {product_id}")
        return product

    def _get_cart_lock(self, user_id: str) -> RLock:
        with self._cart_registry_lock:
            lock = self._cart_locks.get(user_id)
            if lock is None:
                lock = RLock()
                self._cart_locks[user_id] = lock
                self._carts[user_id] = {}
            return lock

    def add_to_cart(self, user_id: str, product_id: str, quantity: int) -> CartSnapshot:
        """Adds delta quantity while enforcing cart_qty <= available_stock."""
        if quantity <= 0:
            raise ValueError("quantity to add must be > 0")
        product = self.get_product(product_id)
        cart_lock = self._get_cart_lock(user_id)

        with cart_lock:
            with product.lock:
                cart = self._carts[user_id]
                new_qty = cart.get(product_id, 0) + quantity
                if new_qty > product.stock:
                    raise InsufficientStockError(
                        f"Requested {new_qty} of {product_id}, only {product.stock} in stock"
                    )
                cart[product_id] = new_qty
            return self._build_cart_snapshot_unlocked(user_id)

    def update_cart_quantity(
        self, user_id: str, product_id: str, new_quantity: int
    ) -> CartSnapshot:
        """Sets exact quantity (0 removes item), enforcing invariant against stock."""
        if new_quantity < 0:
            raise ValueError("new_quantity must be >= 0")
        product = self.get_product(product_id)
        cart_lock = self._get_cart_lock(user_id)

        with cart_lock:
            cart = self._carts[user_id]
            if new_quantity == 0:
                cart.pop(product_id, None)
            else:
                with product.lock:
                    if new_quantity > product.stock:
                        raise InsufficientStockError(
                            f"Requested {new_quantity} of {product_id}, only {product.stock} in stock"
                        )
                    cart[product_id] = new_quantity
            return self._build_cart_snapshot_unlocked(user_id)

    def get_cart(self, user_id: str) -> CartSnapshot:
        cart_lock = self._get_cart_lock(user_id)
        with cart_lock:
            return self._build_cart_snapshot_unlocked(user_id)

    def _build_cart_snapshot_unlocked(self, user_id: str) -> CartSnapshot:
        cart = self._carts[user_id]
        total = 0
        for pid, qty in cart.items():
            product = self.get_product(pid)
            total += qty * product.unit_price_minor
        return CartSnapshot(user_id=user_id, items=dict(cart), total_minor=total)

    def place_order(
        self, user_id: str, idempotency_key: str | None = None
    ) -> Order:
        """Atomically validates stock, deducts inventory, creates order, clears cart."""
        if idempotency_key is not None:
            with self._order_lock:
                existing_id = self._idempotency_keys.get(idempotency_key)
                if existing_id is not None:
                    return self._orders[existing_id]

        cart_lock = self._get_cart_lock(user_id)
        with cart_lock:
            cart = self._carts[user_id]
            if not cart:
                raise EmptyCartError(f"Cart is empty for user {user_id}")

            sorted_pids = sorted(cart.keys())
            products = [self.get_product(pid) for pid in sorted_pids]

            acquired: list[RLock] = []
            try:
                for p in products:
                    p.lock.acquire()
                    acquired.append(p.lock)

                # Phase 1: Validate ALL products before deducting any stock
                for p in products:
                    req_qty = cart[p.product_id]
                    if p.stock < req_qty:
                        raise InsufficientStockError(
                            f"Insufficient stock for {p.product_id}: "
                            f"need {req_qty}, have {p.stock}"
                        )

                # Phase 2: Deduct stock and snapshot unit prices
                order_items: list[OrderItem] = []
                total_minor = 0
                for p in products:
                    req_qty = cart[p.product_id]
                    p.stock -= req_qty
                    p.version += 1
                    item = OrderItem(
                        product_id=p.product_id,
                        quantity=req_qty,
                        unit_price_minor=p.unit_price_minor,
                    )
                    order_items.append(item)
                    total_minor += item.line_total_minor

                order = Order(
                    order_id=str(uuid.uuid4()),
                    user_id=user_id,
                    currency=self._currency,
                    items=tuple(order_items),
                    total_minor=total_minor,
                    status=OrderStatus.CONFIRMED,
                )

                with self._order_lock:
                    if idempotency_key is not None:
                        existing_id = self._idempotency_keys.get(idempotency_key)
                        if existing_id is not None:
                            for p in products:
                                p.stock += cart[p.product_id]
                                p.version += 1
                            return self._orders[existing_id]
                        self._idempotency_keys[idempotency_key] = order.order_id
                    self._orders[order.order_id] = order

                cart.clear()
                return order
            finally:
                for lock in reversed(acquired):
                    lock.release()

    def cancel_order(self, order_id: str) -> Order:
        """Idempotently cancels a CONFIRMED order and restores product stock."""
        with self._order_lock:
            order = self._orders.get(order_id)
            if order is None:
                raise OrderNotFoundError(f"Unknown order: {order_id}")
            if order.status == OrderStatus.CANCELLED:
                return order
            if order.status != OrderStatus.CONFIRMED:
                raise InvalidOrderTransitionError(
                    f"Cannot cancel order in state {order.status.value}"
                )
            sorted_items = sorted(order.items, key=lambda i: i.product_id)

        products = [(self.get_product(i.product_id), i.quantity) for i in sorted_items]
        acquired: list[RLock] = []
        try:
            for p, _ in products:
                p.lock.acquire()
                acquired.append(p.lock)

            with self._order_lock:
                if order.status == OrderStatus.CANCELLED:
                    return order
                if order.status != OrderStatus.CONFIRMED:
                    raise InvalidOrderTransitionError(
                        f"Cannot cancel order in state {order.status.value}"
                    )
                order.status = OrderStatus.CANCELLED
                for p, qty in products:
                    p.stock += qty
                    p.version += 1
                return order
        finally:
            for lock in reversed(acquired):
                lock.release()


if __name__ == "__main__":
    svc = EcommerceService(currency="USD")
    svc.add_product("P1", "Mechanical Keyboard", unit_price_minor=12999, stock=5)
    svc.add_product("P2", "USB-C Hub", unit_price_minor=4550, stock=2)

    snap = svc.add_to_cart("u1", "P1", 3)
    assert snap.total_minor == 38997
    snap = svc.add_to_cart("u1", "P2", 2)
    assert snap.total_minor == 48097

    order = svc.place_order("u1", idempotency_key="req-001")
    assert svc.get_product("P1").stock == 2
    assert svc.get_product("P2").stock == 0
    assert svc.place_order("u1", idempotency_key="req-001").order_id == order.order_id

    svc.cancel_order(order.order_id)
    svc.cancel_order(order.order_id)  # Idempotent: stock must not exceed original
    assert svc.get_product("P1").stock == 5
    assert svc.get_product("P2").stock == 2

    # 10 concurrent buyers race for 3 units of P3 -> exactly 3 succeed
    svc.add_product("P3", "Limited Mouse", unit_price_minor=8000, stock=3)
    for i in range(10):
        svc.add_to_cart(f"buyer-{i}", "P3", 1)

    winners: list[str] = []
    barrier = threading.Barrier(10)

    def _checkout(i: int) -> None:
        barrier.wait()
        try:
            winners.append(svc.place_order(f"buyer-{i}").order_id)
        except InsufficientStockError:
            pass

    threads = [threading.Thread(target=_checkout, args=(i,)) for i in range(10)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    assert len(winners) == 3 and svc.get_product("P3").stock == 0
```

## Worked Example

**Setup:** Catalog holds `P1` (`unit_price_minor = 12999`, `stock = 5`) and `P2` (`unit_price_minor = 4550`, `stock = 2`). User `u1` adds `3` of `P1` and `2` of `P2`.

1. **Live cart total calculation:**

$$
\text{total\_minor} = (3 \times 12999) + (2 \times 4550) = 38997 + 9100 = 48097
$$

   In major USD units, `48097` cents equals `$480.97` with zero floating-point error.

2. **Atomic checkout (`place_order("u1", idempotency_key="req-001")`):** `EcommerceService` acquires `u1`'s cart lock, then `P1.lock`, then `P2.lock`. Both stock checks pass ($5 \ge 3$ and $2 \ge 2$). Stock updates atomically to `P1.stock = 2` and `P2.stock = 0`, the order records `total_minor = 48097`, and `u1`'s cart clears.

3. **Duplicate cancel retry:** Calling `cancel_order(order.order_id)` transitions `status` from `CONFIRMED` to `CANCELLED` and restores `P1.stock = 5`, `P2.stock = 2`. A second retry observes `status == CANCELLED` and returns immediately without modifying stock.

## Limitations & Common Pitfalls

- **Carts do not reserve stock:** Adding an item to a cart validates `cart_qty <= stock` at that instant, but does *not* hold inventory indefinitely (otherwise abandoned carts would lock up the entire catalog). Consequently, `place_order` must re-verify stock under locks. High-demand flash-sale flows that need temporary holds require a time-bounded reservation table with TTL expiry.
- **External payment gateways outside the DB transaction:** Never hold a database `FOR UPDATE` lock while making a network call to a payment processor. In distributed deployments, split checkout into an inventory reservation step, an asynchronous payment capture, and a compensating release on failure (see [[Saga Pattern]] and [[System_Design - HLD/Order Management System|Order Management System (HLD)]]).
- **Single-currency carts:** This implementation assumes a single `currency` per service instance. Multi-currency storefronts must either enforce one currency per cart or attach an explicit FX rate snapshot at order placement.

## Related Notes

- [[Money and Currency Representation]] — Why integer minor units and explicit currency codes prevent floating-point rounding bugs.
- [[Transaction Boundaries]] — Locking strategies (`FOR UPDATE` vs optimistic versioning) and transaction scoping.
- [[Delivery Semantics and Idempotency]] — Idempotency keys for safely retrying `place_order` and `cancel_order`.
- [[System_Design - HLD/Order Management System|Order Management System (HLD)]] — Distributed architecture for scaling orders, inventory reservations, and payment workflows.

## References & Useful Links

- [Ecommerce Cart, Stock and Orders](https://codezym.com/question/497-ecommerce-cart-stock-orders) — Core problem statement covering cart stock invariants, live totals, atomic checkout, and cancellation.
- [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — Official reference on row-level `FOR UPDATE` locking and deadlock prevention via consistent lock ordering.
