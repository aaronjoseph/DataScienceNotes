---
tags:
  - system-design
  - lld
---

This note covers the low-level design (LLD) of a **Pizza Pricing System** using the **Decorator pattern** paired with dedicated **Rule Validation** and **Tax Calculation** layers. It addresses both the base pricing problem (base pizza + toppings with non-linear serving costs, mutual exclusions, and dynamic tax modifiers) and the size-based follow-up (size-dependent serving caps, topping eligibility, and size-scaled topping prices).

## Problem Statement & Scope

Design an extensible pricing engine for a customizable pizza ordering service that computes an exact, itemized price breakdown (`subtotal`, `tax_rate`, `tax`, `total`) while enforcing domain constraints:

- **Base pizza by size:** `SMALL` (`$8.00`), `MEDIUM` (`$10.00`), and `LARGE` (`$12.00`), represented in integer minor units (cents) — never binary floats (see [[Money and Currency Representation]]).
- **Composable toppings:** `Cheeseburst`, `Mushroom`, `Pineapple`, and `Corn`, where customers may add multiple servings of the same topping.
- **Non-linear serving pricing:** The 1st serving of `Cheeseburst` costs `$2.00` ($200\text{ cents}$), and each additional serving costs `$1.50` ($150\text{ cents}$).
- **Mutual-exclusion rules:** `Cheeseburst` and `Mushroom` cannot be combined on the same pizza.
- **Size-based caps & eligibility (Follow-up):**
  - `Cheeseburst` servings are capped by pizza size: at most $1$ on `SMALL`, $2$ on `MEDIUM`, and $3$ on `LARGE`.
  - `Pineapple` is only eligible on `MEDIUM` and `LARGE` pizzas (rejected on `SMALL`).
  - `Corn` price scales with pizza size: `$0.75` (`SMALL`), `$1.00` (`MEDIUM`), `$1.25` (`LARGE`).
- **Dynamic tax-rate modifiers:** Base tax is $10\%$ ($1000\text{ bps}$). Adding `Cheeseburst` raises the effective tax rate by $+2\%$ ($+200\text{ bps}$), while adding `Mushroom` lowers it by $-1\%$ ($-100\text{ bps}$), floored at $0\text{ bps}$.

> [!tip] Interview Coding Priority: What to Code First
> In a 45-minute LLD interview, write these two pieces first to demonstrate architectural clarity:
> 1. **`ToppingDecorator.get_subtotal_cents()` (with `CheeseburstDecorator` and `CornDecorator`)** — proves you can express both non-linear serving counts and size-dependent pricing cleanly inside the Decorator hierarchy.
> 2. **`RuleValidator.validate(pizza)` + `TaxCalculator.compute_tax_cents(subtotal, rate_bps)`** — proves you know where the Decorator pattern stops and why cross-cutting rules and tax belong in separate layers.

## Why Separate Decorators, Rules, and Tax?

A common LLD interview trap is stuffing every requirement into `ToppingDecorator`:

| Anti-Pattern (Everything in Decorator) | Failure Mode | Clean 3-Layer Solution |
| :--- | :--- | :--- |
| Checking mutual exclusion inside `ToppingDecorator.__init__` | Order-dependent bugs, partial object construction, and tight coupling between concrete toppings (`Cheeseburst` must import `Mushroom`). | **`RuleValidator` (Specification pattern):** Stateless `PricingRule` objects inspect `pizza.get_topping_counts()` and `pizza.size` after assembly, completely order-independent. |
| Applying tax percentages inside `get_cost()` | Compounding math bugs: if `Cheeseburst` multiplies its inner cost by $1.12$ and `Corn` wraps it afterward, `Corn` is either untaxed or double-taxed. | **`TaxCalculator` (Strategy/Policy):** Sums the pre-tax subtotal via the decorator chain first, computes the effective tax rate in basis points once, and rounds tax once. |
| Storing prices as Python `float` | Binary rounding errors (e.g., `0.1 + 0.2 != 0.3`) cause penny discrepancies on receipts. | **Integer minor units + basis points:** Store cents as `int` and tax rates as integer basis points ($10{,}000\text{ bps} = 100\%$) with `HALF_UP` integer rounding. |

