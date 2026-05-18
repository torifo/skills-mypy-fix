---
name: mypy-fix
description: Use when fixing mypy or pyright type errors - reads error message, distinguishes type mismatch from missing annotation, applies minimal fix preferring TypedDict/NewType/Literal over Any
---

# Mypy Fix

## Overview

Fix mypy/pyright type errors by addressing root cause, not silencing.
Prefer narrow types (TypedDict, NewType, Literal) over `Any` or
`# type: ignore`. Match annotations to actual data shape.

## When to Use

- mypy/pyright reports errors
- Adding type hints to existing code (basic1, basic2 style exercises)
- Migrating Any → typed
- Reviewing type definitions for consistency

## Common Error Categories

### 1. Type Mismatch

```
error: Argument 1 to "process" has incompatible type "str"; expected "int"
```

Fix: Determine which side is wrong
- If callers pass str → fix the call (cast or change input)
- If function should accept str → fix the signature
- NEVER add `# type: ignore` to silence

### 2. Missing Annotation

```
error: Function is missing a type annotation
```

Fix: Add explicit type:
```python
# Bad: implicit Any
def process(data):
    ...

# Good: explicit type
def process(data: dict[str, int]) -> Order:
    ...
```

### 3. Optional/None Issues

```
error: Item "None" of "Optional[Order]" has no attribute "id"
```

Fix: Narrow with check
```python
order: Order | None = find_order(id)
if order is None:
    raise NotFound
print(order.id)  # mypy knows order is Order here
```

### 4. Incompatible Return

```
error: Incompatible return value type (got "dict", expected "Order")
```

Fix: Construct the right type
```python
return Order(**data)  # not just `return data`
```

### 5. Dict vs TypedDict

```
error: TypedDict "Order" has no key "qty"
```

Fix: Use the actual key name (case-sensitive!) or update the TypedDict

## Fix Priorities (Use the Highest Applicable)

| Priority | Approach | When |
|----------|----------|------|
| 1 | TypedDict | Dict has known keys with mixed value types |
| 2 | NewType | Distinguishing IDs of same primitive (UserId vs OrderId) |
| 3 | Literal | Limited value set (status: "pending" \| "paid") |
| 4 | Protocol | Structural typing (duck typing) |
| 5 | dataclass | Object with behavior |
| 6 | TypeAlias | Just a complex type, no semantic distinction |
| 7 | Any | LAST RESORT — document why |

## TypedDict Pattern

```python
from typing import TypedDict, Literal

class Order(TypedDict):
    id: int
    user_id: int
    items: list[str]
    status: Literal["pending", "paid", "shipped"]

# Now mypy catches typos in keys and value types
order: Order = {
    "id": 1,
    "user_id": 42,
    "items": ["book"],
    "status": "pending"  # only literal values allowed
}
```

## NewType Pattern

```python
from typing import NewType

UserId = NewType("UserId", int)
OrderId = NewType("OrderId", int)

def get_user(id: UserId) -> User: ...

# Catches mixing up IDs
user_id = UserId(1)
order_id = OrderId(2)
get_user(order_id)  # mypy error: expected UserId, got OrderId
```

## Workflow

### Step 1: Read the Full Error

mypy errors include:
- File:line:col
- Error category (assignment, arg-type, return-value, attr-defined)
- Expected vs actual type
- Reveal-type hint sometimes

### Step 2: Identify Root Cause

- Wrong data shape? Fix the data construction.
- Wrong annotation? Fix the annotation.
- Missing narrowing? Add `if x is None` or `isinstance(x, Y)`.

### Step 3: Choose Fix Pattern

Use the priority table above. NEVER jump to `Any` first.

### Step 4: Verify

```bash
mypy <file>
# or
pyright <file>
```

Expected: 0 errors, 0 warnings.

## Boundary Pattern (Internal Static, External Dynamic)

Recent best practice for Python projects:

```python
# Internal: mypy/static
def calculate_total(items: list[Item]) -> Decimal:
    return sum(i.price for i in items)

# Boundary (API/JSON): Pydantic for runtime validation
from pydantic import BaseModel

class CheckoutRequest(BaseModel):
    items: list[ItemPayload]
    coupon: str | None = None

# At the boundary, validate JSON → strongly typed object
@app.post("/checkout")
def checkout(req: CheckoutRequest):
    # Inside: pure typed Python (mypy)
    return calculate_total(req.items_to_domain())
```

## Rules

1. NEVER add `# type: ignore` without a comment explaining why
2. NEVER use `Any` if a more specific type works
3. ALWAYS read the full error before fixing
4. ALWAYS prefer TypedDict / NewType / Literal over loose dict / int / str
5. ALWAYS run mypy after fix to verify

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Adding `# type: ignore` to silence | Fix root cause instead |
| Using `Any` everywhere | Use narrow types — that's the point |
| Annotating after `if data` check | Type narrows naturally — don't re-annotate |
| Mixing TypedDict and dict[str, Any] | Pick one — TypedDict for known shape |
| Forgetting Optional → `T \| None` | Same thing, prefer the modern syntax |

## Red Flags — STOP

- "I'll just use Any to make it pass" → defeats the purpose
- "type: ignore is fine for now" → it accumulates, never gets removed
- "The error is mypy's fault, not the code" → 99% of the time it's the code
- "Don't need types for tests" → tests benefit from types too
