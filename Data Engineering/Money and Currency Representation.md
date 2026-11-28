---
tags:
  - system-design
  - data-engineering
  - backend
---

## Overview

In casual code, developers reach for `float` or `double` to store a product price or order total. In production payment, billing, and ledger systems, that single choice causes silent cent drift, failed reconciliation audits, broken equality checks, and lost revenue.

As Martin Fowler formalised in the **Money Pattern**[^fowler-money], money is **not** a bare floating-point number—it is an immutable **Value Object** pairing an **exact numeric amount** with an explicit **ISO-4217 currency code** (so you can never accidentally add `USD` to `JPY` without an explicit exchange rate) and deterministic rounding and allocation rules.

## Why IEEE-754 `float` and `double` Break Financial Math

Standard hardware `float` (32-bit) and `double` (64-bit) use **IEEE-754 binary floating-point** representation. A binary float can represent a fraction *exactly* if and only if its reduced denominator is a power of $2$ (such as $1/2 = 0.5$, $1/4 = 0.25$, or $3/8 = 0.375$).

Base-10 decimal fractions like $0.1 = 1/10$, $0.2 = 1/5$, and $0.01 = 1/100$ contain a prime factor of $5$ in their denominator, so they become **infinite repeating fractions in base-2**—exactly the way $1/3 = 0.3333\dots$ repeats infinitely in base-10:

$$
0.1_{10} = \frac{1}{10} = 0.00011001100110011\dots_2
$$

Because a 64-bit `double` has only 53 bits of significand precision, it must truncate and round that infinite binary expansion. That tiny representation error immediately breaks three financial invariants:

1. **Simple addition fails exactness:**
   `0.1 + 0.2` evaluates to `0.30000000000000004`, not `0.3`.
2. **Equality and ledger balance checks break:**
   `(0.1 + 0.2) == 0.3` evaluates to `false`. A ledger check asserting `sum(debits) == sum(credits)` fails unpredictably when sums drift by $10^{-16}$.
3. **Cumulative drift across tax, interest, and line items:**
   Summing 10,000 items priced at `$0.10` or compounding daily interest accumulates binary rounding error until totals disagree by whole cents across services, invoices, and bank statements.

**Illustrative Python contrast (not executed here):**

```python
from decimal import Decimal

# IEEE-754 binary float: representation error leaks into business logic
print(0.1 + 0.2)                    # 0.30000000000000004
print((0.1 + 0.2) == 0.3)           # False
print(sum([0.1] * 10) == 1.0)       # False (0.9999999999999999)

# Exact base-10 Decimal (constructed from strings, NEVER from floats!)
print(Decimal("0.1") + Decimal("0.2"))           # Decimal('0.3')
print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))  # True
```

## Correct Representations and Tradeoffs

Production systems use one of two exact representations—often combining both (minor-unit integers for settled account balances and APIs, fixed-point decimals for rates, FX, and intermediate pricing math):

| Approach | Typical Types (App / SQL / JSON) | Strengths | Watch-Outs & Edge Cases | Best Fit |
|---|---|---|---|---|
| **IEEE-754 Binary Float** | `float`, `double` / `REAL`, `DOUBLE PRECISION` / JSON number | Fast hardware ALU instructions | Cannot represent `0.1` or `0.01` exactly; fails equality & audits | **Never** for monetary amounts (acceptable only for approximate analytics/ML features) |
| **Integer Minor Units** | Java `long`, Go/Rust `int64`, Python `int` / SQL `BIGINT` / JSON integer or string | Exact integer math; compact 8-byte storage; fast indexing and `SUM()`; matches payment APIs like Stripe[^stripe-currencies] | Must track ISO-4217 currency exponent (not every currency has 2 decimals!); cannot store sub-cent unit prices (e.g., `$0.0025/API call`) without choosing smaller micro-units | Payment processing, order totals, wallets, settled double-entry ledgers |
| **Fixed-Point Arbitrary-Precision Decimal** | Java `BigDecimal`, Python `Decimal`[^py-decimal] / SQL `NUMERIC(19, 4)` or `DECIMAL(19, 4)` / JSON **string** | Exact base-10 arithmetic; handles arbitrary fractional rates, unit prices, taxes, and FX conversions cleanly | Slightly higher memory/CPU than `int64`; requires explicit rounding mode on division; scale mismatches in `equals()` | Pricing engines, billing with fractional usage rates, FX rates, accounting/tax calculations |

