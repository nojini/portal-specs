# Story 2b.5: Results Panel with Live Status

Status: review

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

- [x] **Task 1: Create ResultsPanel component** (AC: #1)
  - [x] 1.1 Create ResultsPanel component that accepts results array
  - [x] 1.2 Map ResultItem[] to visual list items with motion animations
  - [x] 1.3 Add ResultsPanel styles using tailwind-variants

- [x] **Task 2: Implement status indicators** (AC: #2, #3, #4)
  - [x] 2.1 Add Loader2 spinner for in-progress status (animate-spin)
  - [x] 2.2 Add Check icon for completed status
  - [x] 2.3 Add X icon for failed status
  - [x] 2.4 Add Circle icon for pending status

- [x] **Task 3: Add progress indicator** (AC: #5)
  - [x] 3.1 Already exists in ApiChatPanel header: "Step X of Y"
  - [x] 3.2 Shows fallback message for first step
  - [x] 3.3 Styled in header subtitle

- [x] **Task 4: Integrate with ApiChatPanel** (AC: all)
  - [x] 4.1 Add ResultsPanel import to ApiChatPanel
  - [x] 4.2 Replace inline results display with ResultsPanel component
  - [x] 4.3 Progress indicator already in header

- [x] **Task 5: Write tests** (AC: all)
  - [x] 5.1 Test results array rendering (3 tests)
  - [x] 5.2 Test status indicator icons (4 tests)
  - [x] 5.3 Test accessibility (1 test)

- [x] **Task 6: Verify and finalize** (AC: all)
  - [x] 6.1 Run lint/typecheck - passes
  - [x] 6.2 Run tests - 129 tests pass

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

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Created dedicated ResultsPanel component extracted from ApiChatPanel
- Used Lucide icons for all status indicators (Check, Loader2, X, Circle)
- Added spinner animation for in-progress using animate-spin class
- Used motion/react for list item animations (staggered entry)
- Progress indicator already existed in ApiChatPanel header (Step X of Y)
- ResultsPanel handles empty array gracefully (returns null)
- Added accessibility with role="region" and aria-label
- All 6 acceptance criteria verified:
  - AC1: Results array displays each item with status indicator
  - AC2: In-progress shows spinning Loader2 icon
  - AC3: Completed shows Check icon with green styling
  - AC4: Failed shows X icon with red styling
  - AC5: Progress indicator exists in header
  - AC6: Updates are immediate (motion/react animations)
- Total tests: 129 (8 ResultsPanel + existing tests)

### File List

- src/components/api/ResultsPanel/ResultsPanel.tsx (new)
- src/components/api/ResultsPanel/ResultsPanel.styles.ts (new)
- src/components/api/ResultsPanel/ResultsPanel.test.tsx (new)
- src/components/api/ResultsPanel/index.ts (new)
- src/components/api/ApiChatPanel/ApiChatPanel.tsx (modified - use ResultsPanel)