> [!note] GoF Decorator vs Python `@decorator`
> The GoF **object Decorator pattern** used here wraps an instance (`Pizza`) with another object implementing the same interface to accumulate state/behavior dynamically at runtime. This is distinct from Python's function/class `@decorator` syntax (see [[Python Decorators]]).

## Object-Oriented Design & Architecture

### Class Diagram

```mermaid
classDiagram
    class PizzaSize {
        <<enumeration>>
        SMALL
        MEDIUM
        LARGE
    }

    class ToppingType {
        <<enumeration>>
        CHEESEBURST
        MUSHROOM
        PINEAPPLE
        CORN
    }

    class Pizza {
        <<abstract>>
        +size() PizzaSize
        +get_subtotal_cents() int
        +get_description() str
        +get_topping_counts() Counter
    }

    class BasePizza {
        -PizzaSize _size
        +size() PizzaSize
        +get_subtotal_cents() int
        +get_description() str
        +get_topping_counts() Counter
    }

    class ToppingDecorator {
        <<abstract>>
        -Pizza _wrapped
        -ToppingType _topping_type
        #_serving_number() int
        #_unit_price_cents(serving_number: int) int
        +get_subtotal_cents() int
        +get_description() str
        +get_topping_counts() Counter
    }

    class CheeseburstDecorator {
        #_unit_price_cents(serving_number: int) int
    }

    class MushroomDecorator {
        #_unit_price_cents(serving_number: int) int
    }

    class PineappleDecorator {
        #_unit_price_cents(serving_number: int) int
    }

    class CornDecorator {
        #_unit_price_cents(serving_number: int) int
    }

    class PricingRule {
        <<interface>>
        +validate(pizza: Pizza) None
    }

    class MutualExclusionRule {
        -ToppingType _a
        -ToppingType _b
        +validate(pizza: Pizza) None
    }

    class SizeEligibilityRule {
        -ToppingType _topping
        -frozenset _allowed
        +validate(pizza: Pizza) None
    }

    class MaxServingsBySizeRule {
        -ToppingType _topping
        -dict _max_by_size
        +validate(pizza: Pizza) None
    }

    class RuleValidator {
        -List~PricingRule~ _rules
        +validate(pizza: Pizza) None
    }

    class TaxCalculator {
        -int _base_rate_bps
        -dict _modifiers
        +effective_rate_bps(pizza: Pizza) int
        +compute_tax_cents(subtotal_cents: int, rate_bps: int) int
    }

    class PizzaPricingService {
        -RuleValidator _validator
        -TaxCalculator _tax_calculator
        +build_pizza(size: PizzaSize, toppings: Sequence) Pizza
        +price_order(size: PizzaSize, toppings: Sequence) PriceBreakdown
    }

    Pizza <|-- BasePizza
    Pizza <|-- ToppingDecorator
    ToppingDecorator o-- Pizza : wraps
    ToppingDecorator <|-- CheeseburstDecorator
    ToppingDecorator <|-- MushroomDecorator
    ToppingDecorator <|-- PineappleDecorator
    ToppingDecorator <|-- CornDecorator

    PricingRule <|.. MutualExclusionRule
    PricingRule <|.. SizeEligibilityRule
    PricingRule <|.. MaxServingsBySizeRule
    RuleValidator o-- PricingRule : runs

    PizzaPricingService --> RuleValidator : validates with
    PizzaPricingService --> TaxCalculator : taxes with
    PizzaPricingService ..> Pizza : builds and prices
```

### Pricing & Validation Pipeline

