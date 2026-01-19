# Story 6.6: KB Integration in Flows

Status: ready-for-dev

---

## Story

As a **user with a common issue**,
I want **the system to show me KB articles before creating a ticket**,
So that **I might resolve it myself**.

---

## Acceptance Criteria

### AC1: KB Lookup Before Ticket Creation

**Given** user issue matches SSO or browser-related patterns
**When** flow reaches resolution step
**Then** KB lookup runs before ticket creation

### AC2: Show KB Articles with High Confidence

**Given** KB returns articles with confidence > 60%
**When** results are displayed
**Then** user sees "These articles might help:" with article links
**And** option to continue to ticket if not resolved

### AC3: Skip KB for Low Confidence

**Given** KB returns no relevant articles (confidence < 60%)
**When** flow continues
**Then** it proceeds directly to ticket creation

### AC4: Timeout Handling

**Given** KB lookup times out
**When** 6 seconds pass
**Then** flow continues to ticket creation without blocking

### AC5: User Can Dismiss KB Suggestions

**Given** user clicks "This didn't help"
**When** they dismiss KB suggestions
**Then** flow proceeds to ticket creation with note that KB was tried

---

## Tasks / Subtasks

- [ ] **Task 1: Add KBService dependency** (AC: #1)
  - [ ] 1.1 Add `get_kb_service` function to `app/api/deps.py`
  - [ ] 1.2 Use @lru_cache for caching

- [ ] **Task 2: Add kb_lookup action type to flows** (AC: #1, #2, #3)
  - [ ] 2.1 Add "kb_lookup" action type to ActionSpec
  - [ ] 2.2 Add KB lookup step before create_ticket in no_access flows
  - [ ] 2.3 Add condition to check match_confidence > 0.60

- [ ] **Task 3: Add kb_suggestion step type** (AC: #2, #5)
  - [ ] 3.1 Create InputSpec for kb_suggestion type
  - [ ] 3.2 Include article links and "This didn't help" option

- [ ] **Task 4: Write unit tests**
  - [ ] 4.1 Test KB lookup step in flows
  - [ ] 4.2 Test high confidence shows articles
  - [ ] 4.3 Test low confidence skips to ticket

- [ ] **Task 5: Verify and finalize**
  - [ ] 5.1 Run full test suite
  - [ ] 5.2 Run ruff linter

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-backend`, NOT the specs repo.

### KB Lookup Step Pattern

```python
Step(
    id="kb_lookup",
    message="Checking knowledge base for relevant articles...",
    action=ActionSpec(
        type="kb_lookup",
        service="kb",
        method="search",
        params={},
    ),
    conditions=[
        Condition(
            field="match_confidence",
            operator="greater_than",
            value="0.60",
            next_step="show_kb_articles",
        ),
    ],
    next_step="create_ticket",
),
Step(
    id="show_kb_articles",
    message="These articles might help resolve your issue:",
    input=InputSpec(
        id="kb_articles",
        type="kb_suggestion",
        label="Did any of these help?",
        # Articles populated from KB lookup result
    ),
    next_step="create_ticket",
),
```

### Confidence Threshold

KB_CONFIDENCE_THRESHOLD = 0.60

### Critical Implementation Rules

1. **Type hints:** Use `str | None` NOT `Optional[str]`
2. **Timeout handling:** 6 second timeout (defer to Story 6.7)
3. **KB note in ticket:** If KB was tried but dismissed, note in ticket

### Git Commit Pattern

```
[TOOLS-377] feat(flows): add KB integration to flows
```

### Dependencies

- Story 6.5 (Mock KB Lookup Service) - COMPLETED

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.6]
