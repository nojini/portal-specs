# Story 1.3: Error Handling Infrastructure

Status: review

---

## Story

As a **support team member**,
I want **errors to automatically create tickets**,
So that **no user issue falls through the cracks**.

---

## Acceptance Criteria

### AC1: AppError Base Class and Subclasses

**Given** `app/core/exceptions.py` defines AppError base class
**When** I create subclasses BedrockError, ServiceNowError, ToolAPIError
**Then** each has `message: str`, `code: str`, `details: dict | None`

### AC2: Global Exception Handler Registration

**Given** `app/core/error_handlers.py` registers a global handler
**When** any AppError is raised in a route
**Then** the handler catches it and returns ErrorResponse with:
- `error`, `code`, `details`
- `ticket` (placeholder — logs payload until ServiceNow mock exists)
- `fallback_action: "email_support"` if ticket creation fails

### AC3: Auto-Ticket Logging (MVP)

**Given** auto-ticket logic is invoked
**When** ServiceNow client doesn't exist yet
**Then** handler logs the ticket payload to structlog and sets `ticket: null`
**And** includes `fallback_action: "email_support"`

### AC4: Unhandled Exception Wrapping

**Given** an unhandled exception occurs
**When** it's not an AppError subclass
**Then** it's wrapped in AppError with code "INTERNAL_ERROR" and sanitized details

---

## Tasks / Subtasks

