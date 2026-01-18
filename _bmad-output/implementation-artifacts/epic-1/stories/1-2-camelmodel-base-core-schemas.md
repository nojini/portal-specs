# Story 1.2: CamelModel Base & Core Schemas

Status: done

---

## Story

As a **frontend developer**,
I want **API responses in camelCase**,
So that **I can consume them directly without transformation**.

---

## Acceptance Criteria

### AC1: CamelModel Base Class

**Given** `app/schemas/base.py` contains CamelModel
**When** a response model inherits from CamelModel with `session_id: str`
**Then** JSON output serializes as `{"sessionId": "..."}`

### AC2: SessionResponse Schema

**Given** I define SessionResponse schema
**When** it includes `session_id`, `message`, `input`, `progress`, `results`, `complete`
**Then** all fields serialize to camelCase and types match Architecture spec

### AC3: InputSpec Schema

**Given** I define InputSpec schema
**When** it includes `id`, `type`, `label`, `placeholder`, `options`, `required`
**Then** `type` is a Literal["text", "select", "multi-select", "radio"]

### AC4: ProgressInfo Schema

**Given** I define ProgressInfo schema
**When** it includes `current_step`, `total_steps`, `step_id`
**Then** all fields serialize correctly

### AC5: ResultItem Schema

**Given** I define ResultItem schema
**When** it includes `id`, `type`, `description`, `status`, `details`, `timestamp`
**Then** `type` is Literal["selection", "api-call", "action", "ticket", "next-step", "error"]
**And** `status` is Literal["pending", "in-progress", "completed", "failed"] (required, no None)
**And** `pending` is used as initial/default state for all result items

---

## Tasks / Subtasks

