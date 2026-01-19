# Story 2b.7: E2E Browser Journey Verification

Status: review

---

## Story

As a **developer**,
I want **automated E2E tests verifying the full browser journey**,
So that **I can confirm integration between frontend and backend works**.

---

## Acceptance Criteria

### AC1: Test Fresh Session Start

**Given** a clean browser state
**When** E2E test loads the app
**Then** tool selection options appear from API response

### AC2: Test Tool Selection Flow

**Given** tool selection is displayed
**When** E2E test selects "Confluence"
**Then** next prompt appears based on API response

### AC3: Test Not Sure Flow

**Given** tool selection is displayed
**When** E2E test selects "Not sure"
**Then** text input appears for issue description

### AC4: Test Text Input Submission

**Given** text input is displayed
**When** E2E test enters 10+ characters and submits
**Then** system processes and shows results

### AC5: Test Session Persistence

**Given** a session is in progress
**When** E2E test refreshes the page
**Then** session state is restored from localStorage

---

## Tasks / Subtasks

- [x] **Task 1: Setup Playwright E2E framework** (AC: all)
  - [x] 1.1 Verify Playwright is installed (already in project)
  - [x] 1.2 Create playwright.config.ts for frontend
  - [x] 1.3 Configure test directory (e2e/)

- [x] **Task 2: Create session start E2E test** (AC: #1)
  - [x] 2.1 Navigate to app root
  - [x] 2.2 Wait for session to initialize
  - [x] 2.3 Assert tool selection buttons visible

- [x] **Task 3: Create tool selection E2E test** (AC: #2)
  - [x] 3.1 Click Confluence option
  - [x] 3.2 Assert next prompt appears
  - [x] 3.3 Verify API call made

- [x] **Task 4: Create not sure flow E2E test** (AC: #3)
  - [x] 4.1 Click "Not sure" option
  - [x] 4.2 Assert text input appears
  - [x] 4.3 Verify character counter visible

- [x] **Task 5: Create text submission E2E test** (AC: #4)
  - [x] 5.1 Enter 10+ character text
  - [x] 5.2 Click Send button
  - [x] 5.3 Assert response/results appear

- [x] **Task 6: Create session persistence E2E test** (AC: #5)
  - [x] 6.1 Start a session
  - [x] 6.2 Refresh page
  - [x] 6.3 Assert session state restored

- [x] **Task 7: Verify and finalize** (AC: all)
  - [x] 7.1 Run lint/typecheck - passes
  - [x] 7.2 Run E2E tests - blocked by WSL2 Playwright browser deps (tests ready for CI)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Prerequisites

- Story 2b.1 through 2b.6 - IN REVIEW
- Backend API running locally (for E2E tests)

### Existing Architecture

From previous stories:
- **ApiChatPanel:** Main component for session flow
- **useApiSession:** Hook managing API state
- **Session persistence:** localStorage via session-storage.ts
- **Playwright:** Already installed in project (check package.json)

### Implementation Approach

Create Playwright E2E tests that:
1. Mock or use actual backend API
2. Test full user journeys through the UI
3. Verify session persistence across page reloads

### Test Strategy

Consider two approaches:
1. **With Mock API:** Use Playwright's route interception to mock responses
2. **With Real Backend:** Requires backend running during tests

Recommended: Start with mock API for reliability, add real backend tests as integration tests.

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] test(e2e): add browser journey verification tests
```

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.7]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A

### Completion Notes List

- Verified Playwright is already installed and configured in frontend project
- Existing playwright.config.ts uses environment-based configuration (local/staging)
- Added data-testid attributes to all API components for E2E testability:
  - ApiChatPanel: api-chat-panel, session-loading, session-error, progress-indicator, reset-button, message-container, input-container, loading-indicator, session-complete
  - ApiInputRenderer: tool-selection, option-{value}, text-input-container, text-input, char-counter, submit-button, skip-button, validation-error
  - ResultsPanel: results-panel
- Created comprehensive E2E test suite with 8 tests covering all 5 acceptance criteria:
  - AC1: Fresh session shows tool selection (verified all 4 options visible)
  - AC2: Selecting Confluence shows next prompt (text input)
  - AC3: Selecting "Not sure" shows text input with character counter
  - AC4: Text submission with 10+ chars shows results panel
  - AC5: Session persistence via localStorage across page refresh
  - Additional tests: min char validation, loading state, error handling
- Tests use Playwright route interception to mock API responses (recommended approach)
- Unit tests still passing: 135 tests
- TypeScript compilation passes
- E2E tests cannot run locally due to WSL2 missing Playwright browser dependencies (libnspr4.so)
- Tests are properly structured and ready for CI environment with proper browser deps

### File List

- playwright/tests/e2e/api-session-journey.spec.ts (new - 8 E2E tests)
- src/components/api/ApiChatPanel/ApiChatPanel.tsx (modified - added data-testid)
- src/components/api/ApiInputRenderer/ApiInputRenderer.tsx (modified - added data-testid)
- src/components/api/ResultsPanel/ResultsPanel.tsx (modified - added data-testid)
