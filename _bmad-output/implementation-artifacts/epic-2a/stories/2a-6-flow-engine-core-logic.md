# Story 2a.6: Flow Engine Core Logic

Status: review

---

## Story

As a **developer**,
I want **a flow engine that executes step logic**,
So that **sessions progress through flows**.

---

## Acceptance Criteria

### AC1: FlowEngine Class Exists

**Given** `app/core/flow_engine.py` contains FlowEngine
**When** I examine the class
**Then** it provides methods for:
- Loading and retrieving flow definitions
- Getting the next step based on current state
- Executing step actions
- Evaluating conditions for branching

### AC2: Get Flow by Tool and Issue Type

**Given** the FlowEngine is initialized
**When** I call `engine.get_flow(tool, issue_type)`
**Then** it returns the matching FlowDefinition from the registry
**And** raises FlowNotFoundError if no matching flow exists

### AC3: Get Next Step with Condition Evaluation

**Given** a flow and current step ID
**When** I call `engine.get_next_step(flow, current_step_id, collected_answers)`
**Then** it:
- Evaluates any conditions on the current step using collected_answers
- Returns the next Step based on matching condition or default next_step
- Returns None if flow is complete (no next step)

### AC4: Execute Step Actions

**Given** a step has an action
**When** I call `engine.execute_action(action, context)`
**Then** it:
- Dispatches to the appropriate service based on action.service
- Calls the specified method with action.params
- Returns the action result

### AC5: Flow Completion Detection

**Given** a step has no next_step and no matching conditions
**When** the engine processes it
**Then** the flow is considered complete (returns None for next step)

### AC6: Condition Operators Work Correctly

**Given** conditions with different operators
**When** evaluated against collected_answers
**Then**:
- `equals`: matches if field value equals expected value
- `not_equals`: matches if field value does not equal expected value
- `contains`: matches if field value contains expected substring
- `exists`: matches if field exists in collected_answers (value can be None)

### AC7: FlowEngine is Injectable via Depends

**Given** FlowEngine is registered in `app/api/deps.py`
**When** I use `Depends(get_flow_engine)`
**Then** it returns a cached instance via `@lru_cache`

---

## Tasks / Subtasks

