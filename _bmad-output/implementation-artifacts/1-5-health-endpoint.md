# Story 1.5: Health Endpoint

Status: ready-for-dev

---

## Story

As a **DevOps engineer**,
I want **a health check endpoint**,
So that **I can verify the service is running**.

---

## Acceptance Criteria

### AC1: Health Endpoint Returns Healthy Status

**Given** the app is running
**When** I call `GET /health`
**Then** response is 200 with:
```json
{
  "status": "healthy",
  "version": "0.1.0",
  "timestamp": "2026-01-18T12:34:56.789Z"
}
```

### AC2: No Warm-Up Dependencies

**Given** the app just started
**When** I call `GET /health` immediately
**Then** it returns 200 (no warm-up dependencies)

### AC3: Response Uses CamelCase

**Given** the health response model
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern)

---

## Tasks / Subtasks

- [ ] **Task 1: Create health response schema** (AC: #1, #3)
  - [ ] 1.1 Create `app/schemas/health.py`
  - [ ] 1.2 Define `HealthResponse` model inheriting from `CamelModel`
  - [ ] 1.3 Add `status: str`, `version: str`, `timestamp: datetime` fields

- [ ] **Task 2: Create health route** (AC: #1, #2)
  - [ ] 2.1 Create `app/api/routes/health.py`
  - [ ] 2.2 Implement `GET /health` endpoint
  - [ ] 2.3 Return hardcoded version from config or constant
  - [ ] 2.4 Generate timestamp using `datetime.now(UTC)`

- [ ] **Task 3: Register health router in main.py** (AC: #1)
  - [ ] 3.1 Import health router in `app/main.py`
  - [ ] 3.2 Include router with appropriate prefix/tags

- [ ] **Task 4: Add version configuration** (AC: #1)
  - [ ] 4.1 Add `app_version: str = "0.1.0"` to `app/core/config.py` Settings class
  - [ ] 4.2 Inject version from config into health response

- [ ] **Task 5: Write comprehensive tests** (AC: #1, #2, #3)
  - [ ] 5.1 Create `tests/api/routes/test_health.py`
  - [ ] 5.2 Test endpoint returns 200 status code
  - [ ] 5.3 Test response contains `status: "healthy"`
  - [ ] 5.4 Test response contains `version` field
  - [ ] 5.5 Test response contains `timestamp` field in ISO format
  - [ ] 5.6 Test response uses camelCase keys
  - [ ] 5.7 Test endpoint responds immediately (no blocking)

- [ ] **Task 6: Update package exports** (AC: all)
  - [ ] 6.1 Update `app/schemas/__init__.py` with health exports
  - [ ] 6.2 Update `app/api/routes/__init__.py` with health router export

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.4)

**structlog is now configured:**
- `app/core/logging.py` provides `configure_logging()` and `get_logger()`
- `app/middleware/logging_context.py` binds request context
- Logging is initialized in `app/main.py` at startup

**Logging can be added to health endpoint (optional):**
```python
import structlog

logger = structlog.get_logger()

@router.get("/health")
async def health_check() -> HealthResponse:
    logger.debug("health_check_called")
    return HealthResponse(...)
```

### Architecture Health Endpoint Pattern

From Architecture document:
```
app/api/routes/health.py    # GET /health
```

**Response schema location:** `app/schemas/health.py`

### Health Response Schema Pattern

```python
# app/schemas/health.py
from datetime import datetime

from .base import CamelModel


class HealthResponse(CamelModel):
    """Health check response model."""

    status: str
    version: str
    timestamp: datetime
```

### Health Route Implementation Pattern

```python
# app/api/routes/health.py
from datetime import UTC, datetime

from fastapi import APIRouter

from ...core.config import settings
from ...schemas.health import HealthResponse

router = APIRouter(tags=["health"])


@router.get("/health", response_model=HealthResponse)
async def health_check() -> HealthResponse:
    """Return service health status.

    Returns immediately with no external dependencies.
    Used by load balancers and monitoring systems.
    """
    return HealthResponse(
        status="healthy",
        version=settings.app_version,
        timestamp=datetime.now(UTC),
    )
```

### Config Addition Pattern

```python
# app/core/config.py (add to existing Settings class)
class Settings(BaseSettings):
    # ... existing settings ...

    # App metadata
    app_version: str = "0.1.0"
```

### Router Registration Pattern

```python
# app/main.py (additions)
from .api.routes import health

# Register routers
app.include_router(health.router)
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...core.config import settings`)
3. **External imports:** Always absolute (`from fastapi import APIRouter`)
4. **Async patterns:** `async def` only when function contains `await` - BUT FastAPI route handlers should be `async def` by convention
5. **Response models:** All inherit from `CamelModel`
6. **No try/except in routes:** Let global error handler manage errors

### Testing Pattern

```python
# tests/api/routes/test_health.py
from datetime import datetime

import pytest
from fastapi.testclient import TestClient

from app.main import app


@pytest.fixture
def client():
    """Create test client."""
    return TestClient(app)


def test_health_returns_200(client):
    """Verify health endpoint returns 200 OK."""
    response = client.get("/health")
    assert response.status_code == 200


def test_health_response_structure(client):
    """Verify health response contains required fields."""
    response = client.get("/health")
    data = response.json()

    assert data["status"] == "healthy"
    assert "version" in data
    assert "timestamp" in data


def test_health_uses_camel_case(client):
    """Verify response uses camelCase keys."""
    response = client.get("/health")
    data = response.json()

    # All keys should be camelCase (for this model they happen to be single words)
    assert "status" in data
    assert "version" in data
    assert "timestamp" in data
    # If we had multi-word fields like "app_version", they would be "appVersion"


def test_health_timestamp_is_iso_format(client):
    """Verify timestamp is valid ISO 8601 format."""
    response = client.get("/health")
    data = response.json()

    # Should parse without error
    timestamp = datetime.fromisoformat(data["timestamp"].replace("Z", "+00:00"))
    assert timestamp is not None


def test_health_responds_immediately(client):
    """Verify health endpoint has no blocking dependencies."""
    import time

    start = time.time()
    response = client.get("/health")
    elapsed = time.time() - start

    assert response.status_code == 200
    assert elapsed < 1.0  # Should complete in under 1 second
```

### Project Structure After Implementation

```
app/
├── api/
│   ├── __init__.py
│   ├── deps.py              # (existing from 1.3)
│   └── routes/
│       ├── __init__.py      # Updated with health export
│       └── health.py        # NEW: Health check endpoint
├── core/
│   ├── __init__.py
│   ├── config.py            # Updated with app_version
│   ├── exceptions.py        # (existing from 1.3)
│   ├── error_handlers.py    # (existing from 1.3)
│   └── logging.py           # (existing from 1.4)
├── middleware/
│   ├── __init__.py          # (existing from 1.4)
│   └── logging_context.py   # (existing from 1.4)
├── schemas/
│   ├── __init__.py          # Updated with health export
│   ├── base.py              # (existing from 1.2)
│   └── health.py            # NEW: HealthResponse schema
└── main.py                  # Updated with health router

tests/
├── api/
│   └── routes/
│       ├── __init__.py
│       └── test_health.py   # NEW: Health endpoint tests
```

### Dependencies

This story has NO additional dependencies. Uses only:
- `fastapi` (already in requirements.txt)
- `pydantic` (already in requirements.txt)
- Python standard library `datetime`

### Environment Variable Control

The version can optionally be controlled via environment:

```python
# app/core/config.py
class Settings(BaseSettings):
    # ... existing settings ...

    # App metadata
    app_version: str = "0.1.0"  # Override via APP_VERSION env var
```

### Project Structure Notes

- Health endpoint is simple with no external dependencies
- No database checks, no service calls - just returns static data
- Follows the "no warm-up dependencies" requirement exactly
- Can be extended later for deeper health checks if needed

### Simplicity Note

This is intentionally a simple story. The health endpoint:
- Has no business logic
- Makes no external calls
- Has no authentication requirements
- Serves as a baseline for load balancer health checks

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.5]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/implementation-artifacts/1-4-structlog-logging-setup.md#Previous Story Intelligence]

---

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List

---

## Change Log

| Date | Change | Author |
|------|--------|--------|
| 2026-01-18 | Story created by SM agent (YOLO mode) | SM Agent (Claude Opus 4.5) |
