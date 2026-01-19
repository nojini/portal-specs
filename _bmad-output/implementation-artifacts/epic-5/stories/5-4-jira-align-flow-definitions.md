# Story 5.4: Jira Align Flow Definitions

Status: ready-for-dev

---

## Story

As a **user with a Jira Align problem**,
I want **predefined flows for common issues**,
So that **my problem can be diagnosed and resolved**.

---

## Acceptance Criteria

### AC1: Flow Definitions Directory Exists

**Given** the codebase
**When** I examine `app/core/flows/definitions/align/`
**Then** it contains flow definition files

### AC2: No Align Access Flow Exists

**Given** flow definitions exist
**When** I examine the no_align_access flow
**Then** it:
- Checks basic Jira Align access
- Auto-fixes if possible
- Creates ticket if cannot fix

### AC3: Missing Resource Access Flow Exists

**Given** flow definitions exist
**When** I examine the missing_resource_access flow
**Then** it:
- Prompts for resource type (portfolio, solution, program, team)
- Prompts for resource selection (dropdown)
- Prompts for expected role
- Checks current role vs expected
- Auto-fixes or creates ticket

### AC4: Flows Registered with Engine

**Given** the flows are defined
**When** load_all_flows is called
**Then** both Align flows are registered with the FlowEngine

### AC5: Role Options Defined

**Given** the missing_resource_access flow
**When** user selects expected role
**Then** options include: Portfolio Lead, Executive, CPO, RTE, PO, SM, Solution Architect, Tech Lead, Coach

---

## Tasks / Subtasks

- [ ] **Task 1: Create no_access.py flow** (AC: #2)
  - [ ] 1.1 Create `app/core/flows/definitions/align/no_access.py`
  - [ ] 1.2 Define check_align_access step with diagnostic
  - [ ] 1.3 Add already_has_access step
  - [ ] 1.4 Add auto_fix step
  - [ ] 1.5 Add create_ticket step
  - [ ] 1.6 Add ticket_template

- [ ] **Task 2: Create missing_resource_access.py flow** (AC: #3, #5)
  - [ ] 2.1 Create `app/core/flows/definitions/align/missing_resource_access.py`
  - [ ] 2.2 Define ALIGN_ROLE_OPTIONS constant
  - [ ] 2.3 Add select_resource_type step (radio)
  - [ ] 2.4 Add select_resource step (dropdown)
  - [ ] 2.5 Add select_role step (radio)
  - [ ] 2.6 Add check_role step with diagnostic
  - [ ] 2.7 Add auto_fix and create_ticket steps

- [ ] **Task 3: Update align __init__.py** (AC: #1)
  - [ ] 3.1 Export both flow definitions
  - [ ] 3.2 Export ALIGN_ROLE_OPTIONS

- [ ] **Task 4: Register flows in loader** (AC: #4)
  - [ ] 4.1 Import Align flows in `app/core/flows/__init__.py`
  - [ ] 4.2 Register both flows in load_all_flows

- [ ] **Task 5: Write unit tests**
  - [ ] 5.1 Create `tests/core/flows/definitions/align/` directory
  - [ ] 5.2 Test no_access flow structure
  - [ ] 5.3 Test missing_resource_access flow structure
  - [ ] 5.4 Test flows are registered correctly

- [ ] **Task 6: Verify and finalize**
  - [ ] 6.1 Run full test suite
  - [ ] 6.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.4)

**From Story 4.4 (Jira Flow Definitions):**
- Pattern: FlowDefinition with Steps, Conditions, ActionSpec
- InputSpec for user input collection
- TicketTemplate for ServiceNow tickets
- Hardcoded role options as OptionItem list

### Jira Align Role Options (per epics.md)

```python
ALIGN_ROLE_OPTIONS = [
    OptionItem(value="portfolio_lead", label="Portfolio Lead"),
    OptionItem(value="executive", label="Executive"),
    OptionItem(value="cpo", label="CPO"),
    OptionItem(value="rte", label="RTE"),
    OptionItem(value="po", label="PO"),
    OptionItem(value="sm", label="SM"),
    OptionItem(value="solution_architect", label="Solution Architect"),
    OptionItem(value="tech_lead", label="Tech Lead"),
    OptionItem(value="coach", label="Coach"),
]
```

### Resource Type Options

```python
RESOURCE_TYPE_OPTIONS = [
    OptionItem(value="portfolio", label="Portfolio"),
    OptionItem(value="solution", label="Solution"),
    OptionItem(value="program", label="Program"),
    OptionItem(value="team", label="Team"),
]
```

### Simplified Cascading Approach

For MVP, the missing_resource_access flow will:
1. Ask user to select resource type (radio)
2. Based on resource_type, dynamically load appropriate options
3. Then collect expected role

This avoids complex conditional step logic while still collecting necessary information.

### no_access.py Pattern

```python
align_no_access_flow = FlowDefinition(
    id="align_no_access",
    tool="jira_align",
    issue_type="no_align_access",
    steps=[
        Step(
            id="check_align_access",
            message="Let me check your Jira Align access status...",
            action=ActionSpec(
                type="diagnostic",
                service="align",
                method="check_user_role",  # Check at portfolio level
                params={"resource_type": "portfolio", "resource_id": "any"},
            ),
            conditions=[...],
        ),
        # ... similar to jira_no_access_flow
    ],
)
```

### missing_resource_access.py Pattern

```python
align_missing_resource_access_flow = FlowDefinition(
    id="align_missing_resource_access",
    tool="jira_align",
    issue_type="missing_resource_access",
    steps=[
        Step(
            id="select_resource_type",
            message="What type of Jira Align resource do you need access to?",
            input=InputSpec(
                id="resource_type",
                type="radio",
                label="Select resource type",
                options=RESOURCE_TYPE_OPTIONS,
                required=True,
            ),
            next_step="select_resource",
        ),
        Step(
            id="select_resource",
            message="Which specific resource do you need access to?",
            input=InputSpec(
                id="resource_id",
                type="select",
                label="Select resource",
                # Options loaded dynamically based on resource_type
                required=True,
            ),
            next_step="select_role",
        ),
        # ... continue with role selection and diagnostics
    ],
)
```

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Imports:** Use relative imports from `.....schemas.flow`
3. **Issue type:** Must match AI classification: "no_align_access", "missing_resource_access"

### Git Commit Pattern

```
[TOOLS-377] feat(flows): add Jira Align flow definitions
```

### Dependencies

- Story 5.1 (Mock Jira Align Adapter) - COMPLETED
- Story 5.3 (AI Classification for Jira Align) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 5.4]
