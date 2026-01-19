# Story 2a.3: Mock Confluence Adapter

Status: review

---

## Story

As a **developer**,
I want **a mock Confluence API client**,
So that **I can test without real API access**.

---

## Acceptance Criteria

### AC1: ConfluenceClient Exists in Services

**Given** `app/services/tools/confluence.py` exists
**When** I examine it
**Then** it contains a `ConfluenceClient` class with async methods

### AC2: Mock Client Activated by Config

**Given** `use_mock_services` is True in config
**When** the ConfluenceClient is instantiated
**Then** MockConfluenceClient behavior is used instead of real API calls

### AC3: Get Spaces Returns Generic Data

**Given** I call `client.get_spaces()`
**When** using mock client
**Then** it returns generic spaces:
```json
[
  {"key": "SPACE_A", "name": "Space A"},
  {"key": "SPACE_B", "name": "Space B"},
  {"key": "SPACE_C", "name": "Space C"}
]
```

### AC4: Check User Access Returns Configurable Result

**Given** I call `client.check_user_access(space_key, user_email)`
**When** using mock client
**Then** it returns configurable result (pass/fail based on test scenario)

### AC5: Grant Access Logs and Returns Success

**Given** I call `client.grant_access(space_key, user_email)`
**When** using mock client
**Then** it logs the action and returns success

### AC6: CamelCase Response Serialization

