# Story 2a.9: Mock ServiceNow Client

Status: review

---

## Story

As a **developer**,
I want **a mock ServiceNow client**,
So that **I can test ticket creation without real API**.

---

## Acceptance Criteria

### AC1: ServiceNowClient Class Exists

**Given** `app/services/tools/servicenow.py` contains ServiceNowClient
**When** I examine the class
**Then** it provides methods for ticket creation with mock support

### AC2: Mock Mode Detection

**Given** `use_mock_services` is True
**When** ServiceNowClient is instantiated
**Then** it operates in mock mode

### AC3: Create Ticket Returns Fake Info

**Given** I call `client.create_ticket(ticket_data)`
**When** using mock client
**Then** it:
- Logs the full ticket payload to structlog
- Returns fake ticket info: `{ticket_id: "MOCK-12345", url: "https://mock.service-now.com/MOCK-12345"}`

### AC4: Ticket Payload Structure

**Given** a ticket creation request
**When** I examine the ticket_data parameter
**Then** it includes:
- `tool`: Tool identified (confluence, jira, etc.)
- `description`: User's issue description
- `answers`: All collected answers (Q&A from flow)
- `session_id`: Session identifier
- `diagnostic_results`: Results from diagnostics (optional)

### AC5: Mock Ticket ID Incrementing

**Given** multiple tickets are created
**When** in mock mode
**Then** each ticket has a unique incrementing ID (MOCK-00001, MOCK-00002, etc.)

### AC6: Service Injectable via Depends

**Given** ServiceNowClient is registered in `app/api/deps.py`
**When** I use `Depends(get_servicenow_client)`
**Then** it returns a cached instance via `@lru_cache`

### AC7: Real Mode Not Implemented

**Given** `use_mock_services` is False
**When** I call create_ticket
**Then** it raises NotImplementedError

---

## Tasks / Subtasks

