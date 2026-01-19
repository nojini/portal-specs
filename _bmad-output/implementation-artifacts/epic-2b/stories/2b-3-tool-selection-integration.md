# Story 2b.3: Tool Selection Integration

Status: review

---

## Story

As a **user**,
I want **to select a tool and describe my issue**,
So that **the system routes me to the right flow**.

---

## Acceptance Criteria

### AC1: Fresh Session Start

**Given** the app loads fresh (no session)
**When** I land on the page
**Then** it calls `POST /api/session/start` and displays tool selection from response

### AC2: Tool Selection Submit

**Given** I select "Confluence" from the tool options
**When** I submit
**Then** it calls `POST /api/session/respond` with my selection
**And** displays the next prompt from the response

### AC3: Not Sure Selection

**Given** I select "Not sure"
**When** I submit
**Then** the next screen shows free-text input for describing my issue

---

## Tasks / Subtasks

- [x] **Task 1: Integrate useApiSession hook into app** (AC: #1)
  - [x] 1.1 Create ApiChatPanel component using useApiSession
  - [x] 1.2 Display loading state while initializing session
  - [x] 1.3 Display error state if session fails to start

- [x] **Task 2: Render tool selection from API response** (AC: #1, #2)
  - [x] 2.1 Parse `input` field from SessionResponse in ApiInputRenderer
  - [x] 2.2 Render button options for select/radio types
  - [x] 2.3 Style buttons using tailwind-variants

- [x] **Task 3: Handle tool selection submission** (AC: #2, #3)
  - [x] 3.1 Call respond() from useApiSession on button click
  - [x] 3.2 Update UI with next prompt from response (AnimatePresence)
  - [x] 3.3 Handle "Not sure" selection flow (text input rendered)

- [x] **Task 4: Display next input based on response** (AC: #2, #3)
  - [x] 4.1 Handle text input type for issue description (textarea)
  - [x] 4.2 Handle button input type for subsequent selections
  - [x] 4.3 Show loading state during respond call

- [x] **Task 5: Write tests** (AC: all)
  - [x] 5.1 Test fresh session displays tool selection (9 ApiChatPanel tests)
  - [x] 5.2 Test tool selection calls respond
  - [x] 5.3 Test "Not sure" shows text input (9 ApiInputRenderer tests)

- [x] **Task 6: Verify and finalize** (AC: all)
  - [x] 6.1 Run lint/typecheck - ensure passes
  - [x] 6.2 Run tests - ensure no regressions (110 tests pass)

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Prerequisites

- Story 2b.1 (API Client Setup) - COMPLETED
- Story 2b.2 (Session State Management) - COMPLETED (provides useApiSession hook)

### Existing Architecture

From previous story analysis:
- **useApiSession hook:** Manages API session lifecycle with localStorage persistence
- **Generated API types:** SessionResponse with input spec, InputSpec with type/options
- **UI Components:** Radix UI + Tailwind CSS for styling
- **State:** Zustand for local UI state, react-query for API state

### Implementation Approach

The useApiSession hook from Story 2b.2 already handles:
- Session initialization (start or restore)
- Responding to prompts
- Session state persistence

This story focuses on:
1. Creating the UI component that consumes useApiSession
2. Rendering the appropriate input type based on SessionResponse.input
3. Handling user selections and triggering respond()

### Input Types from API

```typescript
interface InputSpec {
  id: string;
  type: "buttons" | "text" | "select";
  label: string;
  placeholder?: string;
  options?: OptionItem[];
}

interface OptionItem {
  value: string;
  label: string;
}
```

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(ui): integrate tool selection with backend API
```

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.3]

---

## Dev Agent Record

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Debug Log References

N/A - no debug logs required

### Completion Notes List

- Implemented ApiInputRenderer component to render InputSpec from API responses (select/text types)
- Implemented ApiChatPanel component that consumes useApiSession hook for full session lifecycle
- Used tailwind-variants for styling consistency across components
- Added Framer Motion (motion/react) animations for smooth transitions between prompts
- All 3 acceptance criteria verified:
  - AC1: Fresh session displays tool selection from POST /api/session/start response
  - AC2: Tool selection calls POST /api/session/respond and displays next prompt
  - AC3: "Not sure" selection leads to text input for issue description
- Total test count: 110 tests (9 ApiChatPanel + 9 ApiInputRenderer + existing tests)
- TypeScript strict mode compliant
- Biome linting passes

### File List

- src/components/api/ApiInputRenderer/ApiInputRenderer.tsx (new)
- src/components/api/ApiInputRenderer/ApiInputRenderer.styles.ts (new)
- src/components/api/ApiInputRenderer/ApiInputRenderer.test.tsx (new)
- src/components/api/ApiInputRenderer/index.ts (new)
- src/components/api/ApiChatPanel/ApiChatPanel.tsx (new)
- src/components/api/ApiChatPanel/ApiChatPanel.styles.ts (new)
- src/components/api/ApiChatPanel/ApiChatPanel.test.tsx (new)
- src/components/api/ApiChatPanel/index.ts (new)