```mermaid
flowchart TD
    START["Representing Monetary Value"] --> Q1{"Need fractional minor units, tax rates, or FX multipliers?"}
    Q1 -->|"No: settled currency amounts"| INT["Integer Minor Units (int64 / BIGINT) + ISO-4217 currency_code"]
    Q1 -->|"Yes: rates, unit prices, FX"| DEC["Fixed-Point Decimal (BigDecimal / Decimal / NUMERIC(19,4))"]
    INT --> Q2{"Cross-currency settlement?"}
    DEC --> Q2
    Q2 -->|"Yes"| FX["Store original + settlement amounts + immutable FX rate snapshot"]
    Q2 -->|"No"| SINGLE["Store single amount + explicit currency_code"]
```

### ISO-4217 Minor Unit Pitfalls

A classic bug when adopting integer minor units is hardcoding `major_units * 100` everywhere. Under **ISO-4217**, currencies have different minor-unit exponents[^stripe-currencies]:

- **0-decimal currencies (exponent `0`):** Japanese Yen (`JPY`), South Korean Won (`KRW`), Vietnamese Dong (`VND`). `¥1,500 JPY` is stored as `1500` minor units—multiplying by 100 overcharges customers by **$100\times$**!
- **2-decimal currencies (exponent `2`):** US Dollar (`USD`), Euro (`EUR`), Indian Rupee (`INR`), British Pound (`GBP`). `$12.50 USD` is stored as `1250` cents.
- **3-decimal currencies (exponent `3`):** Kuwaiti Dinar (`KWD`), Bahraini Dinar (`BHD`), Omani Rial (`OMR`). `1.250 KWD` is stored as `1250` fils (1 Dinar = 1,000 fils).

Always derive the scaling factor $10^{e}$ from a maintained ISO-4217 currency metadata table rather than a hardcoded constant `100`.

### Language & Serialization Traps

- **Java `BigDecimal(double)` constructor trap:** `new BigDecimal(0.1)` converts the *inexact* binary double into `0.1000000000000000055511151231257827021181583404541015625`! Always construct from strings (`new BigDecimal("0.10")`) or minor units (`BigDecimal.valueOf(10, 2)`).
- **Java `BigDecimal.equals()` vs `compareTo()`:** `new BigDecimal("10.0").equals(new BigDecimal("10.00"))` returns **`false`** because `equals()` compares both value **and** scale. Always compare monetary magnitudes with `a.compareTo(b) == 0`.
- **JSON numbers in JavaScript clients:** JavaScript's `Number` type is an IEEE-754 `double` with only 53 bits of exact integer precision (`Number.MAX_SAFE_INTEGER = 9,007,199,254,740,991`). Serialize high-precision decimals (and very large `int64` minor-unit totals) as **JSON strings** (for example, `"amount": "1250.00"` or `"amount_minor": 1250, "currency": "USD"`).

## Rounding Modes and the Penny Allocation Problem

Addition and subtraction of exact minor units never lose precision, but **division** and **percentage calculations** (taxes, discounts, interest, split bills) produce fractional minor units that must be rounded or distributed.

### Half-Up vs Half-Even (Banker's Rounding)

When a value lands squarely on a midpoint (`.5` of a minor unit):

- **Half-Up (`ROUND_HALF_UP`):** Always rounds `.5` away from zero (`2.5 -> 3`, `3.5 -> 4`). Intuitive for single-item consumer receipts, but introduces a **systematic upward bias** across millions of high-volume financial transactions because every midpoint rounds up and none rounds down.
- **Half-Even / Banker's Rounding (`ROUND_HALF_EVEN`):** Rounds `.5` to the **nearest even** digit (`2.5 -> 2`, `3.5 -> 4`, `4.5 -> 4`, `5.5 -> 6`). Because half of midpoints round up and half round down, cumulative bias cancels out over large transaction volumes—making it the default in Python's `decimal` module[^py-decimal] and standard in accounting ledgers.

