# Story 2b.4: Dynamic Input Rendering

Status: ready-for-dev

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

- [ ] **Task 1: Extend ApiInputRenderer for dropdown select** (AC: #2)
  - [ ] 1.1 Add select type rendering using Radix Select component
  - [ ] 1.2 Populate options from InputSpec.options
  - [ ] 1.3 Call onSubmit with selected value

- [ ] **Task 2: Add multi-select input type** (AC: #4)
  - [ ] 2.1 Create checkbox group for multi-select type
  - [ ] 2.2 Track selected values as array
  - [ ] 2.3 Submit comma-separated or JSON array of values

- [ ] **Task 3: Add required field validation** (AC: #5)
  - [ ] 3.1 Check `input.required` prop before submission
  - [ ] 3.2 Display validation message when required field is empty
  - [ ] 3.3 Disable submit button until valid

- [ ] **Task 4: Add Skip option for optional fields** (AC: #6)
  - [ ] 4.1 Show "Skip" button when input.required is false
  - [ ] 4.2 Submit null/empty value when Skip clicked
  - [ ] 4.3 Style Skip button as secondary action

- [ ] **Task 5: Write tests** (AC: all)
  - [ ] 5.1 Test dropdown select renders and submits
  - [ ] 5.2 Test multi-select with checkbox behavior
  - [ ] 5.3 Test required field validation blocks submission
  - [ ] 5.4 Test Skip button for optional fields

- [ ] **Task 6: Verify and finalize** (AC: all)
  - [ ] 6.1 Run lint/typecheck - ensure passes
  - [ ] 6.2 Run tests - ensure no regressions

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

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
