# Story 3.4: Auto-Ticket on AppError

Status: ready-for-dev

## Story

As a user who encountered a system error,
I want a ticket created automatically,
So that my issue is tracked even when things break.

## Acceptance Criteria

1. **Given** any AppError is raised during session processing **When** the global exception handler catches it **Then** it attempts to create a ServiceNow ticket with:
   - Error code and message
   - Stack trace (sanitized)
   - Session context at time of failure
   - `issue_type`: "system_error"

2. **Given** an unhandled exception (not AppError subclass) **When** it bubbles up **Then** it's wrapped in AppError with code "INTERNAL_ERROR" **And** auto-ticket is attempted

3. **Given** auto-ticket creation itself fails **When** ServiceNow is unavailable **Then** email fallback is triggered (Story 3.3) **And** error response includes both error info and fallback email

4. **Given** auto-ticket succeeds **When** response is returned to user **Then** it includes ticket info: `{ticket_id, ticket_url}` **And** message acknowledges the error and provides ticket reference

## Tasks / Subtasks

- [ ] Task 1: Add stack trace capture and sanitization (AC: 1)
  - [ ] 1.1: Create `sanitize_stack_trace()` helper in `app/core/error_handlers.py`
  - [ ] 1.2: Capture stack trace from exception using `traceback` module
  - [ ] 1.3: Sanitize to remove sensitive paths and internal details
  - [ ] 1.4: Write unit tests for sanitization function

- [ ] Task 2: Update TicketPayload for auto-tickets (AC: 1)
  - [ ] 2.1: Add `stack_trace: str | None` field to TicketPayload in `app/schemas/ticket.py`
  - [ ] 2.2: Update `_build_ticket_payload()` to include stack trace
  - [ ] 2.3: Set `issue_type` to "system_error" for AppError tickets
  - [ ] 2.4: Write tests for updated payload builder

- [ ] Task 3: Wire ServiceNow client in error handler (AC: 1, 3, 4)
  - [ ] 3.1: Add ServiceNow client import and instantiation in error handler
  - [ ] 3.2: Call `create_ticket_from_payload()` in `app_error_handler`
  - [ ] 3.3: Handle ServiceNowError and trigger fallback email (from Story 3.3)
  - [ ] 3.4: Include TicketInfo in ErrorResponse on success
  - [ ] 3.5: Write integration tests for successful ticket creation path

- [ ] Task 4: Update generic_error_handler for auto-tickets (AC: 2)
  - [ ] 4.1: Wrap generic exceptions in AppError before ticket creation
  - [ ] 4.2: Use code "INTERNAL_ERROR" and sanitized message
  - [ ] 4.3: Attempt auto-ticket creation for unhandled exceptions
  - [ ] 4.4: Write tests verifying generic exceptions trigger tickets

- [ ] Task 5: Add user-friendly error acknowledgment (AC: 4)
  - [ ] 5.1: Update ErrorResponse to include human-readable ticket reference message
  - [ ] 5.2: Format message: "Your issue has been logged. Reference: {ticket_id}"
  - [ ] 5.3: Write tests for response message format

## Dev Notes

### Architecture Compliance

**Location:** Backend repo (`gto-agile-tooling-portal-backend`)

**Files to create/modify:**
- `app/schemas/ticket.py` - Add stack_trace field to TicketPayload
- `app/core/error_handlers.py` - Wire ServiceNow client, add stack trace capture
- `app/api/deps.py` - Add ServiceNow client dependency (if not exists)
- `tests/core/test_error_handlers.py` - Update integration tests
- `tests/schemas/test_ticket.py` - Add stack_trace field tests

### Technical Requirements

**Stack Trace Sanitization:**
```python
# app/core/error_handlers.py
import traceback

def sanitize_stack_trace(exc: Exception, max_lines: int = 20) -> str:
    """Capture and sanitize stack trace for ticket creation.

    Removes sensitive paths and limits length to prevent payload bloat.
    """
    tb_lines = traceback.format_exception(type(exc), exc, exc.__traceback__)
    full_trace = "".join(tb_lines)

    # Sanitize sensitive paths
    sanitized = full_trace
    sanitized = sanitized.replace("/home/", "/[HOME]/")
    sanitized = sanitized.replace("/.venv/", "/[VENV]/")

    # Truncate to max_lines
    lines = sanitized.split("\n")
    if len(lines) > max_lines:
        lines = lines[:max_lines] + ["... (truncated)"]

    return "\n".join(lines)
```