> [!warning] Never Leave Rounding Mode Implicit
> Always pass an explicit `RoundingMode` (or `Decimal` quantize mode) at every division or percentage boundary, and document whether tax/fee rules in your jurisdiction mandate `HALF_UP` or `HALF_EVEN`.

### The Penny Allocation Problem

Rounding each share independently breaks **conservation of money**: the sum of the parts no longer equals the whole.

Suppose a customer pays $\$1.00$ ($100$ cents) to be split equally across $n = 3$ recipients. Naive rounding gives each recipient $\$0.33$, yielding a sum of $\$0.99$—**$1$ cent vanishes into thin air**. Rounding up gives $\$0.34 \times 3 = \$1.02$—creating $2$ cents out of nothing!

Martin Fowler's **Allocate** algorithm[^fowler-money] preserves conservation of money (ensuring the allocated shares sum exactly to the original total) by splitting into integer quotient and remainder distribution.

```mermaid
flowchart LR
    TOT["Total: 100 cents ($1.00)"] --> DIV["Integer Division by n = 3"]
    DIV --> BASE["Base Share: q = 33 cents each"]
    DIV --> REM["Remainder: r = 1 cent"]
    BASE --> DIST["Add +1 cent to first r buckets"]
    REM --> DIST
    DIST --> OUT["Allocations: 34, 33, 33 cents (Sum = 100 cents)"]
```

### Worked Calculation: Equal and Weighted Allocation

#### Case 1: Equal Split of $\$1.00$ Across $n = 3$ Parties

**Inputs:**
- Total amount in minor units: $A = 100\text{ cents}$
- Number of recipients: $n = 3$

**Step 1: Compute the integer base share $q$ and remainder $r$.**

$$
q = \left\lfloor \frac{A}{n} \right\rfloor = \left\lfloor \frac{100}{3} \right\rfloor = 33\text{ cents}
$$

$$
r = A \bmod n = 100 \bmod 3 = 1\text{ cent}
$$

**Step 2: Distribute $1$ extra minor unit to the first $r$ recipients (or deterministic/fair rotation across cycles).**

$$
a_1 = q + 1 = 34\text{ cents}, \quad a_2 = q = 33\text{ cents}, \quad a_3 = q = 33\text{ cents}
$$

**Step 3: Verify conservation of money.**

$$
\sum_{i=1}^{3} a_i = 34 + 33 + 33 = 100\text{ cents} = A
$$

**Interpretation:** Every cent is accounted for (`$0.34`, `$0.33`, `$0.33`). No ledger discrepancy is created.

#### Case 2: Proportional (Weighted) Split Using the Largest Remainder Method

**Inputs:**
- Promotional discount to allocate across an order: $A = 100\text{ cents}$ ($\$1.00$)
- Three line items with proportional weights: $w_1 = 2$, $w_2 = 3$, $w_3 = 4$, giving total weight $W = 2 + 3 + 4 = 9$

**Step 1: Compute each item's exact quota $e_i$, integer floor share $b_i$, and fractional remainder $f_i$.**

$$
e_i = \frac{A \cdot w_i}{W}, \quad b_i = \lfloor e_i \rfloor, \quad f_i = e_i - b_i
$$

$$
e_1 = \frac{100 \times 2}{9} = 22.\overline{2} \implies b_1 = 22,\; f_1 = \frac{2}{9}
$$

$$
e_2 = \frac{100 \times 3}{9} = 33.\overline{3} \implies b_2 = 33,\; f_2 = \frac{3}{9}
$$

$$
e_3 = \frac{100 \times 4}{9} = 44.\overline{4} \implies b_3 = 44,\; f_3 = \frac{4}{9}
$$

**Step 2: Compute leftover minor units $R$.**

$$
R = A - \sum_{i=1}^{3} b_i = 100 - (22 + 33 + 44) = 1\text{ cent}
$$

**Step 3: Award $+1$ cent to the $R$ items with the largest fractional remainders $f_i$.**

Since $f_3 = 4/9 > f_2 = 3/9 > f_1 = 2/9$, item 3 receives the extra cent:

