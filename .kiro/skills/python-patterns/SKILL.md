---
name: "python-patterns"
description: "Python coding patterns for Python 3.11+ including project structure, FastAPI patterns, Lambda handler patterns with Powertools, testing with pytest, structured JSON logging, secure coding practices, and dependency management. Activate when generating, reviewing, or refactoring Python code."
---

# Python Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides Python coding patterns, project structure conventions, framework guidance (FastAPI for services, Lambda handlers for serverless), testing patterns, logging standards, and secure coding practices.

---

## Language Requirements

- **Minimum runtime:** Python 3.11+
- **Style:** PEP 8. Use `ruff` (preferred) or `black` for automated formatting.
- **Type hints:** Required on all function signatures. Use built-in generics (Python 3.10+).
- **Docstrings:** Required on all public functions, classes, and modules. Use Google-style docstrings.
- **Dependencies:** Pin exact versions in `requirements.txt` or use `poetry.lock` for dependency locking.

---

## Project Structure

### Lambda Project

```
my-lambda/
  handler.py                           # Lambda entry point
  requirements.txt                     # Pinned dependencies
  src/
    my_service/
      __init__.py
      service.py                       # Business logic
      models.py                        # Data models
      repository.py                    # Data access
      exceptions.py                    # Custom exceptions
  tests/
    __init__.py
    test_handler.py
    test_service.py
    conftest.py                        # Shared fixtures
```

### FastAPI Project

```
my-service/
  requirements.txt
  Dockerfile
  server.py                            # FastAPI app creation, middleware, startup
  db.py                                # Database engine and session management
  models.py                            # ORM models
  schemas.py                           # Pydantic request/response schemas
  services/                            # Business logic
    __init__.py
    booking.py
    flight.py
  tests/
    __init__.py
    conftest.py                        # Fixtures, test DB setup
    test_services.py
    test_rest.py
```

### Naming Conventions

- Files: `snake_case.py`
- Functions/variables: `snake_case`
- Classes/Pydantic models: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Packages: lowercase with underscores

---

## Lambda Handler Patterns

### Basic Handler

```python
import json
import logging
from typing import Any

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)


def lambda_handler(event: dict[str, Any], context: Any) -> dict[str, Any]:
    """Process incoming API Gateway request."""
    try:
        body = json.loads(event.get("body", "{}"))
        order_id = body.get("order_id")

        if not order_id:
            return {
                "statusCode": 400,
                "body": json.dumps({"error": "order_id is required"}),
            }

        result = process_order(order_id)

        return {
            "statusCode": 200,
            "body": json.dumps({"order_id": order_id, "status": result}),
        }
    except Exception:
        logger.exception("Unexpected error processing order")
        return {
            "statusCode": 500,
            "body": json.dumps({"error": "Internal server error"}),
        }
```

### Handler with Powertools (Recommended)

```python
from aws_lambda_powertools import Logger, Tracer
from aws_lambda_powertools.event_handler import APIGatewayRestResolver
from aws_lambda_powertools.utilities.typing import LambdaContext

logger = Logger(service="booking-service")
tracer = Tracer(service="booking-service")
app = APIGatewayRestResolver()


@app.get("/bookings/<booking_id>")
@tracer.capture_method
def get_booking(booking_id: str) -> dict:
    """Retrieve booking by ID."""
    logger.info("Fetching booking", extra={"booking_id": booking_id})
    booking = booking_service.get(booking_id)
    if not booking:
        raise app.not_found()
    return booking.to_dict()


@logger.inject_lambda_context(log_event=True)
@tracer.capture_lambda_handler
def lambda_handler(event: dict, context: LambdaContext) -> dict:
    return app.resolve(event, context)
```

---

## FastAPI Patterns

### Service Layer Pattern

Service functions accept a database session as the first argument and return a Union type:

```python
from sqlalchemy.orm import Session
from schemas import BookingOut, ErrorResponse


def book_flight(
    db: Session, user_id: int, flight_id: int, seat_class: str = "economy"
) -> BookingOut | ErrorResponse:
    """Book a seat on a flight. Returns result or error -- never raises for business logic."""
    if not flight:
        return ErrorResponse(
            error="Flight not found",
            error_code="FLIGHT_NOT_FOUND",
            details=f"Flight {flight_id} does not exist."
        )

    # Business logic...
    return BookingOut.model_validate(new_booking)
```

### Dependency Injection

```python
from fastapi import Depends
from db import get_db

@app.post("/book", response_model=Union[BookingOut, ErrorResponse])
def book_flight_endpoint(request: BookingRequest, db: Session = Depends(get_db)):
    """REST endpoint using FastAPI DI for session lifecycle."""
    return booking.book_flight(db, request.user_id, request.flight_id)
```

---

## Testing with pytest

### Fixtures

```python
@pytest.fixture(scope="function")
def db_session():
    """In-memory SQLite, fresh per test."""
    Base.metadata.create_all(bind=test_engine)
    session = TestingSessionLocal()
    try:
        yield session
    finally:
        session.close()
        Base.metadata.drop_all(bind=test_engine)
```

### Unit Test Pattern

```python
class TestBookingService:
    def test_book_flight_success(self, db_session):
        """Should decrement seat and calculate price correctly."""
        # Arrange
        db_session.add(User(name="Alice", email="alice@test.com"))
        db_session.add(Flight(origin="Earth", destination="Mars", base_price=1000, ...))
        db_session.commit()

        # Act
        result = booking.book_flight(db_session, 1, 1, "economy")

        # Assert
        assert isinstance(result, BookingOut)
        assert result.price_paid == 1000

    def test_book_flight_no_seats_returns_error(self, db_session):
        """Should return error when no seats available."""
        # ... setup with 0 seats ...
        result = booking.book_flight(db_session, 1, 1, "economy")
        assert isinstance(result, ErrorResponse)
        assert result.error_code == "NO_SEATS_AVAILABLE"
```

---

## Logging

Use structured JSON logging. For Lambda, use Powertools. For FastAPI/Flask, use Python's logging module configured for JSON output.

```python
import logging
import json

class StructuredFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        return json.dumps({
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "service": "booking-service",
            "message": record.getMessage(),
        })
```

---

## Secure Coding

- Always use parameterized queries (SQLAlchemy ORM or `text()` with bound params)
- Validate input with Pydantic models and Field constraints
- Never hardcode secrets -- use `os.getenv()` or AWS Secrets Manager
- No bare `except:` or `except Exception:` without re-raising or logging
- No mutable default arguments
- No `import *`

---

## Common Anti-Patterns to Flag

- Bare `except:` without re-raising or logging
- F-strings in SQL queries
- `print()` instead of structured logging
- Missing type hints on function signatures
- Mutable default arguments (`def func(items=[])`)
- Hardcoded URLs, hostnames, or IP addresses
- Unpinned dependencies
- `os.system()` or `subprocess` with `shell=True` and user input
- Secrets in source code
- Global mutable state shared across requests
