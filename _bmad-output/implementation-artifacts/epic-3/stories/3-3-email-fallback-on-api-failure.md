# Story 3.3: Email Fallback on API Failure

Status: review

## Story

As a user whose issue couldn't create a ticket,
I want a pre-formatted email I can send to support,
So that my issue still gets tracked.

## Acceptance Criteria

1. **Given** ServiceNow API call fails (timeout, 5xx, auth error) **When** the error is caught **Then** response includes `fallback_action: "email_support"` **And** `fallback_email` object with pre-formatted content

2. **Given** fallback email is generated **When** I examine it **Then** it includes:
   - `to`: Support team email address
   - `subject`: "[Auto-Generated] {tool} Issue - {issue_type}"
   - `body`: Full ticket payload in readable format

3. **Given** the fallback email content **When** user copies and sends it **Then** the email body contains all information needed for support to manually create a ticket

4. **Given** ServiceNow fails **When** error is logged **Then** structlog captures: error details, attempted payload, session_id

## Tasks / Subtasks

- [x] Task 1: Create FallbackEmail Pydantic model (AC: 1, 2)
  - [x] 1.1: Create `FallbackEmail` schema in `app/schemas/fallback.py` with `to`, `subject`, `body` fields
  - [x] 1.2: Add `FallbackEmailConfig` in Settings for support team email address
  - [x] 1.3: Write unit tests for FallbackEmail model serialization

- [x] Task 2: Implement FallbackEmailBuilder utility (AC: 2, 3)
  - [x] 2.1: Create `app/services/fallback_email_builder.py` with `FallbackEmailBuilder` class
  - [x] 2.2: Implement `build_from_ticket_payload()` method that formats TicketPayload into readable email body
  - [x] 2.3: Implement subject line generation: `[Auto-Generated] {tool} Issue - {issue_type}`
  - [x] 2.4: Ensure email body contains all info for manual ticket creation (tool, issue_type, user_description, clarifying_answers, session_id, work_notes)
  - [x] 2.5: Write unit tests for builder methods

- [x] Task 3: Update ErrorResponse schema (AC: 1)
  - [x] 3.1: Add `fallback_email: FallbackEmail | None` field to ErrorResponse in `app/schemas/errors.py`
  - [x] 3.2: Update ErrorResponse tests

- [x] Task 4: Integrate with global error handler (AC: 1, 4)
  - [x] 4.1: Update `app/core/error_handlers.py` to generate fallback email when ServiceNow fails
  - [x] 4.2: Ensure structlog captures error details, attempted payload, and session_id
  - [x] 4.3: Set `fallback_action: "email_support"` in response
  - [x] 4.4: Include generated `fallback_email` object in response
  - [x] 4.5: Write integration tests for error handler fallback path

- [x] Task 5: Update MockServiceNowClient for testing (AC: 1, 4)
  - [x] 5.1: Add configurable failure mode to MockServiceNowClient
  - [x] 5.2: Support simulation of timeout, 5xx, and auth errors
  - [x] 5.3: Write tests verifying fallback triggers on each failure type

## Dev Notes

### Architecture Compliance

**Location:** Backend repo (`gto-agile-tooling-portal-backend`)

**Files to create/modify:**
- `app/schemas/fallback.py` - New file for FallbackEmail schema
- `app/schemas/errors.py` - Add fallback_email field to ErrorResponse
- `app/services/fallback_email_builder.py` - New file for builder utility
- `app/core/config.py` - Add support_email setting
- `app/core/error_handlers.py` - Integrate fallback email generation
- `app/services/tools/servicenow.py` - Add failure modes to mock client
- `tests/schemas/test_fallback.py` - New unit tests
- `tests/services/test_fallback_email_builder.py` - New unit tests
- `tests/core/test_error_handlers.py` - Update integration tests

### Technical Requirements

**FallbackEmail Schema:**
```python
# app/schemas/fallback.py
from .base import CamelModel


class FallbackEmail(CamelModel):
    """Pre-formatted email for manual ticket creation when ServiceNow fails."""
    to: str
    subject: str
    body: str
```

**Settings Update:**
```python
# app/core/config.py - add to Settings class
support_email: str = "support@example.com"  # Fallback email recipient
```

**FallbackEmailBuilder Pattern:**
```python
# app/services/fallback_email_builder.py
from ..core.config import settings
from ..schemas.fallback import FallbackEmail
from ..schemas.ticket import TicketPayload


class FallbackEmailBuilder:
    """Builds pre-formatted fallback emails from ticket payloads."""

    def build_from_ticket_payload(
        self,
        payload: TicketPayload,
        session_id: str,
    ) -> FallbackEmail:
        subject = f"[Auto-Generated] {payload.tool} Issue - {payload.issue_type}"

        body = self._format_body(payload, session_id)

        return FallbackEmail(
            to=settings.support_email,
            subject=subject,
            body=body,
        )

    def _format_body(self, payload: TicketPayload, session_id: str) -> str:
        lines = [
            "=== AUTO-GENERATED SUPPORT REQUEST ===",
            "",
            f"Session ID: {session_id}",
            f"Tool: {payload.tool}",
            f"Issue Type: {payload.issue_type}",
            "",
            "--- USER DESCRIPTION ---",
            payload.user_description or "(No description provided)",
            "",
        ]

        if payload.clarifying_answers:
            lines.append("--- CLARIFYING Q&A ---")
            for qa in payload.clarifying_answers:
                lines.append(f"Q: {qa.question}")
                lines.append(f"A: {qa.answer}")
                lines.append("")

        if payload.work_notes:
            lines.append("--- SESSION WORK NOTES ---")
            lines.append(payload.work_notes)
            lines.append("")

        lines.extend([
            "--- END REQUEST ---",
            "",
            "Please create a ticket from this information.",
        ])

        return "\n".join(lines)
```

