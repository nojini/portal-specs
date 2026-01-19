# Story 1.8: Session Restore Endpoint

Status: review

---

## Story

As a **user who refreshed my browser**,
I want **to restore my session**,
So that **I can continue where I left off**.

---

## Acceptance Criteria

### AC1: Valid State Restoration

**Given** my frontend has LocalStorage state:
```json
{
  "sessionId": "abc-123",
  "tool": "confluence",
  "answers": {"space": "Marketing"},
  "currentStep": "select_space"
}
```
**When** I call `POST /api/session/restore` with that state
**Then** response reconstructs the session:
- Same `sessionId`
- `message`: Appropriate for `currentStep`
- `input`: Next expected input (or null if complete)
- `progress`: Reflects current position

### AC2: Empty or Invalid State Starts Fresh

**Given** I call restore with empty/invalid state
**When** the request is processed
**Then** it behaves like `/session/start` (fresh session with tool selection)

### AC3: Null State Starts Fresh

**Given** I call restore with null body
**When** the request is processed
**Then** it behaves like `/session/start` (fresh session with tool selection)

### AC4: Partial State Handled Gracefully

**Given** I call restore with partial state (e.g., only sessionId, no tool)
**When** the request is processed
**Then** it starts fresh with a new session (missing required context)

### AC5: Response Uses CamelCase

**Given** any restore response
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern):
- `sessionId` not `session_id`
- `currentStep` not `current_step`

### AC6: Step ID Determines Response Content

**Given** I restore with `currentStep: "tool_selection"`
**When** the request is processed
**Then** response shows tool selection prompt with radio buttons

**Given** I restore with `currentStep: "describe_issue"` and valid tool
**When** the request is processed
**Then** response shows issue description prompt with text input

### AC7: Results Array Preserved Context

**Given** I restore a session
**When** response is returned
**Then** `results[]` is present (empty for Epic 1 stub)

---

## Tasks / Subtasks

