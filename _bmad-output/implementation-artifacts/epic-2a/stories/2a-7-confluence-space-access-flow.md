# Story 2a.7: Confluence Space Access Flow

Status: review

---

## Story

As a **user who can't access a Confluence space**,
I want **the system to check my permissions and fix them**,
So that **I can access the space without waiting for support**.

---

## Acceptance Criteria

### AC1: Flow Definition Exists

**Given** the flow definition for "confluence/space_access"
**When** I examine it
**Then** it exists in `app/core/flows/definitions/confluence/space_access.py`
**And** it is a valid FlowDefinition with:
- `id`: "confluence_space_access"
- `tool`: "confluence"
- `issue_type`: "space_access"
- Complete step definitions

### AC2: Flow Steps Are Complete

**Given** the flow definition
**When** I examine its steps
**Then** it includes:
1. **confirm_space**: Confirm which space (dropdown if not extracted by AI)
2. **check_permissions**: Diagnostic action to check user's permissions
3. **auto_fix**: If fixable, grant access automatically
4. **confirm_success**: Confirm access was granted
5. **create_ticket**: If not fixable, create ServiceNow ticket

### AC3: Space Confirmation Step

**Given** user enters the space_access flow
**When** space was NOT extracted by AI classification
**Then** step shows:
- `message`: "Which Confluence space do you need access to?"
- `input`: type=select, options loaded from `/api/options/confluence/spaces`
- `next_step`: "check_permissions"

**Given** space WAS extracted by AI (e.g., "Marketing")
**When** flow starts
**Then** it confirms: "You need access to the Marketing space, correct?"
**And** offers Yes/No options

### AC4: Permission Check Diagnostic

**Given** the user confirmed the space
**When** diagnostics run
**Then** step executes action:
- `type`: "diagnostic"
- `service`: "confluence"
- `method`: "check_user_access"
- `params`: includes space_key and user context

**And** conditions route based on result:
- If `has_access: true` → flow completes (already has access)
- If `can_fix: true` → auto_fix step
- If `can_fix: false` → create_ticket step

### AC5: Auto-Fix Step

**Given** permissions can be auto-fixed
**When** auto-fix step executes
**Then** action is:
- `type`: "auto_fix"
- `service`: "confluence"
- `method`: "grant_access"
- `params`: space_key, user_email, permission level

**And** on success routes to confirm_success
**And** on failure routes to create_ticket

### AC6: Success Confirmation

**Given** access was granted successfully
**When** confirm_success step displays
**Then** message is: "Access to {space_name} has been granted. Please try accessing it now."
**And** flow completes (`next_step: null`)

### AC7: Ticket Creation Step

**Given** permissions cannot be auto-fixed
**When** create_ticket step executes
**Then** action is:
- `type`: "create_ticket"
- `service`: "servicenow"
- `method`: "create_ticket"

**And** ticket_template includes:
- summary_template: "Confluence Space Access Request - {{space_name}}"
- description_template: Full context with user, space, attempted checks
- category: "Access Request"

### AC8: Flow Registered with Engine

**Given** application starts
**When** FlowEngine is initialized
**Then** confluence_space_access flow is registered
**And** `engine.get_flow("confluence", "space_access")` returns the flow

---

## Tasks / Subtasks

