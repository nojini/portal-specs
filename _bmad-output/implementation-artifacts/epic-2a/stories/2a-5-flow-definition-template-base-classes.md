# Story 2a.5: Flow Definition Template & Base Classes

Status: review

---

## Story

As a **developer**,
I want **Pydantic models for flow definitions**,
So that **I can define flows with type safety**.

---

## Acceptance Criteria

### AC1: FlowDefinition Model Exists

**Given** `app/schemas/flow.py` contains FlowDefinition
**When** I define a flow
**Then** it includes:
- `id`: unique flow identifier (str)
- `tool`: which tool this flow belongs to (str)
- `issue_type`: what issue this flow handles (str)
- `steps`: list of Step objects

### AC2: Step Model Exists

**Given** Step model exists
**When** I define a step
**Then** it includes:
- `id`: step identifier (str)
- `message`: text to display (str)
- `input`: InputSpec | None
- `action`: ActionSpec | None (diagnostic check, API call, etc.)
- `next_step`: str | None (or conditions for branching)

### AC3: ActionSpec Model Exists

**Given** ActionSpec model exists
**When** I define an action
**Then** it includes:
- `type`: "diagnostic", "api_call", "auto_fix", "create_ticket"
- `service`: which service to call (str)
- `method`: method name (str)
- `params`: dict of parameters

### AC4: All Models Inherit CamelModel

**Given** any flow-related model is defined
**When** serialized to JSON
**Then** all fields use camelCase format (per CamelModel pattern)

### AC5: Condition Model Supports Branching

**Given** a step needs conditional branching
**When** I define conditions
**Then** Condition model includes:
- `field`: which answer field to check (str)
- `operator`: "equals", "not_equals", "contains", "exists" (str)
- `value`: expected value (str | None)
- `next_step`: step to go to if condition matches (str)

### AC6: TicketTemplate Model for Escalation

**Given** a flow reaches ticket creation
**When** TicketTemplate is used
**Then** it includes:
- `summary_template`: str (with {{placeholders}})
- `description_template`: str (with {{placeholders}})
- `category`: str
- `subcategory`: str | None

---

## Tasks / Subtasks

