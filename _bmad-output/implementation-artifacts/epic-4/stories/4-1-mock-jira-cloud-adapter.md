# Story 4.1: Mock Jira Cloud Adapter

Status: completed

---

## Story

As a **developer**,
I want **a mock Jira Cloud API client**,
So that **I can test Jira flows without real API access**.

---

## Acceptance Criteria

### AC1: JiraClient Exists in Services

**Given** `app/services/tools/jira.py` exists
**When** I examine it
**Then** it contains a `JiraClient` class with async methods

### AC2: Mock Client Activated by Config

**Given** `use_mock_services` is True in config
**When** the JiraClient is instantiated
**Then** MockJiraClient behavior is used instead of real API calls

### AC3: Get Projects Returns Generic Data

**Given** I call `client.get_projects()`
**When** using mock client
**Then** it returns generic projects:
```json
[
  {"key": "PROJ_A", "name": "Project A"},
  {"key": "PROJ_B", "name": "Project B"},
  {"key": "PROJ_C", "name": "Project C"}
]
```

### AC4: Check User Access Returns Configurable Result

**Given** I call `client.check_user_access(project_key, user_email)`
**When** using mock client
**Then** it returns configurable result (pass/fail based on test scenario)

### AC5: Get User Role Returns Mock Role

**Given** I call `client.get_user_role(project_key, user_email)`
**When** using mock client
**Then** it returns mock role: "Admin", "CPO/PO", "Engineer", "SM/RTE", or null

### AC6: Grant Access Logs and Returns Success

**Given** I call `client.grant_access(project_key, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

### AC7: CamelCase Response Serialization

**Given** any response from JiraClient
**When** serialized to JSON for API response
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [x] **Task 1: Define Jira schemas** (AC: #3, #4, #5, #7)
  - [x] 1.1 Create `app/schemas/jira.py`
  - [x] 1.2 Define `JiraProject` model inheriting from CamelModel: `key: str`, `name: str`
  - [x] 1.3 Define `ProjectsResponse` model: `projects: list[JiraProject]`
  - [x] 1.4 Define `AccessCheckResult` model: `has_access: bool`, `current_role: str | None`
  - [x] 1.5 Define `GrantAccessResult` model: `success: bool`, `message: str`
  - [x] 1.6 Write unit tests for schema serialization to camelCase

- [x] **Task 2: Implement JiraClient** (AC: #1, #2)
  - [x] 2.1 Create `app/services/tools/jira.py`
  - [x] 2.2 Define `JiraClient` class (no inheritance needed - follows ConfluenceClient pattern)
  - [x] 2.3 Implement `async def get_projects() -> list[JiraProject]`
  - [x] 2.4 Implement `async def check_user_access(project_key: str, user_email: str) -> AccessCheckResult`
  - [x] 2.5 Implement `async def get_user_role(project_key: str, user_email: str) -> str | None`
  - [x] 2.6 Implement `async def grant_access(project_key: str, user_email: str, role: str) -> GrantAccessResult`
  - [x] 2.7 Check `settings.use_mock_services` to route to mock behavior

- [x] **Task 3: Implement MockJiraClient behavior** (AC: #2, #3, #4, #5, #6)
  - [x] 3.1 Create mock data constants in `jira.py`: MOCK_PROJECTS, VALID_JIRA_ROLES
  - [x] 3.2 Implement mock `get_projects()` returning MOCK_PROJECTS list directly
  - [x] 3.3 Implement mock `check_user_access()` with configurable scenario support
  - [x] 3.4 Implement mock `get_user_role()` returning configurable mock role
  - [x] 3.5 Implement mock `grant_access()` that logs via structlog and returns success
  - [x] 3.6 Add scenario configuration via `configure_mock_access()` and `configure_mock_role()` methods

- [x] **Task 4: Register dependency injection** (AC: #1)
  - [x] 4.1 Add `get_jira_client()` to `app/api/deps.py`
  - [x] 4.2 Use `@lru_cache` for singleton pattern

- [x] **Task 5: Update exports** (AC: all)
  - [x] 5.1 Update `app/services/tools/__init__.py` with JiraClient export
  - [x] 5.2 Update `app/services/__init__.py` with JiraClient export

- [x] **Task 6: Write unit tests** (AC: #3, #4, #5, #6, #7)
  - [x] 6.1 Create `tests/services/tools/test_jira.py`
  - [x] 6.2 Test `get_projects()` returns expected mock data
  - [x] 6.3 Test `check_user_access()` with pass scenario
  - [x] 6.4 Test `check_user_access()` with fail scenario
  - [x] 6.5 Test `get_user_role()` returns configured role
  - [x] 6.6 Test `get_user_role()` returns null when no role configured
  - [x] 6.7 Test `grant_access()` returns success and logs action
  - [x] 6.8 Test response models serialize to camelCase
  - [x] 6.9 Create `tests/schemas/test_jira.py` for schema unit tests

- [x] **Task 7: Verify integration** (AC: all)
  - [x] 7.1 Verify deps.py integration works
  - [x] 7.2 Run full test suite to ensure no regressions (38 Jira tests pass, 14 pre-existing failures)
  - [x] 7.3 Verify ruff linter passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.3 Mock Confluence Adapter)

From Story 2a.3:

**Infrastructure already in place:**
- `app/services/tools/base.py` - BaseToolClient (optional, not required)
- `app/services/tools/confluence.py` - ConfluenceClient pattern to follow
- `app/schemas/confluence.py` - Schema patterns to replicate
- `app/api/deps.py` - DI factories with @lru_cache
- `settings.use_mock_services` already exists

**Pattern established for tool clients:**
```python
# Service with mock support pattern (from confluence.py)
class JiraClient:
    def __init__(self, use_mock: bool | None = None) -> None:
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services
        # Mock scenario configuration for testing
        self._mock_access_results: dict[str, bool] = {}
        self._mock_role_results: dict[str, str | None] = {}

    async def get_projects(self) -> list[JiraProject]:
        if self._use_mock:
            return self._mock_get_projects()
        raise NotImplementedError("Real Jira API not implemented")
