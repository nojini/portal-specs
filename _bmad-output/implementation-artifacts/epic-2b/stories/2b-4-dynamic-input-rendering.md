# Story 2b.4: Dynamic Input Rendering

Status: review

---

## Story

As a **user**,
I want **the UI to render whatever input type the backend requests**,
So that **I can answer questions in the appropriate format**.

---

## Acceptance Criteria

### AC1: Text Input Rendering

**Given** response includes `input.type: "text"`
**When** UI renders
**Then** a text input field appears with the provided `label` and `placeholder`

### AC2: Select Dropdown Rendering

**Given** response includes `input.type: "select"` with `options[]`
**When** UI renders
**Then** a dropdown appears populated with backend options

### AC3: Radio Button Rendering

**Given** response includes `input.type: "radio"` with `options[]`
**When** UI renders
**Then** styled buttons appear for each option (single-select behavior)

### AC4: Multi-Select Rendering

**Given** response includes `input.type: "multi-select"`
**When** UI renders
**Then** checkboxes appear allowing multiple selections

### AC5: Required Field Validation

**Given** `input.required: true`
**When** I try to submit without a value
**Then** validation prevents submission with appropriate message

### AC6: Optional Field with Skip

**Given** `input.required: false`
**When** I submit without a value
**Then** submission proceeds with empty/null answer
**And** a "Skip" or "Continue" option is visible to make this clear

---

## Tasks / Subtasks

- [x] **Task 1: Extend ApiInputRenderer for dropdown select** (AC: #2)
  - [x] 1.1 Add select type rendering using Radix Select component
  - [x] 1.2 Populate options from InputSpec.options
  - [x] 1.3 Call onSubmit with selected value

- [x] **Task 2: Add multi-select input type** (AC: #4)
  - [x] 2.1 Create checkbox group for multi-select type (fieldset/legend)
  - [x] 2.2 Track selected values as array
  - [x] 2.3 Submit comma-separated values

- [x] **Task 3: Add required field validation** (AC: #5)
  - [x] 3.1 Check `input.required` prop before submission
  - [x] 3.2 Display validation message when required field is empty
  - [x] 3.3 Disable submit button until valid

- [x] **Task 4: Add Skip option for optional fields** (AC: #6)
  - [x] 4.1 Show "Skip" button when input.required is false
  - [x] 4.2 Submit empty string when Skip clicked
  - [x] 4.3 Style Skip button as ghost/secondary action

- [x] **Task 5: Write tests** (AC: all)
  - [x] 5.1 Test dropdown select renders and submits (4 tests)
  - [x] 5.2 Test multi-select with checkbox behavior (3 tests)
  - [x] 5.3 Test required field validation blocks submission (2 tests)
  - [x] 5.4 Test Skip button for optional fields (3 tests)

- [x] **Task 6: Verify and finalize** (AC: all)
  - [x] 6.1 Run lint/typecheck - passes
  - [x] 6.2 Run tests - 121 tests pass

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Prerequisites

- Story 2b.3 (Tool Selection Integration) - IN REVIEW (provides ApiInputRenderer base)

### Existing Architecture

From Story 2b.3:
- **ApiInputRenderer:** Already handles text (textarea) and select/radio (as buttons)
- **Generated API types:** InputSpec with type field (includes "multi-select" variant)
- **UI Components:** Radix UI + Tailwind CSS for styling

### Implementation Approach

Story 2b.3 implemented buttons for select/radio and textarea for text. This story extends:
1. **Dropdown select:** Use Radix Select for proper dropdown behavior (vs buttons)
2. **Multi-select:** Add checkbox group component
3. **Validation:** Add required field validation with error messages
4. **Skip option:** Show secondary action for optional inputs

The current ApiInputRenderer treats select and radio as buttons. Per AC#2 and AC#3:
- `select` should be a dropdown
- `radio` should be styled buttons (already done)

May need to differentiate the two type behaviors.

### Input Types from API

```typescript
interface InputSpec {
  id: string;
  type: "buttons" | "text" | "select" | "radio" | "multi-select";
  label: string;
  placeholder?: string;
  options?: OptionItem[];
  required?: boolean; // New field to check
}
```

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(ui): add dynamic input rendering for all types
```

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.4]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Extended ApiInputRenderer to differentiate select (dropdown) from radio (buttons)
- Added multi-select with native checkboxes using fieldset/legend for accessibility
- Added required field validation with error messages and disabled submit button
- Added Skip button for optional fields (required=false)
- Updated ApiChatPanel tests to use radio type for tool selection tests
- All 6 acceptance criteria verified:
  - AC1: Text input renders with label and placeholder
  - AC2: Select type renders as Radix dropdown component
  - AC3: Radio type renders as styled buttons (existing behavior)
  - AC4: Multi-select renders checkboxes with comma-separated submission
  - AC5: Required fields disable submit and show validation errors
  - AC6: Optional fields show Skip button and allow empty submission
- Total tests: 121 (20 ApiInputRenderer + 9 ApiChatPanel + existing)

### File List

- src/components/api/ApiInputRenderer/ApiInputRenderer.tsx (modified)
- src/components/api/ApiInputRenderer/ApiInputRenderer.styles.ts (modified)
- src/components/api/ApiInputRenderer/ApiInputRenderer.test.tsx (modified)
- src/components/api/ApiChatPanel/ApiChatPanel.test.tsx (modified)
- src/components/api/ApiChatPanel/ApiChatPanel.styles.ts (modified - formatting)
- src/components/api/ApiChatPanel/ApiChatPanel.tsx (modified - formatting)
