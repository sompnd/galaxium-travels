---
name: "testing-patterns"
description: "Test generation patterns per language with production-ready code examples. Covers JUnit 5 and Mockito for Java, pytest for Python, Jest and Vitest for TypeScript, BDD with Cucumber, contract testing with Pact, and mock strategies. Activate when generating, reviewing, or refactoring tests."
---

# Testing Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides complete test generation patterns per language with production-ready code examples, mock strategies, BDD patterns, and contract testing guidance.

---

## Test Generation Strategy

When generating tests for any codebase:

1. **Detect the language and framework** -- check config files
2. **Find existing test conventions** -- check for existing test directories and patterns
3. **Match the project's style exactly** -- do not introduce a different test framework
4. **Generate tests in priority order** -- happy path, input boundaries, error cases, edge cases
5. **Ensure all test types needed for production** -- unit (required), contract (recommended), smoke (required)

---

## Python Testing Patterns (pytest)

Test files in `tests/` directory, named `test_*.py`.

### Unit Tests

```python
import pytest
from unittest.mock import Mock, patch
from services.booking import book_flight
from schemas import BookingOut, ErrorResponse

class TestBookingService:
    def test_book_flight_success(self, db_session):
        """Should create booking and decrement seat count."""
        # Arrange: create test data
        db_session.add(User(name="Alice", email="alice@test.com"))
        db_session.add(Flight(origin="Earth", destination="Mars", base_price=1000,
                              economy_seats_available=5, business_seats_available=3,
                              galaxium_seats_available=1))
        db_session.commit()

        # Act
        result = book_flight(db_session, 1, "Alice", 1, "economy")

        # Assert
        assert isinstance(result, BookingOut)
        assert result.price_paid == 1000
        assert result.seat_class == "economy"

    def test_book_flight_no_seats_returns_error(self, db_session):
        """Should return ErrorResponse when no seats available."""
        # ... setup with 0 seats ...
        result = book_flight(db_session, 1, "Alice", 1, "economy")
        assert isinstance(result, ErrorResponse)
        assert result.error_code == "NO_SEATS_AVAILABLE"

    @pytest.mark.parametrize("seat_class,multiplier", [
        ("economy", 1.0),
        ("business", 2.5),
        ("galaxium", 5.0),
    ])
    def test_price_calculation_by_seat_class(self, db_session, seat_class, multiplier):
        """Should apply correct multiplier per seat class."""
        # ... setup with base_price=1000 ...
        result = book_flight(db_session, 1, "Alice", 1, seat_class)
        assert result.price_paid == int(1000 * multiplier)
```

### REST Endpoint Tests

```python
class TestBookingEndpoints:
    def test_book_endpoint_success(self, client, db_session):
        """Integration test through HTTP layer."""
        # Setup test data in db_session...
        response = client.post("/book", json={
            "user_id": 1, "name": "Alice", "flight_id": 1, "seat_class": "business"
        })
        assert response.status_code == 200
        assert response.json()["seat_class"] == "business"
```

---

## Java Testing Patterns (JUnit 5 + Mockito)

Test files in `src/test/java` with matching package, named `*Test.java`.

```java
@ExtendWith(MockitoExtension.class)
class HoldServiceTest {

    @Mock private HoldRepository holdRepository;
    @Mock private QuoteRepository quoteRepository;
    @Mock private PythonBackendClient pythonClient;

    @InjectMocks private HoldService holdService;

    @Test
    @DisplayName("Should create hold when quote is valid")
    void shouldCreateHoldWhenQuoteIsValid() {
        Quote quote = Quote.builder().quoteId("Q-2025-000001")
            .expiresAt(Instant.now().plus(1, ChronoUnit.HOURS)).build();
        when(quoteRepository.findById("Q-2025-000001")).thenReturn(Optional.of(quote));
        when(holdRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        Hold result = holdService.createHold("Q-2025-000001");

        assertThat(result.getStatus()).isEqualTo(Hold.HoldStatus.HELD);
        verify(holdRepository).save(any());
    }

    @Test
    @DisplayName("Should reject hold when quote expired")
    void shouldRejectHoldWhenQuoteExpired() {
        Quote quote = Quote.builder().quoteId("Q-2025-000001")
            .expiresAt(Instant.now().minus(1, ChronoUnit.HOURS)).build();
        when(quoteRepository.findById("Q-2025-000001")).thenReturn(Optional.of(quote));

        assertThrows(IllegalStateException.class,
            () -> holdService.createHold("Q-2025-000001"));
    }
}
```

---

## TypeScript Testing Patterns (Jest/Vitest)

```typescript
describe('BookingService', () => {
  let service: BookingService;
  let mockApi: jest.Mocked<ApiClient>;

  beforeEach(() => {
    mockApi = { post: jest.fn(), get: jest.fn() } as any;
    service = new BookingService(mockApi);
  });

  it('should book flight with valid request', async () => {
    mockApi.post.mockResolvedValue({ data: { booking_id: 1, status: 'booked' } });

    const result = await service.bookFlight({ userId: 1, flightId: 1 });

    expect(result.booking_id).toBe(1);
    expect(mockApi.post).toHaveBeenCalledWith('/book', expect.objectContaining({ user_id: 1 }));
  });

  it('should handle proxy error in response body', async () => {
    mockApi.post.mockResolvedValue({ data: { error: 'Java service unavailable' } });

    await expect(service.createHold('Q-invalid')).rejects.toThrow('Java service unavailable');
  });
});
```

---

## E2E Testing Patterns

### Cross-Service Flow (httpx + Docker)

```python
def test_full_hold_lifecycle(client, traveler):
    """Quote -> Hold -> Confirm creates a real booking."""
    flight_id = find_flight_with_seats(client, "business")
    before = seats_available(client, flight_id, "business")

    quote = create_quote(client, flight_id, traveler, "business")
    hold = create_hold(client, quote["quoteId"])
    assert hold["status"] == "HELD"

    r = client.post(f"/holds/{hold['holdId']}/confirm")
    confirmed = r.json()
    assert confirmed["status"] == "CONFIRMED"
    assert seats_available(client, flight_id, "business") == before - 1
```

### Key E2E Patterns

- Assert on **deltas** not absolute counts (seed data varies)
- Register fresh users per session (avoid seed-data coupling)
- Check for `"error"` key in body for proxy endpoints (not HTTP status)
- Use future dates (2099+) for test data to avoid time-sensitivity

---

## Contract Testing (Pact)

```java
@ExtendWith(PactConsumerTestExt.class)
class BookingApiConsumerTest {

    @Pact(consumer = "frontend", provider = "booking-service")
    public V4Pact createPact(PactDslWithProvider builder) {
        return builder
            .given("flight has available seats")
            .uponReceiving("book a flight")
            .path("/book")
            .method("POST")
            .body(new PactDslJsonBody()
                .integerType("user_id", 1)
                .stringType("name", "Alice")
                .integerType("flight_id", 1))
            .willRespondWith()
            .status(200)
            .body(new PactDslJsonBody()
                .integerType("booking_id")
                .stringType("status", "booked"))
            .toPact(V4Pact.class);
    }
}
```

---

## Test Naming Convention

```
test_<action>_<scenario>_<expected_outcome>      # Python
should_<expected>_when_<scenario>                 # Java
it('should <expected> when <scenario>')           # TypeScript
```

---

## Common Testing Mistakes

- Asserting on absolute values instead of deltas
- Missing `db_session.commit()` before querying results
- Testing implementation instead of behavior
- Not mocking external dependencies
- Using real credentials or production data in tests
- Time-dependent tests (use future dates or freeze time)
- Tests with ordering dependencies
