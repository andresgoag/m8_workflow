---
name: no-argument-mutation
description: Mandatory rule for all code: functions must never mutate their input arguments; they build and return a new value and the caller reassigns it. Apply it whenever writing or reviewing code.
---

# No Mutation of Input Arguments

Functions must never mutate their input arguments as a side effect. A function that receives a collection or object and silently modifies it in place hides the data flow from the caller and makes the change invisible at the call site.

## Rules

1. Treat every argument as read-only. Never call mutating operations on an argument.
2. Instead, build and return a new value: copy the input, apply the change to the copy, and return it. Use `{**d, key: value}`, `[*items, new_item]`, `dataclasses.replace`, etc as appropriate.
3. The caller is responsible for reassigning the result if it wants the change: `items = accumulate(items, item)`. The reassignment at the call site is the point, make the state change visible and explicit.
4. A function should either return a useful value with no side effects, or perform a clearly named side effect on state it owns — never mutate what was handed to it. Returning `None` while mutating an argument is the worst of both and is forbidden.
5. If in-place mutation is genuinely required it must be an explicit, deliberate exception: name the function so the mutation is obvious (e.g. `append_in_place`).

## Example

Bad — mutates the `items` argument and returns nothing:

```python
def accumulate(items, item):
    if item is None:
        return
    existing = items.get(item.price_id)
    if existing is None:
        items[item.price_id] = item
        return
    items[item.price_id] = replace(
        existing, quantity=existing.quantity + item.quantity
    )
```

Good — returns a new dict; the caller reassigns:

```python
def accumulate(items, item):
    if item is None:
        return items
    existing = items.get(item.price_id)
    if existing is None:
        return {**items, item.price_id: item}
    merged = replace(existing, quantity=existing.quantity + item.quantity)
    return {**items, item.price_id: merged}

items = accumulate(items, item)
```