- [x] **Task 1: Create session restore request schema** (AC: #1, #2, #3, #4, #5)
  - [x] 1.1 Add `SessionRestoreRequest` model to `app/schemas/session.py`
  - [x] 1.2 Define `session_id: str | None` field (optional - missing means fresh start)
  - [x] 1.3 Define `tool: ToolType | None` field (optional - selected tool if any)
  - [x] 1.4 Define `answers: dict[str, str]` field (default empty dict - accumulated answers)
  - [x] 1.5 Define `current_step: str | None` field (optional - where user was in flow)
  - [x] 1.6 Ensure model inherits from `CamelModel` for request body aliasing

- [x] **Task 2: Implement restore endpoint** (AC: #1, #2, #3, #4, #6, #7)
  - [x] 2.1 Add `POST /api/session/restore` route to `app/api/routes/session.py`
  - [x] 2.2 Accept `SessionRestoreRequest | None` body (None = fresh start)
  - [x] 2.3 Implement fresh start logic when state is empty/invalid/missing
  - [x] 2.4 Implement state restoration when valid sessionId and currentStep present
  - [x] 2.5 Map `currentStep` to appropriate message and InputSpec
  - [x] 2.6 Build ProgressInfo reflecting restored position
  - [x] 2.7 Return SessionResponse matching restored state

- [x] **Task 3: Implement step-based response logic** (AC: #6)
  - [x] 3.1 If `currentStep` is "tool_selection" or missing: return tool selection prompt
  - [x] 3.2 If `currentStep` is "describe_issue" and tool is valid: return issue description prompt
  - [x] 3.3 If `currentStep` is "processing" or unknown: return appropriate stub
  - [x] 3.4 Reuse existing `TOOL_OPTIONS`, `TOOL_MESSAGES` constants from start endpoint

- [x] **Task 4: Write comprehensive tests** (AC: #1, #2, #3, #4, #5, #6, #7)
  - [x] 4.1 Create `tests/api/routes/test_session_restore.py`
  - [x] 4.2 Test valid state restoration returns correct session
  - [x] 4.3 Test empty body starts fresh session
  - [x] 4.4 Test null/missing fields start fresh session
  - [x] 4.5 Test partial state starts fresh session
  - [x] 4.6 Test currentStep="tool_selection" returns tool prompt
  - [x] 4.7 Test currentStep="describe_issue" with tool returns text input
  - [x] 4.8 Test response uses camelCase keys
  - [x] 4.9 Test results array is present (empty for stub)
  - [x] 4.10 Test sessionId is preserved when valid state provided
  - [x] 4.11 Test new sessionId generated for fresh start

- [x] **Task 5: Update package exports** (AC: all)
  - [x] 5.1 Update `app/schemas/__init__.py` with SessionRestoreRequest export
  - [x] 5.2 Verify session router is already registered (from 1.6)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.7)

From the session respond endpoint implementation:

**Infrastructure in place:**
- `app/schemas/session.py` already contains:
  - `ToolType` enum with 5 values: jira_cloud, jira_align, confluence, miro, not_sure
  - `SessionStartRequest` model with optional tool field
  - `SessionRespondRequest` model with session_id, tool, answers, latest_answer
  - `SessionResponse`, `InputSpec`, `OptionItem`, `ProgressInfo`, `ResultItem`
- `app/api/routes/session.py` has:
  - Router with `/api/session` prefix and `tags=["session"]`
  - `POST /start` endpoint with tool selection logic
  - `POST /respond` endpoint with tool selection and issue description handling
  - `TOOL_OPTIONS` list and `TOOL_MESSAGES` dict constants
  - `MIN_TEXT_INPUT_LENGTH = 10` constant
- Router already registered in `app/main.py`

**Patterns established from 1.7:**
```python
# Request body pattern with optional body
from typing import Annotated
from fastapi import Body

@router.post("/respond", response_model=SessionResponse)
async def respond_session(
    request: Annotated[SessionRespondRequest, Body()],
) -> SessionResponse:
    ...
```

**Key implementation details:**
- Used `Annotated[..., Body()]` pattern to satisfy ruff B008 linting rule
- Session ID echoed back (stateless backend)
- Tool selection handled via `ToolType(request.latest_answer.lower().strip())`
- All tests use `TestClient(app)` pattern
- 254 total tests passing after 1.7

### Architecture Requirements

From Architecture document:

**API Contract:**
- `POST /api/session/restore` → Restore session after page refresh
- Request: `{ sessionId?, tool?, answers, currentStep? }`
- Response: `{ sessionId, message, input?, progress, results[], complete }`

**Restore Flow (from Architecture):**
```
1. User refreshes page
2. Frontend reads LocalStorage → { sessionId, tool, answers, currentStep }
3. POST /api/session/restore with that state
4. Backend returns correct message + input for currentStep
5. Frontend renders — user continues where they left off
```

### SessionRestoreRequest Schema

```python
# app/schemas/session.py (add to existing)
class SessionRestoreRequest(CamelModel):
    """Request to restore a session after page refresh."""

    session_id: str | None = Field(
        default=None,
        description="Session ID from previous session (None = start fresh)",
    )
    tool: ToolType | None = Field(
        default=None,
        description="Selected tool from previous session",
    )
    answers: dict[str, str] = Field(
        default_factory=dict,
        description="Accumulated answers from previous session",
    )
    current_step: str | None = Field(
        default=None,
        description="Current step ID from previous session",
    )
```

### Restore Endpoint Implementation Pattern

```python
# app/api/routes/session.py (add to existing)
import uuid
from typing import Annotated

from fastapi import Body


@router.post("/restore", response_model=SessionResponse)
async def restore_session(
    request: Annotated[SessionRestoreRequest | None, Body()] = None,
) -> SessionResponse:
    """Restore a session after page refresh.

    If valid state is provided, reconstructs the session at the correct step.
    If state is empty/invalid, starts a fresh session (like /start).
    """
    # Fresh start cases: no body, no session_id, or no current_step
    if (
        request is None
        or request.session_id is None
        or request.current_step is None
    ):
        # Start fresh - same as /session/start
        return SessionResponse(
            session_id=str(uuid.uuid4()),
            message="Which tool do you need help with?",
            input=InputSpec(
                id="tool_selection",
                type="radio",
                label="Select a tool",
                required=True,
                options=TOOL_OPTIONS,
            ),
            progress=ProgressInfo(
                current_step=1,
                total_steps=2,
                step_id="tool_selection",
            ),
            results=[],
            complete=False,
        )

    # Restore based on current_step
    if request.current_step == "tool_selection":
        # User was at tool selection
        return SessionResponse(
            session_id=request.session_id,
            message="Which tool do you need help with?",
            input=InputSpec(
                id="tool_selection",
                type="radio",
                label="Select a tool",
                required=True,
                options=TOOL_OPTIONS,
            ),
            progress=ProgressInfo(
                current_step=1,
                total_steps=2,
                step_id="tool_selection",
            ),
            results=[],
            complete=False,
        )

    if request.current_step == "describe_issue" and request.tool is not None:
        # User was at issue description
        message = TOOL_MESSAGES.get(
            request.tool.value,
            f"What's happening with {request.tool.value}?",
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

    # Unknown step or processing - return stub acknowledgment
    return SessionResponse(
        session_id=request.session_id,
        message="Session restored. Processing... (stub)",
        input=None,
        progress=ProgressInfo(
            current_step=2,
            total_steps=2,
            step_id="processing",
        ),
        results=[],
        complete=False,
    )
```

### Testing Pattern

```python
# tests/api/routes/test_session_restore.py
import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def client():
    """Create test client."""
    return TestClient(app)


class TestSessionRestore:
    """Tests for POST /api/session/restore endpoint."""

    def test_restore_with_valid_state(self, client):
        """Valid state should restore session at correct step."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "abc-123",
                "tool": "confluence",
                "answers": {"tool_selection": "confluence"},
                "currentStep": "describe_issue",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["sessionId"] == "abc-123"
        assert "Confluence" in data["message"]
        assert data["progress"]["stepId"] == "describe_issue"
        assert data["input"]["type"] == "text"

    def test_restore_with_empty_body_starts_fresh(self, client):
        """Empty body should start fresh session."""
        response = client.post("/api/session/restore", json={})
        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["stepId"] == "tool_selection"
        assert data["input"]["type"] == "radio"
        # New session ID should be generated
        assert len(data["sessionId"]) > 0

    def test_restore_with_null_body_starts_fresh(self, client):
        """Null body should start fresh session."""
        response = client.post(
            "/api/session/restore",
            content="null",
            headers={"Content-Type": "application/json"},
        )
        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["stepId"] == "tool_selection"

    def test_restore_with_partial_state_starts_fresh(self, client):
        """Partial state (missing currentStep) should start fresh."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "abc-123",
                "tool": "confluence",
                # Missing currentStep
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["stepId"] == "tool_selection"
        # New session ID generated (old one not preserved for invalid state)
        assert data["sessionId"] != "abc-123"

    def test_restore_tool_selection_step(self, client):
        """Restore at tool_selection returns tool prompt."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "abc-123",
                "tool": None,
                "answers": {},
                "currentStep": "tool_selection",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["sessionId"] == "abc-123"
        assert data["progress"]["currentStep"] == 1
        assert data["progress"]["stepId"] == "tool_selection"
        assert data["input"]["type"] == "radio"
        assert len(data["input"]["options"]) == 5

    def test_restore_describe_issue_step(self, client):
        """Restore at describe_issue returns text input."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "abc-123",
                "tool": "jira_cloud",
                "answers": {"tool_selection": "jira_cloud"},
                "currentStep": "describe_issue",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["sessionId"] == "abc-123"
        assert data["progress"]["currentStep"] == 2
        assert data["progress"]["stepId"] == "describe_issue"
        assert data["input"]["type"] == "text"
        assert "Jira" in data["message"]

    def test_restore_uses_camel_case_keys(self, client):
        """Response keys should be camelCase."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "test-session",
                "currentStep": "tool_selection",
            },
        )
        data = response.json()
        assert "sessionId" in data
        assert "session_id" not in data
        assert "currentStep" in data["progress"]
        assert "current_step" not in data["progress"]

    def test_restore_results_array_present(self, client):
        """Results array should be present (empty for stub)."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "test-session",
                "currentStep": "tool_selection",
            },
        )
        data = response.json()
        assert "results" in data
        assert data["results"] == []

    def test_restore_preserves_session_id(self, client):
        """Valid restore should preserve the original sessionId."""
        original_id = "my-original-session-id"
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": original_id,
                "tool": "miro",
                "answers": {},
                "currentStep": "describe_issue",
            },
        )
        assert response.json()["sessionId"] == original_id

    def test_restore_complete_is_false_for_stub(self, client):
        """Complete should be False for stub implementation."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "test-session",
                "currentStep": "tool_selection",
            },
        )
        assert response.json()["complete"] is False

    @pytest.mark.parametrize(
        "tool",
        ["jira_cloud", "jira_align", "confluence", "miro", "not_sure"],
    )
    def test_restore_describe_issue_for_each_tool(self, client, tool):
        """Each tool should restore correctly at describe_issue step."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "test-session",
                "tool": tool,
                "answers": {},
                "currentStep": "describe_issue",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["progress"]["stepId"] == "describe_issue"
        assert data["input"]["type"] == "text"

    def test_restore_unknown_step_returns_stub(self, client):
        """Unknown step should return stub acknowledgment."""
        response = client.post(
            "/api/session/restore",
            json={
                "sessionId": "test-session",
                "tool": "confluence",
                "answers": {},
                "currentStep": "some_unknown_step",
            },
        )
        assert response.status_code == 200
        data = response.json()
        assert data["input"] is None
        assert data["progress"]["stepId"] == "processing"
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...schemas.session import`)
3. **External imports:** Always absolute (`from fastapi import APIRouter`)
4. **Response models:** All inherit from `CamelModel`
5. **No try/except in routes:** Let global error handler manage errors
6. **Services:** Register via `Depends()` with `@lru_cache` factories in `app/api/deps.py`

### Project Structure After Implementation

```
app/
├── api/
│   ├── __init__.py
│   ├── deps.py
│   └── routes/
│       ├── __init__.py
│       ├── health.py
│       └── session.py       # UPDATED: Added restore endpoint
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
│   ├── __init__.py          # UPDATED: Added SessionRestoreRequest export
│   ├── base.py
│   ├── health.py
│   └── session.py           # UPDATED: Added SessionRestoreRequest
└── main.py

tests/
├── api/
│   └── routes/
│       ├── __init__.py
│       ├── test_health.py
│       ├── test_session.py
│       ├── test_session_start.py
│       ├── test_session_respond.py
│       └── test_session_restore.py  # NEW: Restore endpoint tests
├── schemas/
│   ├── test_session_start_request.py
│   └── test_session_restore_request.py  # NEW: Optional schema tests
```

### Dependencies

This story has NO additional dependencies. Uses only:
- `fastapi` (already in requirements.txt)
- `pydantic` (already in requirements.txt)
- Python standard library (`uuid`)

### Frontend Contract Notes

This endpoint supports session recovery after page refresh:

**LocalStorage Structure (Frontend):**
```typescript
interface SessionState {
  sessionId: string;
  tool: string | null;
  answers: Record<string, string>;
  currentStep: string;
}
```

**Frontend Recovery Flow:**
```typescript
// On app init
const savedState = localStorage.getItem('session');
if (savedState) {
  const state = JSON.parse(savedState);
  const response = await fetch('/api/session/restore', {
    method: 'POST',
    body: JSON.stringify({
      sessionId: state.sessionId,
      tool: state.tool,
      answers: state.answers,
      currentStep: state.currentStep,
    }),
  });
  // Render restored state
} else {
  // Start fresh
  await fetch('/api/session/start', { method: 'POST' });
}
```

**Request/Response Pattern:**
```typescript
// Request
interface SessionRestoreRequest {
  sessionId?: string;
  tool?: string;
  answers?: Record<string, string>;
  currentStep?: string;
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
- Restore reconstructs state from the request body
- Backend doesn't validate if sessionId was previously issued
- Frontend is responsible for persisting state to LocalStorage
- Invalid/missing state triggers fresh session start

### Edge Cases to Consider

1. **Corrupted LocalStorage:** Partial JSON → should start fresh
2. **Missing sessionId but valid currentStep:** Should start fresh (can't restore without ID)
3. **Valid sessionId but missing currentStep:** Should start fresh (don't know where user was)
4. **describe_issue step without tool:** Should fall back to unknown step handling
5. **Empty answers dict:** Valid - user may not have accumulated any answers yet

### Difference from /session/start

| Aspect | /session/start | /session/restore |
|--------|----------------|------------------|
| Purpose | Begin new session | Resume existing session |
| Body | Optional `{tool?}` | Optional `{sessionId?, tool?, answers, currentStep?}` |
| Session ID | Always generates new | Preserves provided ID (or generates new) |
| State | Always fresh | Attempts to reconstruct from body |
| Use case | First visit | Page refresh, browser back |

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API Contract]
- [Source: _bmad-output/planning-artifacts/architecture.md#Page Refresh Recovery]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.8]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-1/stories/1-7-session-respond-endpoint.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A - clean implementation with no debug issues.

### Completion Notes List

- Implemented `SessionRestoreRequest` schema with all optional fields following CamelModel pattern
- Added `POST /api/session/restore` endpoint with step-based response logic
- Fresh start triggered by: null body, missing sessionId, or missing currentStep
- Valid restore preserves sessionId and returns appropriate step content
- Step-based logic: tool_selection → radio buttons, describe_issue → text input, unknown → stub
- Reused existing `TOOL_OPTIONS` and `TOOL_MESSAGES` constants
- Added export to `app/schemas/__init__.py`
- All 286 tests pass (22 new tests added, no regressions)
- Linting and formatting checks pass

### File List

**Modified:**
- `app/schemas/session.py` - Added SessionRestoreRequest model
- `app/schemas/__init__.py` - Added SessionRestoreRequest export
- `app/api/routes/session.py` - Added restore_session endpoint

**Created:**
- `tests/schemas/test_session_restore_request.py` - Schema unit tests (10 tests)
- `tests/api/routes/test_session_restore.py` - Endpoint integration tests (22 tests)

### Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-01-18 | Implemented session restore endpoint with full test coverage | Dev Agent (Claude Opus 4.5) |

