# Story 1.4: structlog Logging Setup

Status: review

---

## Story

As an **administrator**,
I want **structured JSON logs with session context**,
So that **I can debug issues efficiently**.

---

## Acceptance Criteria

### AC1: structlog Configuration Module

**Given** structlog is configured in `app/core/logging.py`
**When** the app starts
**Then** logs output as JSON with timestamp, level, event, and any bound context

### AC2: Session Context Binding

**Given** a request arrives with session_id
**When** I bind `session_id` to structlog contextvars
**Then** all subsequent log entries include `session_id` automatically

### AC3: Structured Log Output Format

**Given** I call `logger.info("checking_permissions", tool="confluence")`
**When** the log is written
**Then** output is: `{"event": "checking_permissions", "tool": "confluence", "session_id": "abc123", "timestamp": "..."}`

### AC4: Error Logging with Context

**Given** an error occurs
**When** it's logged
**Then** the log includes error details and any bound context

---

## Tasks / Subtasks

- [x] **Task 1: Create structlog configuration module** (AC: #1)
  - [x] 1.1 Create `app/core/logging.py`
  - [x] 1.2 Configure structlog with JSON processor chain
  - [x] 1.3 Add timestamp processor (ISO format)
  - [x] 1.4 Add log level processor
  - [x] 1.5 Configure contextvars for async context propagation
  - [x] 1.6 Set up foreign pre-chain for standard library integration

- [x] **Task 2: Create logging initialization function** (AC: #1)
  - [x] 2.1 Implement `configure_logging()` function
  - [x] 2.2 Configure for development mode (pretty printing optional)
  - [x] 2.3 Configure for production mode (JSON output)
  - [x] 2.4 Export `get_logger` convenience function

- [x] **Task 3: Create session context middleware** (AC: #2)
  - [x] 3.1 Create `app/middleware/logging_context.py`
  - [x] 3.2 Implement middleware to extract/generate request_id
  - [x] 3.3 Bind request_id to structlog contextvars
  - [x] 3.4 Clear context at request end

- [x] **Task 4: Integrate logging in main.py** (AC: #1, #2)
  - [x] 4.1 Import and call `configure_logging()` at startup
  - [x] 4.2 Register logging context middleware
  - [x] 4.3 Verify logging works with existing error handlers

- [x] **Task 5: Update error handlers to use configured logging** (AC: #4)
  - [x] 5.1 Verify `app/core/error_handlers.py` uses `structlog.get_logger()`
  - [x] 5.2 Ensure error logs include bound context
  - [x] 5.3 Test error logging with session context

- [x] **Task 6: Write comprehensive tests** (AC: #1, #2, #3, #4)
  - [x] 6.1 Create `tests/core/test_logging.py`
  - [x] 6.2 Test structlog configuration produces JSON output
  - [x] 6.3 Test timestamp is included in logs
  - [x] 6.4 Test contextvars binding propagates to all log calls
  - [x] 6.5 Test session_id appears in logs after binding
  - [x] 6.6 Create `tests/middleware/test_logging_context.py`
  - [x] 6.7 Test middleware extracts request_id from request
  - [x] 6.8 Test middleware generates request_id if not provided
  - [x] 6.9 Test context is cleared between requests

- [x] **Task 7: Export logging utilities from package** (AC: all)
  - [x] 7.1 Update `app/core/__init__.py` with logging exports
  - [x] 7.2 Create `app/middleware/__init__.py` if needed

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.3)

**Error Handling Already Uses structlog:**
- `app/core/error_handlers.py` already imports and uses `structlog.get_logger()`
- `logger.error()` and `logger.exception()` calls exist
- BUT: structlog is not formally configured yet - relying on defaults

**Key Pattern from 1.3:**
```python
# app/core/error_handlers.py (existing)
import structlog

logger = structlog.get_logger()

async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    logger.error(
        "app_error_occurred",
        error_code=exc.code,
        error_message=exc.message,
        error_details=exc.details,
        # ...
    )
```

### Architecture Logging Pattern (Target State)

From Architecture document:
```python
import structlog

logger = structlog.get_logger()

# Bind session context at request start
structlog.contextvars.bind_contextvars(session_id=session_id)

# All subsequent logs include session_id
logger.info("checking_permissions", tool="jira", user="john@...")
# Output: {"event": "checking_permissions", "tool": "jira", "session_id": "abc123", ...}
```

### structlog Configuration Pattern

```python
# app/core/logging.py
import logging
import sys

import structlog


def configure_logging(*, json_logs: bool = True, log_level: str = "INFO") -> None:
    """Configure structlog for JSON logging with context binding.

    Args:
        json_logs: If True, output JSON. If False, use console renderer (dev mode).
        log_level: Logging level (DEBUG, INFO, WARNING, ERROR).
    """
    shared_processors: list[structlog.types.Processor] = [
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.add_log_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.PositionalArgumentsFormatter(),
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
        structlog.processors.UnicodeDecoder(),
    ]

    if json_logs:
        # Production: JSON output
        shared_processors.append(structlog.processors.format_exc_info)
        renderer = structlog.processors.JSONRenderer()
    else:
        # Development: Pretty console output
        renderer = structlog.dev.ConsoleRenderer(colors=True)

    structlog.configure(
        processors=shared_processors + [
            structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
        ],
        logger_factory=structlog.stdlib.LoggerFactory(),
        wrapper_class=structlog.stdlib.BoundLogger,
        cache_logger_on_first_use=True,
    )

    # Configure standard logging to use structlog
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(
        structlog.stdlib.ProcessorFormatter(
            foreign_pre_chain=shared_processors,
            processors=[
                structlog.stdlib.ProcessorFormatter.remove_processors_meta,
                renderer,
            ],
        )
    )

    root_logger = logging.getLogger()
    root_logger.addHandler(handler)
    root_logger.setLevel(getattr(logging, log_level.upper()))

    # Silence noisy loggers
    logging.getLogger("httpx").setLevel(logging.WARNING)
    logging.getLogger("httpcore").setLevel(logging.WARNING)


def get_logger(name: str | None = None) -> structlog.stdlib.BoundLogger:
    """Get a logger instance with optional name."""
    return structlog.get_logger(name)
```

### Session Context Middleware Pattern

```python
# app/middleware/logging_context.py
import uuid
from collections.abc import Callable
from typing import Awaitable

import structlog
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class LoggingContextMiddleware(BaseHTTPMiddleware):
    """Middleware to bind session context to structlog for all requests."""

    async def dispatch(
        self, request: Request, call_next: Callable[[Request], Awaitable[Response]]
    ) -> Response:
        # Extract session_id from request body or generate new one
        # Note: For POST requests, session_id comes in the body
        # For now, use request-scoped ID; session_id binding happens in route
        request_id = str(uuid.uuid4())[:8]

        # Clear any previous context and bind request context
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(request_id=request_id)

        try:
            response = await call_next(request)
            return response
        finally:
            # Clear context after request
            structlog.contextvars.clear_contextvars()
```

### Integration in main.py

```python
# app/main.py (additions)
from .core.logging import configure_logging
from .middleware.logging_context import LoggingContextMiddleware

# Configure logging first (before creating app or importing other modules)
configure_logging(json_logs=True, log_level="INFO")

app = FastAPI(title="GTO Agile Tooling Portal API")

# Add middleware
app.add_middleware(LoggingContextMiddleware)

# Existing exception handlers...
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..core.logging import configure_logging`)
3. **External imports:** Always absolute (`import structlog`)
4. **Async patterns:** `async def` only when function contains `await`

### Dependencies

This story requires:
- `structlog` (should already be in requirements.txt from Story 1.3 usage)

Verify in `requirements.txt`:
```
structlog
```

If not present, add it.

### Testing Approach

```python
# tests/core/test_logging.py
import json
import logging
from io import StringIO

import structlog

from app.core.logging import configure_logging, get_logger


def test_configure_logging_produces_json_output(capfd):
    """Verify JSON log output when json_logs=True."""
    configure_logging(json_logs=True, log_level="INFO")
    logger = get_logger("test")

    logger.info("test_event", key="value")

    captured = capfd.readouterr()
    # Parse the JSON output
    log_line = captured.out.strip()
    log_data = json.loads(log_line)

    assert log_data["event"] == "test_event"
    assert log_data["key"] == "value"
    assert "timestamp" in log_data


def test_contextvars_binding_propagates():
    """Verify bound context appears in all subsequent logs."""
    configure_logging(json_logs=True, log_level="INFO")

    # Bind context
    structlog.contextvars.bind_contextvars(session_id="test-session-123")

    logger = get_logger("test")

    # Capture log output
    # ... test that session_id appears in output


def test_timestamp_is_iso_format():
    """Verify timestamp follows ISO 8601 format."""
    # ... verify timestamp format
```

```python
# tests/middleware/test_logging_context.py
import pytest
from fastapi import FastAPI
from fastapi.testclient import TestClient

from app.middleware.logging_context import LoggingContextMiddleware


@pytest.fixture
def app_with_middleware():
    """Create test app with logging middleware."""
    app = FastAPI()
    app.add_middleware(LoggingContextMiddleware)

    @app.get("/test")
    async def test_route():
        return {"status": "ok"}

    return app


def test_middleware_binds_request_id(app_with_middleware, capfd):
    """Verify middleware binds request_id to context."""
    client = TestClient(app_with_middleware)
    response = client.get("/test")

    assert response.status_code == 200
    # Verify request_id in logs...
```

### Project Structure After Implementation

```
app/
├── core/
│   ├── __init__.py          # Updated with logging exports
│   ├── config.py            # (existing from 1.1)
│   ├── exceptions.py        # (existing from 1.3)
│   ├── error_handlers.py    # (existing from 1.3)
│   └── logging.py           # NEW: structlog configuration
├── middleware/
│   ├── __init__.py          # NEW: Package init
│   └── logging_context.py   # NEW: Context binding middleware
└── main.py                  # Updated with logging init + middleware

tests/
├── core/
│   ├── test_exceptions.py   # (existing from 1.3)
│   ├── test_error_handlers.py  # (existing from 1.3)
│   └── test_logging.py      # NEW: Logging configuration tests
└── middleware/
    ├── __init__.py          # NEW: Test package init
    └── test_logging_context.py  # NEW: Middleware tests
```

### Session Context Binding in Routes

For the session endpoints (implemented in later stories), the session_id will be bound like this:

```python
# app/api/routes/session.py (future implementation pattern)
import structlog

@router.post("/session/respond")
async def respond(request: SessionRespondRequest) -> SessionResponse:
    # Bind session_id from request to logging context
    structlog.contextvars.bind_contextvars(session_id=request.session_id)

    logger = structlog.get_logger()
    logger.info("processing_response", tool=request.tool)
    # All subsequent logs in this request will include session_id

    # ... rest of implementation
```

### Environment Variable Control

The logging configuration should respect environment:

```python
# app/core/config.py (add these settings)
class Settings(BaseSettings):
    # ... existing settings ...

    # Logging
    log_level: str = "INFO"
    log_json: bool = True  # Set to False for local development
```

```python
# app/main.py
from .core.config import settings
from .core.logging import configure_logging

configure_logging(json_logs=settings.log_json, log_level=settings.log_level)
```

### Project Structure Notes

- Middleware is a new package - create `app/middleware/` directory
- Logging configuration runs BEFORE app creation to capture all startup logs
- Context is cleared between requests to prevent cross-request contamination
- Tests need to handle log output capture carefully due to structlog's configuration

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Infrastructure & Observability]
- [Source: _bmad-output/planning-artifacts/architecture.md#Logging pattern]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.4]
- [Source: _bmad-output/project-context.md#Technology Stack (structlog)]
- [Source: _bmad-output/implementation-artifacts/1-3-error-handling-infrastructure.md#structlog usage]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None

### Completion Notes List

- Implemented `app/core/logging.py` with `configure_logging()` and `get_logger()` functions
- JSON output with ISO 8601 timestamps, log levels, and contextvars support
- Console renderer available for development mode (`log_json=False`)
- Created `LoggingContextMiddleware` that binds unique `request_id` to each request
- Middleware clears context between requests to prevent cross-request contamination
- Updated `app/core/config.py` with `log_level` and `log_json` settings
- Updated `app/main.py` to configure logging at startup and register middleware
- Error handlers already use structlog - now properly configured with context binding
- All 163 tests pass (8 skipped for not-yet-implemented features)
- 19 new logging-specific tests covering AC1-AC4
- Linting and formatting clean (ruff check + ruff format)

### File List

**New Files:**
- app/core/logging.py
- app/middleware/__init__.py
- app/middleware/logging_context.py
- tests/core/test_logging.py
- tests/middleware/__init__.py
- tests/middleware/test_logging_context.py

**Modified Files:**
- app/core/__init__.py (added logging exports)
- app/core/config.py (added log_level, log_json settings)
- app/main.py (added logging configuration and middleware)
- tests/core/test_error_handlers.py (added context logging test)
- tests/fixtures/factories.py (line length fixes for linting)

---

## Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-01-18 | Story created by SM agent (YOLO mode) | SM Agent (Claude Opus 4.5) |
| 2026-01-18 | Story implemented - all tasks complete, tests passing | Dev Agent (Claude Opus 4.5) |
