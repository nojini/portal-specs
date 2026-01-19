# Story 2b.2: Session State Management

Status: ready-for-dev

---

## Story

As a **user who refreshed my browser**,
I want **my session to persist and restore automatically**,
So that **I don't lose my progress**.

---

## Acceptance Criteria

### AC1: Save State on Answer

**Given** I'm in an active session
**When** I provide any answer
**Then** session state is saved to LocalStorage: `{sessionId, tool, answers, currentStep}`

### AC2: Restore Session on Refresh

**Given** I refresh the browser with saved session state
**When** the app initializes
**Then** it calls `POST /api/session/restore` with the saved state
**And** UI reflects the restored session position

### AC3: Start Fresh Without State

**Given** LocalStorage has no session or invalid state
**When** the app initializes
**Then** it starts fresh via `POST /api/session/start`

### AC4: Clear State on Complete

**Given** session completes (`complete: true`)
**When** I view the results
**Then** LocalStorage is cleared after user dismisses or navigates away

---

## Tasks / Subtasks

- [ ] **Task 1: Create session persistence utilities** (AC: #1, #4)
  - [ ] 1.1 Create `src/lib/session-storage.ts` with get/set/clear functions
  - [ ] 1.2 Define SessionState type matching API requirements
  - [ ] 1.3 Add JSON parse/stringify with error handling

- [ ] **Task 2: Update session store for persistence** (AC: #1, #2, #3)
  - [ ] 2.1 Integrate localStorage save on state changes
  - [ ] 2.2 Add restore logic on app initialization
  - [ ] 2.3 Call `/api/session/restore` when state exists
  - [ ] 2.4 Call `/api/session/start` when no state

- [ ] **Task 3: Handle session completion** (AC: #4)
  - [ ] 3.1 Clear localStorage when `complete: true`
  - [ ] 3.2 Clear on explicit user dismissal

- [ ] **Task 4: Write tests** (AC: all)
  - [ ] 4.1 Test save on answer
  - [ ] 4.2 Test restore on init
  - [ ] 4.3 Test fresh start without state
  - [ ] 4.4 Test clear on complete

- [ ] **Task 5: Verify and finalize** (AC: all)
  - [ ] 5.1 Run lint/typecheck - ensure passes
  - [ ] 5.2 Run tests - ensure no regressions

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the backend or specs repo.

### Existing Frontend Architecture

From previous story analysis:
- **State Management:** Zustand store exists at `src/stores/conversationStore.ts`
- **HTTP Client:** Generated API client in `src/api/generated/`
- **Testing:** Vitest with @testing-library/react

### Complete Implementation Guide

```typescript
// src/lib/session-storage.ts
const SESSION_KEY = "gto-session-state";

export interface SessionState {
  sessionId: string;
  tool: string | null;
  answers: Record<string, string>;
  currentStep: string;
}

export function saveSessionState(state: SessionState): void {
  try {
    localStorage.setItem(SESSION_KEY, JSON.stringify(state));
  } catch (error) {
    console.error("Failed to save session state:", error);
  }
}

export function loadSessionState(): SessionState | null {
  try {
    const data = localStorage.getItem(SESSION_KEY);
    if (!data) return null;
    return JSON.parse(data) as SessionState;
  } catch (error) {
    console.error("Failed to load session state:", error);
    return null;
  }
}

export function clearSessionState(): void {
  localStorage.removeItem(SESSION_KEY);
}

export function isValidSessionState(state: unknown): state is SessionState {
  if (!state || typeof state !== "object") return false;
  const s = state as Record<string, unknown>;
  return (
    typeof s.sessionId === "string" &&
    (s.tool === null || typeof s.tool === "string") &&
    typeof s.answers === "object" &&
    typeof s.currentStep === "string"
  );
}
```

### Integration with Existing Store

The existing `conversationStore.ts` should be updated to:
1. Call `saveSessionState()` whenever relevant state changes
2. On initialization, check `loadSessionState()` and restore if valid
3. Clear state when session completes

### Git Commit Pattern

Epic 2b belongs to TOOLS-377:
```
[TOOLS-377] feat(session): add session state persistence to localStorage
```

### Important Notes

1. **Error handling** - localStorage can throw in private browsing mode
2. **Type safety** - Validate loaded state before using
3. **Clear on complete** - Prevent stale sessions from persisting

### Dependencies

- Story 2b.1 (API Client Setup) - COMPLETED (provides generated API)

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 2b.2]

---

## Dev Agent Record

### Agent Model Used

{{agent_model_name_version}}

### Debug Log References

### Completion Notes List

### File List