**Given** any response from ConfluenceClient
**When** serialized to JSON for API response
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [x] **Task 1: Create base tool client interface** (AC: #1)
  - [x] 1.1 Create `app/services/tools/__init__.py` if not exists
  - [x] 1.2 Create `app/services/tools/base.py` with `BaseToolClient` abstract class
  - [x] 1.3 Define common async patterns: `_make_request()`, error handling
  - [x] 1.4 Include httpx.AsyncClient setup with timeout from settings

- [x] **Task 2: Define Confluence schemas** (AC: #3, #4, #6)
  - [x] 2.1 Create `app/schemas/confluence.py`
  - [x] 2.2 Define `ConfluenceSpace` model inheriting from CamelModel: `key: str`, `name: str`
  - [x] 2.3 Define `SpacesResponse` model: `spaces: list[ConfluenceSpace]`
  - [x] 2.4 Define `AccessCheckResult` model: `has_access: bool`, `current_permission: str | None`
  - [x] 2.5 Define `GrantAccessResult` model: `success: bool`, `message: str`

- [x] **Task 3: Implement ConfluenceClient** (AC: #1, #2)
  - [x] 3.1 Create `app/services/tools/confluence.py`
  - [x] 3.2 Define `ConfluenceClient` class inheriting from `BaseToolClient`
  - [x] 3.3 Implement `async def get_spaces() -> list[ConfluenceSpace]`
  - [x] 3.4 Implement `async def check_user_access(space_key: str, user_email: str) -> AccessCheckResult`
  - [x] 3.5 Implement `async def grant_access(space_key: str, user_email: str, permission: str = "view") -> GrantAccessResult`
  - [x] 3.6 Check `settings.use_mock_services` to route to mock behavior

- [x] **Task 4: Implement MockConfluenceClient behavior** (AC: #2, #3, #4, #5)
  - [x] 4.1 Create mock data constants in `confluence.py` or separate `_mock_data.py`
  - [x] 4.2 Implement `_mock_get_spaces()` returning MOCK_SPACES list
  - [x] 4.3 Implement `_mock_check_user_access()` with configurable scenario support
  - [x] 4.4 Implement `_mock_grant_access()` that logs via structlog and returns success
  - [x] 4.5 Add scenario configuration via class-level or injection (for test flexibility)

- [x] **Task 5: Add config setting** (AC: #2)
  - [x] 5.1 Add `use_mock_services: bool = True` to `app/core/config.py` Settings if not exists
  - [x] 5.2 Verify it loads from environment variable `USE_MOCK_SERVICES`

- [x] **Task 6: Register dependency injection** (AC: #1)
  - [x] 6.1 Add `get_confluence_client()` to `app/api/deps.py`
  - [x] 6.2 Use `@lru_cache` for singleton pattern
  - [x] 6.3 Inject Settings via Depends or direct import

- [x] **Task 7: Update exports** (AC: all)
  - [x] 7.1 Update `app/services/__init__.py` with ConfluenceClient export
  - [x] 7.2 Update `app/services/tools/__init__.py` with exports

- [x] **Task 8: Write unit tests** (AC: #3, #4, #5)
  - [x] 8.1 Create `tests/services/tools/__init__.py`
  - [x] 8.2 Create `tests/services/tools/test_confluence.py`
  - [x] 8.3 Test `get_spaces()` returns expected mock data
  - [x] 8.4 Test `check_user_access()` with pass scenario
  - [x] 8.5 Test `check_user_access()` with fail scenario
  - [x] 8.6 Test `grant_access()` returns success and logs action
  - [x] 8.7 Test response models serialize to camelCase

- [x] **Task 9: Verify integration** (AC: all)
  - [x] 9.1 Verify deps.py integration works
  - [x] 9.2 Run full test suite to ensure no regressions
  - [x] 9.3 Verify ruff linter passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.2)

From Story 2a.2 Issue Classification:

**Infrastructure already in place:**
- `app/services/bedrock.py` - BedrockClassifier
- `app/services/issue_classifier.py` - IssueClassifier wrapping Bedrock
- `app/services/prompts.py` - Prompt builder functions
- `app/core/issue_types.py` - CONFLUENCE_ISSUE_TYPES definition
- `app/schemas/classification.py` - ClassificationResult
- `app/api/deps.py` - DI factories with @lru_cache
- 335 tests passing

**Recent commits in backend:**
```
5e3a4e8 [TOOLS-377] feat(classification): add tool-scoped issue classification service
f5dc34f [TOOLS-377] feat(bedrock): add BedrockClassifier service for AI classification
0289bb7 [TOOLS-377] feat(schemas): add ClassificationResult schema for AI responses
```

**Pattern established for services:**
```python
# Service with mock support pattern (inspired by bedrock.py)
class ConfluenceClient:
    def __init__(self, settings: Settings) -> None:
        self._settings = settings
        self._use_mock = settings.use_mock_services

    async def get_spaces(self) -> list[ConfluenceSpace]:
        if self._use_mock:
            return self._mock_get_spaces()
        return await self._real_get_spaces()
```

### Architecture Requirements

From Architecture document:

**Mock-First Strategy:**
```
All tool APIs and ServiceNow use mocks with generic data. Real Bedrock for AI classification.
`use_mock_services` config toggle for future real API integration.
```

**Tool Adapters Location:**
```
app/services/tools/
├── __init__.py
├── base.py           # BaseToolClient (httpx async)
├── jira.py
├── confluence.py     # THIS STORY
├── miro.py
└── align.py
```

**Async HTTP Pattern:**
```python
# From Architecture - httpx async client
import httpx

class BaseToolClient:
    def __init__(self, base_url: str, timeout: int = 6) -> None:
        self._client = httpx.AsyncClient(
            base_url=base_url,
            timeout=timeout,
        )
```

### ConfluenceClient Interface

**Recommended implementation:**
```python
# app/services/tools/confluence.py
from typing import Any

import structlog

from ...core.config import settings
from ...schemas.confluence import (
    AccessCheckResult,
    ConfluenceSpace,
    GrantAccessResult,
)

logger = structlog.get_logger()

# Mock data
MOCK_SPACES = [
    ConfluenceSpace(key="SPACE_A", name="Space A"),
    ConfluenceSpace(key="SPACE_B", name="Space B"),
    ConfluenceSpace(key="SPACE_C", name="Space C"),
]


class ConfluenceClient:
    """Confluence API client with mock support."""

    def __init__(self, use_mock: bool | None = None) -> None:
        """Initialize client.

        Args:
            use_mock: Override mock setting (defaults to settings.use_mock_services)
        """
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services
        # Mock scenario configuration for testing
        self._mock_access_results: dict[str, bool] = {}

    def configure_mock_access(self, space_key: str, has_access: bool) -> None:
        """Configure mock access check result for testing.

        Args:
            space_key: Space key to configure
            has_access: Whether user should have access
        """
        self._mock_access_results[space_key] = has_access

    async def get_spaces(self) -> list[ConfluenceSpace]:
        """Get all Confluence spaces.

        Returns:
            List of ConfluenceSpace objects
        """
        if self._use_mock:
            logger.info("confluence_get_spaces_mock")
            return MOCK_SPACES

        # Real implementation placeholder
        raise NotImplementedError("Real Confluence API not implemented")

    async def check_user_access(
        self,
        space_key: str,
        user_email: str,
    ) -> AccessCheckResult:
        """Check if user has access to a space.

        Args:
            space_key: Confluence space key
            user_email: User's email address

        Returns:
            AccessCheckResult with access status
        """
        if self._use_mock:
            # Use configured result or default to True
            has_access = self._mock_access_results.get(space_key, True)
            logger.info(
                "confluence_check_access_mock",
                space_key=space_key,
                user_email=user_email,
                has_access=has_access,
            )
            return AccessCheckResult(
                has_access=has_access,
                current_permission="view" if has_access else None,
            )

        raise NotImplementedError("Real Confluence API not implemented")

    async def grant_access(
        self,
        space_key: str,
        user_email: str,
        permission: str = "view",
    ) -> GrantAccessResult:
        """Grant user access to a space.

        Args:
            space_key: Confluence space key
            user_email: User's email address
            permission: Permission level to grant

        Returns:
            GrantAccessResult with operation status
        """
        if self._use_mock:
            logger.info(
                "confluence_grant_access_mock",
                space_key=space_key,
                user_email=user_email,
                permission=permission,
            )
            return GrantAccessResult(
                success=True,
                message=f"Granted {permission} access to {space_key} for {user_email}",
            )

        raise NotImplementedError("Real Confluence API not implemented")
```

### Confluence Schemas

```python
# app/schemas/confluence.py
from ..base import CamelModel


class ConfluenceSpace(CamelModel):
    """Confluence space representation."""

    key: str
    name: str


class SpacesResponse(CamelModel):
    """Response containing list of spaces."""

    spaces: list[ConfluenceSpace]


class AccessCheckResult(CamelModel):
    """Result of checking user access to a space."""

    has_access: bool
    current_permission: str | None = None


class GrantAccessResult(CamelModel):
    """Result of granting user access to a space."""

    success: bool
    message: str
```

### Dependency Injection Pattern

```python
# app/api/deps.py (add to existing)
from functools import lru_cache

from ..services.tools.confluence import ConfluenceClient


@lru_cache
def get_confluence_client() -> ConfluenceClient:
    """Get ConfluenceClient instance (cached singleton)."""
    return ConfluenceClient()
```

### Testing Patterns

```python
# tests/services/tools/test_confluence.py
import pytest

from app.services.tools.confluence import ConfluenceClient, MOCK_SPACES
from app.schemas.confluence import AccessCheckResult, GrantAccessResult


class TestConfluenceClient:
    """Tests for ConfluenceClient service."""

    @pytest.fixture
    def client(self) -> ConfluenceClient:
        """Create client with mock enabled."""
        return ConfluenceClient(use_mock=True)

    async def test_get_spaces_returns_mock_data(self, client: ConfluenceClient):
        """get_spaces returns expected mock spaces."""
        spaces = await client.get_spaces()

        assert len(spaces) == 3
        assert spaces[0].key == "SPACE_A"
        assert spaces[0].name == "Space A"

    async def test_check_user_access_default_true(self, client: ConfluenceClient):
        """check_user_access returns True by default."""
        result = await client.check_user_access("SPACE_A", "user@example.com")

        assert result.has_access is True
        assert result.current_permission == "view"

    async def test_check_user_access_configured_false(self, client: ConfluenceClient):
        """check_user_access respects configured scenario."""
        client.configure_mock_access("SPACE_A", has_access=False)

        result = await client.check_user_access("SPACE_A", "user@example.com")

        assert result.has_access is False
        assert result.current_permission is None

    async def test_grant_access_returns_success(self, client: ConfluenceClient):
        """grant_access returns success and logs."""
        result = await client.grant_access("SPACE_A", "user@example.com", "edit")

        assert result.success is True
        assert "SPACE_A" in result.message
        assert "user@example.com" in result.message

    def test_response_serializes_to_camelcase(self):
        """Response models serialize to camelCase."""
        result = AccessCheckResult(has_access=True, current_permission="view")
        json_data = result.model_dump(by_alias=True)

        assert "hasAccess" in json_data
        assert "currentPermission" in json_data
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
class SpacesResponse(BaseModel):  # Should inherit CamelModel
    space_key: str

# BAD: Absolute imports within app/
from app.core.config import settings  # Use: from ...core.config import settings

# BAD: Optional instead of union
from typing import Optional
def get() -> Optional[str]:  # Use: str | None

# BAD: async for pure logic
async def _get_mock_spaces():  # No await = don't use async

# BAD: Global client instances
confluence_client = ConfluenceClient()  # Use Depends() instead
```

### Project Structure After Implementation

```
app/
├── api/
│   ├── deps.py               # UPDATED: Added get_confluence_client
│   └── routes/
│       └── session.py
├── core/
│   ├── config.py             # VERIFY: use_mock_services exists
│   ├── exceptions.py
│   ├── issue_types.py
│   └── logging.py
├── schemas/
│   ├── base.py
│   ├── classification.py
│   ├── confluence.py         # NEW: Confluence schemas
│   └── session.py
├── services/
│   ├── __init__.py           # UPDATED: Added ConfluenceClient export
│   ├── bedrock.py
│   ├── issue_classifier.py
│   ├── prompts.py
│   └── tools/
│       ├── __init__.py       # NEW: Tool exports
│       ├── base.py           # NEW: BaseToolClient (optional)
│       └── confluence.py     # NEW: ConfluenceClient
└── main.py

tests/
├── services/
│   ├── test_bedrock.py
│   ├── test_issue_classifier.py
│   ├── test_prompts.py
│   └── tools/
│       ├── __init__.py       # NEW
│       └── test_confluence.py  # NEW
```

### Dependencies

No new dependencies required - uses existing httpx and structlog.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(confluence): add mock Confluence API client
```

### Important Notes

1. **This story builds on 2a.2** - Issue classifier now has Confluence issue types
2. **Mock-first approach** - Real API implementation deferred (NotImplementedError)
3. **Configurable scenarios** - `configure_mock_access()` method enables flexible test scenarios
4. **Used by Story 2a.4** - Confluence Options Endpoint will depend on this client
5. **Used by Story 2a.7** - Confluence Space Access Flow will use this for diagnostics

### Mock Scenario Examples

| Test Scenario | Configuration |
|---------------|---------------|
| User has access | `configure_mock_access("SPACE_A", True)` or default |
| User lacks access | `configure_mock_access("SPACE_A", False)` |
| Auto-fix success | Default - `grant_access()` always returns success in mock |

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Mock-First Strategy]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.3]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-2-issue-classification-tool-scoped.md]

---

## Dev Agent Record

### Agent Model Used

claude-opus-4-5-20251101 (Amelia - Developer Agent)

### Debug Log References

### Completion Notes List

- **Task 1**: Created BaseToolClient in `app/services/tools/base.py` with httpx.AsyncClient setup. Timeout defaults to `settings.api_timeout_seconds`. 7 tests.
- **Task 2**: Created Confluence schemas in `app/schemas/confluence.py`: ConfluenceSpace, SpacesResponse, AccessCheckResult, GrantAccessResult. All inherit CamelModel. 8 tests.
- **Task 3-4**: Implemented ConfluenceClient in `app/services/tools/confluence.py` with mock behavior. Methods: get_spaces(), check_user_access(), grant_access(). Uses settings.use_mock_services for mock/real routing. Configurable mock scenarios via configure_mock_access(). 16 tests.
- **Task 5**: Verified use_mock_services already exists in config.py and loads from USE_MOCK_SERVICES env var.
- **Task 6**: Added get_confluence_client() to deps.py with @lru_cache singleton pattern. 3 tests.
- **Task 7**: Updated exports in app/services/__init__.py and app/services/tools/__init__.py.
- **Task 8**: All unit tests written via red-green-refactor cycle (total: 34 new tests).
- **Task 9**: Full test suite passes (369 tests), ruff linter passes.

### File List

- app/services/tools/base.py (NEW)
- app/services/tools/confluence.py (NEW)
- app/services/tools/__init__.py (MODIFIED)
- app/schemas/confluence.py (NEW)
- app/services/__init__.py (MODIFIED)
- app/api/deps.py (MODIFIED)
- tests/services/tools/test_base.py (NEW)
- tests/services/tools/test_confluence.py (NEW)
- tests/schemas/test_confluence.py (NEW)
- tests/api/test_deps.py (MODIFIED)
