# Story 2b.5: Results Panel with Live Status

Status: ready-for-dev

---

## Story

As a **user**,
I want **to see step-by-step progress as the system works**,
So that **I know what's happening and what was tried**.

---

## Acceptance Criteria

### AC1: Results Array Display

**Given** response includes `results[]` array
**When** UI renders
**Then** Results Panel displays each item with its status indicator

### AC2: In-Progress Status

**Given** a result has `status: "in-progress"`
**When** displayed
**Then** it shows a spinner/loading indicator

### AC3: Completed Status

**Given** a result has `status: "completed"`
**When** displayed
**Then** it shows a success checkmark

### AC4: Failed/Timeout Status

**Given** a result has `status: "failed"` or `status: "timeout"`
**When** displayed
**Then** it shows appropriate failure/warning indicator

### AC5: Progress Indicator

**Given** response includes `progress: {currentStep, totalSteps}`
**When** displayed
**Then** a progress indicator shows current position (e.g., "Step 2 of 4")

### AC6: Responsive Updates (NFR-03)

**Given** Results Panel updates within 500ms of API response (NFR-03)
**When** I observe the UI
**Then** updates appear without noticeable delay

---

## Tasks / Subtasks

- [ ] **Task 1: Create ResultsPanel component** (AC: #1)
  - [ ] 1.1 Create ResultsPanel component that accepts results array
  - [ ] 1.2 Map ResultItem[] to visual list items
  - [ ] 1.3 Add ResultsPanel styles using tailwind-variants

- [ ] **Task 2: Implement status indicators** (AC: #2, #3, #4)
  - [ ] 2.1 Add spinner for in-progress status
  - [ ] 2.2 Add checkmark for completed status
  - [ ] 2.3 Add error/warning icons for failed/timeout status
  - [ ] 2.4 Add pending indicator (empty circle)

- [ ] **Task 3: Add progress indicator** (AC: #5)
  - [ ] 3.1 Display current step and total steps
  - [ ] 3.2 Show step ID or description if available
  - [ ] 3.3 Style as breadcrumb or stepper

- [ ] **Task 4: Integrate with ApiChatPanel** (AC: all)
  - [ ] 4.1 Add ResultsPanel to ApiChatPanel layout
  - [ ] 4.2 Pass sessionResponse.results to ResultsPanel
  - [ ] 4.3 Pass sessionResponse.progress to progress indicator

- [ ] **Task 5: Write tests** (AC: all)
  - [ ] 5.1 Test results array rendering
  - [ ] 5.2 Test status indicator icons
  - [ ] 5.3 Test progress display

- [ ] **Task 6: Verify and finalize** (AC: all)
  - [ ] 6.1 Run lint/typecheck - ensure passes
  - [ ] 6.2 Run tests - ensure no regressions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Prerequisites

- Story 2b.3 (Tool Selection Integration) - IN REVIEW
- Story 2b.4 (Dynamic Input Rendering) - IN REVIEW

### Existing Architecture

From previous stories:
- **ApiChatPanel:** Main container component with results display (basic)
- **Generated API types:** ResultItem with status, type, description
- **UI Components:** Radix UI + Tailwind CSS + Lucide icons

### Implementation Approach

ApiChatPanel already has basic results display. This story enhances it:
1. Extract ResultsPanel as dedicated component
2. Add proper status icons (spinner, checkmark, error, warning)
3. Improve visual design with status colors
4. Add progress stepper/indicator

### API Types (from generated)

```typescript
interface ResultItem {
  id: string;
  type: ResultItemType;
  description: string;
  status: ResultItemStatus;
  details?: Record<string, any>;
  timestamp: string;
}

type ResultItemStatus = "pending" | "in-progress" | "completed" | "failed";
```

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(ui): add results panel with live status indicators
```

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.5]

---

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
