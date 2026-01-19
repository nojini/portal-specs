# Story 2a.8: Mock Diagnostics Service

Status: review

---

## Story

As a **developer**,
I want **a mock diagnostics service**,
So that **I can test different resolution scenarios**.

---

## Acceptance Criteria

### AC1: DiagnosticsService Class Exists

**Given** `app/services/diagnostics.py` contains DiagnosticsService
**When** I examine the class
**Then** it provides methods for:
- Running multiple diagnostic checks
- Handling timeouts gracefully
- Returning structured results

### AC2: Run Checks in Parallel

**Given** I call `service.run_checks(checks, context)`
**When** multiple checks are provided
**Then** it executes checks in parallel via `asyncio.gather()` or `asyncio.wait()`
**And** returns all results when complete

### AC3: Timeout Handling

**Given** a check takes longer than 6 seconds
**When** timeout is reached
**Then** check returns "timeout" status
**And** flow continues with available results
**And** the check may complete in background (fire and forget)

### AC4: Mock Mode Configurable Results

**Given** mock mode is enabled (`use_mock_services=True`)
**When** I run diagnostics
**Then** results are configurable via test fixtures (pass/fail/timeout)
**And** different scenarios can be simulated

### AC5: Results Sorted by Order

**Given** multiple checks run
**When** they complete in random order
**Then** results are sorted by predefined order before returning
**And** order is consistent regardless of completion time

### AC6: Check Result Structure

**Given** a diagnostic check completes
**When** result is returned
**Then** it includes:
- `check_id`: Identifier for the check
- `status`: "passed" | "failed" | "timeout"
- `message`: Human-readable description
- `details`: Optional additional data
- `duration_ms`: How long the check took

### AC7: Service Injectable via Depends

**Given** DiagnosticsService is registered in `app/api/deps.py`
**When** I use `Depends(get_diagnostics_service)`
**Then** it returns a cached instance via `@lru_cache`

---

## Tasks / Subtasks

