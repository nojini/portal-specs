# Story 4.7: E2E Jira Journey Verification

Status: ready-for-dev

---

## Story

As a **developer**,
I want **to verify Jira flows work end-to-end**,
So that **I'm confident the second tool integration is complete**.

---

## Acceptance Criteria

### AC1: No Jira Access Journey Works

**Given** Jira "no access" journey
**When** I run curl calls for starting session and responding with Jira access issue
**Then** response shows:
- AI classification result (no_jira_access)
- Diagnostic check result
- Resolution (auto-fix or ticket)

### AC2: Missing Project Access Journey Works

**Given** Jira "missing project access" journey
**When** I complete the flow via curl
**Then** diagnostics check current role vs expected
**And** result shows auto-fix or ticket creation

### AC3: Both Flow Types Route Correctly

**Given** both Jira flow types
**When** tested via curl
**Then** each routes correctly and produces expected output

### AC4: Integration Tests Exist

**Given** E2E test suite
**When** tests run
**Then** all Jira journey tests pass

---

## Tasks / Subtasks

- [ ] **Task 1: Create E2E test file for Jira journeys** (AC: #1, #2, #3, #4)
  - [ ] 1.1 Create `tests/api/routes/test_jira_journeys.py`
  - [ ] 1.2 Add fixture for test client

- [ ] **Task 2: Implement no_jira_access journey test** (AC: #1)
  - [ ] 2.1 Test session start
  - [ ] 2.2 Test tool selection (jira)
  - [ ] 2.3 Test problem description ("I cannot access Jira at all")
  - [ ] 2.4 Verify AI classification returns no_jira_access
  - [ ] 2.5 Verify diagnostic check runs
  - [ ] 2.6 Verify resolution path (auto-fix or ticket)

- [ ] **Task 3: Implement missing_project_access journey test** (AC: #2)
  - [ ] 3.1 Test session start
  - [ ] 3.2 Test tool selection (jira)
  - [ ] 3.3 Test problem description ("I need Engineer access to Project A")
  - [ ] 3.4 Test project selection step
  - [ ] 3.5 Test role selection step
  - [ ] 3.6 Verify diagnostic check runs
  - [ ] 3.7 Verify resolution path (auto-fix or ticket)

- [ ] **Task 4: Verify all tests pass** (AC: #4)
  - [ ] 4.1 Run pytest on new test file
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 2a.12, 4.1-4.6)

**From Story 2a.12 (E2E Journey Tests):**
- Journey tests use TestClient with async support
- Tests follow session flow: start → respond → respond → ...
- Tests verify AI classification, diagnostics, and resolution

**From Story 4.4 (Jira Flow Definitions):**
- Two flows exist: `jira_no_access` and `jira_missing_project_access`
- no_access flow: check_jira_access → auto_fix or ticket
- missing_project_access flow: select_project → select_role → check_role → auto_fix or ticket

**From Story 4.5 (Jira Diagnostics Mock):**
- JiraClient has `check_jira_access()` and `check_project_role()` methods
- Mock scenarios: "default", "no_access", "has_access", "no_fix"
- Default behavior: has_access=True, can_fix=True for check_jira_access
- Default behavior: has_role=False, can_fix=True for check_project_role

### Test Implementation

```python
# tests/api/routes/test_jira_journeys.py

"""E2E journey tests for Jira flows."""

import pytest
from httpx import AsyncClient

from app.main import app


@pytest.fixture
async def async_client():
    """Create async test client."""
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client


class TestJiraNoAccessJourney:
    """E2E tests for Jira no access journey."""

    async def test_complete_no_access_journey(self, async_client):
        """Complete no_jira_access journey from start to resolution."""
        # Step 1: Start session
        start_resp = await async_client.post("/api/session/start")
        assert start_resp.status_code == 200
        data = start_resp.json()
        session_id = data["sessionId"]

        # Step 2: Select tool (jira)
        tool_resp = await async_client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "jira"},
        )
        assert tool_resp.status_code == 200

        # Step 3: Describe problem
        problem_resp = await async_client.post(
            "/api/session/respond",
            json={
                "sessionId": session_id,
                "latestAnswer": "I cannot access Jira at all",
            },
        )
        assert problem_resp.status_code == 200
        data = problem_resp.json()

        # Verify AI classification
        # Should route to no_jira_access flow

        # Continue flow until resolution...


class TestJiraMissingProjectAccessJourney:
    """E2E tests for Jira missing project access journey."""

    async def test_complete_missing_project_access_journey(self, async_client):
        """Complete missing_project_access journey from start to resolution."""
        # Step 1: Start session
        start_resp = await async_client.post("/api/session/start")
        assert start_resp.status_code == 200
        data = start_resp.json()
        session_id = data["sessionId"]

        # Step 2: Select tool (jira)
        tool_resp = await async_client.post(
            "/api/session/respond",
            json={"sessionId": session_id, "latestAnswer": "jira"},
        )
        assert tool_resp.status_code == 200

        # Step 3: Describe problem
        problem_resp = await async_client.post(
            "/api/session/respond",
            json={
                "sessionId": session_id,
                "latestAnswer": "I need Engineer access to Project A",
            },
        )
        assert problem_resp.status_code == 200

        # Continue flow with project/role selection...
```

### Mock Bedrock Consideration

Tests should use mock Bedrock to ensure deterministic AI classification:
- Mock should return `no_jira_access` for "I cannot access Jira"
- Mock should return `missing_project_access` for "I need access to Project"

### Critical Implementation Rules

1. **Use async test client** - All session endpoints are async
2. **Follow conversation flow** - Each respond call builds on previous
3. **Verify intermediate states** - Check progress, results, and input prompts
4. **Test both happy and edge paths** - Auto-fix success and ticket creation

### Git Commit Pattern

```
[TOOLS-377] test(jira): add E2E journey tests for Jira flows
```

### Dependencies

- Story 4.1 (Mock Jira Adapter) - COMPLETED
- Story 4.2 (Jira Options Endpoint) - COMPLETED
- Story 4.3 (AI Classification for Jira) - COMPLETED
- Story 4.4 (Jira Flow Definitions) - COMPLETED
- Story 4.5 (Jira Diagnostics Mock) - COMPLETED
- Story 4.6 (Real Jira API Spike) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.7]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-12-e2e-journey-tests.md]
