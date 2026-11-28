---
name: explicit-data-structures
description: Mandatory rule for all code: data that crosses a function boundary must be an explicit, immutable typed structure (dataclass, NamedTuple, Pydantic model, interface), never an anonymous dict, list or tuple, and functions return a single structured value. Apply it whenever designing, writing or reviewing code.
---

# Prefer Explicit Data Structures Over Anonymous Collections

Data that travels between functions must be modelled with an explicit type for example a dataclass, a NamedTuple, a Pydantic model, a TypeScript interface, a struct, etc. not with an anonymous dictionary, list, or tuple. Anonymous collections carry no names, no types, and no contract: the caller has to read the callee's body to learn what position `1` means or which keys exist.

## Rules

1. Model every non-trivial value as an explicit type. A dict passed around as a record, a tuple used as a pair of unrelated values, or a list whose positions have different meanings must become a type with named fields.
2. A function returns exactly one value, and that value is a single structured object. Returning `(user, token, expiry)` or `[total, items]` forces the caller into positional unpacking that silently breaks when the order changes.
3. Never require the caller to destructure by position: `left, right = compute()` is forbidden. The caller reads named attributes off the returned object: `result = compute()`, then `result.left`.
4. Prefer immutable structures — `@dataclass(frozen=True)`, `NamedTuple`, `readonly` fields. Combined with [[no-argument-mutation]], this makes data flow explicit: new values are built and returned, never edited in place.
5. Field names carry the meaning, so the code needs no comment to explain the shape. If a field name needs a comment, rename the field.
6. Homogeneous collections are still correct: a `list[LineItem]` or a `dict[OrderId, Order]` is fine. What is forbidden is using a collection as a stand-in for a record — heterogeneous values keyed by position or by string literal.
7. Do not build a structured type for a value that never leaves a single expression or a two-line local scope. The rule governs data crossing a function boundary.
8. When an external boundary hands over raw JSON or a database row, parse it into a structured type at the edge and pass the structured type inward. Raw dicts stop at the boundary.

## Example

Bad — the shape lives only in the callee's head; the caller unpacks by position and indexes by string:

```python
def summarize_order(order):
    subtotal = sum(line["price"] * line["quantity"] for line in order["lines"])
    tax = subtotal * Decimal("0.19")
    return subtotal, tax, subtotal + tax


subtotal, tax, total = summarize_order(order)
```

Good — the contract is the type; the caller reads named fields:

```python
@dataclass(frozen=True)
class OrderLine:
    price: Decimal
    quantity: int


@dataclass(frozen=True)
class OrderSummary:
    subtotal: Decimal
    tax: Decimal
    total: Decimal


def summarize_order(lines: list[OrderLine]) -> OrderSummary:
    subtotal = sum(line.price * line.quantity for line in lines)
    tax = subtotal * Decimal("0.19")
    return OrderSummary(subtotal=subtotal, tax=tax, total=subtotal + tax)


summary = summarize_order(order.lines)
```

Adding a `discount` field to `OrderSummary` breaks no call site. Adding a fourth element to the returned tuple breaks every one of them.
