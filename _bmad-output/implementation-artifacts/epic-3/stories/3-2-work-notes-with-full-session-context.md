# Story 3.2: Work Notes with Full Session Context

Status: review

## Story

As a support team member (Alex),
I want work notes that show everything the system tried,
So that I don't repeat failed diagnostic steps.

## Acceptance Criteria

1. **Given** a session that ran diagnostic checks **When** ticket is created **Then** work notes include:
   - Each diagnostic step attempted
   - Status of each step (passed/failed/timeout)
   - Timestamp of each action
   - Any auto-fix attempts and their results

2. **Given** a session with multiple user interactions **When** work notes are assembled **Then** they include chronological session history:
   - Tool selection
   - Issue description
   - Each clarifying question and answer
   - Flow steps executed

3. **Given** an API call was made during diagnostics **When** work notes are written **Then** they include sanitized API response (no secrets/tokens)

4. **Given** work notes exceed ServiceNow field limit **When** content is too long **Then** it's truncated with "[truncated]" indicator and most recent info preserved

## Tasks / Subtasks

- [x] Task 1: Create WorkNotes Pydantic models (AC: 1, 2)
  - [x] 1.1: Create `WorkNoteEntry` model with timestamp, entry_type, description, status, details
  - [x] 1.2: Create `WorkNotes` container model with entries list and builder methods
  - [x] 1.3: Create `WorkNoteEntryType` enum (diagnostic, user_interaction, api_call, auto_fix, flow_step)
  - [x] 1.4: Create `WorkNoteStatus` enum (passed, failed, timeout, pending)
  - [x] 1.5: Write unit tests for work note models

- [x] Task 2: Implement WorkNotesBuilder utility (AC: 1, 2, 3)
  - [x] 2.1: Create `WorkNotesBuilder` class with fluent API
  - [x] 2.2: Add `add_diagnostic_step()` method with status tracking
  - [x] 2.3: Add `add_user_interaction()` method for Q&A pairs
  - [x] 2.4: Add `add_api_call()` method with response sanitization
  - [x] 2.5: Add `add_auto_fix_attempt()` method with result tracking
  - [x] 2.6: Add `add_flow_step()` method
  - [x] 2.7: Write unit tests for builder methods

- [x] Task 3: Implement sanitization and truncation (AC: 3, 4)
  - [x] 3.1: Create `sanitize_response()` helper to remove secrets/tokens
  - [x] 3.2: Create `truncate_work_notes()` method with character limit (default: 4000 chars)
  - [x] 3.3: Ensure truncation preserves most recent entries and adds "[truncated]" indicator
  - [x] 3.4: Write unit tests for sanitization and truncation

- [x] Task 4: Integrate with TicketPayload (AC: 1, 2)
  - [x] 4.1: Add `work_notes: str | None` field to TicketPayload schema
  - [x] 4.2: Add `to_formatted_string()` method to WorkNotes for ServiceNow format
  - [x] 4.3: Update TicketPayload tests

- [x] Task 5: Integrate with ServiceNow client (AC: 1, 2, 3, 4)
  - [x] 5.1: Update `create_ticket_from_payload()` to include work_notes in logged payload
  - [x] 5.2: Log work notes to structlog for verification
  - [x] 5.3: Write integration tests verifying work notes flow

## Dev Notes

### Architecture Compliance

**Location:** Backend repo (`gto-agile-tooling-portal-backend`)

**Files to create/modify:**
- `app/schemas/work_notes.py` - New file for work notes models
- `app/services/work_notes_builder.py` - New file for builder utility
- `app/schemas/ticket.py` - Add work_notes field to TicketPayload
- `app/services/tools/servicenow.py` - Update to handle work notes
- `tests/schemas/test_work_notes.py` - New unit tests
- `tests/services/test_work_notes_builder.py` - New unit tests

### Technical Requirements

