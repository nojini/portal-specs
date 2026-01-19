# Story 2b.6: Input Validation (10-char minimum)

Status: ready-for-dev

---

## Story

As a **user**,
I want **validation feedback before submitting**,
So that **I don't waste time on invalid requests**.

---

## Acceptance Criteria

### AC1: Minimum Character Validation

**Given** I type fewer than 10 characters in a text input
**When** I try to submit
**Then** a validation message appears: "Please provide at least 10 characters"

### AC2: Character Counter Display

**Given** a text input field is displayed
**When** I am typing
**Then** I see a character counter (e.g., "5/10" or "15 characters")

### AC3: Enable/Disable Submit Based on Validation

**Given** validation rules are not met
**When** I view the submit button
**Then** it is disabled or shows visual indication

### AC4: Real-time Validation Feedback

**Given** I am typing in a text input
**When** I type character by character
**Then** validation status updates in real-time without page refresh

---

## Tasks / Subtasks

- [ ] **Task 1: Add character counter to text input** (AC: #2)
  - [ ] 1.1 Add character count display below textarea
  - [ ] 1.2 Update count on each keystroke
  - [ ] 1.3 Style counter (subtle, right-aligned)

- [ ] **Task 2: Implement minimum character validation** (AC: #1, #4)
  - [ ] 2.1 Add minLength prop support to ApiInputRenderer
  - [ ] 2.2 Show validation error when < 10 chars on submit attempt
  - [ ] 2.3 Clear error when reaching minimum

- [ ] **Task 3: Update submit button state** (AC: #3)
  - [ ] 3.1 Disable Send button when validation fails
  - [ ] 3.2 Add visual indication (opacity, cursor)
  - [ ] 3.3 Keep button enabled for Skip on optional fields

- [ ] **Task 4: Write tests** (AC: all)
  - [ ] 4.1 Test character counter displays current count
  - [ ] 4.2 Test validation message appears for < 10 chars
  - [ ] 4.3 Test submit disabled when validation fails
  - [ ] 4.4 Test real-time validation update

- [ ] **Task 5: Verify and finalize** (AC: all)
  - [ ] 5.1 Run lint/typecheck - ensure passes
  - [ ] 5.2 Run tests - ensure no regressions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Prerequisites

- Story 2b.4 (Dynamic Input Rendering) - IN REVIEW (provides text input rendering)

### Existing Architecture

From previous stories:
- **ApiInputRenderer:** Handles text input with required field validation
- **Validation state:** Already tracks validation errors
- **UI Components:** Tailwind CSS for styling

### Implementation Approach

Extend the text input in ApiInputRenderer:
1. Add character counter component/span
2. Add minLength validation (10 chars minimum for text type)
3. Show validation error on submit if < 10 chars
4. Real-time feedback as user types

### Validation Constants

```typescript
const MIN_TEXT_LENGTH = 10;
const VALIDATION_MESSAGES = {
  minLength: "Please provide at least 10 characters",
};
```

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(ui): add input validation with character counter
```

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.6]

---

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