**ErrorResponse Update:**
```python
# app/schemas/errors.py
from .fallback import FallbackEmail

class ErrorResponse(CamelModel):
    error: str
    code: str
    details: dict | None = None
    ticket: TicketInfo | None = None
    fallback_action: str | None = None  # "email_support" when ticket creation fails
    fallback_email: FallbackEmail | None = None  # Pre-formatted email content
```

**Error Handler Integration:**
```python
# app/core/error_handlers.py - update app_error_handler
import structlog

from ..services.fallback_email_builder import FallbackEmailBuilder

logger = structlog.get_logger()

async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    """Global handler for all AppError subclasses — auto-creates tickets."""
    servicenow = get_servicenow_client()
    session_context = getattr(request.state, "session_context", {})
    session_id = session_context.get("session_id", "unknown")

    # Build ticket payload
    ticket_payload = build_ticket_payload_from_error(exc, session_context)

    try:
        ticket = await servicenow.create_ticket_from_payload(ticket_payload)
        return JSONResponse(
            status_code=500,
            content=ErrorResponse(
                error=exc.message,
                code=exc.code,
                details=exc.details,
                ticket=ticket,
                fallback_action=None,
                fallback_email=None,
            ).model_dump(by_alias=True),
        )
    except ServiceNowError as sn_error:
        # Log the failure with full context
        logger.error(
            "servicenow_ticket_creation_failed",
            error=str(sn_error),
            attempted_payload=ticket_payload.model_dump(),
            session_id=session_id,
        )

        # Generate fallback email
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
                details=exc.details,
                ticket=None,
                fallback_action="email_support",
                fallback_email=fallback_email,
            ).model_dump(by_alias=True),
        )
```

**MockServiceNowClient Failure Modes:**
```python
# app/services/tools/servicenow.py - update MockServiceNowClient
class MockServiceNowClient(ServiceNowClient):
    """Mock client for testing without real ServiceNow."""

    def __init__(self, failure_mode: str | None = None):
        self.failure_mode = failure_mode  # "timeout", "server_error", "auth_error"

    async def create_ticket_from_payload(self, payload: TicketPayload) -> TicketInfo:
        if self.failure_mode == "timeout":
            raise ServiceNowError(
                message="ServiceNow request timed out",
                code="SERVICENOW_TIMEOUT",
                details={"timeout_seconds": 6},
            )
        elif self.failure_mode == "server_error":
            raise ServiceNowError(
                message="ServiceNow returned 500 Internal Server Error",
                code="SERVICENOW_SERVER_ERROR",
                details={"status_code": 500},
            )
        elif self.failure_mode == "auth_error":
            raise ServiceNowError(
                message="ServiceNow authentication failed",
                code="SERVICENOW_AUTH_ERROR",
                details={"status_code": 401},
            )

        # Normal mock behavior
        return TicketInfo(
            ticket_id=f"MOCK-{uuid4().hex[:8].upper()}",
            url="https://mock.service-now.com/...",
        )
```

### Testing Standards

**Test location:** `tests/` folder mirroring `app/` structure
**Async tests:** Auto-enabled via `asyncio_mode = "auto"` in pyproject.toml

