# Story 2a.12: E2E Journey Tests

Status: review

---

## Story

As a **developer**,
I want **curl-testable E2E journeys**,
So that **I can verify the vertical slice works**.

---

## Acceptance Criteria

### AC1: Maria's Journey - Clear Intent Auto-Resolved

**Given** Maria's journey (clear intent, auto-resolved):
```bash
# Start session
curl -X POST /api/session/start
# Select Confluence
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"confluence"}'
# Describe issue
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"I cannot access Space A"}'
```
**When** I run these calls
**Then** final response shows:
- `results` with diagnostic checks and/or auto-fix
- `complete: true` or ticket info

### AC2: David's Journey - Ambiguous Ticket Created

**Given** David's journey (ambiguous, ticket created):
```bash
# Start session
curl -X POST /api/session/start
# Select "Not sure"
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"not_sure"}'
# Describe vague issue
curl -X POST /api/session/respond -d '{"sessionId":"...","latestAnswer":"Something is broken"}'
```
**When** I run these calls
**Then** final response shows ticket info in results

### AC3: Session Start Returns Tool Selection

**Given** a new session
**When** I call POST /api/session/start
**Then** response includes:
- `sessionId`
- Tool selection input with radio options
- `complete: false`

### AC4: Tool Selection Transitions to Describe Issue

**Given** a session at tool selection
**When** I respond with "confluence"
**Then** response asks for issue description

### AC5: Issue Description Triggers Classification

**Given** a session with tool selected
**When** I describe my issue
**Then** response shows:
- Flow step with appropriate message
- Progress info

---

## Tasks / Subtasks