- [ ] **Task 1: Create ServiceNowClient class** (AC: #1, #2, #7)
  - [ ] 1.1 Create `app/services/tools/servicenow.py`
  - [ ] 1.2 Define ServiceNowClient class with mock mode support
  - [ ] 1.3 Add use_mock parameter (default from settings)
  - [ ] 1.4 Raise NotImplementedError in real mode

- [ ] **Task 2: Define ticket schema** (AC: #4)
  - [ ] 2.1 Create `app/schemas/servicenow.py`
  - [ ] 2.2 Define CreateTicketRequest schema
  - [ ] 2.3 Define CreateTicketResult schema

- [ ] **Task 3: Implement create_ticket method** (AC: #3, #5)
  - [ ] 3.1 Accept CreateTicketRequest parameter
  - [ ] 3.2 Log full payload to structlog
  - [ ] 3.3 Generate incrementing mock ticket ID
  - [ ] 3.4 Return CreateTicketResult with fake URL

- [ ] **Task 4: Register in deps.py** (AC: #6)
  - [ ] 4.1 Add `get_servicenow_client()` factory function
  - [ ] 4.2 Use `@lru_cache` decorator

- [ ] **Task 5: Export from services __init__.py**
  - [ ] 5.1 Add ServiceNowClient to exports

- [ ] **Task 6: Write unit tests** (AC: #1-#7)
  - [ ] 6.1 Create `tests/services/tools/test_servicenow.py`
  - [ ] 6.2 Test mock mode returns fake ticket
  - [ ] 6.3 Test payload is logged
  - [ ] 6.4 Test incrementing ticket IDs
  - [ ] 6.5 Test real mode raises NotImplementedError

- [ ] **Task 7: Verify and finalize** (AC: all)
  - [ ] 7.1 Run full test suite - ensure no regressions
  - [ ] 7.2 Run ruff linter - ensure passes

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### Previous Story Intelligence

**From Story 2a.3 Mock Confluence Adapter:**
- Pattern: Class with `use_mock` parameter defaulting from settings
- Pattern: `_use_mock` private attribute for mode detection
- Pattern: Raise NotImplementedError for real mode

**From Story 2a.7 Confluence Space Access Flow:**
- Flow creates ticket via action: `type="create_ticket", service="servicenow"`

**From existing codebase:**
- `TicketInfo` schema already exists in `app/schemas/session.py`
- `ServiceNowError` exception exists in `app/core/exceptions.py`
- Config has `servicenow_url`, `servicenow_api_user`, `servicenow_api_key`

### Complete Implementation Guide

```python
# app/schemas/servicenow.py
"""Schemas for ServiceNow ticket operations."""

from typing import Any

from .base import CamelModel


class CreateTicketRequest(CamelModel):
    """Request to create a ServiceNow ticket.

    Attributes:
        tool: Tool identifier (confluence, jira, etc.)
        description: User's issue description
        answers: Collected answers from flow steps
        session_id: Session identifier
        diagnostic_results: Optional diagnostic results
        summary: Ticket summary (from template)
        category: ServiceNow category
        subcategory: Optional subcategory
    """

    tool: str
    description: str
    answers: dict[str, Any] = {}
    session_id: str
    diagnostic_results: dict[str, Any] = {}
    summary: str
    category: str = "General"
    subcategory: str | None = None


class CreateTicketResult(CamelModel):
    """Result of ticket creation.

    Attributes:
        success: Whether ticket was created
        ticket_id: ServiceNow ticket ID
        url: URL to view ticket
        message: Human-readable message
    """

    success: bool
    ticket_id: str
    url: str
    message: str
```

```python
# app/services/tools/servicenow.py
"""ServiceNow API client with mock support.

Provides async methods for creating ServiceNow tickets.
Mock mode returns fake ticket info when settings.use_mock_services is True.
"""

import structlog

from ...core.config import settings
from ...schemas.servicenow import CreateTicketRequest, CreateTicketResult

logger = structlog.get_logger()


class ServiceNowClient:
    """ServiceNow API client with mock support.

    When use_mock is True (default from settings), returns mock data.
    Real API implementation will be added later.
    """

    # Class-level counter for unique mock ticket IDs
    _mock_ticket_counter = 0

    def __init__(self, use_mock: bool | None = None) -> None:
        """Initialize client.

        Args:
            use_mock: Override mock setting (defaults to settings.use_mock_services)
        """
        self._use_mock = use_mock if use_mock is not None else settings.use_mock_services

    @classmethod
    def _get_next_ticket_id(cls) -> str:
        """Get next mock ticket ID (incrementing)."""
        cls._mock_ticket_counter += 1
        return f"MOCK-{cls._mock_ticket_counter:05d}"

    @classmethod
    def reset_mock_counter(cls) -> None:
        """Reset mock ticket counter (for testing)."""
        cls._mock_ticket_counter = 0

    async def create_ticket(
        self,
        request: CreateTicketRequest,
    ) -> CreateTicketResult:
        """Create a ServiceNow ticket.

        Args:
            request: Ticket creation request with all details

        Returns:
            CreateTicketResult with ticket info
        """
        if self._use_mock:
            ticket_id = self._get_next_ticket_id()

            # Log full payload for debugging/testing
            logger.info(
                "servicenow_create_ticket_mock",
                ticket_id=ticket_id,
                tool=request.tool,
                summary=request.summary,
                category=request.category,
                subcategory=request.subcategory,
                session_id=request.session_id,
                description=request.description,
                answers=request.answers,
                diagnostic_results=request.diagnostic_results,
            )

            url = f"https://mock.service-now.com/{ticket_id}"

            return CreateTicketResult(
                success=True,
                ticket_id=ticket_id,
                url=url,
                message=f"Mock ticket {ticket_id} created successfully",
            )

        raise NotImplementedError("Real ServiceNow API not implemented")
```

### Dependency Injection

```python
# Add to app/api/deps.py

from ..services.tools.servicenow import ServiceNowClient


@lru_cache
def get_servicenow_client() -> ServiceNowClient:
    """Get cached ServiceNowClient instance.

    Uses settings.use_mock_services to determine mock/real mode.
    The @lru_cache decorator ensures singleton behavior.
    """
    return ServiceNowClient()
```

### Update services __init__.py

```python
# Add to app/services/__init__.py

from .tools.servicenow import ServiceNowClient

# Update __all__ to include ServiceNowClient
```

### Update schemas __init__.py

```python
# Add to app/schemas/__init__.py

from .servicenow import CreateTicketRequest, CreateTicketResult

# Update __all__ to include new schemas
```

### Test Implementation

```python
# tests/services/tools/test_servicenow.py
"""Unit tests for ServiceNowClient."""

import pytest

from app.schemas.servicenow import CreateTicketRequest
from app.services.tools.servicenow import ServiceNowClient


@pytest.fixture
def client() -> ServiceNowClient:
    """Create fresh ServiceNowClient for each test."""
    # Reset counter for predictable IDs
    ServiceNowClient.reset_mock_counter()
    return ServiceNowClient(use_mock=True)


@pytest.fixture
def sample_request() -> CreateTicketRequest:
    """Create sample ticket request."""
    return CreateTicketRequest(
        tool="confluence",
        description="Cannot access Space A",
        answers={"space_key": "SPACE_A"},
        session_id="test-session-123",
        diagnostic_results={"has_access": False},
        summary="Confluence Space Access Request - Space A",
        category="Access Request",
    )


class TestServiceNowClient:
    """Tests for ServiceNowClient."""

    @pytest.mark.asyncio
    async def test_create_ticket_returns_result(
        self, client: ServiceNowClient, sample_request: CreateTicketRequest
    ):
        """create_ticket returns CreateTicketResult."""
        result = await client.create_ticket(sample_request)

        assert result.success is True
        assert result.ticket_id.startswith("MOCK-")
        assert "mock.service-now.com" in result.url

    @pytest.mark.asyncio
    async def test_mock_ticket_id_increments(self, client: ServiceNowClient):
        """Each ticket gets incrementing ID."""
        request = CreateTicketRequest(
            tool="test",
            description="test",
            session_id="test",
            summary="test",
        )

        result1 = await client.create_ticket(request)
        result2 = await client.create_ticket(request)
        result3 = await client.create_ticket(request)

        assert result1.ticket_id == "MOCK-00001"
        assert result2.ticket_id == "MOCK-00002"
        assert result3.ticket_id == "MOCK-00003"

    @pytest.mark.asyncio
    async def test_url_contains_ticket_id(
        self, client: ServiceNowClient, sample_request: CreateTicketRequest
    ):
        """URL contains the ticket ID."""
        result = await client.create_ticket(sample_request)
        assert result.ticket_id in result.url


class TestServiceNowClientRealMode:
    """Tests for real mode behavior."""

    @pytest.mark.asyncio
    async def test_real_mode_raises_not_implemented(self):
        """Real mode raises NotImplementedError."""
        client = ServiceNowClient(use_mock=False)
        request = CreateTicketRequest(
            tool="test",
            description="test",
            session_id="test",
            summary="test",
        )

        with pytest.raises(NotImplementedError, match="Real ServiceNow API not implemented"):
            await client.create_ticket(request)


class TestServiceNowClientLogging:
    """Tests for logging behavior."""

    @pytest.mark.asyncio
    async def test_create_ticket_logs_payload(
        self, client: ServiceNowClient, sample_request: CreateTicketRequest, caplog
    ):
        """create_ticket logs the full payload."""
        import logging

        with caplog.at_level(logging.INFO):
            await client.create_ticket(sample_request)

        # Check that key fields were logged
        assert any("servicenow_create_ticket_mock" in record.message for record in caplog.records)
```

### Critical Implementation Rules

From `project-context.md`:

1. **Type hints:** Use `str | None` NOT `Optional[str]` (Python 3.12 style)
2. **Imports within `app/`:** Always relative (`from ...core.config import settings`)
3. **External imports:** Always absolute (`import structlog`)
4. **Async usage:** Use `async def` only when function contains `await` or is meant for async callers
5. **DI pattern:** Use `@lru_cache` for singleton services
6. **Logging:** Use structlog with context binding
7. **Line length:** 100 characters max

### Project Structure After Implementation

```
app/
├── schemas/
│   └── servicenow.py          # NEW: CreateTicketRequest, CreateTicketResult
├── services/
│   └── tools/
│       └── servicenow.py      # NEW: ServiceNowClient
├── api/
│   └── deps.py                # ADD: get_servicenow_client()

tests/
├── services/
│   └── tools/
│       └── test_servicenow.py # NEW: ServiceNowClient tests
```

### Git Commit Pattern

Epic 2a belongs to TOOLS-377:
```
[TOOLS-377] feat(servicenow): add mock servicenow client
```

### Important Notes

1. **Class-level counter** - Mock ticket IDs increment across all instances
2. **Reset method** - `reset_mock_counter()` for predictable test behavior
3. **Full payload logging** - All ticket data logged for debugging
4. **TicketInfo reuse** - Existing `TicketInfo` in session.py for response mapping
5. **ServiceNowError** - Already exists in exceptions.py for future use

### Dependencies

- Story 2a.7 (Confluence Space Access Flow) - Uses create_ticket action

### References

- [Source: _bmad-output/planning-artifacts/architecture.md#ServiceNow Integration]
- [Source: _bmad-output/planning-artifacts/epics.md#Story 2a.9]
- [Source: app/schemas/session.py#TicketInfo]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- ServiceNowClient implemented with mock mode support
- Class-level counter for incrementing mock ticket IDs (MOCK-00001, MOCK-00002, etc.)
- Full payload logging via structlog
- CreateTicketRequest and CreateTicketResult schemas
- reset_mock_counter() for predictable test behavior
- All 8 unit tests passing
- Full test suite: 444 passed, 7 skipped

### File List

- app/schemas/servicenow.py (NEW)
- app/services/tools/servicenow.py (NEW)
- app/api/deps.py (MODIFIED - added get_servicenow_client)
- app/schemas/__init__.py (MODIFIED - export schemas)
- app/services/tools/__init__.py (MODIFIED - export ServiceNowClient)
- tests/services/tools/test_servicenow.py (NEW)