```mermaid
flowchart TD
    A["Order Request (Size + Toppings)"] --> B["Build Decorator Chain (BasePizza -> ToppingDecorators)"]
    B --> C["RuleValidator.validate(pizza)"]
    C --> D{"Mutual Exclusion, Size Eligibility, Serving Caps OK?"}
    D -- "No" --> E["Raise PricingRuleViolationError"]
    D -- "Yes" --> F["Compute Subtotal via Decorator Chain (cents)"]
    F --> G["TaxCalculator.effective_rate_bps(pizza)"]
    G --> H["Compute Tax with HALF_UP Rounding (cents)"]
    H --> I["Return Immutable PriceBreakdown"]
```

### Order Pricing Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Service as PizzaPricingService
    participant Chain as "Decorator Chain (Corn -> CB -> CB -> Base)"
    participant Validator as RuleValidator
    participant Tax as TaxCalculator

    Client->>Service: price_order(MEDIUM, [CHEESEBURST, CORN, CHEESEBURST])
    Service->>Chain: build_pizza(MEDIUM, toppings)
    Service->>Validator: validate(pizza)
    Validator->>Chain: get_topping_counts(), size
    Validator-->>Service: valid
    Service->>Chain: get_subtotal_cents()
    Chain-->>Service: 1450
    Service->>Tax: effective_rate_bps(pizza)
    Tax-->>Service: 1200
    Service->>Tax: compute_tax_cents(1450, 1200)
    Tax-->>Service: 174
    Service-->>Client: PriceBreakdown(subtotal=1450, tax=174, total=1624)