**TicketPayload Update:**
```python
# app/schemas/ticket.py
class TicketPayload(CamelModel):
    # ... existing fields ...
    stack_trace: str | None = None  # Sanitized stack trace for system errors
```

**Updated app_error_handler:**
```python
# app/core/error_handlers.py
from ..services.tools.servicenow import ServiceNowClient

async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    """Global handler for all AppError subclasses — auto-creates tickets."""
    # Build validated ticket payload with stack trace
    ticket_payload = _build_ticket_payload(request, exc)

    if ticket_payload:
        # Add sanitized stack trace
        ticket_payload.stack_trace = sanitize_stack_trace(exc)

    session_id = getattr(request.state, "session_id", None) or str(uuid4())

    # Log the error
    logger.error(
        "app_error_occurred",
        error_code=exc.code,
        error_message=exc.message,
        session_id=session_id,
        ticket_payload=ticket_payload.model_dump() if ticket_payload else None,
    )

    # Attempt ServiceNow ticket creation
    ticket_info = None
    fallback_email = None

    if ticket_payload:
        try:
            servicenow = ServiceNowClient()
            ticket_info = await servicenow.create_ticket_from_payload(ticket_payload)
            logger.info(
                "auto_ticket_created",
                ticket_id=ticket_info.ticket_id,
                session_id=session_id,
            )
        except ServiceNowError as sn_error:
            # Log failure and generate fallback email
            logger.error(
                "servicenow_ticket_creation_failed",
                error=str(sn_error),
                attempted_payload=ticket_payload.model_dump(),
                session_id=session_id,
            )
            fallback_builder = FallbackEmailBuilder()
            fallback_email = fallback_builder.build_from_ticket_payload(
                payload=ticket_payload,
                session_id=session_id,
            )

    return JSONResponse(
        status_code=500,
        content=ErrorResponse(
            error=exc.message,
            code=exc.code,
            details=exc.details or None,
            ticket=ticket_info,
            fallback_action="email_support" if not ticket_info else None,
            fallback_email=fallback_email,
        ).model_dump(by_alias=True),
    )
```

**Updated generic_error_handler:**
```python
async def generic_error_handler(request: Request, exc: Exception) -> JSONResponse:
    """Catch-all handler for unhandled exceptions — wraps in AppError and creates ticket."""
    # Wrap in AppError for consistent handling
    wrapped_error = AppError(
        message="An unexpected error occurred",
        code="INTERNAL_ERROR",
        details={"exception_type": type(exc).__name__},
    )

    # Delegate to app_error_handler for ticket creation
    return await app_error_handler(request, wrapped_error)
```

### Testing Standards

**Test location:** `tests/` folder mirroring `app/` structure
**Async tests:** Auto-enabled via `asyncio_mode = "auto"` in pyproject.toml

