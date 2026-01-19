# Story 5.5: Confluence Flow Expansion

Status: ready-for-dev

---

## Story

As a **user with a Confluence problem**,
I want **complete flows for common issues**,
So that **my problem can be diagnosed and resolved**.

---

## Acceptance Criteria

### AC1: No Confluence Access Flow Exists

**Given** flow definitions exist
**When** I examine the no_confluence_access flow
**Then** it:
- Checks basic Confluence access (can user access any space?)
- Auto-fixes if possible
- Creates ticket if cannot fix

### AC2: Space Access Flow Has Permission Selection

**Given** the confluence_space_access flow
**When** user enters the flow
**Then** it prompts for:
- Space (dropdown from `/options/confluence/spaces`)
- Expected permission (hardcoded radio: View, Edit, Admin)

### AC3: Permission Options Defined

**Given** the space_access flow
**When** user selects expected permission
**Then** options include: View, Edit, Admin

### AC4: Flows Registered with Engine

**Given** the flows are defined
**When** load_all_flows is called
**Then** both Confluence flows are registered with the FlowEngine

### AC5: Directory Structure

**Given** the codebase
**When** I examine `app/core/flows/definitions/confluence/`
**Then** it contains:
- `no_access.py` (new)
- `space_access.py` (updated with permission selection)
- `__init__.py` (exports both flows and CONFLUENCE_PERMISSION_OPTIONS)

---

## Tasks / Subtasks

- [ ] **Task 1: Create no_access.py flow** (AC: #1)
  - [ ] 1.1 Create `app/core/flows/definitions/confluence/no_access.py`
  - [ ] 1.2 Define check_confluence_access step with diagnostic
  - [ ] 1.3 Add already_has_access step
  - [ ] 1.4 Add auto_fix step
  - [ ] 1.5 Add create_ticket step
  - [ ] 1.6 Add ticket_template

- [ ] **Task 2: Update space_access.py flow** (AC: #2, #3)
  - [ ] 2.1 Define CONFLUENCE_PERMISSION_OPTIONS constant
  - [ ] 2.2 Add select_permission step (radio) after confirm_space
  - [ ] 2.3 Update check_permissions to use expected_permission
  - [ ] 2.4 Update ticket_template to include permission

- [ ] **Task 3: Update confluence __init__.py** (AC: #5)
  - [ ] 3.1 Export confluence_no_access_flow
  - [ ] 3.2 Export CONFLUENCE_PERMISSION_OPTIONS

- [ ] **Task 4: Register flows in loader** (AC: #4)
  - [ ] 4.1 Import no_access flow in `app/core/flows/__init__.py`
  - [ ] 4.2 Register confluence_no_access_flow in load_all_flows

- [ ] **Task 5: Write unit tests**
  - [ ] 5.1 Create `tests/core/flows/test_confluence_flows.py`
  - [ ] 5.2 Test no_access flow structure
  - [ ] 5.3 Test space_access flow has permission selection
  - [ ] 5.4 Test flows are registered correctly

- [ ] **Task 6: Verify and finalize**
  - [ ] 6.1 Run full test suite
  - [ ] 6.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 5.4)

**From Story 5.4 (Jira Align Flow Definitions):**
- Pattern: FlowDefinition with Steps, Conditions, ActionSpec
- InputSpec for user input collection
- TicketTemplate for ServiceNow tickets
- Hardcoded options as OptionItem list

### Confluence Permission Options

```python
CONFLUENCE_PERMISSION_OPTIONS = [
    OptionItem(value="view", label="View"),
    OptionItem(value="edit", label="Edit"),
    OptionItem(value="admin", label="Admin"),
]
```

### no_access.py Pattern

```python
confluence_no_access_flow = FlowDefinition(
    id="confluence_no_access",
    tool="confluence",
    issue_type="no_confluence_access",
    steps=[
        Step(
            id="check_confluence_access",
            message="Let me check your Confluence access status...",
            action=ActionSpec(
                type="diagnostic",
                service="confluence",
                method="check_user_access",
                params={"space_key": "any"},  # Check any space to verify basic access
            ),
            conditions=[...],
        ),
        # ... similar to align_no_access_flow
    ],
)
```

### Updated space_access.py Pattern

```python
confluence_space_access_flow = FlowDefinition(
    id="confluence_space_access",
    tool="confluence",
    issue_type="space_access",
    steps=[
        Step(
            id="confirm_space",
            message="Which Confluence space do you need access to?",
            input=InputSpec(
                id="space_key",
                type="select",
                label="Select a space",
                required=True,
            ),
            next_step="select_permission",  # NEW: go to permission selection
        ),
        Step(
            id="select_permission",  # NEW STEP
            message="What permission level do you need?",
            input=InputSpec(
                id="expected_permission",
                type="radio",
                label="Select permission level",
                options=CONFLUENCE_PERMISSION_OPTIONS,
                required=True,
            ),
            next_step="check_permissions",
        ),
        # ... rest of flow
    ],
)
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports:** Use relative imports from `.....schemas.flow`
3. **Issue type:** Must match AI classification: "no_confluence_access", "space_access"

### Git Commit Pattern

```
[TOOLS-377] feat(flows): add Confluence no_access flow and permission selection
```

### Dependencies

- Story 2a-7 (Confluence Space Access Flow) - COMPLETED (base flow exists)
- Story 5.4 (Jira Align Flow Definitions) - COMPLETED (pattern reference)

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.5]