- [x] **Task 1: Create AppError exception hierarchy** (AC: #1)
  - [x] 1.1 Create `app/core/exceptions.py`
  - [x] 1.2 Implement AppError base class with `message: str`, `code: str`, `details: dict | None`
  - [x] 1.3 Create BedrockError subclass
  - [x] 1.4 Create ServiceNowError subclass
  - [x] 1.5 Create ToolAPIError subclass
  - [x] 1.6 Add docstrings explaining each error type's use case

- [x] **Task 2: Create global exception handler** (AC: #2, #3, #4)
  - [x] 2.1 Create `app/core/error_handlers.py`
  - [x] 2.2 Implement `app_error_handler(request: Request, exc: AppError)` function
  - [x] 2.3 Log ticket payload to structlog (MVP placeholder for ServiceNow)
  - [x] 2.4 Return JSONResponse with ErrorResponse model
  - [x] 2.5 Set `fallback_action: "email_support"` in response
  - [x] 2.6 Set `ticket: None` (ServiceNow integration not yet implemented)

- [x] **Task 3: Create generic exception handler for unhandled errors** (AC: #4)
  - [x] 3.1 Implement `generic_error_handler(request: Request, exc: Exception)` function
  - [x] 3.2 Wrap exception in AppError with code "INTERNAL_ERROR"
  - [x] 3.3 Sanitize details (remove stack traces from response, keep for logs)
  - [x] 3.4 Log full exception details to structlog for debugging

- [x] **Task 4: Register handlers in FastAPI app** (AC: #2)
  - [x] 4.1 Update `app/main.py` to import exception handlers
  - [x] 4.2 Register `app_error_handler` for `AppError` exceptions
  - [x] 4.3 Register `generic_error_handler` for `Exception` base class

- [x] **Task 5: Write tests for exception handling** (AC: #1, #2, #3, #4)
  - [x] 5.1 Create `tests/core/test_exceptions.py`
  - [x] 5.2 Test AppError instantiation with all parameters
  - [x] 5.3 Test subclass inheritance (BedrockError, ServiceNowError, ToolAPIError)
  - [x] 5.4 Create `tests/core/test_error_handlers.py`
  - [x] 5.5 Test app_error_handler returns correct ErrorResponse structure
  - [x] 5.6 Test generic_error_handler wraps unknown exceptions
  - [x] 5.7 Test ErrorResponse serializes to camelCase
  - [x] 5.8 Verify ticket is null and fallback_action is "email_support"

- [x] **Task 6: Export exceptions from package** (AC: all)
  - [x] 6.1 Update `app/core/__init__.py` with exception exports

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.2)

**Schema Setup Complete:**
- ErrorResponse schema already exists in `app/schemas/errors.py`
- CamelModel base class exists in `app/schemas/base.py`
- All schemas inherit from CamelModel for automatic camelCase serialization

**Key Learnings from 1.2:**
- Use relative imports within `app/` package
- Tests in `tests/` folder mirroring `app/` structure
- Use `str | None` not `Optional[str]` (Python 3.12 style)
- `model_dump(by_alias=True)` for camelCase JSON output

### Exception Hierarchy Pattern (from Architecture)

```python
# app/core/exceptions.py
class AppError(Exception):
    """Base exception for all application errors."""
    def __init__(self, message: str, code: str, details: dict | None = None):
        self.message = message
        self.code = code
        self.details = details or {}
        super().__init__(message)


class BedrockError(AppError):
    """AI classification failures."""
    pass


class ServiceNowError(AppError):
    """Ticket creation failures."""
    pass


class ToolAPIError(AppError):
    """Jira/Confluence/Miro API failures."""
    pass
```

### Global Exception Handler Pattern (from Architecture)

```python
# app/core/error_handlers.py
import structlog
from fastapi import Request
from fastapi.responses import JSONResponse

from ..schemas.errors import ErrorResponse
from .exceptions import AppError

logger = structlog.get_logger()


async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    """Global handler for all AppError subclasses — auto-creates tickets (MVP: logs only)."""

    # MVP: Log ticket payload (ServiceNow integration comes later)
    logger.error(
        "app_error_occurred",
        error_code=exc.code,
        error_message=exc.message,
        error_details=exc.details,
        ticket_payload={
            "summary": f"Error: {exc.code}",
            "description": exc.message,
            "details": exc.details,
        },
    )

    return JSONResponse(
        status_code=500,
        content=ErrorResponse(
            error=exc.message,
            code=exc.code,
            details=exc.details,
            ticket=None,  # ServiceNow not implemented yet
            fallback_action="email_support",
        ).model_dump(by_alias=True),
    )


async def generic_error_handler(request: Request, exc: Exception) -> JSONResponse:
    """Catch-all handler for unhandled exceptions."""

    # Log full exception for debugging
    logger.exception(
        "unhandled_exception",
        error_type=type(exc).__name__,
        error_message=str(exc),
    )

    # Wrap in AppError with sanitized details
    return JSONResponse(
        status_code=500,
        content=ErrorResponse(
            error="An unexpected error occurred",
            code="INTERNAL_ERROR",
            details=None,  # Don't expose internal details
            ticket=None,
            fallback_action="email_support",
        ).model_dump(by_alias=True),
    )
```

### Handler Registration Pattern

```python
# app/main.py
from fastapi import FastAPI

from .core.exceptions import AppError
from .core.error_handlers import app_error_handler, generic_error_handler

app = FastAPI(title="GTO Agile Tooling Portal API")

# Register exception handlers
app.add_exception_handler(AppError, app_error_handler)
app.add_exception_handler(Exception, generic_error_handler)
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..schemas.errors import ErrorResponse`)
3. **External imports:** Always absolute (`from fastapi import Request`)
4. **No try/except in routes:** Let global handler catch exceptions
5. **Raise typed AppError subclasses:** Never return error responses manually from routes

### ErrorResponse Schema (Already Exists)

The ErrorResponse schema was created in Story 1.2 at `app/schemas/errors.py`:

```python
# app/schemas/errors.py (existing)
from .base import CamelModel


class ErrorResponse(CamelModel):
    error: str
    code: str
    details: dict | None = None
    ticket: TicketInfo | None = None  # May need to use dict | None if TicketInfo not imported
    fallback_action: str | None = None
```

**Note:** Verify the exact structure of ErrorResponse. If `ticket` field type needs adjustment for this story (since TicketInfo may not be defined yet), update it to `dict | None` temporarily.

### Testing Approach

```python
# tests/core/test_exceptions.py
from app.core.exceptions import AppError, BedrockError, ServiceNowError, ToolAPIError


def test_app_error_instantiation():
    """Verify AppError can be created with all parameters."""
    error = AppError(
        message="Something went wrong",
        code="TEST_ERROR",
        details={"key": "value"},
    )

    assert error.message == "Something went wrong"
    assert error.code == "TEST_ERROR"
    assert error.details == {"key": "value"}
    assert str(error) == "Something went wrong"


def test_bedrock_error_is_app_error():
    """Verify BedrockError inherits from AppError."""
    error = BedrockError(
        message="AI classification failed",
        code="BEDROCK_TIMEOUT",
        details=None,
    )

    assert isinstance(error, AppError)
    assert error.code == "BEDROCK_TIMEOUT"


def test_servicenow_error_is_app_error():
    """Verify ServiceNowError inherits from AppError."""
    error = ServiceNowError(
        message="Ticket creation failed",
        code="SERVICENOW_ERROR",
    )

    assert isinstance(error, AppError)


def test_tool_api_error_is_app_error():
    """Verify ToolAPIError inherits from AppError."""
    error = ToolAPIError(
        message="Jira API failed",
        code="JIRA_API_ERROR",
        details={"status_code": 500},
    )

    assert isinstance(error, AppError)
    assert error.details["status_code"] == 500
```

```python
# tests/core/test_error_handlers.py
import pytest
from fastapi import FastAPI
from fastapi.testclient import TestClient

from app.core.exceptions import AppError, BedrockError
from app.core.error_handlers import app_error_handler, generic_error_handler


@pytest.fixture
def app_with_handlers():
    """Create test app with error handlers registered."""
    app = FastAPI()
    app.add_exception_handler(AppError, app_error_handler)
    app.add_exception_handler(Exception, generic_error_handler)

    @app.get("/raise-app-error")
    async def raise_app_error():
        raise BedrockError(
            message="AI classification failed",
            code="BEDROCK_ERROR",
            details={"model": "claude"},
        )

    @app.get("/raise-generic-error")
    async def raise_generic_error():
        raise ValueError("Unexpected error")

    return app


def test_app_error_handler_returns_error_response(app_with_handlers):
    """Verify AppError handler returns correct ErrorResponse structure."""
    client = TestClient(app_with_handlers)
    response = client.get("/raise-app-error")

    assert response.status_code == 500
    data = response.json()

    assert data["error"] == "AI classification failed"
    assert data["code"] == "BEDROCK_ERROR"
    assert data["details"] == {"model": "claude"}
    assert data["ticket"] is None
    assert data["fallbackAction"] == "email_support"  # camelCase!


def test_generic_error_handler_wraps_exception(app_with_handlers):
    """Verify generic handler wraps unknown exceptions in INTERNAL_ERROR."""
    client = TestClient(app_with_handlers)
    response = client.get("/raise-generic-error")

    assert response.status_code == 500
    data = response.json()

    assert data["code"] == "INTERNAL_ERROR"
    assert data["details"] is None  # Sanitized
    assert data["fallbackAction"] == "email_support"
```

### Project Structure After Implementation

```
app/core/
├── __init__.py          # Export exceptions
├── config.py            # (existing from 1.1)
├── exceptions.py        # NEW: AppError, BedrockError, etc.
└── error_handlers.py    # NEW: Global exception handlers

tests/core/
├── test_exceptions.py   # NEW: Exception class tests
└── test_error_handlers.py  # NEW: Handler integration tests
```

### Dependencies

This story requires:
- `structlog` (already in requirements.txt from architecture spec)
- Story 1.2 complete (ErrorResponse schema exists)

If structlog is not yet installed, add to requirements.txt:
```
structlog
```

### Project Structure Notes

- This story builds on Story 1.1 (scaffolding) and Story 1.2 (schemas)
- Error handlers use relative imports within `app/` package
- Tests use absolute imports (`from app.core.exceptions import ...`)
- ErrorResponse serializes to camelCase via CamelModel inheritance

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Error Handling Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#Exception Hierarchy]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.3]
- [Source: _bmad-output/project-context.md#Critical Implementation Rules]
- [Source: _bmad-output/implementation-artifacts/1-2-camelmodel-base-core-schemas.md#ErrorResponse Schema]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None required - all tests pass on first implementation attempt.

### Completion Notes List

- Implemented AppError base class with `message`, `code`, `details` attributes following architecture patterns
- Created BedrockError, ServiceNowError, ToolAPIError subclasses with comprehensive docstrings
- Implemented `app_error_handler` that logs ticket payload to structlog (MVP) and returns ErrorResponse
- Implemented `generic_error_handler` for unhandled exceptions with INTERNAL_ERROR code and sanitized details
- Registered both handlers in `app/main.py`
- Exported all exceptions and handlers from `app/core/__init__.py`
- All 135 tests pass (24 new tests added for this story)

### File List

**New Files:**
- `app/core/exceptions.py` - AppError hierarchy
- `app/core/error_handlers.py` - Global exception handlers
- `tests/core/__init__.py` - Test package init
- `tests/core/test_exceptions.py` - 10 tests for exception classes
- `tests/core/test_error_handlers.py` - 12 tests for handlers

**Modified Files:**
- `app/core/__init__.py` - Added exports for exceptions and handlers
- `app/main.py` - Registered exception handlers
- `tests/test_main.py` - Added 2 tests for handler registration

---

## Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-01-18 | Story implementation complete - all ACs satisfied | Dev Agent (Claude Opus 4.5) |
