# Story 6.2: Miro Options Endpoints

Status: ready-for-dev

---

## Story

As a **frontend developer**,
I want **endpoints to fetch Miro resources**,
So that **I can populate dropdowns**.

---

## Acceptance Criteria

### AC1: Get Boards Endpoint

**Given** the app is running
**When** I call `GET /api/options/miro/boards`
**Then** response is 200 with options array

### AC2: Get Teams Endpoint

**Given** the app is running
**When** I call `GET /api/options/miro/teams`
**Then** response is 200 with options array

### AC3: Error Handling

**Given** the Miro client fails
**When** the endpoint handles the error
**Then** it returns appropriate error response

---

## Tasks / Subtasks

- [ ] **Task 1: Add MiroClient dependency** (AC: #1, #2)
  - [ ] 1.1 Add `get_miro_client` function to `app/api/deps.py`
  - [ ] 1.2 Use @lru_cache for caching

- [ ] **Task 2: Add Miro options endpoints** (AC: #1, #2)
  - [ ] 2.1 Add `GET /api/options/miro/boards` endpoint
  - [ ] 2.2 Add `GET /api/options/miro/teams` endpoint
  - [ ] 2.3 Return OptionsResponse with OptionItem list

- [ ] **Task 3: Write unit tests** (AC: #1, #2, #3)
  - [ ] 3.1 Test boards endpoint returns correct data
  - [ ] 3.2 Test teams endpoint returns correct data

- [ ] **Task 4: Verify and finalize**
  - [ ] 4.1 Run full test suite
  - [ ] 4.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.2)

**From Story 5.2 (Jira Align Options Endpoints):**
- Pattern: @lru_cache dependency injection
- OptionsResponse with list of OptionItem
- Endpoint in app/api/routes/options.py

### Dependency Pattern

```python
@lru_cache
def get_miro_client() -> MiroClient:
    """Get cached MiroClient instance."""
    return MiroClient()
```

### Endpoint Pattern

```python
@router.get("/miro/boards", response_model=OptionsResponse)
async def get_miro_boards(
    client: MiroClient = Depends(get_miro_client),  # noqa: B008
) -> OptionsResponse:
    """Get all Miro boards as options."""
    boards = await client.get_boards()
    return OptionsResponse(
        options=[OptionItem(value=b.id, label=b.name) for b in boards]
    )
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports:** Use relative imports for internal modules
3. **noqa B008:** Required for Depends() in function signatures

### Git Commit Pattern

```
[TOOLS-377] feat(options): add Miro options endpoints
```

### Dependencies

- Story 6.1 (Mock Miro Adapter) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.2]
