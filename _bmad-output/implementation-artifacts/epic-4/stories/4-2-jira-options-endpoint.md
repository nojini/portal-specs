# Story 4.2: Jira Options Endpoint

Status: completed

---

## Story

As a **frontend developer**,
I want **an endpoint to fetch Jira projects**,
So that **I can populate dropdowns for Jira project selection**.

---

## Acceptance Criteria

### AC1: Endpoint Exists and Returns Projects

**Given** the app is running
**When** I call `GET /api/options/jira/projects`
**Then** response is 200 with:
```json
{
  "options": [
    {"value": "PROJ_A", "label": "Project A"},
    {"value": "PROJ_B", "label": "Project B"},
    {"value": "PROJ_C", "label": "Project C"}
  ]
}
```

### AC2: Response Uses CamelCase Serialization

**Given** the response is returned
**When** I examine the JSON
**Then** all field names are camelCase (per CamelModel pattern)

### AC3: Error Handling Returns 500

**Given** the Jira client fails
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response

### AC4: Optional Search Parameter Filters Results

**Given** user types in the project dropdown
**When** I call `GET /api/options/jira/projects?search=proj`
**Then** response contains only projects matching the search term (case-insensitive)

---

## Tasks / Subtasks

- [x] **Task 1: Add Jira endpoint to options router** (AC: #1, #2)
  - [x] 1.1 Import JiraClient and get_jira_client in `app/api/routes/options.py`
  - [x] 1.2 Add `GET /jira/projects` route with response_model=OptionsResponse
  - [x] 1.3 Inject JiraClient via `Depends(get_jira_client)`
  - [x] 1.4 Call `client.get_projects()` and transform to OptionItem list

- [x] **Task 2: Implement search parameter filtering** (AC: #4)
  - [x] 2.1 Add optional `search: str | None = None` query parameter
  - [x] 2.2 Filter projects by key or name containing search term (case-insensitive)
  - [x] 2.3 Return full list if search is None or empty

- [x] **Task 3: Write unit tests** (AC: #1, #2, #3, #4)
  - [x] 3.1 Create `tests/api/routes/test_options.py` (or add to existing)
  - [x] 3.2 Test endpoint returns expected mock projects
  - [x] 3.3 Test response is OptionsResponse with correct structure
  - [x] 3.4 Test search parameter filters correctly
  - [x] 3.5 Test search is case-insensitive
  - [x] 3.6 Test empty search returns all projects

- [x] **Task 4: Verify integration** (AC: all)
  - [x] 4.1 Run full test suite to ensure no regressions (17 options tests pass)
  - [x] 4.2 Verify ruff linter passes
  - [x] 4.3 Manually test via curl if desired (N/A - covered by tests)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.1)

From Story 4.1 (just completed):

**Infrastructure already in place:**
- `app/services/tools/jira.py` - JiraClient with `get_projects()` method
- `app/api/deps.py` - `get_jira_client()` DI factory with `@lru_cache`
- `app/schemas/jira.py` - JiraProject schema
- `app/schemas/options.py` - OptionItem, OptionsResponse schemas

**JiraClient methods available:**
```python
async def get_projects(self) -> list[JiraProject]:
    """Returns list of JiraProject objects with key and name."""
```

### Confluence Options Endpoint Pattern (Story 2a.4)

**Reference implementation in `app/api/routes/options.py`:**
```python
"""Options endpoints for dropdown population."""

from fastapi import APIRouter, Depends

from ...schemas.options import OptionItem, OptionsResponse
from ...services.tools.confluence import ConfluenceClient
from ..deps import get_confluence_client

router = APIRouter(prefix="/api/options", tags=["options"])


@router.get("/confluence/spaces", response_model=OptionsResponse)
async def get_confluence_spaces(
    client: ConfluenceClient = Depends(get_confluence_client),  # noqa: B008
) -> OptionsResponse:
    """Get Confluence spaces for dropdown population.

    Returns:
        OptionsResponse with list of space options
    """
    spaces = await client.get_spaces()
    return OptionsResponse(
        options=[
            OptionItem(value=space.key, label=space.name)
            for space in spaces
        ]
    )
```

### Recommended Implementation

**Add to `app/api/routes/options.py`:**
```python
from ...services.tools.jira import JiraClient
from ..deps import get_jira_client


@router.get("/jira/projects", response_model=OptionsResponse)
async def get_jira_projects(
    search: str | None = None,
    client: JiraClient = Depends(get_jira_client),  # noqa: B008
) -> OptionsResponse:
    """Get Jira projects for dropdown population.

    Args:
        search: Optional search term to filter projects by key or name

    Returns:
        OptionsResponse with list of project options
    """
    projects = await client.get_projects()

    # Filter by search term if provided
    if search:
        search_lower = search.lower()
        projects = [
            p for p in projects
            if search_lower in p.key.lower() or search_lower in p.name.lower()
        ]

    return OptionsResponse(
        options=[
            OptionItem(value=project.key, label=project.name)
            for project in projects
        ]
    )
```

### Testing Pattern

**Add to or create `tests/api/routes/test_options.py`:**
```python
"""Unit tests for options endpoints."""

import pytest
from fastapi.testclient import TestClient

from app.main import app
from app.api.deps import get_jira_client
from app.services.tools.jira import JiraClient


@pytest.fixture
def mock_jira_client():
    """Create mock Jira client."""
    return JiraClient(use_mock=True)


@pytest.fixture
def client_with_jira(mock_jira_client):
    """Create test client with Jira mock."""
    app.dependency_overrides[get_jira_client] = lambda: mock_jira_client
    yield TestClient(app)
    app.dependency_overrides.clear()


class TestJiraProjectsEndpoint:
    """Tests for GET /api/options/jira/projects."""

    def test_returns_all_projects(self, client_with_jira):
        """Endpoint returns all mock projects."""
        response = client_with_jira.get("/api/options/jira/projects")

        assert response.status_code == 200
        data = response.json()
        assert "options" in data
        assert len(data["options"]) == 3
        assert data["options"][0] == {"value": "PROJ_A", "label": "Project A"}

    def test_search_filters_by_key(self, client_with_jira):
        """Search parameter filters by project key."""
        response = client_with_jira.get("/api/options/jira/projects?search=PROJ_A")

        assert response.status_code == 200
        data = response.json()
        assert len(data["options"]) == 1
        assert data["options"][0]["value"] == "PROJ_A"

    def test_search_filters_by_name(self, client_with_jira):
        """Search parameter filters by project name."""
        response = client_with_jira.get("/api/options/jira/projects?search=Project B")

        assert response.status_code == 200
        data = response.json()
        assert len(data["options"]) == 1
        assert data["options"][0]["label"] == "Project B"

    def test_search_is_case_insensitive(self, client_with_jira):
        """Search is case-insensitive."""
        response = client_with_jira.get("/api/options/jira/projects?search=proj_a")

        assert response.status_code == 200
        data = response.json()
        assert len(data["options"]) == 1
        assert data["options"][0]["value"] == "PROJ_A"

    def test_empty_search_returns_all(self, client_with_jira):
        """Empty search returns all projects."""
        response = client_with_jira.get("/api/options/jira/projects?search=")

        assert response.status_code == 200
        data = response.json()
        assert len(data["options"]) == 3

    def test_no_match_returns_empty(self, client_with_jira):
        """Search with no matches returns empty list."""
        response = client_with_jira.get("/api/options/jira/projects?search=xyz")

        assert response.status_code == 200
        data = response.json()
        assert len(data["options"]) == 0
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...services.tools.jira import JiraClient`)
3. **DI pattern:** Use `Depends()` with `# noqa: B008` comment
4. **Response models:** Return typed OptionsResponse
5. **Async:** Use `async def` because we `await client.get_projects()`

### NEVER Do These

```python
# BAD: Absolute imports within app/
from app.services.tools.jira import JiraClient  # Use: from ...services.tools.jira import JiraClient

# BAD: Missing Depends noqa comment
client: JiraClient = Depends(get_jira_client)  # Add: # noqa: B008

# BAD: Optional instead of union
def endpoint(search: Optional[str] = None):  # Use: search: str | None = None

# BAD: Global client instance
jira_client = JiraClient()  # Use Depends() instead
```

### Project Structure After Implementation

```
app/
├── api/
│   ├── deps.py               # Already has get_jira_client
│   └── routes/
│       └── options.py        # UPDATED: Added /jira/projects endpoint
├── schemas/
│   ├── options.py            # Existing: OptionItem, OptionsResponse
│   └── jira.py               # Existing: JiraProject
└── services/
    └── tools/
        └── jira.py           # Existing: JiraClient with get_projects()

tests/
└── api/
    └── routes/
        └── test_options.py   # NEW or UPDATED: Jira endpoint tests
```

### Dependencies

No new dependencies required - uses existing JiraClient and schemas.

### Git Commit Pattern

Epic 4 belongs to TOOLS-377:
```
[TOOLS-377] feat(options): add Jira projects endpoint with search
```

### Important Notes

1. **Follows 2a.4 pattern** - Mirrors Confluence spaces endpoint structure
2. **Search is additive** - Optional feature per AC, not blocking
3. **Used by Story 4.4** - Jira flow definitions will use this for project dropdowns
4. **Error handling** - Let global exception handler manage JiraClient errors

### Mock Data Reference

From `app/services/tools/jira.py`:
```python
MOCK_PROJECTS = [
    JiraProject(key="PROJ_A", name="Project A"),
    JiraProject(key="PROJ_B", name="Project B"),
    JiraProject(key="PROJ_C", name="Project C"),
]
```

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API Contract]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.2]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-4/stories/4-1-mock-jira-cloud-adapter.md]
- [Source: app/api/routes/options.py#get_confluence_spaces]

---

## Dev Agent Record

### Agent Model Used

claude-opus-4-5-20251101

### Debug Log References

No debug issues encountered.

### Completion Notes List

1. **Follows Confluence endpoint pattern** - Mirrors `get_confluence_spaces` endpoint structure exactly
2. **Search parameter implemented** - Case-insensitive filtering by key or name
3. **All 11 new tests pass** - Comprehensive coverage for all ACs
4. **Total 17 options tests pass** - 6 Confluence + 11 Jira
5. **Ruff linter passes** - All checks clean
6. **Red-Green-Refactor cycle followed** - Tests written first, confirmed failing, then implementation

### File List

**Modified Files:**
- `app/api/routes/options.py` - Added `get_jira_projects` endpoint with search parameter
- `tests/api/routes/test_options.py` - Added 11 tests for Jira projects endpoint
