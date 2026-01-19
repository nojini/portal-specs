# Story 4.4: Jira Flow Definitions (Core Set)

Status: completed

---

## Story

As a **user with a Jira problem**,
I want **predefined flows for common issues**,
So that **my problem can be diagnosed and resolved**.

---

## Acceptance Criteria

### AC1: Flow Definitions Exist

**Given** flow definitions exist in `app/core/flows/definitions/jira/`
**When** I examine them
**Then** they include flows for:
1. **No Jira access** - user can't access Jira at all
2. **Missing project access** - user expects a role on a project but doesn't have it

### AC2: No Jira Access Flow Structure

**Given** the "no_jira_access" flow
**When** I examine it
**Then** it is a valid FlowDefinition with:
- `id`: "jira_no_access"
- `tool`: "jira"
- `issue_type`: "no_jira_access"
- Complete step definitions

### AC3: No Jira Access Flow Steps

**Given** the no_jira_access flow definition
**When** I examine its steps
**Then** it includes:
1. **check_jira_access**: Diagnostic action to check user's Jira access
2. **already_has_access**: Early exit if user actually has access
3. **auto_fix**: Attempt to grant basic Jira access if possible
4. **confirm_success**: Confirm access was granted
5. **create_ticket**: If not fixable, create ServiceNow ticket

### AC4: Missing Project Access Flow Structure

**Given** the "missing_project_access" flow
**When** I examine it
**Then** it is a valid FlowDefinition with:
- `id`: "jira_missing_project_access"
- `tool`: "jira"
- `issue_type`: "missing_project_access"
- Complete step definitions

### AC5: Missing Project Access Collects Project and Role

**Given** user enters the missing_project_access flow
**When** the first steps execute
**Then** it prompts for:
- Project (dropdown from `/api/options/jira/projects`)
- Expected role (hardcoded dropdown: Admin, CPO/PO, Engineer, SM/RTE)

### AC6: Missing Project Access Diagnostics

**Given** project and role are collected
**When** diagnostics run
**Then** it checks user's current role vs expected role
**And** routes to auto-fix or ticket creation based on result

### AC7: Flows Follow 2a.5 Template

**Given** each flow definition
**When** I examine its structure
**Then** it follows the template from Epic 2a (Story 2a.5):
- FlowDefinition with id, tool, issue_type, steps, ticket_template
- Steps with id, message, input, action, conditions, next_step
- ActionSpec with type, service, method, params
- Conditions for branching logic

### AC8: Flows Registered with Engine

**Given** application starts
**When** FlowEngine is initialized
**Then** both Jira flows are registered
**And** `engine.get_flow("jira", "no_jira_access")` returns the flow
**And** `engine.get_flow("jira", "missing_project_access")` returns the flow

---

## Tasks / Subtasks

