# Story 3.1: ServiceNow Ticket Schema & Validation

Status: ready-for-dev

## Story

As a support team member (Alex),
I want tickets created with a consistent, complete schema,
so that I can quickly understand and resolve user issues.

## Acceptance Criteria

1. **Given** a ticket is being created **When** the payload is assembled **Then** it includes:
   - `tool`: Which tool the issue relates to (Jira, Confluence, etc.)
   - `issue_type`: Classified issue type
   - `user_description`: Original user input
   - `clarifying_answers`: All Q&A collected during session
   - `user_email`: User's email from SSO
   - `session_id`: For correlation with logs

2. **Given** the ticket payload **When** validated against Pydantic schema **Then** missing required fields raise validation error before API call

3. **Given** a sample ticket is created for Confluence space access **When** Alex reviews the logged mock payload **Then** it matches the agreed format and contains all necessary context

4. **Given** mock ServiceNow client receives a valid payload **When** ticket creation runs **Then** full payload is logged to structlog for verification **And** mock returns `{ticket_id: "MOCK-xxxxx", url: "..."}`

## Tasks / Subtasks

- [ ] Task 1: Create TicketPayload Pydantic schema (AC: 1, 2)
  - [ ] 1.1: Define TicketPayload model in `app/schemas/ticket.py` with all required fields
  - [ ] 1.2: Add ClarifyingAnswer model for Q&A pairs
  - [ ] 1.3: Add field validators for required fields (tool, issue_type, user_description)
  - [ ] 1.4: Add session_id UUID validation
  - [ ] 1.5: Write unit tests for schema validation

- [ ] Task 2: Create TicketResponse schema (AC: 4)
  - [ ] 2.1: Define TicketInfo/TicketResponse model with ticket_id, url fields
  - [ ] 2.2: Ensure CamelModel inheritance for JSON output
  - [ ] 2.3: Write unit tests for response schema

- [ ] Task 3: Update MockServiceNowClient to use schema (AC: 3, 4)
  - [ ] 3.1: Update `create_ticket()` to accept TicketPayload
  - [ ] 3.2: Add structlog logging of full payload before returning mock response
  - [ ] 3.3: Generate realistic mock ticket_id (e.g., "MOCK-{timestamp}-{random}")
  - [ ] 3.4: Return TicketInfo response

- [ ] Task 4: Integration with error handler (AC: 1, 2)
  - [ ] 4.1: Update error_handlers.py to construct TicketPayload
  - [ ] 4.2: Ensure validation runs before calling ServiceNow client
  - [ ] 4.3: Handle validation errors gracefully (log but don't crash)

- [ ] Task 5: Write integration tests (AC: 3, 4)
  - [ ] 5.1: Test Confluence space access flow creates correct ticket payload
  - [ ] 5.2: Test ticket payload is logged to structlog
  - [ ] 5.3: Verify mock response format

## Dev Notes

### Architecture Compliance

**Location:** Backend repo (`gto-agile-tooling-portal-backend`)

**Files to create/modify:**
- `app/schemas/ticket.py` - New file for ticket schemas
- `app/services/servicenow.py` - Update MockServiceNowClient
- `app/core/error_handlers.py` - Update to use TicketPayload
- `tests/schemas/test_ticket.py` - New unit tests
- `tests/services/test_servicenow.py` - Integration tests

### Technical Requirements

**Pydantic Schema Pattern (from Architecture):**
```python
# app/schemas/ticket.py
from pydantic import field_validator
from ..schemas.base import CamelModel

class ClarifyingAnswer(CamelModel):
    question: str
    answer: str
    timestamp: datetime | None = None

class TicketPayload(CamelModel):
    """Ticket creation payload - validated before ServiceNow API call."""
    tool: str  # jira, confluence, miro, jira_align
    issue_type: str  # classified issue type
    user_description: str  # original user input
    clarifying_answers: list[ClarifyingAnswer] = []
    user_email: str
    session_id: str  # UUID for log correlation

    @field_validator("tool")
    @classmethod
    def validate_tool(cls, v: str) -> str:
        allowed = {"jira", "confluence", "miro", "jira_align", "not_sure"}
        if v.lower() not in allowed:
            raise ValueError(f"Invalid tool: {v}. Must be one of {allowed}")
        return v.lower()

class TicketInfo(CamelModel):
    """ServiceNow ticket response."""
    ticket_id: str
    url: str
```

**CamelModel Pattern (from project-context.md):**
```python
# All response models inherit from CamelModel
# JSON output: "ticketId", "sessionId", etc. (auto snake_case -> camelCase)
```

**structlog Logging Pattern (from Architecture):**
```python
import structlog

logger = structlog.get_logger()

# In MockServiceNowClient.create_ticket():
logger.info(
    "ticket_payload_received",
    tool=payload.tool,
    issue_type=payload.issue_type,
    session_id=payload.session_id,
    payload=payload.model_dump()
)
```

### Dependency Injection Pattern

```python
# app/api/deps.py - already exists
@lru_cache
def get_servicenow_client() -> ServiceNowClient:
    return ServiceNowClient(...)
```

### Error Handling Integration

The global error handler already exists in `app/core/error_handlers.py`. Update it to:
1. Construct TicketPayload from error context
2. Validate before calling ServiceNow
3. Pass to ServiceNow client

```python
# app/core/error_handlers.py
async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    # Build payload
    payload = TicketPayload(
        tool=getattr(request.state, "tool", "unknown"),
        issue_type="system_error",
        user_description=exc.message,
        clarifying_answers=[],  # May be populated from session context
        user_email=getattr(request.state, "user_email", "unknown@example.com"),
        session_id=getattr(request.state, "session_id", str(uuid4())),
    )

    # Validate (will raise if invalid)
    # Then call servicenow.create_ticket(payload)
```

### Testing Standards

**Test location:** `tests/` folder mirroring `app/` structure
**Async tests:** Auto-enabled via `asyncio_mode = "auto"` in pyproject.toml
**DI overrides:** Use `app.dependency_overrides[get_service] = lambda: mock`

```python
# tests/schemas/test_ticket.py
def test_ticket_payload_validation():
    # Valid payload
    payload = TicketPayload(
        tool="confluence",
        issue_type="space_access",
        user_description="I can't access Marketing space",
        user_email="user@example.com",
        session_id="abc-123-def-456",
    )
    assert payload.tool == "confluence"

def test_ticket_payload_rejects_invalid_tool():
    with pytest.raises(ValueError, match="Invalid tool"):
        TicketPayload(
            tool="invalid_tool",
            issue_type="test",
            user_description="test",
            user_email="user@example.com",
            session_id="abc-123",
        )
```

### Project Structure Notes

- Alignment with unified project structure (paths, modules, naming): **Confirmed**
- `app/schemas/ticket.py` follows existing pattern in `app/schemas/`
- Tests go in `tests/schemas/test_ticket.py` and `tests/services/test_servicenow.py`

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#Error Handling Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#Implementation Patterns & Consistency Rules]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 3.1]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#Testing Rules]

### Previous Story Intelligence

Epic 2a and 2b are in review status. Key learnings from those stories:
- MockServiceNowClient exists in `app/services/servicenow.py`
- Error handlers exist in `app/core/error_handlers.py`
- CamelModel base class exists in `app/schemas/base.py`
- structlog is configured in `app/core/logging.py`

### Git Intelligence

Recent commits show consistent patterns:
- Stories are being implemented and moved to review
- Commit convention: `[TOOLS-377] type(scope): message`
- Tests are being written alongside implementation

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
