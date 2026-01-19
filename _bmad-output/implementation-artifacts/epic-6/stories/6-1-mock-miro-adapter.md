# Story 6.1: Mock Miro Adapter

Status: ready-for-dev

---

## Story

As a **developer**,
I want **a mock Miro API client**,
So that **I can test Miro flows without real API access**.

---

## Acceptance Criteria

### AC1: MiroClient Class Exists

**Given** `app/services/tools/miro.py` contains MiroClient
**When** `use_mock_services` is True
**Then** MiroClient returns mock data

### AC2: Get Boards Returns Mock Data

**Given** I call `client.get_boards()`
**When** using mock client
**Then** it returns generic boards:
```json
[
  {"id": "board_1", "name": "Design Board"},
  {"id": "board_2", "name": "Planning Board"},
  {"id": "board_3", "name": "Retro Board"}
]
```

### AC3: Get Teams Returns Mock Data

**Given** I call `client.get_teams()`
**When** using mock client
**Then** it returns generic teams

### AC4: Check User Access Returns Mock Result

**Given** I call `client.check_user_access(resource_type, resource_id, user_email)`
**When** using mock client
**Then** it returns mock result: `{has_access: bool, current_role: str | null, can_fix: bool}`

### AC5: Grant Access Logs and Returns Success

**Given** I call `client.grant_access(resource_type, resource_id, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

---

## Tasks / Subtasks

- [ ] **Task 1: Create Miro schemas** (AC: #1)
  - [ ] 1.1 Create `app/schemas/miro.py`
  - [ ] 1.2 Define MiroBoard model (id, name)
  - [ ] 1.3 Define MiroTeam model (id, name)
  - [ ] 1.4 Define MiroAccessResult model (has_access, current_role, can_fix)
  - [ ] 1.5 Define MiroGrantResult model (success, message)

- [ ] **Task 2: Create MiroClient** (AC: #1, #2, #3, #4, #5)
  - [ ] 2.1 Create `app/services/tools/miro.py`
  - [ ] 2.2 Define MOCK_BOARDS constant
  - [ ] 2.3 Define MOCK_TEAMS constant
  - [ ] 2.4 Implement get_boards() method
  - [ ] 2.5 Implement get_teams() method
  - [ ] 2.6 Implement check_user_access() method
  - [ ] 2.7 Implement grant_access() method

- [ ] **Task 3: Write unit tests**
  - [ ] 3.1 Create `tests/schemas/test_miro.py`
  - [ ] 3.2 Create `tests/services/tools/test_miro.py`
  - [ ] 3.3 Test all mock methods return expected data

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.1)

**From Story 5.1 (Mock Jira Align Adapter):**
- Pattern: CamelModel schemas with Pydantic
- MiroClient class with use_mock parameter
- Mock data as module-level constants
- Async methods with structlog logging
- Configure mock scenarios for testing

### Schema Pattern

```python
from ..base import CamelModel

class MiroBoard(CamelModel):
    """Miro board model."""
    id: str
    name: str

class MiroTeam(CamelModel):
    """Miro team model."""
    id: str
    name: str

class MiroAccessResult(CamelModel):
    """Result of checking Miro access."""
    has_access: bool
    current_role: str | None = None
    can_fix: bool = False

class MiroGrantResult(CamelModel):
    """Result of granting Miro access."""
    success: bool
    message: str
```

### Client Pattern

```python
class MiroClient:
    def __init__(self, use_mock: bool | None = None) -> None:
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services
        self._mock_access_results: dict[str, bool] = {}

    async def get_boards(self) -> list[MiroBoard]:
        if self._use_mock:
            logger.info("miro_get_boards_mock")
            return MOCK_BOARDS
        raise NotImplementedError("Real Miro API not implemented")
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports:** Use relative imports from `...core.config`
3. **Async methods:** All API methods must be async
4. **Logging:** Use structlog for all mock operations

### Git Commit Pattern

```
[TOOLS-377] feat(miro): add mock Miro adapter
```

### Dependencies

None (first Epic 6 story)

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.1]