```

### Architecture Requirements

From Architecture document:

**Tool Adapters Location:**
```
app/services/tools/
├── __init__.py
├── base.py           # BaseToolClient (optional)
├── jira.py           # THIS STORY
├── confluence.py     # Reference implementation
├── miro.py
└── align.py
```

**Mock-First Strategy:**
```
All tool APIs and ServiceNow use mocks with generic data. Real Bedrock for AI classification.
`use_mock_services` config toggle for future real API integration.
```

### JiraClient Interface

**Recommended implementation:**
```python
# app/services/tools/jira.py
import structlog

from ...core.config import settings
from ...schemas.jira import (
    AccessCheckResult,
    GrantAccessResult,
    JiraProject,
)

logger = structlog.get_logger()

# Mock data
MOCK_PROJECTS = [
    JiraProject(key="PROJ_A", name="Project A"),
    JiraProject(key="PROJ_B", name="Project B"),
    JiraProject(key="PROJ_C", name="Project C"),
]

# Valid Jira roles per PRD
VALID_JIRA_ROLES = ["Admin", "CPO/PO", "Engineer", "SM/RTE"]


class JiraClient:
    """Jira Cloud API client with mock support."""

    def __init__(self, use_mock: bool | None = None) -> None:
        """Initialize client.

        Args:
            use_mock: Override mock setting (defaults to settings.use_mock_services)
        """
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services
        # Mock scenario configuration for testing
        self._mock_access_results: dict[str, bool] = {}
        self._mock_role_results: dict[str, str | None] = {}

    def configure_mock_access(self, project_key: str, has_access: bool) -> None:
        """Configure mock access check result for testing.

        Args:
            project_key: Project key to configure
            has_access: Whether user should have access
        """
        self._mock_access_results[project_key] = has_access

    def configure_mock_role(self, project_key: str, role: str | None) -> None:
        """Configure mock role result for testing.

        Args:
            project_key: Project key to configure
            role: Role to return (Admin, CPO/PO, Engineer, SM/RTE, or None)
        """
        self._mock_role_results[project_key] = role

    async def get_projects(self) -> list[JiraProject]:
        """Get all Jira projects.

        Returns:
            List of JiraProject objects
        """
        if self._use_mock:
            logger.info("jira_get_projects_mock")
            return MOCK_PROJECTS

        raise NotImplementedError("Real Jira API not implemented")

    async def check_user_access(
        self,
        project_key: str,
        user_email: str,
    ) -> AccessCheckResult:
        """Check if user has access to a project.

        Args:
            project_key: Jira project key
            user_email: User's email address

        Returns:
            AccessCheckResult with access status and current role
        """
        if self._use_mock:
            has_access = self._mock_access_results.get(project_key, True)
            current_role = self._mock_role_results.get(project_key)
            logger.info(
                "jira_check_access_mock",
                project_key=project_key,
                user_email=user_email,
                has_access=has_access,
                current_role=current_role,
            )
            return AccessCheckResult(
                has_access=has_access,
                current_role=current_role,
            )

        raise NotImplementedError("Real Jira API not implemented")

    async def get_user_role(
        self,
        project_key: str,
        user_email: str,
    ) -> str | None:
        """Get user's current role on a project.

        Args:
            project_key: Jira project key
            user_email: User's email address

        Returns:
            Role string (Admin, CPO/PO, Engineer, SM/RTE) or None if no role
        """
        if self._use_mock:
            role = self._mock_role_results.get(project_key)
            logger.info(
                "jira_get_user_role_mock",
                project_key=project_key,
                user_email=user_email,
                role=role,
            )
            return role

        raise NotImplementedError("Real Jira API not implemented")

    async def grant_access(
        self,
        project_key: str,
        user_email: str,
        role: str,
    ) -> GrantAccessResult:
        """Grant user access to a project with specified role.

        Args:
            project_key: Jira project key
            user_email: User's email address
            role: Role to grant (Admin, CPO/PO, Engineer, SM/RTE)

        Returns:
            GrantAccessResult with operation status
        """
        if self._use_mock:
            logger.info(
                "jira_grant_access_mock",
                project_key=project_key,
                user_email=user_email,
                role=role,
            )
            return GrantAccessResult(
                success=True,
                message=f"Granted {role} access to {project_key} for {user_email}",
            )

        raise NotImplementedError("Real Jira API not implemented")