```python
# tests/schemas/test_fallback.py
def test_fallback_email_serializes_to_camel_case():
    email = FallbackEmail(
        to="support@example.com",
        subject="[Auto-Generated] confluence Issue - space_access",
        body="Test body content",
    )
    data = email.model_dump(by_alias=True)
    assert "to" in data  # 'to' is already single word
    assert "subject" in data
    assert "body" in data


# tests/services/test_fallback_email_builder.py
def test_build_from_ticket_payload_includes_all_fields():
    payload = TicketPayload(
        tool="confluence",
        issue_type="space_access",
        user_description="I can't access Marketing space",
        clarifying_answers=[
            ClarifyingAnswer(question="Which space?", answer="Marketing")
        ],
        work_notes="Diagnostic steps here...",
    )

    builder = FallbackEmailBuilder()
    email = builder.build_from_ticket_payload(payload, session_id="abc-123")

    assert email.to == settings.support_email
    assert "[Auto-Generated]" in email.subject
    assert "confluence" in email.subject
    assert "space_access" in email.subject
    assert "abc-123" in email.body
    assert "I can't access Marketing space" in email.body
    assert "Which space?" in email.body
    assert "Marketing" in email.body


def test_subject_format_matches_spec():
    payload = TicketPayload(tool="jira", issue_type="missing_project_access")
    builder = FallbackEmailBuilder()
    email = builder.build_from_ticket_payload(payload, session_id="test")

    assert email.subject == "[Auto-Generated] jira Issue - missing_project_access"


# tests/core/test_error_handlers.py
async def test_fallback_email_on_servicenow_failure(mock_servicenow_failure):
    """Test that fallback email is generated when ServiceNow fails."""
    app.dependency_overrides[get_servicenow_client] = lambda: MockServiceNowClient(
        failure_mode="server_error"
    )

    async with AsyncClient(app=app, base_url="http://test") as client:
        # Trigger an error that would create a ticket
        response = await client.post("/api/session/respond", json={
            "sessionId": "test-session",
            "latestAnswer": "trigger error",
        })

    assert response.status_code == 500
    data = response.json()
    assert data["fallbackAction"] == "email_support"
    assert data["fallbackEmail"] is not None
    assert "[Auto-Generated]" in data["fallbackEmail"]["subject"]

    app.dependency_overrides.clear()


async def test_structlog_captures_failure_details(caplog, mock_servicenow_failure):
    """Test that ServiceNow failure is logged with full context."""
    # ... test implementation
    assert "servicenow_ticket_creation_failed" in caplog.text
    assert "attempted_payload" in caplog.text
    assert "session_id" in caplog.text
```

### Project Structure Notes

- Alignment with unified project structure: **Confirmed**
- `app/schemas/fallback.py` follows existing pattern in `app/schemas/`
- `app/services/fallback_email_builder.py` as utility service (parallel to work_notes_builder.py)
- Tests go in `tests/schemas/test_fallback.py` and `tests/services/test_fallback_email_builder.py`

### Dependencies from Previous Stories

**From Story 3.1 (ServiceNow Ticket Schema):**
- `TicketPayload` schema with all required fields
- `ClarifyingAnswer` model for Q&A pairs
- `TicketInfo` response schema
- `ServiceNowError` exception class

**From Story 3.2 (Work Notes):**
- `work_notes: str | None` field in TicketPayload
- `WorkNotesBuilder` for constructing work notes
- Sanitization patterns for secrets

**From Architecture:**
- `ErrorResponse` schema in `app/schemas/errors.py`
- `app_error_handler` in `app/core/error_handlers.py`
- `CamelModel` base class for all API responses
- structlog for JSON logging

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 3.3]
- [Source: _bmad-output/planning-artifacts/architecture.md#Error Handling Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#Testing Rules]

### Git Intelligence

Recent commits show consistent patterns:
- Stories 3.1 and 3.2 completed, both in review status
- Commit convention: `[TOOLS-377] type(scope): message`
- Tests written alongside implementation

### Previous Story Intelligence

**From Story 3.2 (Work Notes with Full Session Context):**
- Created `app/schemas/work_notes.py` with WorkNoteEntry, WorkNotes models
- Created `app/services/work_notes_builder.py` with fluent WorkNotesBuilder
- Pattern: Builder class with methods returning `self` for fluent API
- Sanitization helper `sanitize_response()` for removing secrets
- `to_formatted_string()` method for human-readable output
- Tests: 45+ unit tests covering models, builder, sanitization, truncation

**Relevant patterns to reuse:**
- Same builder pattern for FallbackEmailBuilder
- Same test file organization (test_fallback.py, test_fallback_email_builder.py)
- Same formatted output style for email body

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A - Clean implementation, no debug issues.

### Completion Notes List

1. Created `app/schemas/fallback.py` with FallbackEmail Pydantic model
2. Added `support_email` setting to `app/core/config.py`
3. Created `app/services/fallback_email_builder.py` with FallbackEmailBuilder class
4. Updated `app/schemas/errors.py` to add fallback_email field to ErrorResponse
5. Updated `app/core/error_handlers.py` to generate fallback emails automatically
6. Added failure modes to `app/services/tools/servicenow.py` (timeout, server_error, auth_error)
7. Created comprehensive tests: 7 (fallback schema) + 21 (builder) + 2 (errors) + 8 (error handlers) + 12 (servicenow failure) + 2 (config) = 52 new tests
8. All Acceptance Criteria verified through tests

### File List

**New Files:**
- `app/schemas/fallback.py` - FallbackEmail schema
- `app/services/fallback_email_builder.py` - Builder utility
- `tests/schemas/test_fallback.py` - Schema tests (7 tests)
- `tests/services/test_fallback_email_builder.py` - Builder tests (21 tests)

**Modified Files:**
- `app/core/config.py` - Added support_email setting
- `app/schemas/errors.py` - Added fallback_email field
- `app/core/error_handlers.py` - Integrated fallback email generation
- `app/services/tools/servicenow.py` - Added failure modes
- `tests/schemas/test_errors.py` - Added fallback_email tests
- `tests/core/test_error_handlers.py` - Added fallback email integration tests
- `tests/services/tools/test_servicenow.py` - Added failure mode tests
- `tests/core/test_config.py` - Added support_email tests