- [x] **Task 1: Create CamelModel base class** (AC: #1)
  - [x] 1.1 Create `app/schemas/base.py`
  - [x] 1.2 Implement CamelModel with `alias_generator=to_camel` and `populate_by_name=True`
  - [x] 1.3 Add docstring explaining the auto-conversion pattern

- [x] **Task 2: Create OptionItem schema** (AC: #3)
  - [x] 2.1 Create `app/schemas/options.py`
  - [x] 2.2 Define OptionItem with `value: str` and `label: str`

- [x] **Task 3: Create InputSpec schema** (AC: #3)
  - [x] 3.1 Add InputSpec to `app/schemas/session.py`
  - [x] 3.2 Include fields: `id`, `type` (Literal), `label`, `placeholder`, `options`, `required`
  - [x] 3.3 Set `type` as Literal["text", "select", "multi-select", "radio"]
  - [x] 3.4 Make `placeholder` and `options` optional (None by default)
  - [x] 3.5 Default `required` to True

- [x] **Task 4: Create ProgressInfo schema** (AC: #4)
  - [x] 4.1 Add ProgressInfo to `app/schemas/session.py`
  - [x] 4.2 Include fields: `current_step: int`, `total_steps: int`, `step_id: str`

- [x] **Task 5: Create ResultItem schema** (AC: #5)
  - [x] 5.1 Add ResultItem to `app/schemas/session.py`
  - [x] 5.2 Include fields: `id`, `type` (Literal), `description`, `status` (Literal), `details`, `timestamp`
  - [x] 5.3 Set `type` as Literal["selection", "api-call", "action", "ticket", "next-step", "error"]
  - [x] 5.4 Set `status` as Literal["pending", "in-progress", "completed", "failed"] - REQUIRED, NOT optional
  - [x] 5.5 Make `details` optional (None by default)
  - [x] 5.6 Use `datetime` type for timestamp

- [x] **Task 6: Create SessionResponse schema** (AC: #2)
  - [x] 6.1 Add SessionResponse to `app/schemas/session.py`
  - [x] 6.2 Include fields: `session_id`, `message`, `input`, `progress`, `results`, `complete`
  - [x] 6.3 Make `input` optional (InputSpec | None)
  - [x] 6.4 Type `results` as `list[ResultItem]`
  - [x] 6.5 Type `complete` as `bool`

- [x] **Task 7: Create TicketInfo schema** (AC: #2)
  - [x] 7.1 Add TicketInfo to `app/schemas/session.py`
  - [x] 7.2 Include fields: `ticket_id: str`, `url: str`
  - [x] 7.3 Add optional `ticket` field to SessionResponse

- [x] **Task 8: Create ErrorResponse schema** (AC: implicit from architecture)
  - [x] 8.1 Create `app/schemas/errors.py`
  - [x] 8.2 Include fields: `error`, `code`, `details`, `ticket`, `fallback_action`
  - [x] 8.3 Make `details`, `ticket`, `fallback_action` optional

- [x] **Task 9: Write tests for camelCase serialization** (AC: #1, #2, #3, #4, #5)
  - [x] 9.1 Create `tests/core/test_schemas.py`
  - [x] 9.2 Test CamelModel serializes snake_case → camelCase
  - [x] 9.3 Test SessionResponse serialization
  - [x] 9.4 Test InputSpec with all type variants
  - [x] 9.5 Test ResultItem status values
  - [x] 9.6 Test ProgressInfo serialization

- [x] **Task 10: Export schemas from package** (AC: all)
  - [x] 10.1 Update `app/schemas/__init__.py` with exports

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (1.1)

**Project Setup Complete:**
- Directory structure exists: `app/api/routes/`, `app/core/`, `app/schemas/`, `app/services/`
- `app/schemas/__init__.py` already exists (empty)
- Config at `app/core/config.py` with Settings class
- Dependencies in `pyproject.toml` (install via `pip install -e ".[dev]"`)

**Key Learnings from 1.1:**
- Use `pyproject.toml` as single source of truth for dependencies
- Tests in `tests/` folder mirroring `app/` structure
- `tests/core/test_schemas.py` already exists but is likely empty/placeholder

### CamelModel Pattern (from Architecture)

```python
# app/schemas/base.py
from pydantic import BaseModel, ConfigDict
from pydantic.alias_generators import to_camel

class CamelModel(BaseModel):
    """Base model for all API responses — auto-converts snake_case to camelCase."""
    model_config = ConfigDict(
        alias_generator=to_camel,
        populate_by_name=True,
    )
```

**Why `populate_by_name=True`:**
- Allows creating models using either Python names (`session_id`) or JSON names (`sessionId`)
- Essential for testing and internal code that uses snake_case

### Schema Definitions (from Architecture)

```python
# app/schemas/session.py
from datetime import datetime
from typing import Literal

from .base import CamelModel
from .options import OptionItem


class InputSpec(CamelModel):
    id: str
    type: Literal["text", "select", "multi-select", "radio"]
    label: str
    placeholder: str | None = None
    options: list[OptionItem] | None = None
    required: bool = True


class ProgressInfo(CamelModel):
    current_step: int
    total_steps: int
    step_id: str


class ResultItem(CamelModel):
    id: str
    type: Literal["selection", "api-call", "action", "ticket", "next-step", "error"]
    description: str
    status: Literal["pending", "in-progress", "completed", "failed"]
    details: str | None = None
    timestamp: datetime


class TicketInfo(CamelModel):
    ticket_id: str
    url: str


class SessionResponse(CamelModel):
    session_id: str
    message: str
    input: InputSpec | None
    progress: ProgressInfo
    results: list[ResultItem]
    complete: bool
    ticket: TicketInfo | None = None
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from .base import CamelModel`)
3. **External imports:** Always absolute (`from pydantic import BaseModel`)
4. **Status field:** MUST be required (no None) — `pending` is the initial state

### File Structure After Implementation

```
app/schemas/
├── __init__.py          # Export all schemas
├── base.py              # CamelModel base class
├── options.py           # OptionItem
├── session.py           # SessionResponse, InputSpec, ProgressInfo, ResultItem, TicketInfo
└── errors.py            # ErrorResponse
```

### Testing Approach

```python
# tests/core/test_schemas.py
from datetime import datetime
from app.schemas.base import CamelModel
from app.schemas.session import (
    InputSpec,
    ProgressInfo,
    ResultItem,
    SessionResponse,
)


def test_camelmodel_serializes_to_camelcase():
    """Verify snake_case fields serialize to camelCase in JSON."""
    class TestModel(CamelModel):
        user_name: str
        is_active: bool

    model = TestModel(user_name="test", is_active=True)
    json_dict = model.model_dump(by_alias=True)

    assert "userName" in json_dict
    assert "isActive" in json_dict
    assert "user_name" not in json_dict


def test_sessionresponse_serialization():
    """Verify SessionResponse serializes all fields to camelCase."""
    response = SessionResponse(
        session_id="abc-123",
        message="Test",
        input=None,
        progress=ProgressInfo(current_step=1, total_steps=3, step_id="step1"),
        results=[],
        complete=False,
    )
    json_dict = response.model_dump(by_alias=True)

    assert "sessionId" in json_dict
    assert json_dict["sessionId"] == "abc-123"
    assert "progress" in json_dict
    assert "currentStep" in json_dict["progress"]
```

### Import Pattern

```python
# Within app/schemas/ - use relative imports
from .base import CamelModel
from .options import OptionItem

# In tests - use absolute imports
from app.schemas.session import SessionResponse
```

### Project Structure Notes

- This story builds directly on Story 1.1's scaffolding
- All schemas inherit from CamelModel for consistent JSON serialization
- `status` on ResultItem is REQUIRED — no optional None allowed
- Use `pending` as initial state when creating ResultItem instances

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Naming Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 1.2]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#Critical Implementation Rules]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

- No debug logs generated (clean implementation)

### Completion Notes List

- CamelModel base class implemented with `alias_generator=to_camel` and `populate_by_name=True`
- All schema files created per architecture spec
- ResultItem.status is required (no None) — uses `pending` as initial state
- All tests pass for camelCase serialization
- Relative imports used within `app/schemas/`, absolute imports in tests

### File List

- `app/schemas/base.py` — CamelModel base class
- `app/schemas/options.py` — OptionItem schema
- `app/schemas/session.py` — SessionResponse, InputSpec, ProgressInfo, ResultItem, TicketInfo
- `app/schemas/errors.py` — ErrorResponse schema
- `app/schemas/__init__.py` — Package exports
- `tests/core/test_schemas.py` — Schema serialization tests