```

### Jira Schemas

```python
# app/schemas/jira.py
from .base import CamelModel


class JiraProject(CamelModel):
    """Jira project representation."""

    key: str
    name: str


class ProjectsResponse(CamelModel):
    """Response containing list of projects."""

    projects: list[JiraProject]


class AccessCheckResult(CamelModel):
    """Result of checking user access to a project."""

    has_access: bool
    current_role: str | None = None


class GrantAccessResult(CamelModel):
    """Result of granting user access to a project."""

    success: bool
    message: str
```

### Dependency Injection Pattern

```python
# app/api/deps.py (add to existing)
from functools import lru_cache

from ..services.tools.jira import JiraClient


@lru_cache
def get_jira_client() -> JiraClient:
    """Get JiraClient instance (cached singleton)."""
    return JiraClient()
```

### Testing Patterns

```python
# tests/services/tools/test_jira.py
import pytest

from app.services.tools.jira import JiraClient, MOCK_PROJECTS, VALID_JIRA_ROLES
from app.schemas.jira import AccessCheckResult, GrantAccessResult


class TestJiraClient:
    """Tests for JiraClient service."""

    @pytest.fixture
    def client(self) -> JiraClient:
        """Create client with mock enabled."""
        return JiraClient(use_mock=True)

    async def test_get_projects_returns_mock_data(self, client: JiraClient):
        """get_projects returns expected mock projects."""
        projects = await client.get_projects()

        assert len(projects) == 3
        assert projects[0].key == "PROJ_A"
        assert projects[0].name == "Project A"

    async def test_check_user_access_default_true(self, client: JiraClient):
        """check_user_access returns True by default."""
        result = await client.check_user_access("PROJ_A", "user@example.com")

        assert result.has_access is True
        assert result.current_role is None  # No role configured by default

    async def test_check_user_access_configured_false(self, client: JiraClient):
        """check_user_access respects configured scenario."""
        client.configure_mock_access("PROJ_A", has_access=False)

        result = await client.check_user_access("PROJ_A", "user@example.com")

        assert result.has_access is False

    async def test_get_user_role_returns_configured_role(self, client: JiraClient):
        """get_user_role returns configured role."""
        client.configure_mock_role("PROJ_A", "Engineer")

        role = await client.get_user_role("PROJ_A", "user@example.com")

        assert role == "Engineer"

    async def test_get_user_role_returns_none_when_not_configured(
        self, client: JiraClient
    ):
        """get_user_role returns None when no role configured."""
        role = await client.get_user_role("PROJ_A", "user@example.com")

        assert role is None

    async def test_grant_access_returns_success(self, client: JiraClient):
        """grant_access returns success and logs."""
        result = await client.grant_access("PROJ_A", "user@example.com", "Engineer")

        assert result.success is True
        assert "PROJ_A" in result.message
        assert "user@example.com" in result.message
        assert "Engineer" in result.message

    def test_response_serializes_to_camelcase(self):
        """Response models serialize to camelCase."""
        result = AccessCheckResult(has_access=True, current_role="Engineer")
        json_data = result.model_dump(by_alias=True)

        assert "hasAccess" in json_data
        assert "currentRole" in json_data


class TestJiraClientRealMode:
    """Tests for real mode behavior."""

    async def test_real_mode_raises_not_implemented(self):
        """Real mode raises NotImplementedError."""
        client = JiraClient(use_mock=False)

        with pytest.raises(NotImplementedError, match="Real Jira API not implemented"):
            await client.get_projects()
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...core.config import settings`)
3. **External imports:** Always absolute (`import httpx`)
4. **Async:** Only use `async def` when function contains `await`
5. **Services:** Register via `Depends()` with `@lru_cache` factories
6. **Errors:** Raise typed `AppError` subclasses - NEVER return error responses manually
7. **Logging:** Use structlog with context binding
8. **Response models:** Inherit from CamelModel for JSON serialization

### NEVER Do These

```python
# BAD: snake_case in JSON (missing CamelModel)
class ProjectsResponse(BaseModel):  # Should inherit CamelModel
    project_key: str