$$
(a_1, a_2, a_3) = (22,\; 33,\; 45)\text{ cents}, \quad 22 + 33 + 45 = 100\text{ cents}
$$

**Illustrative Python Implementation (Largest Remainder, integer-only math):**

```python
def allocate_weighted(amount_minor: int, weights: list[int]) -> list[int]:
    """Split amount_minor proportionally by positive integer weights without losing cents."""
    total_weight = sum(weights)
    if total_weight <= 0:
        raise ValueError("Total weight must be positive")

    floors = []
    remainders = []
    for idx, w in enumerate(weights):
        numerator = amount_minor * w
        base, rem = divmod(numerator, total_weight)
        floors.append(base)
        remainders.append((rem, idx))

    leftover = amount_minor - sum(floors)
    # Award +1 minor unit to the entries with the largest exact remainders
    remainders.sort(key=lambda pair: (-pair[0], pair[1]))
    for i in range(leftover):
        _, bucket_idx = remainders[i]
        floors[bucket_idx] += 1

    return floors
```

## Multi-Currency Storage and Immutable FX Snapshots

When a customer in Europe pays `€100.00 EUR` to a merchant settling in `USD`, storing *only* the converted `$108.50 USD` (or re-fetching "today's FX rate" at query time) breaks three workflows:

1. **Refunds and partial refunds:** If the FX rate moves tomorrow, recomputing from today's rate refunds the wrong EUR amount or leaves a permanent reconciliation gap.
2. **Auditability and receipts:** Financial statements and customer invoices must reproduce the exact numbers charged on the day of checkout.
3. **Inversion bugs:** Storing a bare `fx_rate = 1.085` without recording direction (`EUR -> USD` vs `USD -> EUR`) leads engineers to divide instead of multiply.

**Production Multi-Currency Schema Principles:**
- Store the **original transaction amount** (`amount_minor`, `currency_code`).
- Store the **settlement amount** (`settlement_amount_minor`, `settlement_currency_code`).
- Store the **immutable FX snapshot** used at execution time: `fx_rate` (`NUMERIC(18, 8)`), `fx_base_currency`, `fx_quote_currency`, `fx_source` (e.g., provider quote ID), and `fx_quoted_at` (`TIMESTAMPTZ`).

```mermaid
erDiagram
    PAYMENT_TRANSACTION {
        uuid id PK
        uuid order_id FK
        bigint amount_minor "Original charged minor units (e.g. 10000)"
        char_3 currency_code "ISO-4217 (e.g. EUR)"
        bigint settlement_amount_minor "Settled minor units (e.g. 10850)"
        char_3 settlement_currency_code "ISO-4217 (e.g. USD)"
        numeric_18_8 fx_rate "Immutable snapshot (e.g. 1.08500000)"
        char_3 fx_base_currency "e.g. EUR"
        char_3 fx_quote_currency "e.g. USD"
        timestamptz fx_quoted_at "Rate lock timestamp"
    }
    LEDGER_ENTRY {
        uuid id PK
        uuid transaction_id FK
        varchar account_id
        varchar direction "DEBIT or CREDIT"
        bigint amount_minor
        char_3 currency_code
        timestamptz created_at
    }
    PAYMENT_TRANSACTION ||--|{ LEDGER_ENTRY : "records balanced entries"
```

## PR Review Checklist for Money and Precision Bugs

