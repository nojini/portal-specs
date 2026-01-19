# Story 6.4: Miro Flow Definitions

Status: ready-for-dev

---

## Story

As a **user with a Miro problem**,
I want **predefined flows for common issues**,
So that **my problem can be diagnosed and resolved**.

---

## Acceptance Criteria

### AC1: No Miro Access Flow

**Given** flow definitions exist in `app/core/flows/definitions/miro/`
**When** I examine them
**Then** they include a flow for "No Miro access" (no_miro_access)

### AC2: Missing Resource Access Flow

**Given** flow definitions exist in `app/core/flows/definitions/miro/`
**When** I examine them
**Then** they include a flow for "Missing resource access" (missing_resource_access)

### AC3: Missing Resource Access Flow Prompts

**Given** the "missing resource access" flow
**When** user enters it
**Then** it prompts for:
- Resource type (hardcoded dropdown: Board, Team)
- Resource (dropdown from corresponding options endpoint)
- Expected role (hardcoded dropdown: Editor, Viewer, Commenter)

### AC4: Diagnostic and Resolution Flow

**Given** resource and role are collected
**When** diagnostics run
**Then** it checks user's current access vs expected
**And** routes to auto-fix or ticket creation

---

## Tasks / Subtasks

- [ ] **Task 1: Create no_access flow** (AC: #1)
  - [ ] 1.1 Create `app/core/flows/definitions/miro/no_access.py`
  - [ ] 1.2 Define miro_no_access_flow with check, auto-fix, ticket steps

- [ ] **Task 2: Create missing_resource_access flow** (AC: #2, #3, #4)
  - [ ] 2.1 Create `app/core/flows/definitions/miro/missing_resource_access.py`
  - [ ] 2.2 Define RESOURCE_TYPE_OPTIONS (Board, Team)
  - [ ] 2.3 Define MIRO_ROLE_OPTIONS (Editor, Viewer, Commenter)
  - [ ] 2.4 Define miro_missing_resource_access_flow with input steps

- [ ] **Task 3: Update __init__.py** (AC: #1, #2)
  - [ ] 3.1 Export flows in miro/__init__.py
  - [ ] 3.2 Register flows in definitions/__init__.py

- [ ] **Task 4: Register in flow engine**
  - [ ] 4.1 Add miro flows to load_all_flows function

- [ ] **Task 5: Write unit tests**
  - [ ] 5.1 Test no_access flow structure
  - [ ] 5.2 Test missing_resource_access flow structure
  - [ ] 5.3 Test flows registered in engine

- [ ] **Task 6: Verify and finalize**
  - [ ] 6.1 Run full test suite
  - [ ] 6.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.4)

**From Story 5.4 (Jira Align Flow Definitions):**
- Pattern: FlowDefinition with Steps, Actions, Conditions
- Resource type and role options as lists
- Diagnostic action calls client methods
- Auto-fix action grants roles

### No Access Flow Pattern

```python
miro_no_access_flow = FlowDefinition(
    id="miro_no_access",
    tool="miro",
    issue_type="no_miro_access",
    steps=[
        Step(id="check_miro_access", ...),
        Step(id="already_has_access", ...),
        Step(id="auto_fix", ...),
        Step(id="confirm_success", ...),
        Step(id="create_ticket", ...),
        Step(id="ticket_created", ...),
    ],
    ticket_template=TicketTemplate(...),
)
```

### Missing Resource Access Flow Pattern

```python
RESOURCE_TYPE_OPTIONS = [
    OptionItem(value="board", label="Board"),
    OptionItem(value="team", label="Team"),
]

MIRO_ROLE_OPTIONS = [
    OptionItem(value="editor", label="Editor"),
    OptionItem(value="viewer", label="Viewer"),
    OptionItem(value="commenter", label="Commenter"),
]

miro_missing_resource_access_flow = FlowDefinition(
    id="miro_missing_resource_access",
    tool="miro",
    issue_type="missing_resource_access",
    steps=[
        Step(id="select_resource_type", ...),
        Step(id="select_resource", ...),
        Step(id="select_role", ...),
        Step(id="check_access", ...),
        Step(id="already_has_access", ...),
        Step(id="auto_fix", ...),
        Step(id="confirm_success", ...),
        Step(id="create_ticket", ...),
        Step(id="ticket_created", ...),
    ],
    ticket_template=TicketTemplate(...),
)
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Tool = "miro"**: Must match classifier output
3. **Issue types match classifier**: no_miro_access, missing_resource_access

### Git Commit Pattern

```
[TOOLS-377] feat(flows): add Miro flow definitions
```

### Dependencies

- Story 6.3 (AI Classification for Miro) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.4]