- [ ] **Task 1: Create DiagnosticsService class** (AC: #1, #7)
  - [ ] 1.1 Create `app/services/diagnostics.py`
  - [ ] 1.2 Define DiagnosticsService class with `__init__`
  - [ ] 1.3 Add type hints using Python 3.12 syntax
  - [ ] 1.4 Make service stateless

- [ ] **Task 2: Define check result schema** (AC: #6)
  - [ ] 2.1 Create `DiagnosticCheck` schema for input
  - [ ] 2.2 Create `DiagnosticResult` schema for output
  - [ ] 2.3 Add to `app/schemas/diagnostics.py`

- [ ] **Task 3: Implement run_checks method** (AC: #2, #3, #5)
  - [ ] 3.1 Method signature: `async run_checks(checks: list[DiagnosticCheck], context: dict) -> list[DiagnosticResult]`
  - [ ] 3.2 Use `asyncio.wait()` with timeout for parallel execution
  - [ ] 3.3 Handle timeouts gracefully (return timeout status)
  - [ ] 3.4 Sort results by check order before returning

- [ ] **Task 4: Implement individual check execution** (AC: #4)
  - [ ] 4.1 Create `_execute_check` private method
  - [ ] 4.2 Dispatch to appropriate service based on check.service
  - [ ] 4.3 For mock mode: return configurable results
  - [ ] 4.4 Measure and record duration

- [ ] **Task 5: Register in deps.py** (AC: #7)
  - [ ] 5.1 Add `get_diagnostics_service()` factory function
  - [ ] 5.2 Use `@lru_cache` decorator

- [ ] **Task 6: Write unit tests** (AC: #1-#7)
  - [ ] 6.1 Create `tests/services/test_diagnostics.py`
  - [ ] 6.2 Test parallel check execution
  - [ ] 6.3 Test timeout handling
  - [ ] 6.4 Test result sorting
  - [ ] 6.5 Test configurable mock results
  - [ ] 6.6 Test result structure

- [ ] **Task 7: Verify and finalize** (AC: all)
  - [ ] 7.1 Run full test suite - ensure no regressions
  - [ ] 7.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence

**From Story 2a.3 Mock Confluence Adapter:**
- ConfluenceClient with `check_user_access()` method
- Mock returns configurable pass/fail

**From Story 2a.7 Confluence Space Access Flow:**
- Flow uses diagnostic action with `service="confluence"`, `method="check_user_access"`
- DiagnosticsService needs to dispatch to appropriate tool client

**From project-context.md:**
- 6-second API timeout threshold
- Async architecture with `asyncio.gather()` or `asyncio.wait()`

### Complete Implementation Guide

```python
# app/schemas/diagnostics.py
"""Schemas for diagnostic check definitions and results."""

from typing import Any, Literal

from .base import CamelModel

DiagnosticStatus = Literal["passed", "failed", "timeout", "error"]


class DiagnosticCheck(CamelModel):
    """Definition of a diagnostic check to run.

    Attributes:
        id: Unique identifier for this check
        service: Service to call (e.g., "confluence", "jira")
        method: Method name on the service
        params: Parameters to pass to the method
        order: Execution order (for result sorting)
    """

    id: str
    service: str
    method: str
    params: dict[str, Any] = {}
    order: int = 0


class DiagnosticResult(CamelModel):
    """Result of a diagnostic check.

    Attributes:
        check_id: ID of the check that was run
        status: Result status
        message: Human-readable description
        details: Optional additional data
        duration_ms: How long the check took
    """

    check_id: str
    status: DiagnosticStatus
    message: str
    details: dict[str, Any] = {}
    duration_ms: int = 0
```

```python
# app/services/diagnostics.py
"""Diagnostics service for running parallel checks.

Executes diagnostic checks against tool services and returns
structured results with timeout handling.
"""

import asyncio
import time
from typing import Any

import structlog

from ..core.config import settings
from ..schemas.diagnostics import DiagnosticCheck, DiagnosticResult

logger = structlog.get_logger()

# Default timeout in seconds
DEFAULT_TIMEOUT = 6


class DiagnosticsService:
    """Service for executing diagnostic checks.

    Provides parallel execution of diagnostic checks with timeout
    handling and result aggregation.

    Example:
        service = DiagnosticsService()
        checks = [
            DiagnosticCheck(id="check_access", service="confluence", method="check_user_access"),
        ]
        results = await service.run_checks(checks, {"space_key": "SPACE_A"})
    """

    def __init__(self, timeout: int = DEFAULT_TIMEOUT) -> None:
        """Initialize DiagnosticsService.

        Args:
            timeout: Timeout in seconds for individual checks
        """
        self._timeout = timeout
        self._mock_results: dict[str, DiagnosticResult] = {}

    def configure_mock_result(self, check_id: str, result: DiagnosticResult) -> None:
        """Configure a mock result for testing.

        Args:
            check_id: ID of the check to mock
            result: Result to return for this check
        """
        self._mock_results[check_id] = result

    def clear_mock_results(self) -> None:
        """Clear all configured mock results."""
        self._mock_results.clear()

    async def run_checks(
        self,
        checks: list[DiagnosticCheck],
        context: dict[str, Any],
    ) -> list[DiagnosticResult]:
        """Execute multiple diagnostic checks in parallel.

        Args:
            checks: List of checks to execute
            context: Shared context (user info, collected answers, etc.)

        Returns:
            List of results sorted by check order
        """
        if not checks:
            return []

        logger.info(
            "running_diagnostics",
            check_count=len(checks),
            check_ids=[c.id for c in checks],
        )

        # Create tasks for parallel execution
        tasks = [
            asyncio.create_task(
                self._execute_check_with_timeout(check, context),
                name=check.id,
            )
            for check in checks
        ]

        # Wait for all tasks (some may timeout)
        results = await asyncio.gather(*tasks, return_exceptions=True)

        # Process results
        processed_results: list[DiagnosticResult] = []
        for check, result in zip(checks, results, strict=True):
            if isinstance(result, Exception):
                logger.error(
                    "check_exception",
                    check_id=check.id,
                    error=str(result),
                )
                processed_results.append(
                    DiagnosticResult(
                        check_id=check.id,
                        status="error",
                        message=f"Check failed with error: {result}",
                        details={"error": str(result)},
                    )
                )
            else:
                processed_results.append(result)

        # Sort by check order
        check_order = {check.id: check.order for check in checks}
        processed_results.sort(key=lambda r: check_order.get(r.check_id, 999))

        logger.info(
            "diagnostics_complete",
            result_count=len(processed_results),
            statuses=[r.status for r in processed_results],
        )

        return processed_results

    async def _execute_check_with_timeout(
        self,
        check: DiagnosticCheck,
        context: dict[str, Any],
    ) -> DiagnosticResult:
        """Execute a single check with timeout handling.

        Args:
            check: Check to execute
            context: Execution context

        Returns:
            DiagnosticResult with status
        """
        start_time = time.monotonic()

        try:
            result = await asyncio.wait_for(
                self._execute_check(check, context),
                timeout=self._timeout,
            )
            duration_ms = int((time.monotonic() - start_time) * 1000)
            result.duration_ms = duration_ms
            return result

        except asyncio.TimeoutError:
            duration_ms = int((time.monotonic() - start_time) * 1000)
            logger.warning(
                "check_timeout",
                check_id=check.id,
                timeout_seconds=self._timeout,
            )
            return DiagnosticResult(
                check_id=check.id,
                status="timeout",
                message=f"Check timed out after {self._timeout} seconds",
                details={"timeout_seconds": self._timeout},
                duration_ms=duration_ms,
            )

    async def _execute_check(
        self,
        check: DiagnosticCheck,
        context: dict[str, Any],
    ) -> DiagnosticResult:
        """Execute a single diagnostic check.

        Args:
            check: Check to execute
            context: Execution context

        Returns:
            DiagnosticResult with status
        """
        # Check for mock result first
        if check.id in self._mock_results:
            logger.debug("using_mock_result", check_id=check.id)
            return self._mock_results[check.id]

        # In mock mode, return default pass
        if settings.use_mock_services:
            logger.debug("mock_check_pass", check_id=check.id)
            return DiagnosticResult(
                check_id=check.id,
                status="passed",
                message=f"Mock check {check.id} passed",
                details={"mock": True, "service": check.service, "method": check.method},
            )

        # TODO: Dispatch to real service based on check.service
        # This will be implemented when wiring up real services
        logger.warning(
            "real_service_not_implemented",
            check_id=check.id,
            service=check.service,
        )
        return DiagnosticResult(
            check_id=check.id,
            status="error",
            message=f"Real service dispatch not yet implemented for {check.service}",
        )
```

### Dependency Injection

```python
# Add to app/api/deps.py

from ..services.diagnostics import DiagnosticsService


@lru_cache
def get_diagnostics_service() -> DiagnosticsService:
    """Get singleton DiagnosticsService instance."""
    return DiagnosticsService()
```

### Test Implementation

```python
# tests/services/test_diagnostics.py
"""Unit tests for DiagnosticsService."""

import asyncio

import pytest

from app.schemas.diagnostics import DiagnosticCheck, DiagnosticResult
from app.services.diagnostics import DiagnosticsService


@pytest.fixture
def service() -> DiagnosticsService:
    """Create fresh DiagnosticsService for each test."""
    return DiagnosticsService(timeout=6)


@pytest.fixture
def sample_checks() -> list[DiagnosticCheck]:
    """Create sample diagnostic checks."""
    return [
        DiagnosticCheck(id="check_1", service="confluence", method="check_access", order=1),
        DiagnosticCheck(id="check_2", service="confluence", method="check_permissions", order=2),
        DiagnosticCheck(id="check_3", service="jira", method="check_access", order=3),
    ]


class TestDiagnosticsService:
    """Tests for DiagnosticsService."""

    @pytest.mark.asyncio
    async def test_run_checks_returns_results_for_all_checks(
        self, service: DiagnosticsService, sample_checks: list[DiagnosticCheck]
    ):
        """run_checks returns a result for each check."""
        results = await service.run_checks(sample_checks, {})

        assert len(results) == 3
        result_ids = [r.check_id for r in results]
        assert "check_1" in result_ids
        assert "check_2" in result_ids
        assert "check_3" in result_ids

    @pytest.mark.asyncio
    async def test_run_checks_empty_list_returns_empty(self, service: DiagnosticsService):
        """run_checks with empty list returns empty list."""
        results = await service.run_checks([], {})
        assert results == []

    @pytest.mark.asyncio
    async def test_results_sorted_by_order(
        self, service: DiagnosticsService, sample_checks: list[DiagnosticCheck]
    ):
        """Results are sorted by check order."""
        results = await service.run_checks(sample_checks, {})

        assert results[0].check_id == "check_1"
        assert results[1].check_id == "check_2"
        assert results[2].check_id == "check_3"

    @pytest.mark.asyncio
    async def test_mock_result_configuration(self, service: DiagnosticsService):
        """Can configure mock results for specific checks."""
        check = DiagnosticCheck(id="test_check", service="test", method="test")

        mock_result = DiagnosticResult(
            check_id="test_check",
            status="failed",
            message="Mock failure",
            details={"reason": "configured"},
        )
        service.configure_mock_result("test_check", mock_result)

        results = await service.run_checks([check], {})

        assert len(results) == 1
        assert results[0].status == "failed"
        assert results[0].message == "Mock failure"

    @pytest.mark.asyncio
    async def test_clear_mock_results(self, service: DiagnosticsService):
        """Can clear mock results."""
        mock_result = DiagnosticResult(
            check_id="test_check", status="failed", message="Mock"
        )
        service.configure_mock_result("test_check", mock_result)
        service.clear_mock_results()

        check = DiagnosticCheck(id="test_check", service="test", method="test")
        results = await service.run_checks([check], {})

        # Should use default mock behavior, not configured result
        assert results[0].status == "passed"


class TestTimeoutHandling:
    """Tests for timeout handling."""

    @pytest.mark.asyncio
    async def test_timeout_returns_timeout_status(self):
        """Check that times out returns timeout status."""
        service = DiagnosticsService(timeout=1)

        # Create a check that will be slow
        check = DiagnosticCheck(id="slow_check", service="test", method="slow")

        # Configure a mock that simulates slow response
        # We'll use a different approach - create slow mock

        class SlowService(DiagnosticsService):
            async def _execute_check(self, check, context):
                await asyncio.sleep(3)  # Sleep longer than timeout
                return DiagnosticResult(
                    check_id=check.id, status="passed", message="Slow pass"
                )

        slow_service = SlowService(timeout=1)
        results = await slow_service.run_checks([check], {})

        assert len(results) == 1
        assert results[0].status == "timeout"
        assert "timed out" in results[0].message.lower()

    @pytest.mark.asyncio
    async def test_duration_ms_recorded(self, service: DiagnosticsService):
        """Check duration is recorded in milliseconds."""
        check = DiagnosticCheck(id="test_check", service="test", method="test")
        results = await service.run_checks([check], {})

        assert results[0].duration_ms >= 0


class TestParallelExecution:
    """Tests for parallel check execution."""

    @pytest.mark.asyncio
    async def test_checks_run_in_parallel(self):
        """Multiple checks run in parallel, not sequentially."""

        class TimedService(DiagnosticsService):
            def __init__(self):
                super().__init__(timeout=10)
                self.execution_times: list[float] = []

            async def _execute_check(self, check, context):
                import time

                start = time.monotonic()
                await asyncio.sleep(0.1)  # Small delay
                self.execution_times.append(time.monotonic() - start)
                return DiagnosticResult(
                    check_id=check.id, status="passed", message="Done"
                )

        service = TimedService()
        checks = [
            DiagnosticCheck(id=f"check_{i}", service="test", method="test", order=i)
            for i in range(5)
        ]

        import time

        start = time.monotonic()
        results = await service.run_checks(checks, {})
        total_time = time.monotonic() - start

        # If sequential: ~0.5s (5 * 0.1s)
        # If parallel: ~0.1s
        assert total_time < 0.3  # Allow some overhead
        assert len(results) == 5


class TestResultStructure:
    """Tests for result structure."""

    @pytest.mark.asyncio
    async def test_result_has_all_required_fields(self, service: DiagnosticsService):
        """Result includes all required fields."""
        check = DiagnosticCheck(id="test_check", service="test", method="test")
        results = await service.run_checks([check], {})

        result = results[0]
        assert hasattr(result, "check_id")
        assert hasattr(result, "status")
        assert hasattr(result, "message")
        assert hasattr(result, "details")
        assert hasattr(result, "duration_ms")

    @pytest.mark.asyncio
    async def test_default_mock_includes_service_info(self, service: DiagnosticsService):
        """Default mock result includes service info in details."""
        check = DiagnosticCheck(id="test_check", service="confluence", method="check_access")
        results = await service.run_checks([check], {})

        result = results[0]
        assert result.details.get("service") == "confluence"
        assert result.details.get("method") == "check_access"
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ..schemas.diagnostics import`)
3. **External imports:** Always absolute (`import asyncio`)
4. **Async usage:** Use `async def` only when function contains `await`
5. **DI pattern:** Use `@lru_cache` for singleton services
6. **Logging:** Use structlog with context binding
7. **Line length:** 100 characters max

### Project Structure After Implementation

```
app/
├── schemas/
│   └── diagnostics.py        # NEW: DiagnosticCheck, DiagnosticResult
├── services/
│   └── diagnostics.py        # NEW: DiagnosticsService
├── api/
│   └── deps.py               # ADD: get_diagnostics_service()

tests/
├── services/
│   └── test_diagnostics.py   # NEW: DiagnosticsService tests
```

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(diagnostics): add mock diagnostics service
```

### Important Notes

1. **Parallel execution** - Uses `asyncio.gather()` for concurrent check execution
2. **Timeout handling** - Uses `asyncio.wait_for()` with 6-second default
3. **Mock configuration** - Test fixtures can configure specific check results
4. **Result ordering** - Results sorted by check.order for consistent output
5. **Service dispatch** - Real service dispatch will be implemented in Story 2a.11

### Dependencies

- Story 2a.3 (Mock Confluence Adapter) - COMPLETED
- Story 2a.7 (Confluence Space Access Flow) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#Async Architecture]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.8]
- [Source: _bmad-output/project-context.md#API Timeout]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- DiagnosticsService implemented with parallel execution via asyncio.gather()
- Timeout handling with asyncio.wait_for() and 6-second default
- Mock result configuration for testing scenarios
- Results sorted by check.order for consistent output
- All 10 unit tests passing
- Full test suite: 436 passed, 7 skipped

### File List

- app/schemas/diagnostics.py (NEW)
- app/services/diagnostics.py (NEW)
- app/api/deps.py (MODIFIED - added get_diagnostics_service)
- app/schemas/__init__.py (MODIFIED - export schemas)
- app/services/__init__.py (MODIFIED - export service)
- tests/services/test_diagnostics.py (NEW)