- [x] **Task 1: Create flow schema file** (AC: #1, #4)
  - [x] 1.1 Create `app/schemas/flow.py`
  - [x] 1.2 Import CamelModel from base
  - [x] 1.3 Define `FlowDefinition` model with id, tool, issue_type, steps
  - [x] 1.4 Add type hints using Python 3.12 syntax (`str | None`)

- [x] **Task 2: Create Step model** (AC: #2, #4)
  - [x] 2.1 Define `Step` model with id, message, input, action, next_step
  - [x] 2.2 Use `InputSpec | None` for input field (reuse existing from session.py or create)
  - [x] 2.3 Use `ActionSpec | None` for action field
  - [x] 2.4 Use `str | None` for next_step field

- [x] **Task 3: Create ActionSpec model** (AC: #3, #4)
  - [x] 3.1 Define `ActionType` as Literal["diagnostic", "api_call", "auto_fix", "create_ticket"]
  - [x] 3.2 Define `ActionSpec` model with type, service, method, params
  - [x] 3.3 params should be `dict[str, Any]` with default `{}`

- [x] **Task 4: Create Condition model** (AC: #5, #4)
  - [x] 4.1 Define `ConditionOperator` as Literal["equals", "not_equals", "contains", "exists"]
  - [x] 4.2 Define `Condition` model with field, operator, value, next_step
  - [x] 4.3 Update Step to have `conditions: list[Condition] | None`

- [x] **Task 5: Create TicketTemplate model** (AC: #6, #4)
  - [x] 5.1 Define `TicketTemplate` model with summary_template, description_template, category, subcategory
  - [x] 5.2 Add TicketTemplate as optional field in FlowDefinition

- [x] **Task 6: Verify InputSpec integration** (AC: #2, #4)
  - [x] 6.1 Check if InputSpec already exists in `app/schemas/session.py`
  - [x] 6.2 If exists, import and reuse; if not, define in flow.py
  - [x] 6.3 Ensure InputSpec has: id, type, label, placeholder, options, required

- [x] **Task 7: Write unit tests for schemas** (AC: #1-#6)
  - [x] 7.1 Create `tests/schemas/test_flow.py`
  - [x] 7.2 Test FlowDefinition serialization (camelCase)
  - [x] 7.3 Test Step serialization with optional fields
  - [x] 7.4 Test ActionSpec serialization
  - [x] 7.5 Test Condition serialization
  - [x] 7.6 Test TicketTemplate serialization
  - [x] 7.7 Test nested model serialization (FlowDefinition with Steps with Actions)

- [x] **Task 8: Create flow definitions directory structure** (AC: #1)
  - [x] 8.1 Create `app/core/flows/` directory
  - [x] 8.2 Create `app/core/flows/__init__.py`
  - [x] 8.3 Create `app/core/flows/definitions/` directory
  - [x] 8.4 Create `app/core/flows/definitions/__init__.py`
  - [x] 8.5 Create placeholder directories for each tool: `jira/`, `confluence/`, `miro/`, `align/`

- [x] **Task 9: Verify and finalize** (AC: all)
  - [x] 9.1 Run full test suite - ensure no regressions
  - [x] 9.2 Run ruff linter - ensure passes
  - [x] 9.3 Verify all models export from schemas package
  - [x] 9.4 Verify directory structure matches architecture spec

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.4)

From Story 2a.4 Confluence Options Endpoint:

**Infrastructure already in place:**
- `app/schemas/base.py` - CamelModel base class
- `app/schemas/options.py` - OptionItem, OptionsResponse
- `app/schemas/session.py` - Session schemas (may have InputSpec)
- `app/schemas/confluence.py` - ConfluenceSpace, SpacesResponse
- 379 tests passing
- Full test and linter infrastructure working

**Git patterns from recent commits:**
```
bc006b8 chore: update story 2a-4-confluence-options-endpoint to review
6ad2110 chore: update sprint-status 2a-4-confluence-options-endpoint to in-progress
14c6001 [TOOLS-377] chore: update sprint-status and create story 2a.4
```

Commit pattern for this epic: `[TOOLS-377] feat(flows): add flow definition Pydantic models`

### Architecture Requirements

From Architecture document:

**Flow Definition Structure:**
```python
# app/core/flows/definitions/base.py
from pydantic import BaseModel
from typing import Literal

class InputSpec(BaseModel):
    id: str
    type: Literal["text", "select", "multi-select", "user-search", "radio"]
    label: str
    placeholder: str | None = None
    options: list[OptionItem] | None = None
    required: bool = True

class Step(BaseModel):
    id: str
    message: str
    input: InputSpec | None = None
    next_step: str | None = None
    action: ActionSpec | None = None
    conditions: list[Condition] | None = None

class FlowDefinition(BaseModel):
    id: str
    tool: str
    issue_type: str
    steps: list[Step]
    ticket_template: TicketTemplate
```

**Directory Structure per Architecture:**
```
app/
├── core/
│   └── flows/
│       ├── __init__.py
│       ├── loader.py             # Load definitions (future story)
│       └── definitions/
│           ├── __init__.py
│           ├── jira/
│           ├── align/
│           ├── confluence/
│           └── miro/
├── schemas/
│   └── flow.py                   # Pydantic models for flow definitions
```

### Complete Schema Implementation

```python
# app/schemas/flow.py
"""Pydantic models for flow definitions.

These models define the structure of flows that guide users through
diagnostic and resolution processes for each tool.
"""

from typing import Any, Literal

from .base import CamelModel
from .options import OptionItem


# Type aliases for clarity
ActionType = Literal["diagnostic", "api_call", "auto_fix", "create_ticket"]
ConditionOperator = Literal["equals", "not_equals", "contains", "exists"]
InputType = Literal["text", "select", "multi-select", "user-search", "radio"]


class InputSpec(CamelModel):
    """Specification for user input in a flow step.

    Attributes:
        id: Unique identifier for this input
        type: Type of input control to render
        label: Display label for the input
        placeholder: Placeholder text (optional)
        options: List of options for select/radio types
        required: Whether input is required (default True)
    """

    id: str
    type: InputType
    label: str
    placeholder: str | None = None
    options: list[OptionItem] | None = None
    required: bool = True


class ActionSpec(CamelModel):
    """Specification for an action to execute in a flow step.

    Actions can be diagnostic checks, API calls, auto-fix operations,
    or ticket creation.

    Attributes:
        type: Type of action to execute
        service: Service to call (e.g., "confluence", "diagnostics")
        method: Method name on the service
        params: Parameters to pass to the method
    """

    type: ActionType
    service: str
    method: str
    params: dict[str, Any] = {}


class Condition(CamelModel):
    """Condition for branching flow logic.

    Conditions evaluate collected answers to determine which step
    to proceed to next.

    Attributes:
        field: Answer field to evaluate
        operator: Comparison operator
        value: Expected value (None for "exists" operator)
        next_step: Step ID to go to if condition matches
    """

    field: str
    operator: ConditionOperator
    value: str | None = None
    next_step: str


class TicketTemplate(CamelModel):
    """Template for ServiceNow ticket creation.

    Templates support {{placeholder}} syntax for dynamic values
    from collected session data.

    Attributes:
        summary_template: Template for ticket summary/title
        description_template: Template for ticket description
        category: ServiceNow category
        subcategory: ServiceNow subcategory (optional)
    """

    summary_template: str
    description_template: str
    category: str
    subcategory: str | None = None


class Step(CamelModel):
    """Single step in a flow definition.

    Steps define what to show the user, what input to collect,
    what actions to execute, and how to determine the next step.

    Attributes:
        id: Unique identifier for this step within the flow
        message: Message to display to the user
        input: Input specification (None if no input needed)
        action: Action to execute (None if no action)
        next_step: Default next step ID (None if end of flow)
        conditions: List of conditions for branching logic
    """

    id: str
    message: str
    input: InputSpec | None = None
    action: ActionSpec | None = None
    next_step: str | None = None
    conditions: list[Condition] | None = None


class FlowDefinition(CamelModel):
    """Complete flow definition for a specific tool and issue type.

    Flows guide users through diagnosis and resolution of issues.
    Each flow belongs to a tool (Jira, Confluence, etc.) and handles
    a specific issue type.

    Attributes:
        id: Unique identifier for the flow (e.g., "confluence_space_access")
        tool: Tool this flow belongs to
        issue_type: Issue type this flow handles
        steps: Ordered list of steps in the flow
        ticket_template: Template for ticket creation if escalation needed
    """

    id: str
    tool: str
    issue_type: str
    steps: list[Step]
    ticket_template: TicketTemplate | None = None
```

### Test Implementation

```python
# tests/schemas/test_flow.py
"""Unit tests for flow definition schemas."""

import pytest

from app.schemas.flow import (
    ActionSpec,
    Condition,
    FlowDefinition,
    InputSpec,
    Step,
    TicketTemplate,
)
from app.schemas.options import OptionItem


class TestInputSpec:
    """Tests for InputSpec model."""

    def test_serializes_to_camelcase(self):
        """InputSpec fields serialize to camelCase."""
        spec = InputSpec(
            id="space_selection",
            type="select",
            label="Select a space",
            placeholder="Choose...",
            required=True,
        )
        data = spec.model_dump(by_alias=True)

        assert data["id"] == "space_selection"
        assert data["type"] == "select"
        assert data["label"] == "Select a space"
        assert data["placeholder"] == "Choose..."
        assert data["required"] is True

    def test_optional_fields_default_to_none(self):
        """Optional fields default to None."""
        spec = InputSpec(
            id="test",
            type="text",
            label="Test",
        )

        assert spec.placeholder is None
        assert spec.options is None

    def test_with_options(self):
        """InputSpec can include options for select types."""
        options = [
            OptionItem(value="opt1", label="Option 1"),
            OptionItem(value="opt2", label="Option 2"),
        ]
        spec = InputSpec(
            id="test",
            type="select",
            label="Test",
            options=options,
        )

        assert len(spec.options) == 2
        assert spec.options[0].value == "opt1"


class TestActionSpec:
    """Tests for ActionSpec model."""

    def test_serializes_to_camelcase(self):
        """ActionSpec fields serialize to camelCase."""
        action = ActionSpec(
            type="diagnostic",
            service="confluence",
            method="check_user_access",
            params={"space_key": "SPACE_A"},
        )
        data = action.model_dump(by_alias=True)

        assert data["type"] == "diagnostic"
        assert data["service"] == "confluence"
        assert data["method"] == "check_user_access"
        assert data["params"] == {"space_key": "SPACE_A"}

    def test_params_default_to_empty_dict(self):
        """Params default to empty dict."""
        action = ActionSpec(
            type="api_call",
            service="jira",
            method="get_projects",
        )

        assert action.params == {}


class TestCondition:
    """Tests for Condition model."""

    def test_serializes_to_camelcase(self):
        """Condition fields serialize to camelCase."""
        condition = Condition(
            field="has_access",
            operator="equals",
            value="true",
            next_step="step_success",
        )
        data = condition.model_dump(by_alias=True)

        assert data["field"] == "has_access"
        assert data["operator"] == "equals"
        assert data["value"] == "true"
        assert data["nextStep"] == "step_success"

    def test_value_optional_for_exists_operator(self):
        """Value can be None for exists operator."""
        condition = Condition(
            field="space_name",
            operator="exists",
            value=None,
            next_step="step_with_space",
        )

        assert condition.value is None


class TestTicketTemplate:
    """Tests for TicketTemplate model."""

    def test_serializes_to_camelcase(self):
        """TicketTemplate fields serialize to camelCase."""
        template = TicketTemplate(
            summary_template="{{tool}} access issue - {{issue_type}}",
            description_template="User: {{user_email}}\nIssue: {{description}}",
            category="Access Management",
            subcategory="Confluence",
        )
        data = template.model_dump(by_alias=True)

        assert data["summaryTemplate"] == "{{tool}} access issue - {{issue_type}}"
        assert data["descriptionTemplate"] == "User: {{user_email}}\nIssue: {{description}}"
        assert data["category"] == "Access Management"
        assert data["subcategory"] == "Confluence"

    def test_subcategory_optional(self):
        """Subcategory is optional."""
        template = TicketTemplate(
            summary_template="Test",
            description_template="Test",
            category="General",
        )

        assert template.subcategory is None


class TestStep:
    """Tests for Step model."""

    def test_serializes_to_camelcase(self):
        """Step fields serialize to camelCase."""
        step = Step(
            id="select_space",
            message="Which space do you need access to?",
            next_step="check_permissions",
        )
        data = step.model_dump(by_alias=True)

        assert data["id"] == "select_space"
        assert data["message"] == "Which space do you need access to?"
        assert data["nextStep"] == "check_permissions"

    def test_with_input(self):
        """Step can include input specification."""
        step = Step(
            id="describe_issue",
            message="What's happening?",
            input=InputSpec(
                id="description",
                type="text",
                label="Describe your issue",
            ),
        )

        assert step.input is not None
        assert step.input.type == "text"

    def test_with_action(self):
        """Step can include action specification."""
        step = Step(
            id="check_access",
            message="Checking your access...",
            action=ActionSpec(
                type="diagnostic",
                service="confluence",
                method="check_user_access",
            ),
        )

        assert step.action is not None
        assert step.action.type == "diagnostic"

    def test_with_conditions(self):
        """Step can include branching conditions."""
        step = Step(
            id="check_result",
            message="Processing...",
            conditions=[
                Condition(
                    field="has_access",
                    operator="equals",
                    value="true",
                    next_step="success",
                ),
                Condition(
                    field="has_access",
                    operator="equals",
                    value="false",
                    next_step="create_ticket",
                ),
            ],
        )

        assert len(step.conditions) == 2


class TestFlowDefinition:
    """Tests for FlowDefinition model."""

    def test_serializes_to_camelcase(self):
        """FlowDefinition fields serialize to camelCase."""
        flow = FlowDefinition(
            id="confluence_space_access",
            tool="confluence",
            issue_type="space_access",
            steps=[
                Step(
                    id="start",
                    message="Let's check your space access.",
                ),
            ],
        )
        data = flow.model_dump(by_alias=True)

        assert data["id"] == "confluence_space_access"
        assert data["tool"] == "confluence"
        assert data["issueType"] == "space_access"
        assert len(data["steps"]) == 1

    def test_with_ticket_template(self):
        """FlowDefinition can include ticket template."""
        flow = FlowDefinition(
            id="test_flow",
            tool="jira",
            issue_type="access",
            steps=[
                Step(id="start", message="Start"),
            ],
            ticket_template=TicketTemplate(
                summary_template="Access issue",
                description_template="Details",
                category="Access",
            ),
        )

        assert flow.ticket_template is not None
        assert flow.ticket_template.category == "Access"

    def test_complete_flow_serialization(self):
        """Complete flow with all components serializes correctly."""
        flow = FlowDefinition(
            id="confluence_space_access",
            tool="confluence",
            issue_type="space_access",
            steps=[
                Step(
                    id="select_space",
                    message="Which space?",
                    input=InputSpec(
                        id="space",
                        type="select",
                        label="Select space",
                    ),
                    next_step="check_access",
                ),
                Step(
                    id="check_access",
                    message="Checking...",
                    action=ActionSpec(
                        type="diagnostic",
                        service="confluence",
                        method="check_user_access",
                        params={"space_key": "{{space}}"},
                    ),
                    conditions=[
                        Condition(
                            field="result",
                            operator="equals",
                            value="granted",
                            next_step="success",
                        ),
                    ],
                ),
                Step(
                    id="success",
                    message="Access granted!",
                ),
            ],
            ticket_template=TicketTemplate(
                summary_template="Confluence access request",
                description_template="User needs access to {{space}}",
                category="Access Management",
            ),
        )

        # Should serialize without errors
        data = flow.model_dump(by_alias=True)

        assert len(data["steps"]) == 3
        assert data["steps"][0]["input"] is not None
        assert data["steps"][1]["action"] is not None
        assert data["steps"][1]["conditions"] is not None
        assert data["ticketTemplate"] is not None
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from .base import CamelModel`)
3. **External imports:** Always absolute (`from typing import Literal`)
4. **All response/schema models:** Inherit from CamelModel
5. **Line length:** 100 characters max
6. **Linter:** ruff with E, F, I, UP, B, ASYNC rules

### NEVER Do These

```python
# BAD: Optional instead of | None
from typing import Optional
def get_step(id: str) -> Optional[Step]:  # Use Step | None

# BAD: Absolute imports within app/
from app.schemas.base import CamelModel  # Use relative

# BAD: BaseModel instead of CamelModel
class FlowDefinition(BaseModel):  # Should inherit CamelModel

# BAD: snake_case field will stay snake_case in JSON
class Step(BaseModel):  # Missing CamelModel
    next_step: str  # Will serialize as "next_step" not "nextStep"
```

### Project Structure After Implementation

```
app/
├── core/
│   └── flows/
│       ├── __init__.py           # NEW
│       └── definitions/
│           ├── __init__.py       # NEW
│           ├── jira/             # NEW (empty)
│           ├── confluence/       # NEW (empty)
│           ├── miro/             # NEW (empty)
│           └── align/            # NEW (empty)
├── schemas/
│   ├── __init__.py
│   ├── base.py
│   ├── flow.py                   # NEW: All flow-related models
│   ├── options.py
│   ├── session.py
│   └── ...

tests/
├── schemas/
│   ├── test_flow.py              # NEW: Flow schema tests
│   └── ...
```

### Dependencies

No new dependencies required - uses existing Pydantic and typing.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(flows): add flow definition Pydantic models
```

### Important Notes

1. **Foundation for flow engine** - These schemas are used by Story 2a.6 (Flow Engine)
2. **Foundation for all flows** - Stories 2a.7+ will define actual flows using these models
3. **Type safety** - Pydantic validates flow definitions at load time
4. **IDE support** - Full autocomplete and type checking when defining flows
5. **Consistency** - All flows follow the same structure

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Data Architecture - Flow Definition Structure]
- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.5]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#FastAPI Rules]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-4-confluence-options-endpoint.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None - clean implementation.

### Completion Notes List

- Created `app/schemas/flow.py` with all flow definition models (FlowDefinition, Step, ActionSpec, Condition, TicketTemplate, InputSpec)
- All models inherit from CamelModel for automatic snake_case → camelCase serialization
- Used Python 3.12 type hints (`str | None`, not `Optional[str]`)
- Created flow definitions directory structure: `app/core/flows/definitions/{jira,confluence,miro,align}/`
- Wrote 16 unit tests covering all models and serialization behavior
- All 395 tests pass (16 new + 379 existing)
- Ruff linter passes
- Note: InputSpec defined in flow.py separately from session.py's InputSpec (both are identical, but flow.py is self-contained for the flow engine). Future refactor could consolidate.

### File List

- `app/schemas/flow.py` (NEW)
- `tests/schemas/test_flow.py` (NEW)
- `app/core/flows/__init__.py` (NEW)
- `app/core/flows/definitions/__init__.py` (NEW)
- `app/core/flows/definitions/jira/__init__.py` (NEW)
- `app/core/flows/definitions/confluence/__init__.py` (NEW)
- `app/core/flows/definitions/miro/__init__.py` (NEW)
- `app/core/flows/definitions/align/__init__.py` (NEW)