**WorkNoteEntry Model:**
```python
# app/schemas/work_notes.py
from datetime import datetime
from enum import Enum
from typing import Any

from .base import CamelModel


class WorkNoteEntryType(str, Enum):
    DIAGNOSTIC = "diagnostic"
    USER_INTERACTION = "user_interaction"
    API_CALL = "api_call"
    AUTO_FIX = "auto_fix"
    FLOW_STEP = "flow_step"


class WorkNoteStatus(str, Enum):
    PASSED = "passed"
    FAILED = "failed"
    TIMEOUT = "timeout"
    PENDING = "pending"


class WorkNoteEntry(CamelModel):
    """A single entry in the work notes timeline."""
    timestamp: datetime
    entry_type: WorkNoteEntryType
    description: str
    status: WorkNoteStatus | None = None
    details: dict[str, Any] | None = None
```

**WorkNotesBuilder Pattern:**
```python
# app/services/work_notes_builder.py
class WorkNotesBuilder:
    """Fluent builder for constructing work notes."""

    def __init__(self) -> None:
        self._entries: list[WorkNoteEntry] = []

    def add_diagnostic_step(
        self,
        description: str,
        status: WorkNoteStatus,
        details: dict[str, Any] | None = None,
    ) -> "WorkNotesBuilder":
        self._entries.append(WorkNoteEntry(
            timestamp=datetime.now(UTC),
            entry_type=WorkNoteEntryType.DIAGNOSTIC,
            description=description,
            status=status,
            details=details,
        ))
        return self

    def add_user_interaction(
        self,
        question: str,
        answer: str,
    ) -> "WorkNotesBuilder":
        # Implementation
        return self

    def build(self) -> WorkNotes:
        return WorkNotes(entries=self._entries)
```

**Sanitization Pattern:**
```python
# Secrets to remove from API responses
SENSITIVE_KEYS = {"token", "secret", "password", "api_key", "auth", "bearer", "credential"}

def sanitize_response(response: dict[str, Any]) -> dict[str, Any]:
    """Remove sensitive data from API response before logging."""
    sanitized = {}
    for key, value in response.items():
        if any(s in key.lower() for s in SENSITIVE_KEYS):
            sanitized[key] = "[REDACTED]"
        elif isinstance(value, dict):
            sanitized[key] = sanitize_response(value)
        else:
            sanitized[key] = value
    return sanitized
```

**Truncation Pattern:**
```python
MAX_WORK_NOTES_LENGTH = 4000  # ServiceNow field limit

def truncate_work_notes(formatted: str, max_length: int = MAX_WORK_NOTES_LENGTH) -> str:
    """Truncate work notes preserving most recent entries."""
    if len(formatted) <= max_length:
        return formatted

    # Find truncation point, preserve header and footer
    truncation_indicator = "\n\n[... earlier entries truncated ...]\n\n"
    available = max_length - len(truncation_indicator)

    # Keep most recent content (end of string)
    return truncation_indicator + formatted[-available:]
```

**Formatted Output Example:**
```
=== SESSION WORK NOTES ===
Session ID: abc-123-def-456
Generated: 2026-01-19T12:00:00Z

--- TIMELINE ---

[2026-01-19T12:00:01Z] USER_INTERACTION
Tool selected: confluence

[2026-01-19T12:00:05Z] USER_INTERACTION
Issue described: "I can't access Marketing space"

[2026-01-19T12:00:06Z] DIAGNOSTIC (PASSED)
Permission check: User has base Confluence access

[2026-01-19T12:00:07Z] DIAGNOSTIC (FAILED)
Space access check: No access to MARKETING space

[2026-01-19T12:00:08Z] AUTO_FIX (PASSED)
Grant space viewer access: Successfully added user to MARKETING space

--- END WORK NOTES ---
```

### Integration with TicketPayload

Update `app/schemas/ticket.py`:
```python
class TicketPayload(CamelModel):
    # ... existing fields ...
    work_notes: str | None = None  # Formatted work notes string
```

