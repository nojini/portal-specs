# Story 5.2: Jira Align Options Endpoints

Status: ready-for-dev

---

## Story

As a **frontend developer**,
I want **endpoints to fetch Jira Align resources hierarchically**,
So that **I can populate cascading dropdowns**.

---

## Acceptance Criteria

### AC1: GET /api/options/align/portfolios

**Given** the app is running
**When** I call `GET /api/options/align/portfolios`
**Then** response is 200 with OptionsResponse containing portfolio options

### AC2: GET /api/options/align/solutions

**Given** a portfolio is selected
**When** I call `GET /api/options/align/solutions?portfolio_id={id}`
**Then** response is 200 with solutions for that portfolio (may be empty)

### AC3: GET /api/options/align/programs (solution parent)

**Given** a solution is selected
**When** I call `GET /api/options/align/programs?parent_id={id}&parent_type=solution`
**Then** response is 200 with programs for that solution

### AC4: GET /api/options/align/programs (portfolio parent)

**Given** a portfolio with no solution layer is selected
**When** I call `GET /api/options/align/programs?parent_id={id}&parent_type=portfolio`
**Then** response is 200 with programs directly under that portfolio

### AC5: GET /api/options/align/teams

**Given** a program is selected
**When** I call `GET /api/options/align/teams?program_id={id}`
**Then** response is 200 with teams for that program

### AC6: Empty Results

**Given** an id with no children exists
**When** I call any endpoint with that id
**Then** response is 200 with empty options array

### AC7: Dependency Injection

**Given** the endpoints need AlignClient
**When** they are called
**Then** the client is injected via `get_align_client` dependency

---

## Tasks / Subtasks

- [ ] **Task 1: Add AlignClient dependency** (AC: #7)
  - [ ] 1.1 Add `get_align_client` function to `app/api/deps.py`
  - [ ] 1.2 Use `@lru_cache` for singleton behavior

- [ ] **Task 2: Add align router to options.py** (AC: #1-6)
  - [ ] 2.1 Import AlignClient in options.py
  - [ ] 2.2 Add get_align_client dependency
  - [ ] 2.3 Implement `GET /api/options/align/portfolios`
  - [ ] 2.4 Implement `GET /api/options/align/solutions`
  - [ ] 2.5 Implement `GET /api/options/align/programs`
  - [ ] 2.6 Implement `GET /api/options/align/teams`

- [ ] **Task 3: Write unit tests**
  - [ ] 3.1 Create `tests/api/routes/test_options_align.py`
  - [ ] 3.2 Test portfolios endpoint returns mock data
  - [ ] 3.3 Test solutions endpoint filters by portfolio
  - [ ] 3.4 Test programs endpoint with solution parent
  - [ ] 3.5 Test programs endpoint with portfolio parent
  - [ ] 3.6 Test teams endpoint filters by program
  - [ ] 3.7 Test empty results for unknown IDs

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.1)

**From Story 5.1 (Mock Jira Align Adapter):**
- AlignClient exists at `app/services/tools/align.py`
- Methods available:
  - `get_portfolios()` → `list[Portfolio]`
  - `get_solutions(portfolio_id)` → `list[Solution]`
  - `get_programs(parent_id, parent_type)` → `list[Program]`
  - `get_teams(program_id)` → `list[Team]`

### Existing Pattern (From Story 2a.4, 4.2)

```python
# app/api/deps.py
@lru_cache
def get_align_client() -> AlignClient:
    """Get cached AlignClient instance."""
    return AlignClient()


# app/api/routes/options.py
@router.get("/align/portfolios", response_model=OptionsResponse)
async def get_align_portfolios(
    client: AlignClient = Depends(get_align_client),  # noqa: B008
) -> OptionsResponse:
    """Get Jira Align portfolios for dropdown population."""
    portfolios = await client.get_portfolios()
    return OptionsResponse(
        options=[
            OptionItem(value=p.id, label=p.name)
            for p in portfolios
        ]
    )


@router.get("/align/solutions", response_model=OptionsResponse)
async def get_align_solutions(
    portfolio_id: str,
    client: AlignClient = Depends(get_align_client),  # noqa: B008
) -> OptionsResponse:
    """Get Jira Align solutions for a portfolio."""
    solutions = await client.get_solutions(portfolio_id)
    return OptionsResponse(
        options=[
            OptionItem(value=s.id, label=s.name)
            for s in solutions
        ]
    )


@router.get("/align/programs", response_model=OptionsResponse)
async def get_align_programs(
    parent_id: str,
    parent_type: str,
    client: AlignClient = Depends(get_align_client),  # noqa: B008
) -> OptionsResponse:
    """Get Jira Align programs for a solution or portfolio."""
    programs = await client.get_programs(parent_id, parent_type)
    return OptionsResponse(
        options=[
            OptionItem(value=p.id, label=p.name)
            for p in programs
        ]
    )


@router.get("/align/teams", response_model=OptionsResponse)
async def get_align_teams(
    program_id: str,
    client: AlignClient = Depends(get_align_client),  # noqa: B008
) -> OptionsResponse:
    """Get Jira Align teams for a program."""
    teams = await client.get_teams(program_id)
    return OptionsResponse(
        options=[
            OptionItem(value=t.id, label=t.name)
            for t in teams
        ]
    )
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports within `app/`:** Always relative
3. **Async:** Use `async def` for all endpoints
4. **noqa:** Add `# noqa: B008` after `Depends()` calls

### Git Commit Pattern

```
[TOOLS-377] feat(options): add Jira Align options endpoints
```

### Dependencies

- Story 5.1 (Mock Jira Align Adapter) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.2]
