# Story 1.7: Session Respond Endpoint

Status: review

---

## Story

As a **user**,
I want **to respond to prompts in my session**,
So that **the system can help me**.

---

## Acceptance Criteria

### AC1: Valid Response Submission

**Given** I have a valid sessionId from `/session/start`
**When** I call `POST /api/session/respond` with:
```json
{
  "sessionId": "abc-123",
  "tool": null,
  "answers": {},
  "latestAnswer": "I can't access Confluence"
}
```
**Then** response includes:
- Same `sessionId`
- `message`: Stub response acknowledging input
- `progress`: Updated step info
- `complete`: `false` (stub)

### AC2: Stateless Backend Accepts Unknown Session IDs

**Given** I send a respond request with unknown sessionId
**When** the request is processed
**Then** response still works (stateless backend doesn't persist sessions)

### AC3: Input Validation Enforces Minimum Length

**Given** I send latestAnswer with fewer than 10 characters
**When** input validation runs
**Then** response includes validation error or prompts for more detail (per FR-07)

### AC4: Tool Selection Response

**Given** I call `/session/respond` with tool selection answer
**When** latestAnswer is "confluence" (valid tool)
**Then** response:
- `message`: "What's happening with Confluence?"
- `input`: text input for issue description
- `progress`: updated to step 2

### AC5: Response Uses CamelCase

**Given** any session response
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern):
- `sessionId` not `session_id`
- `currentStep` not `current_step`
- `latestAnswer` in request → backend accepts both camelCase and snake_case

### AC6: Empty or Null LatestAnswer Validation

**Given** I send a respond request with empty or null latestAnswer
**When** the request is processed
**Then** response returns 422 validation error with clear message

---

## Tasks / Subtasks