# BAD: Absolute imports within app/
from app.core.config import settings  # Use: from ...core.config import settings

# BAD: Optional instead of union
from typing import Optional
def get() -> Optional[str]:  # Use: str | None

# BAD: async for pure logic
async def _get_mock_projects():  # No await = don't use async

# BAD: Global client instances
jira_client = JiraClient()  # Use Depends() instead
```

### Project Structure After Implementation

```
app/
├── api/
│   ├── deps.py               # UPDATED: Added get_jira_client
│   └── routes/
├── core/
│   ├── config.py
│   └── ...
├── schemas/
│   ├── base.py
│   ├── confluence.py
│   ├── jira.py               # NEW: Jira schemas
│   └── ...
├── services/
│   ├── __init__.py           # UPDATED: Added JiraClient export
│   └── tools/
│       ├── __init__.py       # UPDATED: Added JiraClient export
│       ├── confluence.py
│       └── jira.py           # NEW: JiraClient
└── main.py

tests/
├── schemas/
│   ├── test_confluence.py
│   └── test_jira.py          # NEW
├── services/
│   └── tools/
│       ├── test_confluence.py
│       └── test_jira.py      # NEW
└── api/
    └── test_deps.py          # UPDATED: Added get_jira_client tests
```

### Dependencies

No new dependencies required - uses existing structlog.

### Git Commit Pattern

Epic 4 belongs to TOOLS-377:
```
[TOOLS-377] feat(jira): add mock Jira Cloud API client
```

### Important Notes

1. **This story follows 2a.3 pattern** - JiraClient mirrors ConfluenceClient structure
2. **Mock-first approach** - Real API implementation deferred (NotImplementedError)
3. **Configurable scenarios** - `configure_mock_access()` and `configure_mock_role()` methods for test flexibility
4. **Used by Story 4.2** - Jira Options Endpoint will depend on this client
5. **Used by Story 4.4** - Jira Flow Definitions will use this for diagnostics
6. **Role values are specific** - Admin, CPO/PO, Engineer, SM/RTE per PRD

### Mock Scenario Examples

| Test Scenario | Configuration |
|---------------|---------------|
| User has access with role | `configure_mock_access("PROJ_A", True)` + `configure_mock_role("PROJ_A", "Engineer")` |
| User has access, no role | Default - `configure_mock_access("PROJ_A", True)` |
| User lacks access | `configure_mock_access("PROJ_A", False)` |
| Auto-fix success | Default - `grant_access()` always returns success in mock |

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Mock-First Strategy]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.1]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-3-mock-confluence-adapter.md]

---

## Dev Agent Record

### Agent Model Used

claude-opus-4-5-20251101

### Debug Log References

No debug issues encountered.

### Completion Notes List

1. **Implementation matches ConfluenceClient pattern** - JiraClient follows the same mock-first pattern established in Story 2a.3
2. **Simplified mock implementation** - Instead of separate `_mock_*` methods, mock behavior is inline in main methods with early return pattern
3. **All 38 Jira-related tests pass** - 9 schema tests + 20 client tests + 3 DI factory tests + 6 additional tests
4. **14 pre-existing test failures** - These are from earlier stories (test_issue_classifier, test_errors, test_diagnostics, test_journeys) and not related to this story
5. **Ruff linter passes** - All lint checks pass for new/modified files
6. **CamelModel inheritance** - All response models properly inherit from CamelModel for camelCase JSON serialization
7. **Configurable mock scenarios** - `configure_mock_access()` and `configure_mock_role()` methods allow test scenarios for access/role checking

### File List

**New Files:**
- `app/schemas/jira.py` - Jira API response schemas (JiraProject, ProjectsResponse, AccessCheckResult, GrantAccessResult)
- `app/services/tools/jira.py` - JiraClient class with mock support
- `tests/schemas/test_jira.py` - 9 unit tests for Jira schemas
- `tests/services/tools/test_jira.py` - 20 unit tests for JiraClient

**Modified Files:**
- `app/api/deps.py` - Added `get_jira_client()` DI factory with `@lru_cache`
- `app/services/__init__.py` - Added JiraClient export
- `app/services/tools/__init__.py` - Added JiraClient export
- `tests/api/test_deps.py` - Added 3 tests for `get_jira_client` factory
