# Story 5.1: Mock Jira Align Adapter

Status: ready-for-dev

---

## Story

As a **developer**,
I want **a mock Jira Align API client**,
So that **I can test Align flows without real API access**.

---

## Acceptance Criteria

### AC1: AlignClient Exists with Mock Mode

**Given** `app/services/tools/align.py` contains AlignClient
**When** `use_mock_services` is True
**Then** mock mode is used for all methods

### AC2: get_portfolios Returns Mock Data

**Given** I call `client.get_portfolios()`
**When** using mock client
**Then** it returns generic portfolios

### AC3: get_solutions Returns Mock Data

**Given** I call `client.get_solutions(portfolio_id)`
**When** using mock client
**Then** it returns solutions belonging to that portfolio

### AC4: get_programs Returns Mock Data

**Given** I call `client.get_programs(parent_id, parent_type)`
**When** parent_type is "solution" or "portfolio"
**Then** it returns programs belonging to that parent

### AC5: get_teams Returns Mock Data

**Given** I call `client.get_teams(program_id)`
**When** using mock client
**Then** it returns teams belonging to that program

### AC6: check_user_role Returns Mock Result

**Given** I call `client.check_user_role(resource_type, resource_id, user_email)`
**When** using mock client
**Then** it returns mock result: `{has_access: bool, current_role: str | None}`

### AC7: grant_role Returns Success

**Given** I call `client.grant_role(resource_type, resource_id, user_email, role)`
**When** using mock client
**Then** it logs the action and returns success

### AC8: Response Schemas Use CamelModel

**Given** any response is returned
**When** serialized to JSON
**Then** all fields use camelCase format

---

## Tasks / Subtasks

- [ ] **Task 1: Create response schemas** (AC: #8)
  - [ ] 1.1 Create `app/schemas/align.py`
  - [ ] 1.2 Add Portfolio, Solution, Program, Team schemas
  - [ ] 1.3 Add AccessCheckResult, GrantRoleResult schemas
  - [ ] 1.4 All schemas inherit from CamelModel

- [ ] **Task 2: Create AlignClient** (AC: #1)
  - [ ] 2.1 Create `app/services/tools/align.py`
  - [ ] 2.2 Add `__init__` with use_mock parameter
  - [ ] 2.3 Add mock data constants

- [ ] **Task 3: Implement get_portfolios** (AC: #2)
  - [ ] 3.1 Add method signature
  - [ ] 3.2 Return mock portfolios list

- [ ] **Task 4: Implement get_solutions** (AC: #3)
  - [ ] 4.1 Add method signature
  - [ ] 4.2 Return mock solutions for portfolio

- [ ] **Task 5: Implement get_programs** (AC: #4)
  - [ ] 5.1 Add method signature
  - [ ] 5.2 Handle both "solution" and "portfolio" parent types
  - [ ] 5.3 Return mock programs

- [ ] **Task 6: Implement get_teams** (AC: #5)
  - [ ] 6.1 Add method signature
  - [ ] 6.2 Return mock teams for program

- [ ] **Task 7: Implement check_user_role** (AC: #6)
  - [ ] 7.1 Add method signature
  - [ ] 7.2 Return mock access check result

- [ ] **Task 8: Implement grant_role** (AC: #7)
  - [ ] 8.1 Add method signature
  - [ ] 8.2 Log action and return success

- [ ] **Task 9: Write unit tests**
  - [ ] 9.1 Create `tests/services/tools/test_align.py`
  - [ ] 9.2 Test all methods return expected mock data
  - [ ] 9.3 Test logging
  - [ ] 9.4 Test CamelCase serialization

- [ ] **Task 10: Verify and finalize**
  - [ ] 10.1 Run full test suite
  - [ ] 10.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Stories 4.1, 2a.3)

**From Story 4.1 (Mock Jira Adapter):**
- Pattern: `use_mock` parameter in constructor
- Default to `settings.use_mock_services`
- structlog logging for all operations
- Async methods for future real API calls

**From Story 2a.3 (Mock Confluence Adapter):**
- Similar mock client pattern
- Generic test data for spaces
- CamelModel for all responses

### Jira Align Hierarchy

Per PRD, Jira Align has a cascading hierarchy:
```
Portfolio
  └── Solution (SAFe)
        └── Program (ART)
              └── Team
```

### Response Schema Implementation

```python
# app/schemas/align.py

class Portfolio(CamelModel):
    """Jira Align portfolio."""
    id: str
    name: str


class Solution(CamelModel):
    """Jira Align solution (SAFe)."""
    id: str
    name: str
    portfolio_id: str


class Program(CamelModel):
    """Jira Align program (ART)."""
    id: str
    name: str
    parent_id: str
    parent_type: str  # "solution" or "portfolio"


class Team(CamelModel):
    """Jira Align team."""
    id: str
    name: str
    program_id: str


class AlignAccessResult(CamelModel):
    """Result of Align access check."""
    has_access: bool
    current_role: str | None = None


class AlignGrantResult(CamelModel):
    """Result of Align role grant."""
    success: bool
    message: str
```

### Mock Data

```python
MOCK_PORTFOLIOS = [
    Portfolio(id="port_1", name="Enterprise Portfolio"),
    Portfolio(id="port_2", name="Digital Portfolio"),
]

MOCK_SOLUTIONS = {
    "port_1": [
        Solution(id="sol_1", name="Customer Platform", portfolio_id="port_1"),
        Solution(id="sol_2", name="Internal Tools", portfolio_id="port_1"),
    ],
    "port_2": [
        Solution(id="sol_3", name="Mobile Apps", portfolio_id="port_2"),
    ],
}

MOCK_PROGRAMS = {
    "sol_1": [
        Program(id="prog_1", name="Web ART", parent_id="sol_1", parent_type="solution"),
        Program(id="prog_2", name="API ART", parent_id="sol_1", parent_type="solution"),
    ],
    # ... etc
}

MOCK_TEAMS = {
    "prog_1": [
        Team(id="team_1", name="Frontend Team", program_id="prog_1"),
        Team(id="team_2", name="Backend Team", program_id="prog_1"),
    ],
    # ... etc
}
```

### AlignClient Implementation

```python
class AlignClient:
    """Jira Align API client with mock support."""

    def __init__(self, use_mock: bool | None = None) -> None:
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services

    async def get_portfolios(self) -> list[Portfolio]:
        """Get all portfolios."""
        ...

    async def get_solutions(self, portfolio_id: str) -> list[Solution]:
        """Get solutions for a portfolio."""
        ...

    async def get_programs(
        self, parent_id: str, parent_type: str
    ) -> list[Program]:
        """Get programs for a solution or portfolio."""
        ...

    async def get_teams(self, program_id: str) -> list[Team]:
        """Get teams for a program."""
        ...

    async def check_user_role(
        self, resource_type: str, resource_id: str, user_email: str
    ) -> AlignAccessResult:
        """Check user's role on a resource."""
        ...

    async def grant_role(
        self, resource_type: str, resource_id: str, user_email: str, role: str
    ) -> AlignGrantResult:
        """Grant a role to a user on a resource."""
        ...
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports within `app/`:** Always relative
3. **Async:** Use `async def` for all methods
4. **Logging:** Use structlog with context binding

### Git Commit Pattern

```
[TOOLS-377] feat(align): add mock Jira Align adapter
```

### Dependencies

- Story 4.1 (Mock Jira Adapter) - COMPLETED (pattern reference)
- Story 2a.3 (Mock Confluence Adapter) - COMPLETED (pattern reference)

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.1]
- [Source: _bmad-output/planning-artifacts/prd.md#Jira Align Hierarchy]
