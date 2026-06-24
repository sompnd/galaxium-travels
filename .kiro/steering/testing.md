---
inclusion: auto
name: testing
description: Testing standards including framework preferences per language (JUnit 5, pytest, Jest, Playwright), coverage thresholds, TDD and BDD practices, test naming conventions, and path-to-production test requirements. Use when generating or reviewing tests.
---

# Testing Standards

> **Steering file -- loaded on every Kiro interaction.**
> These are the platform's testing standards. Kiro must follow these conventions when generating tests, reviewing test coverage, or advising on test strategy.

---

## Testing Philosophy

Follow a shift-left testing philosophy. Testing moves as early as possible in the SDLC. Each team owns their testing -- strategy, plan, execution, and tool selection.

The test pyramid prioritizes unit tests at the base:

1. **Unit** -- largest number of tests, fastest execution
2. **Integration** -- validates interactions with real dependencies
3. **Contract** -- validates API contracts between services
4. **End-to-End** -- validates user-facing workflows
5. **Manual** -- only for special cases not covered by automation

---

## Test-Driven Development

TDD is the expected practice. The cycle is:

1. Write a failing test for the requirement
2. Run all tests and confirm the new test fails
3. Write the minimum code to make the test pass
4. Run all tests and confirm they all pass
5. Refactor the code for quality, then re-run tests

---

## Test Frameworks by Language

### Java
- **Unit:** JUnit 5, Mockito
- **BDD:** Cucumber (with JUnit runner)
- **Contract:** Pact
- **E2E:** Playwright

### Python
- **Unit:** pytest, unittest.mock
- **BDD:** pytest-bdd or behave
- **Contract:** Pact
- **E2E:** Playwright

### TypeScript/JavaScript
- **Unit:** Jest, Vitest
- **BDD:** Cucumber.js
- **Contract:** Pact
- **E2E:** Playwright

---

## Test Naming Convention

Tests should describe what they test in a way that documents the system's behavior:

```python
# Python: test_<action>_<scenario>_<expected_outcome>
def test_book_flight_no_seats_returns_error():
def test_cancel_booking_restores_seat_count():
```

```java
// Java: should_<expected>_when_<scenario>
void should_return_404_when_booking_not_found()
void should_reject_hold_when_quote_expired()
```

```typescript
// TypeScript: descriptive in describe/it blocks
it('should create order with valid input')
it('should throw when quantity is zero')
```

---

## Coverage Expectations

- Unit test coverage: aim for 80%+ on service logic
- All public API endpoints: at least one happy path and one error path test
- All error handling branches must be tested
- Coverage is a guide, not a gate -- meaningful assertions matter more than line count

---

## Test Quality Standards

- Each test tests exactly one behavior
- Arrange-Act-Assert structure (or Given-When-Then for BDD)
- No logic in tests (no if statements, no loops, no try-catch)
- Tests must be deterministic -- no dependency on external state or current time
- Mock external dependencies but never mock the code under test
- Use parametrized tests for data-driven scenarios

---

## Pipeline Integration

| Test Type | When | Stage |
|---|---|---|
| Unit tests | Every MR pipeline | Build |
| Integration tests | After deploy to dev | Post-deploy |
| Contract tests | CI pipeline | After build |
| Security scans (SAST) | Every pipeline | Build |
| Smoke tests | After every deployment | Post-deploy |
| E2E tests | Before release | Pre-production |