- [x] **Task 1: Create FlowEngine class** (AC: #1, #7)
  - [x] 1.1 Create `app/core/flow_engine.py`
  - [x] 1.2 Define FlowEngine class with `__init__` that accepts flow registry
  - [x] 1.3 Add type hints using Python 3.12 syntax
  - [x] 1.4 Keep class stateless (flows loaded at init time)

- [x] **Task 2: Implement flow registry** (AC: #2)
  - [x] 2.1 Create private `_flows: dict[tuple[str, str], FlowDefinition]` registry
  - [x] 2.2 Key format: `(tool, issue_type)` tuple
  - [x] 2.3 Implement `register_flow(flow: FlowDefinition)` method
  - [x] 2.4 Implement `get_flow(tool: str, issue_type: str) -> FlowDefinition`
  - [x] 2.5 Raise `FlowNotFoundError` if flow not found

- [x] **Task 3: Implement get_next_step** (AC: #3, #5, #6)
  - [x] 3.1 Method signature: `get_next_step(flow: FlowDefinition, current_step_id: str, collected_answers: dict[str, Any]) -> Step | None`
  - [x] 3.2 Find current step in flow.steps by id
  - [x] 3.3 If current step has conditions, evaluate them in order
  - [x] 3.4 Return step matching first true condition
  - [x] 3.5 If no condition matches, use default next_step
  - [x] 3.6 Return None if no next step (flow complete)

- [x] **Task 4: Implement condition evaluation** (AC: #6)
  - [x] 4.1 Create private `_evaluate_condition(condition: Condition, answers: dict) -> bool`
  - [x] 4.2 Implement `equals` operator: `answers.get(field) == value`
  - [x] 4.3 Implement `not_equals` operator: `answers.get(field) != value`
  - [x] 4.4 Implement `contains` operator: `value in str(answers.get(field, ""))`
  - [x] 4.5 Implement `exists` operator: `field in answers`
  - [x] 4.6 Handle None/missing values gracefully

- [x] **Task 5: Implement execute_action stub** (AC: #4)
  - [x] 5.1 Method signature: `async execute_action(action: ActionSpec, context: dict[str, Any]) -> dict[str, Any]`
  - [x] 5.2 For MVP: return stub result with action type and service
  - [x] 5.3 Add TODO comment for future service dispatch implementation
  - [x] 5.4 Log action execution via structlog

- [x] **Task 6: Create custom exceptions** (AC: #2)
  - [x] 6.1 Add `FlowNotFoundError` to `app/core/exceptions.py`
  - [x] 6.2 Add `StepNotFoundError` to `app/core/exceptions.py`
  - [x] 6.3 Both should inherit from `AppError`

- [x] **Task 7: Register FlowEngine in deps.py** (AC: #7)
  - [x] 7.1 Add `get_flow_engine()` factory function in `app/api/deps.py`
  - [x] 7.2 Use `@lru_cache` decorator
  - [x] 7.3 Return FlowEngine instance with empty registry (flows loaded separately)

- [x] **Task 8: Write unit tests** (AC: #1-#7)
  - [x] 8.1 Create `tests/core/test_flow_engine.py`
  - [x] 8.2 Test `register_flow` and `get_flow` methods
  - [x] 8.3 Test `get_next_step` with simple linear flow
  - [x] 8.4 Test `get_next_step` with branching conditions
  - [x] 8.5 Test all condition operators (equals, not_equals, contains, exists)
  - [x] 8.6 Test flow completion detection (returns None)
  - [x] 8.7 Test `FlowNotFoundError` when flow doesn't exist
  - [x] 8.8 Test `StepNotFoundError` when step doesn't exist
  - [x] 8.9 Test `execute_action` returns stub result

- [x] **Task 9: Verify and finalize** (AC: all)
  - [x] 9.1 Run full test suite - ensure no regressions
  - [x] 9.2 Run ruff linter - ensure passes
  - [x] 9.3 Verify FlowEngine exports from core package
  - [x] 9.4 Verify exceptions export from exceptions module

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence (2a.5)

From Story 2a.5 Flow Definition Template & Base Classes:

**Infrastructure already in place:**
- `app/schemas/flow.py` - FlowDefinition, Step, ActionSpec, Condition, TicketTemplate, InputSpec models
- `app/core/flows/definitions/` - Directory structure for tool-specific flows
- `app/schemas/base.py` - CamelModel base class
- `app/core/exceptions.py` - AppError base exception
- 395 tests passing
- Full test and linter infrastructure working

**Schema models to use:**
```python
from ..schemas.flow import (
    FlowDefinition,
    Step,
    ActionSpec,
    Condition,
)
```

**Git patterns from recent commits:**
```
fbd2d22 chore: update sprint-status 2a-5-flow-definition-template-base-classes to review
d91a656 chore: update story 2a-5-flow-definition-template-base-classes to review
```

Commit pattern for this epic: `[TOOLS-377] feat(flows): add flow engine core logic`

### Architecture Requirements

From Architecture document:

**Flow Engine Location:**
- File: `app/core/flow_engine.py`
- Core flow logic, not a service

**FlowEngine Responsibilities:**
1. Load and store flow definitions in registry
2. Retrieve flows by (tool, issue_type) key
3. Determine next step based on conditions and answers
4. Execute step actions (dispatch to services)

**Key Design Decisions:**
- FlowEngine is stateless (flows loaded at init)
- Uses dependency injection pattern
- Conditions evaluated in order, first match wins
- No database - flows defined in Python code

### Complete Implementation Guide

```python
# app/core/flow_engine.py
"""Flow engine for executing step-based flows.

The FlowEngine manages flow definitions and provides methods for
navigating through flows based on user responses and conditions.
"""

from typing import Any

import structlog

from ..schemas.flow import ActionSpec, Condition, FlowDefinition, Step
from .exceptions import FlowNotFoundError, StepNotFoundError

logger = structlog.get_logger()


class FlowEngine:
    """Engine for managing and executing flow definitions.

    The FlowEngine provides:
    - A registry for flow definitions keyed by (tool, issue_type)
    - Methods to retrieve flows and navigate between steps
    - Condition evaluation for branching logic
    - Action execution (stub for MVP)

    Example:
        engine = FlowEngine()
        engine.register_flow(my_flow)
        flow = engine.get_flow("confluence", "space_access")
        next_step = engine.get_next_step(flow, "check_access", {"has_access": "true"})
    """

    def __init__(self) -> None:
        """Initialize FlowEngine with empty flow registry."""
        self._flows: dict[tuple[str, str], FlowDefinition] = {}
        self._step_index: dict[str, dict[str, Step]] = {}

    def register_flow(self, flow: FlowDefinition) -> None:
        """Register a flow definition in the registry.

        Args:
            flow: FlowDefinition to register

        Note:
            If a flow with the same (tool, issue_type) exists, it will be overwritten.
        """
        key = (flow.tool, flow.issue_type)
        self._flows[key] = flow

        # Build step index for fast lookup
        self._step_index[flow.id] = {step.id: step for step in flow.steps}

        logger.info(
            "flow_registered",
            flow_id=flow.id,
            tool=flow.tool,
            issue_type=flow.issue_type,
            step_count=len(flow.steps),
        )

    def get_flow(self, tool: str, issue_type: str) -> FlowDefinition:
        """Retrieve a flow definition by tool and issue type.

        Args:
            tool: Tool identifier (e.g., "confluence", "jira")
            issue_type: Issue type identifier (e.g., "space_access")

        Returns:
            FlowDefinition matching the tool and issue_type

        Raises:
            FlowNotFoundError: If no matching flow is registered
        """
        key = (tool, issue_type)
        flow = self._flows.get(key)

        if flow is None:
            raise FlowNotFoundError(
                message=f"No flow found for tool='{tool}', issue_type='{issue_type}'",
                code="FLOW_NOT_FOUND",
                details={"tool": tool, "issue_type": issue_type},
            )

        return flow

    def get_step(self, flow: FlowDefinition, step_id: str) -> Step:
        """Retrieve a specific step from a flow.

        Args:
            flow: FlowDefinition to search
            step_id: ID of the step to retrieve

        Returns:
            Step matching the step_id

        Raises:
            StepNotFoundError: If step not found in flow
        """
        step_map = self._step_index.get(flow.id, {})
        step = step_map.get(step_id)

        if step is None:
            raise StepNotFoundError(
                message=f"Step '{step_id}' not found in flow '{flow.id}'",
                code="STEP_NOT_FOUND",
                details={"flow_id": flow.id, "step_id": step_id},
            )

        return step

    def get_next_step(
        self,
        flow: FlowDefinition,
        current_step_id: str,
        collected_answers: dict[str, Any],
    ) -> Step | None:
        """Determine the next step based on current state and answers.

        Evaluates conditions on the current step in order. Returns the step
        matching the first true condition, or the default next_step if no
        conditions match.

        Args:
            flow: FlowDefinition being executed
            current_step_id: ID of the current step
            collected_answers: Dictionary of collected user answers

        Returns:
            Next Step to execute, or None if flow is complete

        Raises:
            StepNotFoundError: If current_step_id not found in flow
        """
        current_step = self.get_step(flow, current_step_id)

        # Evaluate conditions if present
        if current_step.conditions:
            for condition in current_step.conditions:
                if self._evaluate_condition(condition, collected_answers):
                    logger.debug(
                        "condition_matched",
                        step_id=current_step_id,
                        condition_field=condition.field,
                        next_step=condition.next_step,
                    )
                    return self.get_step(flow, condition.next_step)

        # Use default next_step if no condition matched
        if current_step.next_step:
            return self.get_step(flow, current_step.next_step)

        # No next step - flow is complete
        logger.info("flow_complete", flow_id=flow.id, final_step=current_step_id)
        return None

    def _evaluate_condition(
        self,
        condition: Condition,
        answers: dict[str, Any],
    ) -> bool:
        """Evaluate a single condition against collected answers.

        Args:
            condition: Condition to evaluate
            answers: Dictionary of collected answers

        Returns:
            True if condition matches, False otherwise
        """
        field_value = answers.get(condition.field)

        if condition.operator == "exists":
            return condition.field in answers

        if condition.operator == "equals":
            return str(field_value) == condition.value

        if condition.operator == "not_equals":
            return str(field_value) != condition.value

        if condition.operator == "contains":
            return condition.value in str(field_value or "")

        # Unknown operator - log warning and return False
        logger.warning(
            "unknown_condition_operator",
            operator=condition.operator,
            field=condition.field,
        )
        return False

    async def execute_action(
        self,
        action: ActionSpec,
        context: dict[str, Any],
    ) -> dict[str, Any]:
        """Execute a step action.

        MVP Implementation: Returns stub result. Full implementation will
        dispatch to appropriate service based on action.service.

        Args:
            action: ActionSpec defining the action to execute
            context: Execution context including collected answers

        Returns:
            Dictionary containing action result

        TODO: Implement actual service dispatch in Story 2a.11
        """
        logger.info(
            "action_executed",
            action_type=action.type,
            service=action.service,
            method=action.method,
        )

        # MVP: Return stub result
        # Full implementation will dispatch to actual services
        return {
            "action_type": action.type,
            "service": action.service,
            "method": action.method,
            "status": "completed",
            "result": {"stub": True, "message": "Action execution stub"},
        }

    @property
    def registered_flows(self) -> list[tuple[str, str]]:
        """Return list of registered flow keys (tool, issue_type)."""
        return list(self._flows.keys())
```

### Exception Additions

```python
# Add to app/core/exceptions.py

class FlowNotFoundError(AppError):
    """Raised when a requested flow is not registered."""
    pass


class StepNotFoundError(AppError):
    """Raised when a step is not found within a flow."""
    pass
```

### Dependency Injection

```python
# Add to app/api/deps.py

from functools import lru_cache
from ..core.flow_engine import FlowEngine


@lru_cache
def get_flow_engine() -> FlowEngine:
    """Get singleton FlowEngine instance.

    Returns empty FlowEngine - flows are registered separately
    during application startup or by flow loader.
    """
    return FlowEngine()
```

### Test Implementation

```python
# tests/core/test_flow_engine.py
"""Unit tests for FlowEngine."""

import pytest

from app.core.exceptions import FlowNotFoundError, StepNotFoundError
from app.core.flow_engine import FlowEngine
from app.schemas.flow import (
    ActionSpec,
    Condition,
    FlowDefinition,
    Step,
)


@pytest.fixture
def engine() -> FlowEngine:
    """Create fresh FlowEngine for each test."""
    return FlowEngine()


@pytest.fixture
def simple_flow() -> FlowDefinition:
    """Create simple linear flow for testing."""
    return FlowDefinition(
        id="test_linear",
        tool="test",
        issue_type="simple",
        steps=[
            Step(id="step1", message="First step", next_step="step2"),
            Step(id="step2", message="Second step", next_step="step3"),
            Step(id="step3", message="Final step"),
        ],
    )


@pytest.fixture
def branching_flow() -> FlowDefinition:
    """Create flow with branching conditions."""
    return FlowDefinition(
        id="test_branching",
        tool="test",
        issue_type="branching",
        steps=[
            Step(
                id="check",
                message="Checking...",
                conditions=[
                    Condition(field="result", operator="equals", value="success", next_step="success"),
                    Condition(field="result", operator="equals", value="failure", next_step="failure"),
                ],
                next_step="fallback",
            ),
            Step(id="success", message="Success!"),
            Step(id="failure", message="Failed."),
            Step(id="fallback", message="Fallback."),
        ],
    )


class TestFlowRegistry:
    """Tests for flow registration and retrieval."""

    def test_register_and_get_flow(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Can register and retrieve a flow."""
        engine.register_flow(simple_flow)
        retrieved = engine.get_flow("test", "simple")

        assert retrieved.id == simple_flow.id
        assert retrieved.tool == "test"
        assert retrieved.issue_type == "simple"

    def test_get_flow_not_found_raises_error(self, engine: FlowEngine):
        """Raises FlowNotFoundError when flow doesn't exist."""
        with pytest.raises(FlowNotFoundError) as exc_info:
            engine.get_flow("nonexistent", "flow")

        assert "nonexistent" in str(exc_info.value.message)
        assert exc_info.value.code == "FLOW_NOT_FOUND"

    def test_registered_flows_property(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Can list registered flows."""
        engine.register_flow(simple_flow)

        assert ("test", "simple") in engine.registered_flows


class TestGetStep:
    """Tests for step retrieval."""

    def test_get_step_success(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Can retrieve a step by ID."""
        engine.register_flow(simple_flow)
        step = engine.get_step(simple_flow, "step1")

        assert step.id == "step1"
        assert step.message == "First step"

    def test_get_step_not_found_raises_error(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Raises StepNotFoundError when step doesn't exist."""
        engine.register_flow(simple_flow)

        with pytest.raises(StepNotFoundError) as exc_info:
            engine.get_step(simple_flow, "nonexistent")

        assert "nonexistent" in str(exc_info.value.message)
        assert exc_info.value.code == "STEP_NOT_FOUND"


class TestGetNextStep:
    """Tests for next step determination."""

    def test_linear_flow_progression(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Linear flow progresses through steps in order."""
        engine.register_flow(simple_flow)

        next_step = engine.get_next_step(simple_flow, "step1", {})
        assert next_step.id == "step2"

        next_step = engine.get_next_step(simple_flow, "step2", {})
        assert next_step.id == "step3"

    def test_flow_completion_returns_none(self, engine: FlowEngine, simple_flow: FlowDefinition):
        """Returns None when flow is complete (no next step)."""
        engine.register_flow(simple_flow)

        next_step = engine.get_next_step(simple_flow, "step3", {})
        assert next_step is None

    def test_condition_branching(self, engine: FlowEngine, branching_flow: FlowDefinition):
        """Conditions determine next step."""
        engine.register_flow(branching_flow)

        # Success condition
        next_step = engine.get_next_step(branching_flow, "check", {"result": "success"})
        assert next_step.id == "success"

        # Failure condition
        next_step = engine.get_next_step(branching_flow, "check", {"result": "failure"})
        assert next_step.id == "failure"

    def test_fallback_when_no_condition_matches(self, engine: FlowEngine, branching_flow: FlowDefinition):
        """Uses default next_step when no condition matches."""
        engine.register_flow(branching_flow)

        next_step = engine.get_next_step(branching_flow, "check", {"result": "unknown"})
        assert next_step.id == "fallback"


class TestConditionOperators:
    """Tests for condition operator evaluation."""

    @pytest.fixture
    def condition_flow(self) -> FlowDefinition:
        """Flow for testing different operators."""
        return FlowDefinition(
            id="test_conditions",
            tool="test",
            issue_type="conditions",
            steps=[
                Step(
                    id="check",
                    message="Check",
                    conditions=[
                        Condition(field="test", operator="equals", value="match", next_step="matched"),
                    ],
                    next_step="default",
                ),
                Step(id="matched", message="Matched"),
                Step(id="default", message="Default"),
            ],
        )

    def test_equals_operator(self, engine: FlowEngine, condition_flow: FlowDefinition):
        """Equals operator matches exact value."""
        engine.register_flow(condition_flow)

        next_step = engine.get_next_step(condition_flow, "check", {"test": "match"})
        assert next_step.id == "matched"

        next_step = engine.get_next_step(condition_flow, "check", {"test": "no-match"})
        assert next_step.id == "default"

    def test_not_equals_operator(self, engine: FlowEngine):
        """Not equals operator matches when values differ."""
        flow = FlowDefinition(
            id="test_not_equals",
            tool="test",
            issue_type="not_equals",
            steps=[
                Step(
                    id="check",
                    message="Check",
                    conditions=[
                        Condition(field="value", operator="not_equals", value="blocked", next_step="allowed"),
                    ],
                    next_step="denied",
                ),
                Step(id="allowed", message="Allowed"),
                Step(id="denied", message="Denied"),
            ],
        )
        engine.register_flow(flow)

        next_step = engine.get_next_step(flow, "check", {"value": "other"})
        assert next_step.id == "allowed"

        next_step = engine.get_next_step(flow, "check", {"value": "blocked"})
        assert next_step.id == "denied"

    def test_contains_operator(self, engine: FlowEngine):
        """Contains operator matches substring."""
        flow = FlowDefinition(
            id="test_contains",
            tool="test",
            issue_type="contains",
            steps=[
                Step(
                    id="check",
                    message="Check",
                    conditions=[
                        Condition(field="message", operator="contains", value="error", next_step="has_error"),
                    ],
                    next_step="no_error",
                ),
                Step(id="has_error", message="Has error"),
                Step(id="no_error", message="No error"),
            ],
        )
        engine.register_flow(flow)

        next_step = engine.get_next_step(flow, "check", {"message": "An error occurred"})
        assert next_step.id == "has_error"

        next_step = engine.get_next_step(flow, "check", {"message": "All good"})
        assert next_step.id == "no_error"

    def test_exists_operator(self, engine: FlowEngine):
        """Exists operator matches when field is present."""
        flow = FlowDefinition(
            id="test_exists",
            tool="test",
            issue_type="exists",
            steps=[
                Step(
                    id="check",
                    message="Check",
                    conditions=[
                        Condition(field="optional_field", operator="exists", value=None, next_step="has_field"),
                    ],
                    next_step="no_field",
                ),
                Step(id="has_field", message="Has field"),
                Step(id="no_field", message="No field"),
            ],
        )
        engine.register_flow(flow)

        next_step = engine.get_next_step(flow, "check", {"optional_field": "anything"})
        assert next_step.id == "has_field"

        next_step = engine.get_next_step(flow, "check", {})
        assert next_step.id == "no_field"


class TestExecuteAction:
    """Tests for action execution."""

    @pytest.mark.asyncio
    async def test_execute_action_returns_stub(self, engine: FlowEngine):
        """MVP: execute_action returns stub result."""
        action = ActionSpec(
            type="diagnostic",
            service="confluence",
            method="check_user_access",
            params={"space_key": "SPACE_A"},
        )

        result = await engine.execute_action(action, {})

        assert result["action_type"] == "diagnostic"
        assert result["service"] == "confluence"
        assert result["method"] == "check_user_access"
        assert result["status"] == "completed"
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..schemas.flow import FlowDefinition`)
3. **External imports:** Always absolute (`from typing import Any`)
4. **Async usage:** Only use `async def` when function contains `await`
5. **DI pattern:** Use `@lru_cache` for singleton services
6. **Logging:** Use structlog with context binding
7. **Line length:** 100 characters max
8. **Linter:** ruff with E, F, I, UP, B, ASYNC rules

### NEVER Do These

```python
# BAD: Optional instead of | None
from typing import Optional
def get_step(id: str) -> Optional[Step]:  # Use Step | None

# BAD: Absolute imports within app/
from app.schemas.flow import FlowDefinition  # Use relative

# BAD: async for pure logic (no await)
async def _evaluate_condition(...) -> bool:  # No await = don't use async

# BAD: Returning error responses manually
if not flow:
    return {"error": "Not found"}  # Raise FlowNotFoundError instead

# BAD: Global instance
flow_engine = FlowEngine()  # Use Depends() instead
```

### Project Structure After Implementation

```
app/
├── core/
│   ├── __init__.py
│   ├── config.py
│   ├── exceptions.py          # ADD FlowNotFoundError, StepNotFoundError
│   ├── flow_engine.py         # NEW: FlowEngine class
│   └── flows/
│       ├── __init__.py
│       └── definitions/
│           ├── __init__.py
│           ├── jira/
│           ├── confluence/
│           ├── miro/
│           └── align/
├── api/
│   └── deps.py                # ADD get_flow_engine()

tests/
├── core/
│   └── test_flow_engine.py    # NEW: FlowEngine tests
```

### Dependencies

No new dependencies - uses existing structlog and Pydantic.

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(flows): add flow engine core logic
```

### Important Notes

1. **Foundation for session processing** - This engine is used by Story 2a.11 (Wire Session -> AI -> Flow -> Resolution)
2. **MVP action execution** - execute_action returns stubs; real service dispatch in Story 2a.11
3. **Flow loading separate** - Flows registered manually or via loader (future story)
4. **Stateless design** - Engine itself has no state, flows loaded at init
5. **Testable design** - Easy to test with mock flows

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#API & Communication Patterns]
- [Source: _bmad-output/planning-artifacts/architecture.md#Project Structure]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.6]
- [Source: _bmad-output/project-context.md#Python Rules]
- [Source: _bmad-output/project-context.md#Dependency Injection Pattern]
- [Source: _bmad-output/implementation-artifacts/epic-2a/stories/2a-5-flow-definition-template-base-classes.md]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

None - clean implementation.

### Completion Notes List

- Created `app/core/flow_engine.py` with FlowEngine class implementing all required methods
- Added `FlowNotFoundError` and `StepNotFoundError` exceptions to `app/core/exceptions.py`
- Registered `get_flow_engine()` factory in `app/api/deps.py` with `@lru_cache`
- FlowEngine uses tuple (tool, issue_type) as registry key for fast lookups
- Step index built on flow registration for O(1) step lookups
- Condition evaluation supports all 4 operators: equals, not_equals, contains, exists
- execute_action returns MVP stub result (TODO for Story 2a.11)
- Uses structlog for logging flow registration, condition matches, and flow completion
- 18 unit tests covering all acceptance criteria
- All 413 tests pass (18 new + 395 existing)
- Ruff linter passes (fixed unused import in test_flow.py)

### File List

- `app/core/flow_engine.py` (NEW)
- `app/core/exceptions.py` (MODIFIED - added FlowNotFoundError, StepNotFoundError)
- `app/api/deps.py` (MODIFIED - added get_flow_engine)
- `tests/core/test_flow_engine.py` (NEW)
- `tests/schemas/test_flow.py` (MODIFIED - removed unused pytest import)