- [x] **Task 1: Create flow definition directory** (AC: #1)
  - [x] 1.1 Create `app/core/flows/definitions/confluence/` directory if not exists
  - [x] 1.2 Create `__init__.py` in confluence directory
  - [x] 1.3 Create `space_access.py` file

- [x] **Task 2: Define flow steps** (AC: #2, #3, #4, #5, #6, #7)
  - [x] 2.1 Define `confirm_space` step with select input
  - [x] 2.2 Define `already_has_access` step for early exit
  - [x] 2.3 Define `check_permissions` step with diagnostic action
  - [x] 2.4 Define `auto_fix` step with auto_fix action
  - [x] 2.5 Define `confirm_success` step with completion message
  - [x] 2.6 Define `create_ticket` step with ticket action
  - [x] 2.7 Add conditions for branching logic

- [x] **Task 3: Create ticket template** (AC: #7)
  - [x] 3.1 Define TicketTemplate with summary and description templates
  - [x] 3.2 Include placeholders for {{space_name}}, {{user_email}}, {{diagnostic_results}}
  - [x] 3.3 Set appropriate category and subcategory

- [x] **Task 4: Create flow loader/registry** (AC: #8)
  - [x] 4.1 Create `app/core/flows/__init__.py` with flow registration
  - [x] 4.2 Export `load_all_flows()` function
  - [x] 4.3 Register confluence_space_access flow on engine initialization

- [x] **Task 5: Update deps.py for flow loading** (AC: #8)
  - [x] 5.1 Modify `get_flow_engine()` to load flows on initialization
  - [x] 5.2 Ensure flows are registered before engine is returned

- [x] **Task 6: Write unit tests** (AC: #1-#8)
  - [x] 6.1 Create `tests/core/flows/test_confluence_flows.py`
  - [x] 6.2 Test flow definition structure is valid
  - [x] 6.3 Test all steps have required fields
  - [x] 6.4 Test conditions route correctly
  - [x] 6.5 Test flow can be retrieved from engine
  - [x] 6.6 Test ticket template renders correctly

- [x] **Task 7: Verify and finalize** (AC: all)
  - [x] 7.1 Run full test suite - ensure no regressions
  - [x] 7.2 Run ruff linter - ensure passes
  - [x] 7.3 Verify flow exports correctly

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.5, 2a.6)

**From Story 2a.5 Flow Definition Template & Base Classes:**
- `app/schemas/flow.py` contains FlowDefinition, Step, ActionSpec, Condition, TicketTemplate, InputSpec
- ActionType = Literal["diagnostic", "api_call", "auto_fix", "create_ticket"]
- ConditionOperator = Literal["equals", "not_equals", "contains", "exists"]

**From Story 2a.6 Flow Engine Core Logic:**
- FlowEngine in `app/core/flow_engine.py`
- `register_flow()`, `get_flow()`, `get_step()`, `get_next_step()`
- `get_flow_engine()` factory in `app/api/deps.py` with `@lru_cache`

**From Story 2a.3 Mock Confluence Adapter:**
- ConfluenceClient in `app/services/tools/confluence.py`
- Methods: `get_spaces()`, `check_user_access()`, `grant_access()`
- Mock returns generic spaces: SPACE_A, SPACE_B, SPACE_C

**Infrastructure already in place:**
- 413 tests passing
- FlowEngine with condition evaluation
- Confluence mock client

### Complete Implementation Guide

```python
# app/core/flows/definitions/confluence/space_access.py
"""Confluence space access flow definition.

This flow handles users who cannot access a Confluence space.
It checks permissions and either auto-fixes or creates a ticket.
"""

from ....schemas.flow import (
    ActionSpec,
    Condition,
    FlowDefinition,
    InputSpec,
    Step,
    TicketTemplate,
)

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
                placeholder="Choose the space you need access to",
                required=True,
            ),
            next_step="check_permissions",
        ),
        Step(
            id="check_permissions",
            message="Checking your permissions for this space...",
            action=ActionSpec(
                type="diagnostic",
                service="confluence",
                method="check_user_access",
                params={},  # space_key and user injected at runtime
            ),
            conditions=[
                Condition(
                    field="has_access",
                    operator="equals",
                    value="true",
                    next_step="already_has_access",
                ),
                Condition(
                    field="can_fix",
                    operator="equals",
                    value="true",
                    next_step="auto_fix",
                ),
            ],
            next_step="create_ticket",  # default: can't auto-fix
        ),
        Step(
            id="already_has_access",
            message="Good news! You already have access to this space. "
            "If you're still having issues, please try clearing your browser cache "
            "or using an incognito window.",
        ),
        Step(
            id="auto_fix",
            message="Granting you access to the space...",
            action=ActionSpec(
                type="auto_fix",
                service="confluence",
                method="grant_access",
                params={},  # space_key and user injected at runtime
            ),
            conditions=[
                Condition(
                    field="success",
                    operator="equals",
                    value="true",
                    next_step="confirm_success",
                ),
            ],
            next_step="create_ticket",  # fallback if auto-fix fails
        ),
        Step(
            id="confirm_success",
            message="Access to the space has been granted. "
            "Please try accessing it now. "
            "It may take a few minutes for permissions to propagate.",
        ),
        Step(
            id="create_ticket",
            message="I wasn't able to automatically grant you access. "
            "I'm creating a support ticket for the team to assist you.",
            action=ActionSpec(
                type="create_ticket",
                service="servicenow",
                method="create_ticket",
                params={},
            ),
            next_step="ticket_created",
        ),
        Step(
            id="ticket_created",
            message="A support ticket has been created. "
            "The team will review your request and grant access. "
            "You'll receive an email notification when it's resolved.",
        ),
    ],
    ticket_template=TicketTemplate(
        summary_template="Confluence Space Access Request - {{space_name}}",
        description_template=(
            "User {{user_email}} is requesting access to Confluence space: {{space_name}}\n\n"
            "Issue Description: {{issue_description}}\n\n"
            "Diagnostic Results:\n{{diagnostic_results}}\n\n"
            "Auto-fix attempted: {{auto_fix_attempted}}\n"
            "Auto-fix result: {{auto_fix_result}}"
        ),
        category="Access Request",
        subcategory="Confluence",
    ),
)
```

### Flow Loader

```python
# app/core/flows/__init__.py
"""Flow definitions loader.

Loads all flow definitions and registers them with the FlowEngine.
"""

from ..flow_engine import FlowEngine
from .definitions.confluence.space_access import confluence_space_access_flow


def load_all_flows(engine: FlowEngine) -> None:
    """Register all flow definitions with the engine.

    Args:
        engine: FlowEngine instance to register flows with
    """
    # Confluence flows
    engine.register_flow(confluence_space_access_flow)

    # Future: Jira, Miro, Align flows will be added here
```

### Updated deps.py

```python
# Modify get_flow_engine in app/api/deps.py

@lru_cache
def get_flow_engine() -> FlowEngine:
    """Get singleton FlowEngine instance with all flows loaded.

    Returns FlowEngine with all flow definitions registered.
    Uses @lru_cache to ensure singleton behavior.
    """
    from ..core.flows import load_all_flows

    engine = FlowEngine()
    load_all_flows(engine)
    return engine
```

### Test Implementation

```python
# tests/core/flows/test_confluence_flows.py
"""Unit tests for Confluence flow definitions."""

import pytest

from app.core.flows import load_all_flows
from app.core.flows.definitions.confluence.space_access import confluence_space_access_flow
from app.core.flow_engine import FlowEngine


class TestConfluenceSpaceAccessFlow:
    """Tests for the confluence_space_access flow definition."""

    def test_flow_has_correct_metadata(self):
        """Flow has correct id, tool, and issue_type."""
        assert confluence_space_access_flow.id == "confluence_space_access"
        assert confluence_space_access_flow.tool == "confluence"
        assert confluence_space_access_flow.issue_type == "space_access"

    def test_flow_has_all_required_steps(self):
        """Flow contains all expected steps."""
        step_ids = [step.id for step in confluence_space_access_flow.steps]

        assert "confirm_space" in step_ids
        assert "check_permissions" in step_ids
        assert "already_has_access" in step_ids
        assert "auto_fix" in step_ids
        assert "confirm_success" in step_ids
        assert "create_ticket" in step_ids
        assert "ticket_created" in step_ids

    def test_confirm_space_step_has_input(self):
        """confirm_space step has select input for space selection."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "confirm_space")

        assert step.input is not None
        assert step.input.id == "space_key"
        assert step.input.type == "select"
        assert step.input.required is True
        assert step.next_step == "check_permissions"

    def test_check_permissions_step_has_diagnostic_action(self):
        """check_permissions step has diagnostic action."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "check_permissions")

        assert step.action is not None
        assert step.action.type == "diagnostic"
        assert step.action.service == "confluence"
        assert step.action.method == "check_user_access"

    def test_check_permissions_has_conditions(self):
        """check_permissions routes based on diagnostic result."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "check_permissions")

        assert step.conditions is not None
        assert len(step.conditions) >= 2

        # Check has_access condition
        has_access_cond = next(
            (c for c in step.conditions if c.field == "has_access"), None
        )
        assert has_access_cond is not None
        assert has_access_cond.next_step == "already_has_access"

        # Check can_fix condition
        can_fix_cond = next((c for c in step.conditions if c.field == "can_fix"), None)
        assert can_fix_cond is not None
        assert can_fix_cond.next_step == "auto_fix"

    def test_auto_fix_step_has_action(self):
        """auto_fix step has auto_fix action."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "auto_fix")

        assert step.action is not None
        assert step.action.type == "auto_fix"
        assert step.action.service == "confluence"
        assert step.action.method == "grant_access"

    def test_auto_fix_routes_to_success_or_ticket(self):
        """auto_fix routes to confirm_success on success, create_ticket on failure."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "auto_fix")

        assert step.conditions is not None
        success_cond = next((c for c in step.conditions if c.field == "success"), None)
        assert success_cond is not None
        assert success_cond.next_step == "confirm_success"

        # Default fallback
        assert step.next_step == "create_ticket"

    def test_create_ticket_step_has_action(self):
        """create_ticket step has create_ticket action."""
        step = next(s for s in confluence_space_access_flow.steps if s.id == "create_ticket")

        assert step.action is not None
        assert step.action.type == "create_ticket"
        assert step.action.service == "servicenow"

    def test_terminal_steps_have_no_next(self):
        """Terminal steps (success, already_has_access, ticket_created) have no next_step."""
        terminal_ids = ["already_has_access", "confirm_success", "ticket_created"]

        for step_id in terminal_ids:
            step = next(s for s in confluence_space_access_flow.steps if s.id == step_id)
            assert step.next_step is None, f"{step_id} should have no next_step"

    def test_ticket_template_exists(self):
        """Flow has a ticket template defined."""
        assert confluence_space_access_flow.ticket_template is not None
        assert "{{space_name}}" in confluence_space_access_flow.ticket_template.summary_template
        assert "{{user_email}}" in confluence_space_access_flow.ticket_template.description_template


class TestFlowLoader:
    """Tests for flow loading functionality."""

    def test_load_all_flows_registers_confluence_flow(self):
        """load_all_flows registers confluence_space_access flow."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("confluence", "space_access")
        assert flow.id == "confluence_space_access"

    def test_engine_can_navigate_confluence_flow(self):
        """FlowEngine can navigate through confluence flow steps."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("confluence", "space_access")

        # Start at confirm_space
        first_step = engine.get_step(flow, "confirm_space")
        assert first_step.id == "confirm_space"

        # Navigate to check_permissions
        next_step = engine.get_next_step(flow, "confirm_space", {"space_key": "SPACE_A"})
        assert next_step is not None
        assert next_step.id == "check_permissions"

        # If has_access=true, go to already_has_access
        next_step = engine.get_next_step(flow, "check_permissions", {"has_access": "true"})
        assert next_step is not None
        assert next_step.id == "already_has_access"

        # If can_fix=true, go to auto_fix
        next_step = engine.get_next_step(
            flow, "check_permissions", {"has_access": "false", "can_fix": "true"}
        )
        assert next_step is not None
        assert next_step.id == "auto_fix"

        # If neither, go to create_ticket
        next_step = engine.get_next_step(
            flow, "check_permissions", {"has_access": "false", "can_fix": "false"}
        )
        assert next_step is not None
        assert next_step.id == "create_ticket"
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ....schemas.flow import FlowDefinition`)
3. **External imports:** Always absolute (`from typing import Any`)
4. **Line length:** 100 characters max
5. **Linter:** ruff with E, F, I, UP, B, ASYNC rules

### Directory Structure After Implementation

```
app/
├── core/
│   ├── flow_engine.py          # Already exists from 2a.6
│   └── flows/
│       ├── __init__.py         # NEW: Flow loader
│       └── definitions/
│           ├── __init__.py     # NEW
│           └── confluence/
│               ├── __init__.py # NEW
│               └── space_access.py  # NEW: Flow definition

tests/
├── core/
│   ├── test_flow_engine.py     # Already exists from 2a.6
│   └── flows/
│       └── test_confluence_flows.py  # NEW
```

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(flows): add confluence space access flow definition
```

### Flow Visualization

```
                    ┌─────────────────┐
                    │  confirm_space  │
                    │  (select input) │
                    └────────┬────────┘
                             │
                             ▼
                   ┌──────────────────┐
                   │check_permissions │
                   │   (diagnostic)   │
                   └────────┬─────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
   has_access=true    can_fix=true      (default)
          │                 │                 │
          ▼                 ▼                 ▼
┌──────────────────┐ ┌───────────┐   ┌──────────────┐
│already_has_access│ │  auto_fix │   │create_ticket │
│    (terminal)    │ │(auto_fix) │   │(create_ticket│
└──────────────────┘ └─────┬─────┘   │   action)    │
                           │         └──────┬───────┘
                 ┌─────────┼───────┐        │
                 │         │       │        │
                 ▼         ▼       ▼        ▼
          success=true  (default)  ┌────────────────┐
                 │         │       │ ticket_created │
                 ▼         │       │   (terminal)   │
        ┌────────────────┐ │       └────────────────┘
        │confirm_success │ │
        │   (terminal)   │ │
        └────────────────┘ │
                           │
                           └──────────────────────────┘
```

### Important Notes

1. **Options loaded at runtime** - The select input doesn't include static options; they're fetched via API at runtime
2. **Params injected at runtime** - Action params like space_key and user_email are injected by session processing (Story 2a.11)
3. **Template variables** - Ticket template uses {{mustache}} syntax for variable substitution
4. **Terminal steps** - Steps with `next_step: None` end the flow
5. **Conditions evaluated in order** - First matching condition wins

### Dependencies

- Story 2a.5 (FlowDefinition schemas) - COMPLETED
- Story 2a.6 (FlowEngine) - COMPLETED
- Story 2a.3 (Mock Confluence Adapter) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Flow Definitions]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.7]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-5-flow-definition-template-base-classes.md]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-6-flow-engine-core-logic.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None - clean implementation.

### Completion Notes List

- Created flow definition directory structure under `app/core/flows/definitions/confluence/`
- Implemented `confluence_space_access_flow` with 7 steps covering the complete user journey
- Flow includes branching logic for: already has access, can auto-fix, create ticket
- Created TicketTemplate with placeholders for dynamic content
- Updated `app/core/flows/__init__.py` with `load_all_flows()` function
- Modified `get_flow_engine()` in deps.py to auto-load all flows on initialization
- 13 unit tests covering flow structure, step routing, and flow loader functionality
- All 426 tests pass (13 new + 413 existing)
- Ruff linter passes

### File List

- `app/core/flows/__init__.py` (MODIFIED - added load_all_flows)
- `app/core/flows/definitions/confluence/__init__.py` (NEW)
- `app/core/flows/definitions/confluence/space_access.py` (NEW)
- `app/api/deps.py` (MODIFIED - updated get_flow_engine)
- `tests/core/flows/__init__.py` (NEW)
- `tests/core/flows/test_confluence_flows.py` (NEW)