- [x] **Task 1: Create session respond request schema** (AC: #1, #3, #5, #6)
  - [x] 1.1 Add `SessionRespondRequest` model to `app/schemas/session.py`
  - [x] 1.2 Define `session_id: str` field (required)
  - [x] 1.3 Define `tool: ToolType | None` field (optional, for context)
  - [x] 1.4 Define `answers: dict[str, str]` field (accumulated answers, default empty dict)
  - [x] 1.5 Define `latest_answer: str` field (required, the current user input)
  - [x] 1.6 Add Pydantic validator: `latest_answer` must be >= 10 characters for text inputs
  - [x] 1.7 Ensure model inherits from `CamelModel` for request body aliasing

- [x] **Task 2: Implement respond endpoint** (AC: #1, #2, #4)
  - [x] 2.1 Add `POST /api/session/respond` route to `app/api/routes/session.py`
  - [x] 2.2 Accept `SessionRespondRequest` body
  - [x] 2.3 Implement stub logic that echoes back sessionId
  - [x] 2.4 Implement tool selection handling: if previous step was tool_selection and latestAnswer is valid tool, transition to describe_issue step
  - [x] 2.5 Build appropriate InputSpec for next step based on current state
  - [x] 2.6 Build ProgressInfo reflecting updated position
  - [x] 2.7 Return SessionResponse with stub message acknowledging input

- [x] **Task 3: Add validation error handling** (AC: #3, #6)
  - [x] 3.1 Return 422 with clear message if latestAnswer < 10 chars (for text inputs)
  - [x] 3.2 Return 422 with clear message if latestAnswer is empty/null
  - [x] 3.3 Ensure validation errors use standard FastAPI/Pydantic error format

- [x] **Task 4: Write comprehensive tests** (AC: #1, #2, #3, #4, #5, #6)
  - [x] 4.1 Create `tests/api/routes/test_session_respond.py`
  - [x] 4.2 Test valid respond returns updated session state
  - [x] 4.3 Test unknown sessionId still works (stateless)
  - [x] 4.4 Test latestAnswer < 10 chars returns 422
  - [x] 4.5 Test empty/null latestAnswer returns 422
  - [x] 4.6 Test tool selection answer transitions to describe_issue step
  - [x] 4.7 Test response uses camelCase keys
  - [x] 4.8 Test each valid tool selection works
  - [x] 4.9 Test progress info updates correctly
  - [x] 4.10 Test results array is present (empty for stub)

- [x] **Task 5: Update package exports** (AC: all)
  - [x] 5.1 Update `app/schemas/__init__.py` with SessionRespondRequest export
  - [x] 5.2 Verify session router is already registered (from 1.6)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.6)

From the session start endpoint implementation:

**Infrastructure in place:**
- `app/schemas/session.py` already contains:
  - `ToolType` enum with 5 values: jira_cloud, jira_align, confluence, miro, not_sure
  - `SessionStartRequest` model with optional tool field
  - `SessionResponse`, `InputSpec`, `OptionItem`, `ProgressInfo`, `ResultItem`
- `app/api/routes/session.py` has:
  - Router with `/api/session` prefix and `tags=["session"]`
  - `POST /start` endpoint with tool selection logic
  - `TOOL_OPTIONS` list and `TOOL_MESSAGES` dict
- Router already registered in `app/main.py`

**Patterns established:**
```python
# Request body pattern (from session.py)
from typing import Annotated
from fastapi import Body

@router.post("/start", response_model=SessionResponse)
async def start_session(
    request: Annotated[SessionStartRequest | None, Body()] = None,
) -> SessionResponse:
    ...
```

**Key implementation details from 1.6:**
- Used `Annotated[..., Body()]` pattern to satisfy ruff B008 linting rule
- Session ID generated with `str(uuid.uuid4())`
- Total tests: 212 passed, 3 skipped (skipped tests are for 1.7 and 1.8)

### Architecture Requirements

From Architecture document:

**API Contract:**
- `POST /api/session/respond` → Process user response
- Request: `{ sessionId, tool?, answers, latestAnswer }`
- Response: `{ sessionId, message, input?, progress, results[], complete }`

**Response Flow (Stub for Epic 1):**
```
1. User sends respond with latestAnswer
2. Backend validates input (>= 10 chars for text)
3. Backend processes based on current step:
   - tool_selection → transition to describe_issue
   - describe_issue → acknowledge (stub, real AI in Epic 2a)
4. Return updated SessionResponse
```

### SessionRespondRequest Schema

```python
# app/schemas/session.py (add to existing)
class SessionRespondRequest(CamelModel):
    """Request to respond to a session prompt."""

    session_id: str = Field(
        ...,
        description="Session ID from /session/start",
    )
    tool: ToolType | None = Field(
        default=None,
        description="Selected tool (for context)",
    )
    answers: dict[str, str] = Field(
        default_factory=dict,
        description="Accumulated answers from previous steps",
    )
    latest_answer: str = Field(
        ...,
        min_length=1,
        description="User's response to current prompt",
    )

    @field_validator("latest_answer")
    @classmethod
    def validate_latest_answer_not_empty(cls, v: str) -> str:
        """Ensure latest_answer is not empty or whitespace only."""
        if not v.strip():
            raise ValueError("latest_answer cannot be empty or whitespace only")
        return v
```

### Respond Endpoint Implementation Pattern

```python
# app/api/routes/session.py (add to existing)
from typing import Annotated

from fastapi import Body, HTTPException

from ...schemas.session import (
    SessionRespondRequest,
    SessionResponse,
    InputSpec,
    ProgressInfo,
    ToolType,
)


MIN_TEXT_INPUT_LENGTH = 10


@router.post("/respond", response_model=SessionResponse)
async def respond_session(
    request: Annotated[SessionRespondRequest, Body()],
) -> SessionResponse:
    """Process user response in a session.

    Handles:
    - Tool selection (from step 1)
    - Issue description (step 2)
    - Validates minimum input length for text inputs
    """
    # Validate text input length (for describe_issue step)
    # Tool selection uses radio buttons, so no min length needed there
    # Check if this appears to be a text input (not a tool selection)
    if request.tool is not None or request.answers:
        # User has selected a tool, so this is describe_issue step
        if len(request.latest_answer.strip()) < MIN_TEXT_INPUT_LENGTH:
            raise HTTPException(
                status_code=422,
                detail=f"Please provide at least {MIN_TEXT_INPUT_LENGTH} characters",
            )

    # Check if this is tool selection response
    try:
        selected_tool = ToolType(request.latest_answer.lower())
        # Valid tool selection - transition to describe_issue
        message = TOOL_MESSAGES.get(
            selected_tool.value,
            f"What's happening with {selected_tool.value}?",
        )
        return SessionResponse(
            session_id=request.session_id,
            message=message,
            input=InputSpec(
                id="issue_description",
                type="text",
                label="Describe your issue",
                required=True,
                placeholder="Enter at least 10 characters...",
            ),
            progress=ProgressInfo(
                current_step=2,
                total_steps=2,
                step_id="describe_issue",
            ),
            results=[],
            complete=False,
        )
    except ValueError:
        # Not a tool selection - treat as issue description
        pass

    # Stub response for issue description
    # Real AI classification will be implemented in Epic 2a
    return SessionResponse(
        session_id=request.session_id,
        message="Thank you for describing your issue. Processing... (stub)",
        input=None,  # No further input needed for stub
        progress=ProgressInfo(
            current_step=2,
            total_steps=2,
            step_id="processing",
        ),
        results=[],
        complete=False,
    )
```

### Validation Error Handling

Pydantic validation errors automatically return 422 with structured error response. For custom validation:

```python
from fastapi import HTTPException

# For custom length validation
if len(request.latest_answer.strip()) < MIN_TEXT_INPUT_LENGTH:
    raise HTTPException(
        status_code=422,
        detail=f"Please provide at least {MIN_TEXT_INPUT_LENGTH} characters",
    )
```

### Testing Pattern

```python
# tests/api/routes/test_session_respond.py
import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def client():
    """Create test client."""
    return TestClient(app)


class TestSessionRespond:
    """Tests for POST /api/session/respond endpoint."""

    def test_respond_with_valid_input(self, client):
        """Valid response should return updated session state."""
        # First start a session
        start_response = client.post("/api/session/start")
        session_id = start_response.json()["sessionId"]

        # Then respond with tool selection
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": session_id,
                "tool": None,
                "answers": {},
                "latestAnswer": "confluence",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["sessionId"] == session_id
        assert "Confluence" in data["message"]
        assert data["progress"]["currentStep"] == 2

    def test_respond_with_unknown_session_id(self, client):
        """Unknown sessionId should still work (stateless backend)."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "unknown-session-id",
                "tool": None,
                "answers": {},
                "latestAnswer": "confluence",
            },
        )
        assert response.status_code == 200
        assert response.json()["sessionId"] == "unknown-session-id"

    def test_respond_with_short_text_returns_422(self, client):
        """latestAnswer < 10 chars for text input should return 422."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": "confluence",  # Tool selected, so this is text input
                "answers": {},
                "latestAnswer": "short",  # 5 chars
            },
        )
        assert response.status_code == 422

    def test_respond_with_empty_latest_answer_returns_422(self, client):
        """Empty latestAnswer should return 422."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": "",
            },
        )
        assert response.status_code == 422

    def test_respond_with_whitespace_only_returns_422(self, client):
        """Whitespace-only latestAnswer should return 422."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": "   ",
            },
        )
        assert response.status_code == 422

    @pytest.mark.parametrize(
        "tool",
        ["jira_cloud", "jira_align", "confluence", "miro", "not_sure"],
    )
    def test_respond_tool_selection_transitions_correctly(self, client, tool):
        """Each valid tool selection should transition to describe_issue step."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": tool,
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["currentStep"] == 2
        assert data["progress"]["stepId"] == "describe_issue"
        assert data["input"]["type"] == "text"

    def test_respond_uses_camel_case_keys(self, client):
        """Response keys should be camelCase."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": "confluence",
            },
        )
        data = response.json()
        assert "sessionId" in data
        assert "session_id" not in data
        assert "currentStep" in data["progress"]
        assert "current_step" not in data["progress"]

    def test_respond_results_array_present(self, client):
        """Results array should be present (empty for stub)."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": "confluence",
            },
        )
        data = response.json()
        assert "results" in data
        assert data["results"] == []

    def test_respond_complete_is_false_for_stub(self, client):
        """Complete should be False for stub implementation."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": None,
                "answers": {},
                "latestAnswer": "confluence",
            },
        )
        assert response.json()["complete"] is False

    def test_respond_issue_description_stub(self, client):
        """Issue description should return stub acknowledgment."""
        response = client.post(
            "/api/session/respond",
            json={
                "sessionId": "test-session",
                "tool": "confluence",
                "answers": {"tool_selection": "confluence"},
                "latestAnswer": "I cannot access the Marketing space in Confluence",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert "stub" in data["message"].lower() or "processing" in data["message"].lower()
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...schemas.session import`)
3. **External imports:** Always absolute (`from fastapi import APIRouter`)
4. **Response models:** All inherit from `CamelModel`
5. **No try/except in routes:** Let global error handler manage errors (except for business logic validation like HTTPException)
6. **Validation:** Use Pydantic validators and HTTPException for custom validation

### Project Structure After Implementation

```
app/
├── api/
│   ├── __init__.py
│   ├── deps.py
│   └── routes/
│       ├── __init__.py
│       ├── health.py
│       └── session.py       # UPDATED: Added respond endpoint
├── core/
│   ├── __init__.py
│   ├── config.py
│   ├── exceptions.py
│   ├── error_handlers.py
│   └── logging.py
├── middleware/
│   ├── __init__.py
│   └── logging_context.py
├── schemas/
│   ├── __init__.py          # UPDATED: Added SessionRespondRequest export
│   ├── base.py
│   ├── health.py
│   └── session.py           # UPDATED: Added SessionRespondRequest
└── main.py

tests/
├── api/
│   └── routes/
│       ├── __init__.py
│       ├── test_health.py
│       ├── test_session.py
│       ├── test_session_start.py
│       └── test_session_respond.py  # NEW: Respond endpoint tests
├── schemas/
│   └── test_session_start_request.py
```

### Dependencies

This story has NO additional dependencies. Uses only:
- `fastapi` (already in requirements.txt)
- `pydantic` (already in requirements.txt)
- Python standard library

### Frontend Contract Notes

This endpoint continues the session flow started by `/session/start`:

**Flow:**
1. Frontend calls `POST /api/session/start` → receives tool selection prompt
2. User selects a tool
3. Frontend calls `POST /api/session/respond` with tool selection
4. Backend returns issue description prompt
5. User describes their issue (>= 10 chars)
6. Frontend calls `POST /api/session/respond` with issue description
7. Backend returns stub acknowledgment (real AI in Epic 2a)

**Request/Response Pattern:**
```typescript
// Request
interface SessionRespondRequest {
  sessionId: string;
  tool: string | null;
  answers: Record<string, string>;
  latestAnswer: string;
}

// Response (same as SessionResponse)
interface SessionResponse {
  sessionId: string;
  message: string;
  input: InputSpec | null;
  progress: ProgressInfo;
  results: ResultItem[];
  complete: boolean;
}
```

### Important: Stateless Backend

The backend does NOT store session state:
- SessionId is for frontend correlation only
- Backend doesn't validate if sessionId was previously issued
- Frontend persists session state in LocalStorage
- Each request must include all context needed (tool, answers)

### Edge Cases to Consider

1. **Tool selection with wrong case:** Should be case-insensitive (`"CONFLUENCE"` → `confluence`)
2. **Tool selection with extra whitespace:** Should trim (`" confluence "` → `confluence`)
3. **Invalid tool name:** Should return 422 or treat as text input
4. **10-char minimum:** Only applies to text inputs, not tool selection (radio buttons)

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API Contract]
- [Source: _bmad-output/planning-artifacts/architecture.md#Response Contract]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.7]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-1/stories/1-6-session-start-endpoint-tool-first.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A - No debug issues encountered

### Completion Notes List

- Implemented `SessionRespondRequest` schema with all required fields and validators
- Added `@field_validator` for whitespace-only validation on `latest_answer`
- Created `POST /api/session/respond` endpoint with tool selection and issue description handling
- Implemented case-insensitive tool selection with whitespace trimming
- Added 10-character minimum validation for text inputs (issue description step)
- Used HTTPException for 422 validation errors
- All responses use CamelModel for automatic camelCase serialization
- Added SessionRespondRequest to package exports
- Tests follow red-green-refactor methodology
- 42 new tests added (20 schema tests + 22 endpoint tests)
- All 254 tests pass with no regressions

### File List

**Modified:**
- `app/schemas/session.py` - Added SessionRespondRequest model with field_validator
- `app/schemas/__init__.py` - Added SessionRespondRequest export
- `app/api/routes/session.py` - Added respond endpoint with tool selection and validation

**New:**
- `tests/schemas/test_session_respond_request.py` - 20 unit tests for schema
- `tests/api/routes/test_session_respond.py` - 22 integration tests for endpoint

---

## Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-01-18 | Implemented session respond endpoint per story requirements | Claude Opus 4.5 |

