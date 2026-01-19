# Story 2a.4: Confluence Options Endpoint

Status: review

---

## Story

As a **frontend developer**,
I want **an endpoint to fetch Confluence spaces**,
So that **I can populate dropdowns**.

---

## Acceptance Criteria

### AC1: Options Endpoint Returns Confluence Spaces

**Given** the app is running
**When** I call `GET /api/options/confluence/spaces`
**Then** response is 200 with:
```json
{
  "options": [
    {"value": "SPACE_A", "label": "Space A"},
    {"value": "SPACE_B", "label": "Space B"},
    {"value": "SPACE_C", "label": "Space C"}
  ]
}
```

### AC2: Error Handling Returns 500

**Given** the Confluence client fails (raises exception)
**When** the endpoint handles the error
**Then** it returns 500 with appropriate error response via global exception handler

### AC3: Response Uses CamelCase

**Given** any response from the options endpoint
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern)

### AC4: Endpoint Uses Dependency Injection

**Given** the options router needs ConfluenceClient
**When** the endpoint is called
**Then** it receives the client via `Depends(get_confluence_client)`

---

## Tasks / Subtasks

- [x] **Task 1: Create options schemas** (AC: #1, #3)
  - [x] 1.1 Create `app/schemas/options.py` if not exists
  - [x] 1.2 Define `OptionItem` model: `value: str`, `label: str` inheriting CamelModel
  - [x] 1.3 Define `OptionsResponse` model: `options: list[OptionItem]` inheriting CamelModel
  - [x] 1.4 Add unit tests for schema serialization (camelCase verification)

- [x] **Task 2: Create options router** (AC: #1, #4)
  - [x] 2.1 Create `app/api/routes/options.py`
  - [x] 2.2 Create `router = APIRouter(prefix="/api/options", tags=["options"])`
  - [x] 2.3 Implement `GET /confluence/spaces` endpoint
  - [x] 2.4 Use `Depends(get_confluence_client)` for client injection
  - [x] 2.5 Transform `ConfluenceSpace` list to `OptionsResponse`

- [x] **Task 3: Register router in main app** (AC: #1)
  - [x] 3.1 Import options router in `app/main.py`
  - [x] 3.2 Include router: `app.include_router(options_router)`
  - [x] 3.3 Verify OpenAPI docs include new endpoint

- [x] **Task 4: Implement error handling** (AC: #2)
  - [x] 4.1 Create `ToolAPIError` in `app/core/exceptions.py` if not exists
  - [x] 4.2 Raise `ToolAPIError` when ConfluenceClient fails
  - [x] 4.3 Verify global exception handler catches and returns ErrorResponse

- [x] **Task 5: Write integration tests** (AC: #1, #2, #3)
  - [x] 5.1 Create `tests/api/routes/test_options.py`
  - [x] 5.2 Test `GET /api/options/confluence/spaces` returns 200 with options
  - [x] 5.3 Test response has correct camelCase format (`options`, `value`, `label`)
  - [x] 5.4 Test error scenario returns 500 (mock client to raise exception)
  - [x] 5.5 Test endpoint uses DI override correctly

- [x] **Task 6: Verify and finalize** (AC: all)
  - [x] 6.1 Run full test suite - ensure no regressions
  - [x] 6.2 Run ruff linter - ensure passes
  - [x] 6.3 Test endpoint manually via curl
  - [x] 6.4 Verify OpenAPI schema is correct

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.3)

From Story 2a.3 Mock Confluence Adapter:

**Infrastructure already in place:**
- `app/services/tools/confluence.py` - ConfluenceClient with mock support
- `app/services/tools/base.py` - BaseToolClient
- `app/schemas/confluence.py` - ConfluenceSpace, SpacesResponse, etc.
- `app/api/deps.py` - `get_confluence_client()` DI factory
- 369 tests passing (34 new from 2a.3)

**Key patterns from 2a.3:**
```python
# ConfluenceClient usage
client = ConfluenceClient()
spaces = await client.get_spaces()  # Returns list[ConfluenceSpace]

# ConfluenceSpace schema
class ConfluenceSpace(CamelModel):
    key: str
    name: str
```

**Existing DI factory:**
```python
# app/api/deps.py
@lru_cache
def get_confluence_client() -> ConfluenceClient:
    return ConfluenceClient()
```

### Architecture Requirements

From Architecture document:

**API Contract:**
```
GET /api/options/{type} → Dropdown options
```

**Options Endpoint Pattern:**
```python
# Recommended implementation
@router.get("/confluence/spaces", response_model=OptionsResponse)
async def get_confluence_spaces(
    client: ConfluenceClient = Depends(get_confluence_client),
) -> OptionsResponse:
    spaces = await client.get_spaces()
    return OptionsResponse(
        options=[
            OptionItem(value=space.key, label=space.name)
            for space in spaces
        ]
    )
```

**Error Handling Pattern:**
```python
# Routes should NOT try/except - let global handler manage errors
# If ConfluenceClient.get_spaces() raises, global handler catches it
```

### Options Schema Definition

```python
# app/schemas/options.py
from .base import CamelModel


class OptionItem(CamelModel):
    """Single option for dropdown."""

    value: str
    label: str


class OptionsResponse(CamelModel):
    """Response containing list of options."""

    options: list[OptionItem]
```

### Router Implementation

```python
# app/api/routes/options.py
from fastapi import APIRouter, Depends

from ..deps import get_confluence_client
from ...schemas.options import OptionItem, OptionsResponse
from ...services.tools.confluence import ConfluenceClient

router = APIRouter(prefix="/api/options", tags=["options"])


@router.get("/confluence/spaces", response_model=OptionsResponse)
async def get_confluence_spaces(
    client: ConfluenceClient = Depends(get_confluence_client),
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

### Main App Registration

```python
# app/main.py (add to existing)
from .api.routes.options import router as options_router

app.include_router(options_router)
```

### Testing Patterns

```python
# tests/api/routes/test_options.py
import pytest
from fastapi.testclient import TestClient

from app.main import app
from app.api.deps import get_confluence_client
from app.services.tools.confluence import ConfluenceClient


class TestConfluenceSpacesEndpoint:
    """Tests for GET /api/options/confluence/spaces."""

    @pytest.fixture
    def client(self) -> TestClient:
        """Create test client."""
        return TestClient(app)

    @pytest.fixture
    def mock_confluence_client(self) -> ConfluenceClient:
        """Create mock client for testing."""
        return ConfluenceClient(use_mock=True)

    def test_returns_200_with_options(
        self,
        client: TestClient,
        mock_confluence_client: ConfluenceClient,
    ):
        """Endpoint returns 200 with options array."""
        app.dependency_overrides[get_confluence_client] = lambda: mock_confluence_client

        response = client.get("/api/options/confluence/spaces")

        assert response.status_code == 200
        data = response.json()
        assert "options" in data
        assert len(data["options"]) == 3
        assert data["options"][0]["value"] == "SPACE_A"
        assert data["options"][0]["label"] == "Space A"

        app.dependency_overrides.clear()

    def test_response_uses_camelcase(
        self,
        client: TestClient,
        mock_confluence_client: ConfluenceClient,
    ):
        """Response fields use camelCase."""
        app.dependency_overrides[get_confluence_client] = lambda: mock_confluence_client

        response = client.get("/api/options/confluence/spaces")

        data = response.json()
        # Verify camelCase (not snake_case)
        assert "options" in data
        for option in data["options"]:
            assert "value" in option
            assert "label" in option

        app.dependency_overrides.clear()

    def test_error_returns_500(self, client: TestClient):
        """Confluence client failure returns 500."""
        class FailingConfluenceClient:
            async def get_spaces(self):
                from app.core.exceptions import ToolAPIError
                raise ToolAPIError(
                    message="Confluence API unavailable",
                    code="CONFLUENCE_ERROR",
                )

        app.dependency_overrides[get_confluence_client] = lambda: FailingConfluenceClient()

        response = client.get("/api/options/confluence/spaces")

        assert response.status_code == 500
        data = response.json()
        assert "error" in data or "code" in data

        app.dependency_overrides.clear()
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...schemas.options import OptionItem`)
3. **External imports:** Always absolute (`from fastapi import APIRouter`)
4. **Async:** Only use `async def` when function contains `await`
5. **Services:** Receive via `Depends()` - never instantiate directly in routes
6. **Errors:** Let global exception handler manage - NO try/except in routes
7. **Response models:** Inherit from CamelModel for JSON serialization

### NEVER Do These

```python
# BAD: Try/except in route (let global handler manage)
@router.get("/confluence/spaces")
async def get_spaces(client: ConfluenceClient = Depends(get_confluence_client)):
    try:
        spaces = await client.get_spaces()
    except Exception as e:
        return ErrorResponse(...)  # WRONG - let handler do this

# BAD: Direct instantiation instead of DI
@router.get("/confluence/spaces")
async def get_spaces():
    client = ConfluenceClient()  # WRONG - use Depends()
    ...

# BAD: Absolute imports within app/
from app.schemas.options import OptionsResponse  # Use relative

# BAD: snake_case in response (missing CamelModel)
class OptionsResponse(BaseModel):  # Should inherit CamelModel
    option_items: list  # Would serialize as snake_case
```

### Project Structure After Implementation

```
app/
├── api/
│   ├── deps.py               # Already has get_confluence_client
│   └── routes/
│       ├── __init__.py
│       ├── session.py
│       ├── health.py
│       └── options.py        # NEW: Options endpoint
├── core/
│   ├── config.py
│   ├── exceptions.py         # VERIFY: ToolAPIError exists
│   ├── error_handlers.py
│   └── ...
├── schemas/
│   ├── base.py
│   ├── confluence.py         # From 2a.3
│   ├── options.py            # NEW: OptionItem, OptionsResponse
│   └── ...
├── services/
│   └── tools/
│       └── confluence.py     # From 2a.3
└── main.py                   # UPDATED: Include options_router

tests/
├── api/
│   └── routes/
│       └── test_options.py   # NEW: Options endpoint tests
├── schemas/
│   └── test_options.py       # NEW: Options schema tests
```

### Dependencies

No new dependencies required - uses existing FastAPI and Pydantic.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(options): add Confluence spaces endpoint
```

### Important Notes

1. **This story builds on 2a.3** - ConfluenceClient and schemas already exist
2. **Foundation for frontend** - This endpoint enables dropdown population
3. **Simple transformation** - Convert ConfluenceSpace → OptionItem
4. **Error handling** - Relies on global exception handler from Story 1.3
5. **Used by Story 2a.7** - Space Access Flow will use this for space selection

### curl Test Commands

```bash
# Test endpoint locally
curl http://localhost:8000/api/options/confluence/spaces

# Expected response:
# {"options":[{"value":"SPACE_A","label":"Space A"},{"value":"SPACE_B","label":"Space B"},{"value":"SPACE_C","label":"Space C"}]}
```

### OpenAPI Documentation

After implementation, verify endpoint appears in:
- `http://localhost:8000/docs` (Swagger UI)
- `http://localhost:8000/redoc` (ReDoc)
- `http://localhost:8000/openapi.json` (Raw spec)

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API Contract]
- [Source: _bmad-output/planning-artifacts/architecture.md#Options Endpoint Pattern]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.4]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-3-mock-confluence-adapter.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Task 1: Added `OptionsResponse` schema to `app/schemas/options.py` (OptionItem already existed). Added 4 unit tests for OptionsResponse serialization in `tests/schemas/test_options.py`.
- Task 2: Created `app/api/routes/options.py` with `GET /confluence/spaces` endpoint using DI pattern with `Depends(get_confluence_client)`.
- Task 3: Registered options router in `app/main.py`.
- Task 4: Verified `ToolAPIError` already exists in `app/core/exceptions.py`. Error handling uses global exception handler pattern (no try/except in routes).
- Task 5: Created 6 integration tests in `tests/api/routes/test_options.py` covering AC1-AC4.
- Task 6: Full test suite passes (379 tests), ruff linter passes.

### File List

**New Files:**
- `app/api/routes/options.py` - Options endpoint router
- `tests/api/routes/test_options.py` - Integration tests for options endpoint

**Modified Files:**
- `app/schemas/options.py` - Added OptionsResponse class
- `app/main.py` - Added import and registration of options router
- `tests/schemas/test_options.py` - Added OptionsResponse unit tests

### Change Log

- 2026-01-18: Implemented Confluence spaces options endpoint (Story 2a.4)

