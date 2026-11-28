---
name: testing-standards
description: Mandatory rules for every test: each code change ships with unit tests for every unit and integration tests for every path, covering every branch and raise, with no duplicate tests, no logging assertions and a final test audit. Apply them whenever writing, planning or reviewing tests.
---

# Testing

Every code change ships with tests at two levels: unit tests for each unit, and integration tests for each path.

## Unit tests

For every unit of code created or changed (function, method, class):

1. Write optimistic tests: valid input produces the expected result.
2. Write pessimistic tests: invalid input, failures and error conditions produce the expected exception or error result.
3. Cover every branch: each conditional, loop exit and early return has at least one test that takes it.
4. Cover every raise: each exception the unit raises has a test asserting its type and the condition that triggers it.
5. Cover edge cases: empty, missing, null, duplicate, boundary values, invalid types and concurrent access where relevant.
6. Mock the unit's collaborators; the test exercises only the unit's own logic.

## Integration tests

For every path created or touched (endpoint, async job, command, event handler, frontend flow):

1. Assert that each component in the path is called with the proper arguments.
2. Mock the units in the path; their behavior is already verified by their unit tests. The integration test verifies the wiring between them.
3. Assert how the path handles each raise from its components: the translated error, status code or response shape, and that no further components are called after the failure.
4. Cover the path's edge cases: invalid input, permission failures, missing resources and empty results.
5. Cover every behavior scenario or acceptance criterion the requirements define with at least one integration test that exercises it through the path's entry point.

## Logging

Do not write tests that assert logging operations. Never assert that a logger was called, with which level or message, or capture log output (`caplog`, `assertLogs`, mocked loggers, spied `console` calls) to check its content. Log lines are diagnostics, not behavior: asserting them couples the test to wording and breaks on harmless changes. Test the behavior around the log instead, such as the returned value, the raised error or the call to a collaborator. A logging call is not a branch that needs coverage.

## Example

Unit under test:

```python
class OrderService:
    def __init__(self, repository: OrderRepository):
        self.repository = repository

    def cancel(self, order_id: OrderId) -> Order:
        order = self.repository.get(order_id)
        if order is None:
            raise OrderNotFound(order_id)
        if order.is_shipped:
            raise OrderAlreadyShipped(order_id)
        return self.repository.save(replace(order, status=OrderStatus.CANCELLED))
```

Unit tests — one per branch and raise:

```python
def test_cancel_marks_pending_order_as_cancelled(): ...
def test_cancel_raises_order_not_found_when_order_is_missing(): ...
def test_cancel_raises_order_already_shipped_when_order_is_shipped(): ...
```

Integration tests for the endpoint that calls it — `OrderService` is mocked:

```python
def test_cancel_endpoint_calls_service_with_order_id_from_path(): ...
def test_cancel_endpoint_returns_404_when_service_raises_order_not_found(): ...
def test_cancel_endpoint_returns_409_when_service_raises_order_already_shipped(): ...
def test_cancel_endpoint_returns_403_and_does_not_call_service_when_user_is_not_owner(): ...
```

## Avoiding duplicate tests

Each behavior is asserted in exactly one place: the unit that owns it.

1. Before writing a test, search the existing suite for the unit and behavior (grep the function name and the condition). If a test already asserts it, do not write another; extend or reuse that test.
2. Test a unit's own logic only. When a new unit delegates to an existing one (e.g. a service calling a model method), mock the collaborator and assert the call; do not re-test the collaborator's branches through the new unit.
3. Integration tests assert wiring, translation and ordering only. Never re-assert a unit's internal outcome (DB state, computed values) that its unit test already covers.
4. Put a test in the existing test file of the unit under test. Do not create a feature-named test file that collects tests for units that already have a test file.
5. Do not write tests that assert a unit does not call something it never references. Negative assertions belong only where a branch could plausibly make the call.
6. Parametrize only over inputs that take different code paths. Cases that take the same path add no coverage.
7. When code changes make an assertion trivially true (a removed lock, a deleted branch), delete or update the assertion in the same change.
8. After implementing, list every test added and the behavior it uniquely covers. Remove any test whose behavior is already covered elsewhere.

## Final audit

After completing a code change or implementation, audit every test introduced by the change and clean up before finishing:

1. List every test added or modified by the change.
2. For each test, decide whether it is meaningful: it asserts a real behavior or contract that would catch a regression, not an implementation detail, a mock echoing its own setup, or a trivially true condition.
3. For each test, decide whether it is duplicated: its behavior is already asserted by another test in the suite or by another test added in the same change, following the rules in "Avoiding duplicate tests".
4. For each test, decide whether it is worth keeping: its coverage justifies its maintenance cost.
5. Delete every test that fails any of these checks, merge overlapping tests into one, and rewrite weak assertions so they verify the actual behavior.
6. Run the test suite after the clean up to confirm the remaining tests pass and coverage of every branch and raise is preserved.
