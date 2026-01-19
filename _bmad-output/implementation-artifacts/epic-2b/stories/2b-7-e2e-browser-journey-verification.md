# Story 2b.7: E2E Browser Journey Verification

Status: ready-for-dev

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

- [ ] **Task 1: Setup Playwright E2E framework** (AC: all)
  - [ ] 1.1 Verify Playwright is installed (already in project)
  - [ ] 1.2 Create playwright.config.ts for frontend
  - [ ] 1.3 Configure test directory (e2e/)

- [ ] **Task 2: Create session start E2E test** (AC: #1)
  - [ ] 2.1 Navigate to app root
  - [ ] 2.2 Wait for session to initialize
  - [ ] 2.3 Assert tool selection buttons visible

- [ ] **Task 3: Create tool selection E2E test** (AC: #2)
  - [ ] 3.1 Click Confluence option
  - [ ] 3.2 Assert next prompt appears
  - [ ] 3.3 Verify API call made

- [ ] **Task 4: Create not sure flow E2E test** (AC: #3)
  - [ ] 4.1 Click "Not sure" option
  - [ ] 4.2 Assert text input appears
  - [ ] 4.3 Verify character counter visible

- [ ] **Task 5: Create text submission E2E test** (AC: #4)
  - [ ] 5.1 Enter 10+ character text
  - [ ] 5.2 Click Send button
  - [ ] 5.3 Assert response/results appear

- [ ] **Task 6: Create session persistence E2E test** (AC: #5)
  - [ ] 6.1 Start a session
  - [ ] 6.2 Refresh page
  - [ ] 6.3 Assert session state restored

- [ ] **Task 7: Verify and finalize** (AC: all)
  - [ ] 7.1 Run lint/typecheck - ensure passes
  - [ ] 7.2 Run E2E tests - ensure all pass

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

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List