### Testing Standards

**Test location:** `tests/` folder mirroring `app/` structure
**Async tests:** Auto-enabled via `asyncio_mode = "auto"` in pyproject.toml

```python
# tests/schemas/test_work_notes.py
def test_work_note_entry_serializes_correctly():
    entry = WorkNoteEntry(
        timestamp=datetime(2026, 1, 19, 12, 0, 0),
        entry_type=WorkNoteEntryType.DIAGNOSTIC,
        description="Permission check",
        status=WorkNoteStatus.PASSED,
    )
    assert entry.entry_type == WorkNoteEntryType.DIAGNOSTIC
    assert entry.status == WorkNoteStatus.PASSED

def test_work_notes_builder_fluent_api():
    notes = (
        WorkNotesBuilder()
        .add_diagnostic_step("Check 1", WorkNoteStatus.PASSED)
        .add_diagnostic_step("Check 2", WorkNoteStatus.FAILED)
        .build()
    )
    assert len(notes.entries) == 2

def test_truncation_preserves_recent_entries():
    long_notes = "x" * 5000  # Exceeds 4000 limit
    truncated = truncate_work_notes(long_notes)
    assert len(truncated) <= 4000
    assert "[truncated]" in truncated or "earlier entries" in truncated.lower()
```

### Project Structure Notes

- Alignment with unified project structure (paths, modules, naming): **Confirmed**
- `app/schemas/work_notes.py` follows existing pattern in `app/schemas/`
- `app/services/work_notes_builder.py` as utility service
- Tests go in `tests/schemas/test_work_notes.py` and `tests/services/test_work_notes_builder.py`

### Dependencies from Previous Stories

**From Story 3.1:**
- `TicketPayload` schema in `app/schemas/ticket.py`
- `ClarifyingAnswer` model for Q&A pairs
- `TicketInfo` response schema
- `create_ticket_from_payload()` method in ServiceNowClient

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 3.2]
- [Source: _bmad-output/planning-artifacts/architecture.md#Error Handling Patterns]
- [Source: _bmad-output/project-context.md#CamelModel Pattern]
- [Source: _bmad-output/project-context.md#Testing Rules]

### Git Intelligence

Recent commits show consistent patterns:
- Stories are being implemented and moved to review
- Commit convention: `[TOOLS-377] type(scope): message`
- Tests are being written alongside implementation

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

### Completion Notes List

- Task 1: Created `app/schemas/work_notes.py` with `WorkNoteEntry`, `WorkNotes`, `WorkNoteEntryType`, `WorkNoteStatus`. 23 unit tests in `tests/schemas/test_work_notes.py`. All pass.
- Task 2: Created `app/services/work_notes_builder.py` with fluent `WorkNotesBuilder` class. Methods: add_diagnostic_step, add_user_interaction, add_api_call (with sanitize_response), add_auto_fix_attempt, add_flow_step, build. 25 unit tests.
- Task 3: Added `truncate_work_notes()` function with MAX_WORK_NOTES_LENGTH=4000. Added 20 unit tests for sanitize_response and truncate_work_notes. Total 45 tests in test_work_notes_builder.py. All pass.
- Task 4: Added `to_formatted_string(session_id)` method to WorkNotes. Added `work_notes: str | None` field to TicketPayload. 8 new tests for to_formatted_string, 3 new tests for TicketPayload work_notes. All pass.
- Task 5: Updated ServiceNowClient.create_ticket_from_payload() to log work_notes_length. 4 new tests for work notes integration. Total 20 ServiceNow tests pass.

### File List

- app/schemas/work_notes.py (new)
- app/schemas/ticket.py (modified)
- tests/schemas/test_work_notes.py (new)
- tests/schemas/test_ticket.py (modified)
- app/services/work_notes_builder.py (new)
- tests/services/test_work_notes_builder.py (new)
- app/services/tools/servicenow.py (modified)
- tests/services/tools/test_servicenow.py (modified)
