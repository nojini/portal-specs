# Story 6.11: Frontend Refresh Button for Slow Checks [Frontend]

Status: ready-for-dev

---

## Story

**As a** user waiting on a slow diagnostic check,
**I want** to manually retry the check,
**So that** I can get the result without refreshing the whole page.

---

## Acceptance Criteria

### AC1: Refresh Button Displays for Still Running Items

**Given** a result item has `status: "still_running"`
**When** UI renders
**Then** that item displays a refresh/retry icon button

### AC2: Loading State on Click

**Given** I click the refresh button
**When** request is sent
**Then** button shows loading spinner
**And** only that item updates (not the whole Results Panel)

### AC3: Successful Retry Updates Item

**Given** the retry check completes
**When** result returns
**Then** item updates to completed/failed status with details

### AC4: Persistent Still Running Shows Button Again

**Given** the retry check also exceeds 6 seconds
**When** result returns
**Then** item shows "still_running" again with refresh button available

---

## Tasks / Subtasks

- [ ] **Task 1: Add "still_running" status to types** (AC: #1)
  - [ ] 1.1 Update `src/types/results.ts` - Add "still_running" to ResultItemStatus
  - [ ] 1.2 Update StatusIcon component to handle "still_running" status

- [ ] **Task 2: Add refresh button to ResultItemCard** (AC: #1-2)
  - [ ] 2.1 Update `src/components/results/ResultItemCard/ResultItemCard.tsx`
  - [ ] 2.2 Add RefreshCw icon from lucide-react
  - [ ] 2.3 Add onClick handler prop for retry
  - [ ] 2.4 Add loading state with Loader2 spinner
  - [ ] 2.5 Update styles for refresh button

- [ ] **Task 3: Implement retry logic in results store** (AC: #2-4)
  - [ ] 3.1 Add retryItem action to resultsStore
  - [ ] 3.2 Track loading state per item ID
  - [ ] 3.3 Update single item on response (not whole panel)

- [ ] **Task 4: Wire up retry in ResultsPanel** (AC: #2-4)
  - [ ] 4.1 Pass onRetry callback to ResultItemCard
  - [ ] 4.2 Connect to results store retry action

- [ ] **Task 5: Verify and finalize**
  - [ ] 5.1 Run `bun run lint`
  - [ ] 5.2 Run `bun run test`
  - [ ] 5.3 Run `bun run build`

---

## Dev Notes

### Target Repository

**CRITICAL:** This story MUST be implemented in `gto-agile-tooling-portal-frontend`, NOT the specs repo.

### Type Updates

```typescript
// In src/types/results.ts

export type ResultItemStatus =
    | "pending"
    | "in-progress"
    | "completed"
    | "failed"
    | "still_running";  // NEW - for slow diagnostic checks
```

### StatusIcon Update

```typescript
// In StatusIcon.tsx - add case for still_running

if (status === "still_running") {
    return <Clock className={styles.stillRunning()} />;
}
```

### ResultItemCard Update

```typescript
// In ResultItemCard.tsx

import { ExternalLink, Eye, RefreshCw, Loader2 } from "lucide-react";

interface ResultItemCardProps {
    item: ResultItem;
    onRetry?: (itemId: string) => void;
    isRetrying?: boolean;
}

export default function ResultItemCard({
    item,
    onRetry,
    isRetrying = false
}: ResultItemCardProps) {
    // ... existing code ...

    return (
        <motion.div className={...}>
            <div className={styles.statusIconContainer()}>
                <StatusIcon status={item.status} />
            </div>
            <div className={styles.text()}>
                {/* ... existing content ... */}
            </div>

            {/* Refresh button for still_running items */}
            {item.status === "still_running" && onRetry && (
                <button
                    onClick={() => onRetry(item.id)}
                    disabled={isRetrying}
                    className={styles.refreshButton()}
                    aria-label="Retry check"
                >
                    {isRetrying ? (
                        <Loader2 className="h-4 w-4 animate-spin" />
                    ) : (
                        <RefreshCw className="h-4 w-4" />
                    )}
                </button>
            )}
        </motion.div>
    );
}
```

### Styles Addition

```typescript
// In ResultItemCard.styles.ts

export const resultItemCardStyles = tv({
    slots: {
        // ... existing slots ...
        refreshButton: [
            "ml-auto p-2 rounded-md",
            "text-gray-500 hover:text-gray-700",
            "hover:bg-gray-100",
            "transition-colors",
            "disabled:opacity-50 disabled:cursor-not-allowed"
        ],
        stillRunning: "border-l-amber-400"  // For still_running status styling
    }
});
```

### Results Store Updates

```typescript
// In resultsStore.ts

interface ResultsState {
    items: ResultItem[];
    retryingIds: Set<string>;  // Track which items are being retried

    // Actions
    addItem: (item: ResultItem) => void;
    updateItem: (id: string, updates: Partial<ResultItem>) => void;
    retryItem: (id: string) => Promise<void>;  // NEW
    setRetrying: (id: string, isRetrying: boolean) => void;  // NEW
}
```

### StatusIcon Styles

```typescript
// In StatusIcon.styles.ts - add stillRunning slot

slots: {
    // ... existing ...
    stillRunning: "h-4 w-4 text-amber-500"
}
```

### Critical Implementation Rules

1. **Single Item Update:** Only update the specific item being retried, not the whole panel
2. **Loading Isolation:** Track loading state per item ID to allow multiple concurrent retries
3. **Accessibility:** Button must have aria-label for screen readers
4. **Disabled State:** Button should be disabled while retrying to prevent double-clicks

### Git Commit Pattern

```
[TOOLS-377] feat(results): add refresh button for slow diagnostic checks
```

### Dependencies

- Story 6.8 (Performance Validation) - May have introduced still_running status on backend
- Story 2b.5 (Results Panel with Live Status) - Base results panel implementation

### References

- [Source: _bmad-output/planning-artifacts/epics.md#Story 6.11]
- [Source: src/types/results.ts - ResultItemStatus type]
- [Source: src/components/results/ResultItemCard/ResultItemCard.tsx]
- [Source: src/stores/resultsStore.ts]