- [ ] **Zero `float` or `double` types?** Reject `float`/`double` (Java/Go/C++/Python), SQL `FLOAT`/`REAL`/`DOUBLE PRECISION`, and raw JSON float math for any price, fee, tax, balance, or discount.
- [ ] **Explicit currency code paired with every amount?** Never store a bare `amount` column without an ISO-4217 `currency_code` (or a `Money` value object enforcing same-currency arithmetic).
- [ ] **No hardcoded `* 100` or `/ 100`?** Confirm conversion between major and minor units looks up the currency's ISO-4217 exponent (`0` for `JPY`/`KRW`, `2` for `USD`/`INR`, `3` for `KWD`/`BHD`).
- [ ] **Safe `BigDecimal` / `Decimal` construction and comparison?** Reject `new BigDecimal(doubleVal)` (use string or `valueOf`) and reject `.equals()` for value comparison in Java (use `.compareTo(...) == 0`).
- [ ] **Explicit rounding mode on every division or percentage?** Confirm `RoundingMode.HALF_EVEN` or `HALF_UP` is deliberately chosen and passed explicitly.
- [ ] **Conservation of money on splits/discounts?** Any split across $n$ recipients, installments, or line items must use remainder allocation so the allocated shares always sum exactly to the original total.
- [ ] **Immutable FX snapshots persisted?** Cross-currency writes must persist original amount/currency, settlement amount/currency, exact `fx_rate`, rate direction, and quote timestamp.
- [ ] **Double-entry / atomic updates?** Balance mutations must happen atomically inside proper [[Transaction Boundaries]] with idempotency keys ([[Delivery Semantics and Idempotency]]).

## Revision Exercise

> [!example] Exercise: Auditing a Billing Discount PR
> A developer submits the following Java method to split a multi-currency invoice equally across 3 installment payments and persist them:
>
> ```java
> public List<Double> createInstallments(double totalMajor, String currency) {
>     long totalCents = (long) (totalMajor * 100);
>     double each = Math.round((totalCents / 3.0)) / 100.0;
>     return List.of(each, each, each);
> }
> ```
>
> Identify **four bugs** in this code and show how it breaks for `$10.00 USD` and `¥1,000 JPY`.

> [!example]- Solution
> 1. **Uses `double` for monetary input and output:** Binary floating-point inaccuracy (for example, `19.99 * 100 = 1998.9999999999998`, which `(long)` truncates to `1998` cents—silently losing 1 cent before division even starts!).
> 2. **Hardcodes `* 100` / `/ 100` ignoring ISO-4217 exponents:** For `¥1,000 JPY` (a 0-decimal currency), multiplying by `100` treats it as `100,000` minor units and outputs fractional yen (`333.33` JPY), which payment processors reject or mischarge.
> 3. **Violates conservation of money (Penny Allocation bug):** For `$10.00 USD` (`1000` cents), `Math.round(1000 / 3.0) = 333` cents, returning `[$3.33, $3.33, $3.33]`, whose sum is `$9.99`—permanently losing `$0.01`. With remainder allocation (`1000 // 3 = 333`, `1000 % 3 = 1`), installments must be `[334, 333, 333]` cents (`$3.34, $3.33, $3.33`), and for `¥1,000 JPY`, `[334, 333, 333]` yen.
> 4. **Drops currency context from return type:** Returning `List<Double>` strips the currency code, allowing downstream callers to mix currencies accidentally; return `List<Money>` (pairing `long amountMinor` and `Currency`).

## Related Notes

- [[Transaction Boundaries]] — Atomic local commits and preventing race conditions on balance updates.
- [[Delivery Semantics and Idempotency]] — Preventing duplicate charges and double-counted ledger entries during retries.
- [[System_Design - HLD/Order Management System|Order Management System]] — Applying exact money math and ledger models inside checkout and refund pipelines.
- [[System_Design - HLD/Accommodation Booking System|Accommodation Booking System]] — Multi-currency pricing, taxes, and payment settlement flows.
- [[Database Indexing]] — Indexing ledger accounts and transaction timestamps cleanly.

## References & Useful Links

[^fowler-money]: [Martin Fowler: Money Pattern (PoEAA Catalog)](https://martinfowler.com/eaaCatalog/money.html) — Canonical architectural definition of the `Money` value object, currency safety, and the penny allocation algorithm.
[^py-decimal]: [Python Official Documentation: `decimal` — Decimal fixed-point and floating-point arithmetic](https://docs.python.org/3/library/decimal.html) — Detailed explanation of base-10 exact decimals, rounding modes (`ROUND_HALF_EVEN`, `ROUND_HALF_UP`), and pitfalls of binary floating-point math.
[^stripe-currencies]: [Stripe Documentation: Supported Currencies](https://docs.stripe.com/currencies) — Practical engineering reference for integer minor units, ISO-4217 zero-decimal (`JPY`, `KRW`) and three-decimal (`KWD`, `BHD`) currencies, and cross-currency settlement.