```

## Persistence Schema for Dynamic Pricing Rules

While the pricing engine runs in memory for sub-millisecond checkout latency, real menus evolve without code deploys. Storing base prices, size-scaled topping prices, and rules in PostgreSQL lets the service hydrate `DECORATOR_REGISTRY`, `RuleValidator`, and `TaxCalculator` from configuration while snapshotting exact calculated amounts on `ORDERS`.

```mermaid
erDiagram
    PIZZA_SIZES ||--o{ TOPPING_SIZE_PRICES : "scales"
    TOPPINGS ||--o{ TOPPING_SIZE_PRICES : "priced_for"
    TOPPINGS ||--o{ TOPPING_EXCLUSIONS : "excludes"
    PIZZA_SIZES ||--o{ ORDERS : "ordered_as"
    ORDERS ||--o{ ORDER_TOPPINGS : "includes"
    TOPPINGS ||--o{ ORDER_TOPPINGS : "selected_in"

    PIZZA_SIZES {
        text size_code PK
        int base_price_cents
    }

    TOPPINGS {
        text topping_code PK
        int first_serving_cents
        int extra_serving_cents
        int tax_modifier_bps
    }

    TOPPING_SIZE_PRICES {
        text topping_code PK,FK
        text size_code PK,FK
        boolean is_eligible
        int override_unit_cents
        int max_servings
    }

    TOPPING_EXCLUSIONS {
        text topping_a PK,FK
        text topping_b PK,FK
    }

    ORDERS {
        uuid order_id PK
        text size_code FK
        int subtotal_cents
        int tax_rate_bps
        int tax_cents
        int total_cents
        timestamptz created_at
    }

    ORDER_TOPPINGS {
        uuid order_id PK,FK
        text topping_code PK,FK
        int servings
        int line_total_cents
    }
```

## Pricing & Tax Math

All prices use integer minor units (`cents`) and tax rates use integer basis points (`bps`), where $10{,}000\text{ bps} = 100\%$.

Let $S$ be the pre-tax subtotal in cents and $r_{\text{eff}}$ be the effective tax rate in basis points:

$$
r_{\text{eff}} = \max\!\left(0,\; r_{\text{base}} + \sum_{t \in T_{\text{present}}} \Delta r_t\right)
$$

where $T_{\text{present}}$ is the set of distinct topping types present on the pizza (so two servings of `Cheeseburst` apply the $+200\text{ bps}$ modifier once, not twice).

Tax in integer cents using `HALF_UP` rounding is:

$$
\text{tax\_cents} = \left\lfloor \frac{S \cdot r_{\text{eff}} + 5000}{10{,}000} \right\rfloor
$$

And the final total is:

$$
\text{total\_cents} = S + \text{tax\_cents}
$$

## Worked Examples

### Example A: Medium Pizza + 2x Cheeseburst + 1x Corn

**Inputs:**
- Base `MEDIUM` pizza: $1000\text{ cents}$ (`$10.00`)
- `Cheeseburst` serving 1: $200\text{ cents}$; serving 2: $150\text{ cents}$
- `Corn` on `MEDIUM`: $100\text{ cents}$
- Base tax rate: $r_{\text{base}} = 1000\text{ bps}$ ($10\%$); `Cheeseburst` modifier: $+200\text{ bps}$

1. **Rule validation:** No `Mushroom` present (mutual exclusion passes); `Cheeseburst` count is $2 \le 2$ for `MEDIUM` (cap passes).
2. **Subtotal calculation:**

$$
S = 1000 + 200 + 150 + 100 = 1450\text{ cents}
$$

3. **Effective tax rate:**

$$
r_{\text{eff}} = 1000 + 200 = 1200\text{ bps}
$$

4. **Tax calculation (`HALF_UP`):**

$$
\text{tax\_cents} = \left\lfloor \frac{1450 \cdot 1200 + 5000}{10{,}000} \right\rfloor = \left\lfloor \frac{1{,}745{,}000}{10{,}000} \right\rfloor = 174\text{ cents}
$$

5. **Final total:**

$$
\text{total\_cents} = 1450 + 174 = 1624\text{ cents}
$$

The customer pays **`$16.24`** (`$14.50` subtotal + `$1.74` tax at $12\%$). Note that reversing the topping order to `[CHEESEBURST, CHEESEBURST, CORN]` produces the exact same subtotal and total.

### Example B: Large Pizza + 1x Mushroom + 1x Pineapple (Rounding Case)

**Inputs:**
- Base `LARGE` pizza: $1200\text{ cents}$ (`$12.00`)
- `Mushroom`: $125\text{ cents}$; `Pineapple`: $150\text{ cents}$ (eligible on `LARGE`)
- Base tax rate: $1000\text{ bps}$; `Mushroom` modifier: $-100\text{ bps}$

1. **Subtotal calculation:**

$$
S = 1200 + 125 + 150 = 1475\text{ cents}
$$

2. **Effective tax rate:**

$$
r_{\text{eff}} = 1000 - 100 = 900\text{ bps}
$$

3. **Tax calculation (`HALF_UP`):**

$$
\text{tax\_cents} = \left\lfloor \frac{1475 \cdot 900 + 5000}{10{,}000} \right\rfloor = \left\lfloor \frac{1{,}332{,}500}{10{,}000} \right\rfloor = 133\text{ cents}
$$

4. **Final total:**

$$
\text{total\_cents} = 1475 + 133 = 1608\text{ cents}
$$

Exact tax is $\$1.3275$, which rounds cleanly to $\$1.33$ ($133\text{ cents}$) without floating-point representation error, giving a final total of **`$16.08`**.

### Example C: Rule Rejections

- `SMALL` + `[PINEAPPLE]` $\to$ rejected by `SizeEligibilityRule` (`PINEAPPLE` requires `MEDIUM` or `LARGE`).
- `MEDIUM` + `[CHEESEBURST, MUSHROOM]` (in either order) $\to$ rejected by `MutualExclusionRule`.
- `SMALL` + `[CHEESEBURST, CHEESEBURST]` $\to$ rejected by `MaxServingsBySizeRule` (cap on `SMALL` is $1$).

## Runnable Python 3 Implementation

The implementation below was executed and verified against all worked examples, order-independence checks, and rule-violation edge cases.

```python
from __future__ import annotations

from abc import ABC, abstractmethod
from collections import Counter
from dataclasses import dataclass
from enum import Enum
from typing import Dict, Iterable, Mapping, Sequence


class PizzaSize(Enum):
    SMALL = "SMALL"
    MEDIUM = "MEDIUM"
    LARGE = "LARGE"


class ToppingType(Enum):
    CHEESEBURST = "CHEESEBURST"
    MUSHROOM = "MUSHROOM"
    PINEAPPLE = "PINEAPPLE"
    CORN = "CORN"


class PricingRuleViolationError(ValueError):
    """Raised when a pizza configuration violates one or more domain rules."""


@dataclass(frozen=True)
class PriceBreakdown:
    size: PizzaSize
    description: str
    subtotal_cents: int
    tax_rate_bps: int
    tax_cents: int
    total_cents: int


# ---------------------------------------------------------------------------
# 1. Decorator Layer: Composes base price + per-topping line-item cost
# ---------------------------------------------------------------------------

class Pizza(ABC):
    @property
    @abstractmethod
    def size(self) -> PizzaSize:
        """Size of the underlying base pizza."""

    @abstractmethod
    def get_subtotal_cents(self) -> int:
        """Pre-tax subtotal in integer minor units (cents)."""

    @abstractmethod
    def get_description(self) -> str:
        """Human-readable itemization."""

    @abstractmethod
    def get_topping_counts(self) -> Counter[ToppingType]:
        """Count of each topping applied in the decorator chain."""


BASE_PRICE_CENTS: Dict[PizzaSize, int] = {
    PizzaSize.SMALL: 800,    # $8.00
    PizzaSize.MEDIUM: 1000,  # $10.00
    PizzaSize.LARGE: 1200,   # $12.00
}


class BasePizza(Pizza):
    def __init__(self, size: PizzaSize) -> None:
        self._size = size

    @property
    def size(self) -> PizzaSize:
        return self._size

    def get_subtotal_cents(self) -> int:
        return BASE_PRICE_CENTS[self._size]

    def get_description(self) -> str:
        return f"{self._size.value.title()} Base Pizza"

    def get_topping_counts(self) -> Counter[ToppingType]:
        return Counter()


class ToppingDecorator(Pizza, ABC):
    def __init__(self, wrapped: Pizza, topping_type: ToppingType) -> None:
        self._wrapped = wrapped
        self._topping_type = topping_type

    @property
    def size(self) -> PizzaSize:
        return self._wrapped.size

    def _serving_number(self) -> int:
        """1-indexed serving count of this topping including the current wrapper."""
        return self._wrapped.get_topping_counts()[self._topping_type] + 1

    @abstractmethod
    def _unit_price_cents(self, serving_number: int) -> int:
        """Price of this single serving in cents."""

    def get_subtotal_cents(self) -> int:
        serving_num = self._serving_number()
        return self._wrapped.get_subtotal_cents() + self._unit_price_cents(serving_num)

    def get_description(self) -> str:
        return f"{self._wrapped.get_description()} + {self._topping_type.value.title()}"

    def get_topping_counts(self) -> Counter[ToppingType]:
        counts = self._wrapped.get_topping_counts()
        counts[self._topping_type] += 1
        return counts


class CheeseburstDecorator(ToppingDecorator):
    """Non-linear serving pricing: 1st serving $2.00, each extra serving $1.50."""

    FIRST_SERVING_CENTS = 200
    EXTRA_SERVING_CENTS = 150

    def __init__(self, wrapped: Pizza) -> None:
        super().__init__(wrapped, ToppingType.CHEESEBURST)

    def _unit_price_cents(self, serving_number: int) -> int:
        return self.FIRST_SERVING_CENTS if serving_number == 1 else self.EXTRA_SERVING_CENTS


class MushroomDecorator(ToppingDecorator):
    UNIT_PRICE_CENTS = 125  # $1.25

    def __init__(self, wrapped: Pizza) -> None:
        super().__init__(wrapped, ToppingType.MUSHROOM)

    def _unit_price_cents(self, serving_number: int) -> int:
        return self.UNIT_PRICE_CENTS


class PineappleDecorator(ToppingDecorator):
    UNIT_PRICE_CENTS = 150  # $1.50

    def __init__(self, wrapped: Pizza) -> None:
        super().__init__(wrapped, ToppingType.PINEAPPLE)

    def _unit_price_cents(self, serving_number: int) -> int:
        return self.UNIT_PRICE_CENTS


class CornDecorator(ToppingDecorator):
    """Size-dependent unit pricing."""

    PRICE_BY_SIZE_CENTS: Dict[PizzaSize, int] = {
        PizzaSize.SMALL: 75,    # $0.75
        PizzaSize.MEDIUM: 100,  # $1.00
        PizzaSize.LARGE: 125,   # $1.25
    }

    def __init__(self, wrapped: Pizza) -> None:
        super().__init__(wrapped, ToppingType.CORN)

    def _unit_price_cents(self, serving_number: int) -> int:
        return self.PRICE_BY_SIZE_CENTS[self.size]


DECORATOR_REGISTRY = {
    ToppingType.CHEESEBURST: CheeseburstDecorator,
    ToppingType.MUSHROOM: MushroomDecorator,
    ToppingType.PINEAPPLE: PineappleDecorator,
    ToppingType.CORN: CornDecorator,
}


# ---------------------------------------------------------------------------
# 2. Rule Validation Layer: Composable, order-independent domain rules
# ---------------------------------------------------------------------------

class PricingRule(ABC):
    @abstractmethod
    def validate(self, pizza: Pizza) -> None:
        """Raise PricingRuleViolationError if the pizza violates this rule."""


class MutualExclusionRule(PricingRule):
    def __init__(self, topping_a: ToppingType, topping_b: ToppingType) -> None:
        self._a = topping_a
        self._b = topping_b

    def validate(self, pizza: Pizza) -> None:
        counts = pizza.get_topping_counts()
        if counts[self._a] > 0 and counts[self._b] > 0:
            raise PricingRuleViolationError(
                f"{self._a.value} cannot be combined with {self._b.value}"
            )


class SizeEligibilityRule(PricingRule):
    def __init__(self, topping: ToppingType, allowed_sizes: Iterable[PizzaSize]) -> None:
        self._topping = topping
        self._allowed = frozenset(allowed_sizes)

    def validate(self, pizza: Pizza) -> None:
        if pizza.get_topping_counts()[self._topping] > 0 and pizza.size not in self._allowed:
            allowed_names = ", ".join(sorted(s.value for s in self._allowed))
            raise PricingRuleViolationError(
                f"{self._topping.value} is only allowed on sizes: {allowed_names}"
            )


class MaxServingsBySizeRule(PricingRule):
    def __init__(self, topping: ToppingType, max_by_size: Mapping[PizzaSize, int]) -> None:
        self._topping = topping
        self._max_by_size = dict(max_by_size)

    def validate(self, pizza: Pizza) -> None:
        servings = pizza.get_topping_counts()[self._topping]
        limit = self._max_by_size.get(pizza.size)
        if limit is not None and servings > limit:
            raise PricingRuleViolationError(
                f"{self._topping.value} allows at most {limit} serving(s) on {pizza.size.value} "
                f"(got {servings})"
            )


class RuleValidator:
    def __init__(self, rules: Sequence[PricingRule]) -> None:
        self._rules = list(rules)

    def validate(self, pizza: Pizza) -> None:
        for rule in self._rules:
            rule.validate(pizza)


# ---------------------------------------------------------------------------
# 3. Tax Layer: Dynamic tax-rate modifiers in integer basis points (bps)
# ---------------------------------------------------------------------------

class TaxCalculator:
    """
    Computes tax using integer basis points (10,000 bps = 100%) and HALF_UP
    rounding to avoid floating-point drift.
    """

    BPS_SCALE = 10_000

    def __init__(
        self,
        base_rate_bps: int = 1000,  # 10.00%
        topping_rate_modifiers_bps: Mapping[ToppingType, int] | None = None,
    ) -> None:
        self._base_rate_bps = base_rate_bps
        self._modifiers = dict(topping_rate_modifiers_bps or {})

    def effective_rate_bps(self, pizza: Pizza) -> int:
        counts = pizza.get_topping_counts()
        rate = self._base_rate_bps
        for topping, delta_bps in self._modifiers.items():
            if counts[topping] > 0:
                rate += delta_bps
        return max(0, rate)

    def compute_tax_cents(self, subtotal_cents: int, rate_bps: int) -> int:
        return (subtotal_cents * rate_bps + (self.BPS_SCALE // 2)) // self.BPS_SCALE


# ---------------------------------------------------------------------------
# Facade: Builds decorator chain, validates rules, computes final price
# ---------------------------------------------------------------------------

class PizzaPricingService:
    def __init__(self, validator: RuleValidator, tax_calculator: TaxCalculator) -> None:
        self._validator = validator
        self._tax_calculator = tax_calculator

    def build_pizza(self, size: PizzaSize, toppings: Sequence[ToppingType]) -> Pizza:
        pizza: Pizza = BasePizza(size)
        for topping in toppings:
            decorator_cls = DECORATOR_REGISTRY[topping]
            pizza = decorator_cls(pizza)
        return pizza

    def price_order(self, size: PizzaSize, toppings: Sequence[ToppingType]) -> PriceBreakdown:
        pizza = self.build_pizza(size, toppings)
        self._validator.validate(pizza)
        subtotal_cents = pizza.get_subtotal_cents()
        rate_bps = self._tax_calculator.effective_rate_bps(pizza)
        tax_cents = self._tax_calculator.compute_tax_cents(subtotal_cents, rate_bps)
        return PriceBreakdown(
            size=size,
            description=pizza.get_description(),
            subtotal_cents=subtotal_cents,
            tax_rate_bps=rate_bps,
            tax_cents=tax_cents,
            total_cents=subtotal_cents + tax_cents,
        )
```

## Limitations & Common Pitfalls

- **Decorator chain depth on huge orders:** Calling `get_topping_counts()` inside `_serving_number()` at each layer is $O(k^2)$ for $k$ toppings on a pizza. Because $k$ is tiny in practice (typically $\le 15$), this is negligible; if modeling bulk line items with hundreds of modifiers, pass a precomputed `Counter` or collapse identical toppings into `(ToppingType, servings)` pairs.
- **Tax modifier semantics (per-presence vs per-serving):** This design applies each topping's tax modifier once if the topping is present (`counts[topping] > 0`). Clarify in an interview whether a second serving of `Cheeseburst` should stack another $+2\%$ or apply once per pizza — in `TaxCalculator.effective_rate_bps`, switching from presence to per-serving is a single-line change (`rate += delta_bps * counts[topping]`).
- **Discounts & coupons interaction:** If percentage coupons are added later, insert a `DiscountCalculator` stage strictly *between* `get_subtotal_cents()` and `TaxCalculator` so tax is computed on the discounted taxable base (depending on jurisdiction rules).

## Related Notes

- [[Money and Currency Representation]] — Integer minor units, basis points, and `HALF_UP` vs banker's rounding.
- [[Python Decorators]] — Language-level function/class decorators contrasted with the GoF object Decorator pattern.

## References & Useful Links

[^1]: [CodeZym Q18 — Design a Pizza Pricing System](https://codezym.com/question/18-design-pizza-pricing-system) — Base problem specification covering base pizza pricing, non-linear topping servings, mutual exclusions, and tax modifiers.
[^2]: [CodeZym Q19 — Pizza Pricing System Follow-up (Size-Based Rules)](https://codezym.com/question/19-design-pizza-pricing-system-followup) — Follow-up specification adding size-dependent serving caps, topping eligibility, and size-scaled topping prices.
[^3]: [Refactoring.Guru — Decorator Design Pattern](https://refactoring.guru/design-patterns/decorator) — Structural overview of composing behaviors dynamically through wrapped objects.