- [x] **Task 1: Create E2E test fixtures** (AC: #1, #2)
  - [x] 1.1 Create `tests/e2e/__init__.py`
  - [x] 1.2 Create test client fixture
  - [x] 1.3 Mock Bedrock for predictable classification

- [x] **Task 2: Implement Maria's journey test** (AC: #1)
  - [x] 2.1 Test session start
  - [x] 2.2 Test tool selection (confluence)
  - [x] 2.3 Test issue description
  - [x] 2.4 Verify flow step response

- [x] **Task 3: Implement David's journey test** (AC: #2)
  - [x] 3.1 Test session start
  - [x] 3.2 Test "not_sure" selection
  - [x] 3.3 Test vague description
  - [x] 3.4 Verify classification response

- [x] **Task 4: Test session lifecycle** (AC: #3, #4, #5)
  - [x] 4.1 Test start returns tool selection
  - [x] 4.2 Test tool selection transitions correctly
  - [x] 4.3 Test classification is triggered

- [x] **Task 5: Verify and finalize** (AC: all)
  - [x] 5.1 Run full test suite - ensure no regressions
  - [x] 5.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence

**From Story 2a.11 Wire Session:**
- SessionService coordinates classification, flow, actions
- Session endpoints use dependency injection

**From existing session routes:**
- POST /api/session/start - starts session
- POST /api/session/respond - processes answers
- POST /api/session/restore - restores session

### Complete Implementation Guide

```python
# tests/e2e/__init__.py
"""E2E journey tests for the vertical slice."""


# tests/e2e/test_journeys.py
"""E2E journey tests verifying full user flows."""

from unittest.mock import AsyncMock, MagicMock

import pytest
from fastapi.testclient import TestClient

from app.api.deps import (
    get_bedrock_service,
    get_issue_classifier,
    get_session_service,
    get_session_store,
)
from app.main import app
from app.schemas.classification import ClassificationResult
from app.services.bedrock import BedrockClassifier
from app.services.issue_classifier import IssueClassifier


@pytest.fixture
def mock_bedrock_classifier() -> MagicMock:
    """Mock BedrockClassifier for predictable classification."""
    mock = MagicMock(spec=BedrockClassifier)
    mock.classify = AsyncMock(
        return_value=ClassificationResult(
            issue_type="space_access",
            confidence=0.85,
            extracted_entities={"space_name": "Space A"},
            tool="confluence",
        )
    )
    return mock


@pytest.fixture
def client(mock_bedrock_classifier: MagicMock) -> TestClient:
    """Test client with mocked Bedrock."""
    # Override Bedrock to use mock
    app.dependency_overrides[get_bedrock_service] = lambda: mock_bedrock_classifier

    with TestClient(app) as client:
        yield client

    # Clear overrides
    app.dependency_overrides.clear()


class TestMariaJourney:
    """Maria's journey: clear intent, auto-resolved."""

    def test_full_journey(self, client: TestClient, mock_bedrock_classifier: MagicMock):
        """Test complete flow: start -> tool -> describe -> flow step."""
        # Step 1: Start session
        response = client.post("/api/session/start")
        assert response.status_code == 200
        data = response.json()
        session_id = data["sessionId"]
        assert data["input"]["id"] == "tool_selection"
        assert data["complete"] is False

        # Step 2: Select Confluence
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "confluence"},
        )
        assert response.status_code == 200
        data = response.json()
        assert data["input"]["id"] == "issue_description"
        assert "Confluence" in data["message"]

        # Step 3: Describe issue
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "I cannot access Space A"},
        )
        assert response.status_code == 200
        # Verify classification was called
        mock_bedrock_classifier.classify.assert_called()


class TestDavidJourney:
    """David's journey: ambiguous, needs clarification."""

    def test_not_sure_journey(self, client: TestClient, mock_bedrock_classifier: MagicMock):
        """Test flow with 'not_sure' tool selection."""
        # Configure mock for not_sure classification
        mock_bedrock_classifier.classify = AsyncMock(
            return_value=ClassificationResult(
                issue_type="general",
                confidence=0.50,
                tool="confluence",
                needs_clarification=True,
                clarifying_question="Is this about Confluence?",
            )
        )

        # Step 1: Start session
        response = client.post("/api/session/start")
        assert response.status_code == 200
        session_id = response.json()["sessionId"]

        # Step 2: Select "Not sure"
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "not_sure"},
        )
        assert response.status_code == 200
        data = response.json()
        assert data["input"]["id"] == "issue_description"

        # Step 3: Describe vague issue
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "Something is broken"},
        )
        assert response.status_code == 200


class TestSessionStart:
    """Tests for session start endpoint."""

    def test_start_returns_tool_selection(self, client: TestClient):
        """Session start returns tool selection input."""
        response = client.post("/api/session/start")
        assert response.status_code == 200
        data = response.json()

        assert "sessionId" in data
        assert data["input"]["id"] == "tool_selection"
        assert data["input"]["type"] == "radio"
        assert len(data["input"]["options"]) >= 4
        assert data["complete"] is False

    def test_start_with_tool_skips_selection(self, client: TestClient):
        """Session start with tool skips to describe issue."""
        response = client.post("/api/session/start", json={"tool": "confluence"})
        assert response.status_code == 200
        data = response.json()

        assert data["input"]["id"] == "issue_description"


class TestSessionRespond:
    """Tests for session respond endpoint."""

    def test_tool_selection_response(self, client: TestClient):
        """Tool selection transitions to describe issue."""
        # Start session
        start_response = client.post("/api/session/start")
        session_id = start_response.json()["sessionId"]

        # Select tool
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "confluence"},
        )
        assert response.status_code == 200
        data = response.json()

        assert data["input"]["id"] == "issue_description"
        assert "Confluence" in data["message"]

    def test_minimum_input_validation(self, client: TestClient):
        """Validates minimum input length for descriptions."""
        # Start and select tool
        start_response = client.post("/api/session/start")
        session_id = start_response.json()["sessionId"]

        client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "confluence"},
        )

        # Try short input
        response = client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "short"},
        )
        assert response.status_code == 422
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative
3. **External imports:** Always absolute
4. **Test organization:** Use classes to group related tests

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] test(e2e): add journey tests for vertical slice
```

### Important Notes

1. **Mock Bedrock** - Use dependency override for predictable classification
2. **Test isolation** - Each test should be independent
3. **Focus on integration** - Test the full request/response cycle
4. **Verify contracts** - Ensure API responses match schemas

### Dependencies

- Story 2a.11 (Wire Session) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.12]
- [Source: app/api/routes/session.py]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Created tests/e2e/__init__.py and tests/e2e/test_journeys.py
- Implemented 14 E2E journey tests covering Maria and David personas
- Updated app/api/routes/session.py to wire /respond to SessionService
- Session routes now call AI classification and flow engine
- Updated tests/api/routes/test_session_respond.py to mock Bedrock
- All 488 tests pass, linter passes

### File List

- tests/e2e/__init__.py (NEW)
- tests/e2e/test_journeys.py (NEW)
- app/api/routes/session.py (MODIFIED - wired to SessionService)
- tests/api/routes/test_session_respond.py (MODIFIED - added Bedrock mock)