```python
# tests/core/test_error_handlers.py

class TestAutoTicketCreation:
    """Tests for auto-ticket creation on AppError (Story 3.4)."""

    @pytest.fixture
    def app_with_servicenow_success(self):
        """App with mocked ServiceNow that succeeds."""
        app = FastAPI()
        app.add_exception_handler(AppError, app_error_handler)

        @app.get("/trigger-error")
        async def trigger_error(request: Request):
            request.state.tool = "jira"
            request.state.session_id = "test-session"
            raise BedrockError(message="AI failed", code="BEDROCK_ERROR")

        return app

    async def test_successful_ticket_creation_returns_ticket_info(
        self, app_with_servicenow_success
    ):
        """AC4: Successful ticket creation includes ticket_id and url."""
        client = TestClient(app_with_servicenow_success, raise_server_exceptions=False)
        response = client.get("/trigger-error")
        data = response.json()

        assert data["ticket"] is not None
        assert "ticketId" in data["ticket"]
        assert "url" in data["ticket"]
        assert data["fallbackAction"] is None  # No fallback needed
        assert data["fallbackEmail"] is None

    async def test_servicenow_failure_triggers_fallback(
        self, app_with_servicenow_failure
    ):
        """AC3: ServiceNow failure triggers email fallback."""
        # Override ServiceNow client to fail
        ...

        assert data["ticket"] is None
        assert data["fallbackAction"] == "email_support"
        assert data["fallbackEmail"] is not None


class TestStackTraceSanitization:
    """Tests for stack trace sanitization."""

    def test_sanitize_removes_home_paths(self):
        """Stack trace sanitizes /home/ paths."""
        try:
            raise ValueError("Test error")
        except ValueError as e:
            trace = sanitize_stack_trace(e)

        assert "/home/" not in trace
        assert "/[HOME]/" in trace or "HOME" not in trace

    def test_sanitize_truncates_long_traces(self):
        """Stack trace is truncated to max_lines."""
        try:
            raise ValueError("Test error")
        except ValueError as e:
            trace = sanitize_stack_trace(e, max_lines=5)

        assert trace.count("\n") <= 6  # 5 lines + truncation message


class TestGenericExceptionTicketCreation:
    """Tests for auto-ticket on generic exceptions (AC2)."""

    @pytest.fixture
    def app_with_generic_handler(self):
        """App with generic error handler."""
        app = FastAPI()
        app.add_exception_handler(Exception, generic_error_handler)

        @app.get("/unhandled")
        async def unhandled():
            raise RuntimeError("Unexpected failure")

        return app

    async def test_generic_exception_wrapped_in_internal_error(
        self, app_with_generic_handler
    ):
        """AC2: Generic exceptions wrapped in INTERNAL_ERROR."""
        client = TestClient(app_with_generic_handler, raise_server_exceptions=False)
        response = client.get("/unhandled")
        data = response.json()

        assert data["code"] == "INTERNAL_ERROR"
        assert data["error"] == "An unexpected error occurred"

    async def test_generic_exception_attempts_ticket_creation(
        self, app_with_generic_handler
    ):
        """AC2: Generic exceptions attempt auto-ticket."""
        # Verify ticket creation was attempted via mocked ServiceNow
        ...
```

### Project Structure Notes

- Alignment with unified project structure: **Confirmed**
- This story completes Epic 3: ServiceNow Robustness
- Builds on Story 3.1 (TicketPayload), 3.2 (WorkNotes), 3.3 (FallbackEmail)
- Error handler already has fallback email logic from Story 3.3

### Dependencies from Previous Stories

**From Story 3.1 (ServiceNow Ticket Schema):**
- `TicketPayload` schema with all required fields
- `TicketInfo` response schema
- `ServiceNowError` exception class
- `ServiceNowClient.create_ticket_from_payload()` method

**From Story 3.2 (Work Notes):**
- `work_notes: str | None` field in TicketPayload
- Session context capture patterns

**From Story 3.3 (Email Fallback):**
- `FallbackEmail` schema
- `FallbackEmailBuilder` service
- `fallback_email` field in ErrorResponse
- Error handler already generates fallback email (but doesn't try ServiceNow first)

**From Architecture:**
- `ErrorResponse` schema in `app/schemas/errors.py`
- `app_error_handler` and `generic_error_handler` in `app/core/error_handlers.py`
- `CamelModel` base class for all API responses
- structlog for JSON logging

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 3.4]
- [Source: _bmad-output/planning-artifacts/architecture.md#Error Handling Patterns]
- [Source: _bmad-output/project-context.md#Error Handling Pattern]
- [Source: Story 3.3: Email Fallback on API Failure]

### Git Intelligence

Recent commits show consistent patterns:
- Stories 3.1, 3.2, 3.3 completed, all in review status
- Commit convention: `[TOOLS-377] type(scope): message`
- Tests written alongside implementation

### Previous Story Intelligence

**From Story 3.3 (Email Fallback on API Failure):**
- `app/core/error_handlers.py` now generates `fallback_email` automatically
- Error handler logs `ticket_payload` but doesn't call ServiceNow yet
- `ServiceNowClient` has `failure_mode` for testing failures
- Pattern: Check failure mode, attempt operation, fallback on error

**Key insight:** Story 3.3 already has the fallback logic. This story just needs to:
1. Actually call ServiceNow first (before generating fallback)
2. Add stack trace to payload
3. Return ticket info on success

**Patterns to reuse:**
- Same error handler structure
- Same ServiceNow client instantiation
- Same FallbackEmailBuilder usage
- Same test fixture patterns

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