- [ ] **Task 1: Create Jira flow directory** (AC: #1)
  - [ ] 1.1 Create `app/core/flows/definitions/jira/` directory if not exists
  - [ ] 1.2 Create `__init__.py` with flow exports

- [ ] **Task 2: Create no_jira_access flow** (AC: #2, #3, #7)
  - [ ] 2.1 Create `app/core/flows/definitions/jira/no_access.py`
  - [ ] 2.2 Define `check_jira_access` step with diagnostic action
  - [ ] 2.3 Define `already_has_access` step for early exit
  - [ ] 2.4 Define `auto_fix` step with auto_fix action
  - [ ] 2.5 Define `confirm_success` step with completion message
  - [ ] 2.6 Define `create_ticket` step with ticket action
  - [ ] 2.7 Add conditions for branching logic
  - [ ] 2.8 Create ticket_template

- [ ] **Task 3: Create missing_project_access flow** (AC: #4, #5, #6, #7)
  - [ ] 3.1 Create `app/core/flows/definitions/jira/missing_project_access.py`
  - [ ] 3.2 Define `select_project` step with select input
  - [ ] 3.3 Define `select_role` step with hardcoded role options
  - [ ] 3.4 Define `check_role` step with diagnostic action
  - [ ] 3.5 Define `already_has_role` step for early exit
  - [ ] 3.6 Define `auto_fix` step with auto_fix action
  - [ ] 3.7 Define `confirm_success` step
  - [ ] 3.8 Define `create_ticket` step
  - [ ] 3.9 Add conditions for branching logic
  - [ ] 3.10 Create ticket_template

- [ ] **Task 4: Register flows with engine** (AC: #8)
  - [ ] 4.1 Update `app/core/flows/__init__.py` to import Jira flows
  - [ ] 4.2 Add Jira flows to `load_all_flows()` function

- [ ] **Task 5: Write unit tests** (AC: #1-#8)
  - [ ] 5.1 Create `tests/core/flows/test_jira_flows.py`
  - [ ] 5.2 Test no_jira_access flow structure
  - [ ] 5.3 Test no_jira_access flow steps and routing
  - [ ] 5.4 Test missing_project_access flow structure
  - [ ] 5.5 Test missing_project_access flow steps and routing
  - [ ] 5.6 Test flows registered with engine
  - [ ] 5.7 Test flow navigation through engine

- [ ] **Task 6: Verify and finalize** (AC: all)
  - [ ] 6.1 Run full test suite - ensure no regressions
  - [ ] 6.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (Story 4.3, 2a.7)

**From Story 4.3 (AI Classification for Jira):**
- `app/core/issue_types.py` - JIRA_ISSUE_TYPES with no_jira_access, missing_project_access, general
- Classification routes to these issue types with confidence scores

**From Story 2a.7 (Confluence Space Access Flow):**
- `app/core/flows/definitions/confluence/space_access.py` - Example flow pattern
- `app/core/flows/__init__.py` - `load_all_flows()` function
- Flow structure: FlowDefinition, Step, ActionSpec, Condition, TicketTemplate

**Infrastructure already in place:**
- `app/schemas/flow.py` - Flow schema models
- `app/core/flow_engine.py` - FlowEngine with register/get methods
- `app/api/deps.py` - `get_flow_engine()` with auto-loading
- `app/services/tools/jira.py` - JiraClient with get_projects, check_user_access, grant_access

### No Jira Access Flow Implementation

```python
# app/core/flows/definitions/jira/no_access.py
"""Jira no access flow definition.

This flow handles users who cannot access Jira at all.
It checks basic Jira access and either auto-fixes or creates a ticket.
"""

from ....schemas.flow import (
    ActionSpec,
    Condition,
    FlowDefinition,
    Step,
    TicketTemplate,
)

jira_no_access_flow = FlowDefinition(
    id="jira_no_access",
    tool="jira",
    issue_type="no_jira_access",
    steps=[
        Step(
            id="check_jira_access",
            message="Let me check your Jira access status...",
            action=ActionSpec(
                type="diagnostic",
                service="jira",
                method="check_jira_access",
                params={},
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
            next_step="create_ticket",
        ),
        Step(
            id="already_has_access",
            message="Good news! Your Jira account is active. "
            "If you're still having issues, please try clearing your browser cache "
            "or using an incognito window. You may also need to check your network connection.",
        ),
        Step(
            id="auto_fix",
            message="Provisioning your Jira access...",
            action=ActionSpec(
                type="auto_fix",
                service="jira",
                method="provision_access",
                params={},
            ),
            conditions=[
                Condition(
                    field="success",
                    operator="equals",
                    value="true",
                    next_step="confirm_success",
                ),
            ],
            next_step="create_ticket",
        ),
        Step(
            id="confirm_success",
            message="Your Jira access has been provisioned. "
            "Please try logging in now. It may take a few minutes for the changes to take effect.",
        ),
        Step(
            id="create_ticket",
            message="I wasn't able to automatically provision your Jira access. "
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
            "The team will review your Jira access request and provision your account. "
            "You'll receive an email notification when it's resolved.",
        ),
    ],
    ticket_template=TicketTemplate(
        summary_template="Jira Access Request - {{user_email}}",
        description_template=(
            "User {{user_email}} is requesting access to Jira.\n\n"
            "Issue Description: {{issue_description}}\n\n"
            "Diagnostic Results:\n{{diagnostic_results}}\n\n"
            "Auto-fix attempted: {{auto_fix_attempted}}\n"
            "Auto-fix result: {{auto_fix_result}}"
        ),
        category="Access Request",
        subcategory="Jira",
    ),
)
```

### Missing Project Access Flow Implementation

```python
# app/core/flows/definitions/jira/missing_project_access.py
"""Jira missing project access flow definition.

This flow handles users who need a specific role on a Jira project.
It collects project and role, checks current access, and auto-fixes or creates a ticket.
"""

from ....schemas.flow import (
    ActionSpec,
    Condition,
    FlowDefinition,
    InputSpec,
    Step,
    TicketTemplate,
)
from ....schemas.options import OptionItem

# Hardcoded role options per epics.md
JIRA_ROLE_OPTIONS = [
    OptionItem(value="admin", label="Admin"),
    OptionItem(value="cpo_po", label="CPO/PO"),
    OptionItem(value="engineer", label="Engineer"),
    OptionItem(value="sm_rte", label="SM/RTE"),
]

jira_missing_project_access_flow = FlowDefinition(
    id="jira_missing_project_access",
    tool="jira",
    issue_type="missing_project_access",
    steps=[
        Step(
            id="select_project",
            message="Which Jira project do you need access to?",
            input=InputSpec(
                id="project_key",
                type="select",
                label="Select a project",
                placeholder="Choose the project you need access to",
                required=True,
            ),
            next_step="select_role",
        ),
        Step(
            id="select_role",
            message="What role do you need on this project?",
            input=InputSpec(
                id="expected_role",
                type="radio",
                label="Select your expected role",
                options=JIRA_ROLE_OPTIONS,
                required=True,
            ),
            next_step="check_role",
        ),
        Step(
            id="check_role",
            message="Checking your current role on this project...",
            action=ActionSpec(
                type="diagnostic",
                service="jira",
                method="check_project_role",
                params={},
            ),
            conditions=[
                Condition(
                    field="has_role",
                    operator="equals",
                    value="true",
                    next_step="already_has_role",
                ),
                Condition(
                    field="can_fix",
                    operator="equals",
                    value="true",
                    next_step="auto_fix",
                ),
            ],
            next_step="create_ticket",
        ),
        Step(
            id="already_has_role",
            message="Good news! You already have the requested role on this project. "
            "If you're still unable to perform certain actions, "
            "it may be a permission configuration issue. Please try refreshing the page.",
        ),
        Step(
            id="auto_fix",
            message="Granting you the requested role on this project...",
            action=ActionSpec(
                type="auto_fix",
                service="jira",
                method="grant_project_role",
                params={},
            ),
            conditions=[
                Condition(
                    field="success",
                    operator="equals",
                    value="true",
                    next_step="confirm_success",
                ),
            ],
            next_step="create_ticket",
        ),
        Step(
            id="confirm_success",
            message="Your role has been granted on the project. "
            "Please try accessing the project now. "
            "It may take a few minutes for permissions to propagate.",
        ),
        Step(
            id="create_ticket",
            message="I wasn't able to automatically grant you the role. "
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
            "The team will review your request and grant the appropriate access. "
            "You'll receive an email notification when it's resolved.",
        ),
    ],
    ticket_template=TicketTemplate(
        summary_template="Jira Project Role Request - {{project_name}} - {{expected_role}}",
        description_template=(
            "User {{user_email}} is requesting the {{expected_role}} role "
            "on Jira project: {{project_name}} ({{project_key}})\n\n"
            "Issue Description: {{issue_description}}\n\n"
            "Current Role: {{current_role}}\n"
            "Requested Role: {{expected_role}}\n\n"
            "Diagnostic Results:\n{{diagnostic_results}}\n\n"
            "Auto-fix attempted: {{auto_fix_attempted}}\n"
            "Auto-fix result: {{auto_fix_result}}"
        ),
        category="Access Request",
        subcategory="Jira",
    ),
)
```

### Flow Loader Update

```python
# app/core/flows/__init__.py (update)
"""Flow definitions loader.

Loads all flow definitions and registers them with the FlowEngine.
"""

from ..flow_engine import FlowEngine
from .definitions.confluence.space_access import confluence_space_access_flow
from .definitions.jira.missing_project_access import jira_missing_project_access_flow
from .definitions.jira.no_access import jira_no_access_flow


def load_all_flows(engine: FlowEngine) -> None:
    """Register all flow definitions with the engine.

    Args:
        engine: FlowEngine instance to register flows with
    """
    # Confluence flows
    engine.register_flow(confluence_space_access_flow)

    # Jira flows
    engine.register_flow(jira_no_access_flow)
    engine.register_flow(jira_missing_project_access_flow)
```

### Test Implementation

```python
# tests/core/flows/test_jira_flows.py
"""Unit tests for Jira flow definitions."""

import pytest

from app.core.flows import load_all_flows
from app.core.flows.definitions.jira.no_access import jira_no_access_flow
from app.core.flows.definitions.jira.missing_project_access import (
    jira_missing_project_access_flow,
    JIRA_ROLE_OPTIONS,
)
from app.core.flow_engine import FlowEngine


class TestJiraNoAccessFlow:
    """Tests for the jira_no_access flow definition."""

    def test_flow_has_correct_metadata(self):
        """Flow has correct id, tool, and issue_type."""
        assert jira_no_access_flow.id == "jira_no_access"
        assert jira_no_access_flow.tool == "jira"
        assert jira_no_access_flow.issue_type == "no_jira_access"

    def test_flow_has_all_required_steps(self):
        """Flow contains all expected steps."""
        step_ids = [step.id for step in jira_no_access_flow.steps]

        assert "check_jira_access" in step_ids
        assert "already_has_access" in step_ids
        assert "auto_fix" in step_ids
        assert "confirm_success" in step_ids
        assert "create_ticket" in step_ids
        assert "ticket_created" in step_ids

    def test_check_jira_access_has_diagnostic_action(self):
        """check_jira_access step has diagnostic action."""
        step = next(s for s in jira_no_access_flow.steps if s.id == "check_jira_access")

        assert step.action is not None
        assert step.action.type == "diagnostic"
        assert step.action.service == "jira"
        assert step.action.method == "check_jira_access"

    def test_check_jira_access_has_conditions(self):
        """check_jira_access routes based on diagnostic result."""
        step = next(s for s in jira_no_access_flow.steps if s.id == "check_jira_access")

        assert step.conditions is not None
        assert len(step.conditions) >= 2

    def test_ticket_template_exists(self):
        """Flow has a ticket template defined."""
        assert jira_no_access_flow.ticket_template is not None
        assert "{{user_email}}" in jira_no_access_flow.ticket_template.summary_template


class TestJiraMissingProjectAccessFlow:
    """Tests for the jira_missing_project_access flow definition."""

    def test_flow_has_correct_metadata(self):
        """Flow has correct id, tool, and issue_type."""
        assert jira_missing_project_access_flow.id == "jira_missing_project_access"
        assert jira_missing_project_access_flow.tool == "jira"
        assert jira_missing_project_access_flow.issue_type == "missing_project_access"

    def test_flow_has_all_required_steps(self):
        """Flow contains all expected steps."""
        step_ids = [step.id for step in jira_missing_project_access_flow.steps]

        assert "select_project" in step_ids
        assert "select_role" in step_ids
        assert "check_role" in step_ids
        assert "already_has_role" in step_ids
        assert "auto_fix" in step_ids
        assert "confirm_success" in step_ids
        assert "create_ticket" in step_ids
        assert "ticket_created" in step_ids

    def test_select_project_has_select_input(self):
        """select_project step has select input for project selection."""
        step = next(s for s in jira_missing_project_access_flow.steps if s.id == "select_project")

        assert step.input is not None
        assert step.input.id == "project_key"
        assert step.input.type == "select"
        assert step.input.required is True
        assert step.next_step == "select_role"

    def test_select_role_has_radio_input(self):
        """select_role step has radio input with hardcoded role options."""
        step = next(s for s in jira_missing_project_access_flow.steps if s.id == "select_role")

        assert step.input is not None
        assert step.input.id == "expected_role"
        assert step.input.type == "radio"
        assert step.input.options is not None
        assert len(step.input.options) == 4

    def test_role_options_are_correct(self):
        """Role options match the required values."""
        role_values = [opt.value for opt in JIRA_ROLE_OPTIONS]

        assert "admin" in role_values
        assert "cpo_po" in role_values
        assert "engineer" in role_values
        assert "sm_rte" in role_values

    def test_check_role_has_diagnostic_action(self):
        """check_role step has diagnostic action."""
        step = next(s for s in jira_missing_project_access_flow.steps if s.id == "check_role")

        assert step.action is not None
        assert step.action.type == "diagnostic"
        assert step.action.service == "jira"
        assert step.action.method == "check_project_role"

    def test_ticket_template_includes_project_and_role(self):
        """Ticket template includes project and role placeholders."""
        template = jira_missing_project_access_flow.ticket_template

        assert template is not None
        assert "{{project_name}}" in template.summary_template
        assert "{{expected_role}}" in template.summary_template
        assert "{{project_key}}" in template.description_template


class TestJiraFlowLoader:
    """Tests for Jira flow loading functionality."""

    def test_load_all_flows_registers_jira_no_access(self):
        """load_all_flows registers jira_no_access flow."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("jira", "no_jira_access")
        assert flow.id == "jira_no_access"

    def test_load_all_flows_registers_jira_missing_project_access(self):
        """load_all_flows registers jira_missing_project_access flow."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("jira", "missing_project_access")
        assert flow.id == "jira_missing_project_access"

    def test_engine_can_navigate_no_access_flow(self):
        """FlowEngine can navigate through no_access flow steps."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("jira", "no_jira_access")

        # If has_access=true, go to already_has_access
        next_step = engine.get_next_step(flow, "check_jira_access", {"has_access": "true"})
        assert next_step is not None
        assert next_step.id == "already_has_access"

        # If can_fix=true, go to auto_fix
        next_step = engine.get_next_step(
            flow, "check_jira_access", {"has_access": "false", "can_fix": "true"}
        )
        assert next_step is not None
        assert next_step.id == "auto_fix"

    def test_engine_can_navigate_missing_project_access_flow(self):
        """FlowEngine can navigate through missing_project_access flow steps."""
        engine = FlowEngine()
        load_all_flows(engine)

        flow = engine.get_flow("jira", "missing_project_access")

        # Start at select_project -> select_role
        next_step = engine.get_next_step(flow, "select_project", {"project_key": "PROJ_A"})
        assert next_step is not None
        assert next_step.id == "select_role"

        # select_role -> check_role
        next_step = engine.get_next_step(flow, "select_role", {"expected_role": "engineer"})
        assert next_step is not None
        assert next_step.id == "check_role"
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
│   └── flows/
│       ├── __init__.py              # UPDATED: Added Jira flow imports
│       └── definitions/
│           ├── confluence/
│           │   └── space_access.py  # Already exists
│           └── jira/
│               ├── __init__.py      # NEW
│               ├── no_access.py     # NEW
│               └── missing_project_access.py  # NEW

tests/
├── core/
│   └── flows/
│       ├── test_confluence_flows.py  # Already exists
│       └── test_jira_flows.py        # NEW
```

### Git Commit Pattern

Epic 4 belongs to TOOLS-377:
```
[TOOLS-377] feat(flows): add Jira flow definitions (no_access, missing_project_access)
```

### Flow Visualizations

**No Jira Access Flow:**
```
┌────────────────────┐
│ check_jira_access  │
│    (diagnostic)    │
└─────────┬──────────┘
          │
    ┌─────┼──────┐
    │     │      │
    ▼     ▼      ▼
has_access can_fix (default)
  =true   =true
    │     │      │
    ▼     ▼      ▼
┌─────────┐ ┌────────┐ ┌─────────────┐
│already_ │ │auto_fix│ │create_ticket│
│has_acc. │ │        │ └──────┬──────┘
└─────────┘ └───┬────┘        │
                │             ▼
          ┌─────┼─────┐ ┌──────────────┐
          │     │     │ │ticket_created│
          ▼     ▼     │ └──────────────┘
      success (default)
       =true
          │     │
          ▼     │
   ┌──────────┐ │
   │ confirm_ │ │
   │ success  │ │
   └──────────┘ │
                └──────────────────────────┘
```

**Missing Project Access Flow:**
```
┌────────────────┐
│ select_project │
│ (select input) │
└───────┬────────┘
        │
        ▼
┌───────────────┐
│  select_role  │
│ (radio input) │
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  check_role   │
│ (diagnostic)  │
└───────┬───────┘
        │
  ┌─────┼──────┐
  │     │      │
  ▼     ▼      ▼
has_role can_fix (default)
 =true  =true
  │     │      │
  ▼     ▼      ▼
[already_has_role] [auto_fix] [create_ticket]
                       │            │
                 success=true  [ticket_created]
                       │
               [confirm_success]
```

### Important Notes

1. **Options loaded at runtime** - Project select input options are fetched via `/api/options/jira/projects`
2. **Role options hardcoded** - Per epics.md: Admin, CPO/PO, Engineer, SM/RTE
3. **Params injected at runtime** - Action params like project_key and user_email are injected by session processing
4. **Template variables** - Ticket template uses {{mustache}} syntax
5. **Dependency on Story 4.5** - Actual diagnostic methods (check_jira_access, check_project_role) are in Story 4.5

### Dependencies

- Story 2a.5 (FlowDefinition schemas) - COMPLETED
- Story 2a.6 (FlowEngine) - COMPLETED
- Story 4.1 (Mock Jira Adapter) - COMPLETED
- Story 4.2 (Jira Options Endpoint) - COMPLETED
- Story 4.3 (AI Classification for Jira) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Flow Definitions]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 4.4]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-5-flow-definition-template-base-classes.md]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-7-confluence-space-access-flow.md]
- [Source: _bmad-output/implementation-artifacts/epic-4/stories/4-1-mock-jira-cloud-adapter.md]
- [Source: _bmad-output/implementation-artifacts/epic-4/stories/4-3-ai-classification-for-jira.md]

---

## Dev Agent Record

### Agent Model Used

claude-opus-4-5-20251101

### Debug Log References

None - implementation proceeded without errors.

### Completion Notes List

1. **Created jira_no_access_flow** in `app/core/flows/definitions/jira/no_access.py`
   - 6 steps: check_jira_access, already_has_access, auto_fix, confirm_success, create_ticket, ticket_created
   - Diagnostic action for check_jira_access
   - Auto-fix action for provision_access
2. **Created jira_missing_project_access_flow** in `app/core/flows/definitions/jira/missing_project_access.py`
   - 8 steps: select_project, select_role, check_role, already_has_role, auto_fix, confirm_success, create_ticket, ticket_created
   - Project selection via select input (options from API)
   - Role selection via radio input (hardcoded: Admin, CPO/PO, Engineer, SM/RTE)
   - Diagnostic action for check_project_role
3. **Exported flows** from `app/core/flows/definitions/jira/__init__.py`
4. **Updated flow loader** in `app/core/flows/__init__.py` to register both Jira flows
5. **Created 20 unit tests** in `tests/core/flows/test_jira_flows.py`
   - 8 tests for no_access flow structure
   - 8 tests for missing_project_access flow structure
   - 4 tests for flow loader and navigation
6. **All 20 tests pass**
7. **Ruff linter passes** with no errors

### File List

**New Files:**
- `app/core/flows/definitions/jira/no_access.py` - No Jira access flow definition
- `app/core/flows/definitions/jira/missing_project_access.py` - Missing project access flow
- `tests/core/flows/test_jira_flows.py` - Jira flow tests

**Modified Files:**
- `app/core/flows/definitions/jira/__init__.py` - Export Jira flows
- `app/core/flows/__init__.py` - Register Jira flows with load_all_flows()

### Change Log

- 2026-01-19: Implemented Jira flow definitions per Story 4.4
