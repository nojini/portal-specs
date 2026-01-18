# State Management

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Overview

The application uses a dual-store architecture:
- **Zustand** for client state (conversation, results, user)
- **TanStack Query** for server state (API data)

Both systems integrate with localStorage persistence for session recovery.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     State Architecture                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐   ┌─────────────────┐   ┌───────────────┐ │
│  │ conversationStore│   │  resultsStore   │   │   userStore   │ │
│  │    (Zustand)    │   │   (Zustand)     │   │   (Zustand)   │ │
│  ├─────────────────┤   ├─────────────────┤   ├───────────────┤ │
│  │ - conversation  │   │ - items[]       │   │ - currentUser │ │
│  │ - isInitialized │   │ - expandedCats  │   │               │ │
│  └────────┬────────┘   └────────┬────────┘   └───────┬───────┘ │
│           │                     │                     │         │
│           └──────────────┬──────┴─────────────────────┘         │
│                          │                                       │
│                          ▼                                       │
│                   localStorage                                   │
│                   (Persistence)                                  │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    TanStack Query                            ││
│  │                   (Server State)                             ││
│  ├─────────────────────────────────────────────────────────────┤│
│  │  Queries: flows, toolOptions, projects, teams, spaces, users││
│  │  Mutations: troubleshoot, knowledgeSearch, createTicket     ││
│  │  Cache: SWR pattern with configurable stale times           ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Zustand Stores

### 1. Conversation Store

**Location:** `src/stores/conversationStore.ts`
**Storage Key:** `it-support-conversation`

#### State

```typescript
interface ConversationStoreState {
  conversation: ConversationState | null;
  isInitialized: boolean;
}

interface ConversationState {
  id: string;
  tool?: Tool;
  issueType?: IssueType;
  currentFlowId?: string;
  currentStepId?: string;
  messages: Message[];
  collectedData: Record<string, string>;
  status: "active" | "processing" | "completed" | "error";
}

interface Message {
  id: string;
  role: "user" | "assistant";
  content: string;
  timestamp: number;
  input?: FlowInput;
  inputValue?: string;
  isAiGenerated?: boolean;
  isLoading?: boolean;
}
```

#### Actions

| Action | Purpose |
|--------|---------|
| `initializeConversation()` | Create new conversation with greeting |
| `selectTool(tool)` | Set tool and add selection message |
| `selectIssueType(issueType)` | Load flow and advance to first step |
| `submitAnswer(stepId, inputId, value, label?)` | Record user response |
| `advanceToNextStep()` | Transition through flow steps |
| `setProcessing(isProcessing)` | Add/remove loading indicator |
| `setCompleted(ticketId?, ticketUrl?)` | Mark conversation done |
| `setError(message)` | Show error message |
| `addAiResponse(content)` | Add AI-generated message |
| `resetConversation()` | Clear and reinitialize |

#### Computed Getters

```typescript
// Get current flow definition
getCurrentFlow(): FlowDefinition | undefined

// Get current step
getCurrentStep(): FlowStep | undefined

// Get next step (respecting conditions)
getNextStep(): FlowStep | undefined
```

#### Flow Traversal Logic

```typescript
// Lazy step traversal - skips steps without input
advanceToNextStep() {
  let nextStep = getNextStep();

  // Skip steps that have no input (informational only)
  while (nextStep && !nextStep.input) {
    // Add step message
    addMessage({ role: "assistant", content: nextStep.message });

    // Check for terminal action
    if (nextStep.action) {
      executeAction(nextStep.action);
      return;
    }

    nextStep = getNextStep();
  }
}
```

---

### 2. Results Store

**Location:** `src/stores/resultsStore.ts`
**Storage Key:** `it-support-results`

#### State

```typescript
interface ResultsStoreState {
  items: ResultItem[];
  expandedCategories: Record<string, boolean>;
}

type ResultItem =
  | { type: "selection"; id: string; description: string; timestamp: number }
  | { type: "api-call"; id: string; description: string; status: ResultItemStatus; timestamp: number }
  | { type: "action"; id: string; description: string; status: ResultItemStatus; details?: string; timestamp: number }
  | { type: "ticket"; id: string; ticketNumber: string; url: string; timestamp: number }
  | { type: "next-step"; id: string; description: string; timestamp: number }
  | { type: "error"; id: string; message: string; timestamp: number };

type ResultItemStatus = "pending" | "in-progress" | "completed" | "failed";
```

#### Actions

| Action | Purpose |
|--------|---------|
| `addResult(item)` | Add timestamped result item |
| `updateResult(id, updates)` | Update status/description |
| `completeProcessingResults()` | Mark all in-progress as completed |
| `toggleCategory(category)` | Expand/collapse category |
| `clearResults()` | Reset items and categories |

---

### 3. User Store

**Location:** `src/stores/userStore.ts`
**Storage Key:** `it-support-user`

#### State

```typescript
interface UserStoreState {
  currentUser: ApiUser | null;
}

interface ApiUser {
  id: string;
  email: string;
  displayName: string;
  department: string;
}
```

#### Actions

| Action | Purpose |
|--------|---------|
| `setUser(user)` | Update current user |

#### Default User (MVP)

```typescript
{
  id: "mock-user",
  email: "current.user@powerfulfinancial.com",
  displayName: "Current User",
  department: "Engineering"
}
```

---

## TanStack Query Configuration

### QueryClient Setup

```typescript
// src/main.tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,                    // 1 min default
      gcTime: 300_000,                      // 5 min garbage collection
      refetchOnWindowFocus: "always",
      refetchOnReconnect: true,
      retry: 3,
      retryDelay: (attemptIndex) =>
        Math.min(1000 * 2 ** attemptIndex, 30000),
      placeholderData: (previousData) => previousData,  // SWR behavior
    },
    mutations: {
      retry: 1,
    },
  },
});
```

### Query Keys Hierarchy

```typescript
const queryKeys = {
  users: ["users"],
  userSearch: (query: string) => ["users", "search", query],

  flows: ["flows"],

  jira: {
    all: ["jira"],
    projects: ["jira", "projects"],
    teams: ["jira", "teams"],
  },

  confluence: {
    all: ["confluence"],
    spaces: ["confluence", "spaces"],
  },

  miro: {
    all: ["miro"],
    teams: ["miro", "teams"],
  },

  knowledge: {
    all: ["knowledge"],
    search: (tool: string, query: string) => ["knowledge", tool, query],
  },

  apiOptions: (endpoint: string) => ["apiOptions", endpoint],
};
```

### Stale Time Strategy

```typescript
// Cache freshness tiers
const STALE_TIMES = {
  INFINITE: Infinity,           // Static config
  LONG: 10 * 60 * 1000,        // 10 min - Org structures
  MEDIUM: 5 * 60 * 1000,       // 5 min - Projects, spaces
  SHORT: 2 * 60 * 1000,        // 2 min - Search results
  FAST: 30 * 1000,             // 30 sec - User search
  REALTIME: 10 * 1000,         // 10 sec - Real-time
};

// Garbage collection (keep data after operations)
const GC_TIMES = {
  STANDARD: 5 * 60 * 1000,     // 5 min
  EXTENDED: 10 * 60 * 1000,    // 10 min
  SEARCH: 60 * 1000,           // 1 min
};
```

---

## Query Hooks

### Suspense Hooks

```typescript
// Use in components wrapped with <Suspense>
const flowDefinitions = useFlowDefinitionsSuspense();
const toolOptions = useToolOptionsSuspense();
const jiraProjects = useJiraProjectsSuspense();
const jiraTeams = useJiraTeamsSuspense();
const confluenceSpaces = useConfluenceSpacesSuspense();
const miroTeams = useMiroTeamsSuspense();
const apiOptions = useApiOptionsSuspense(endpoint);
```

### Regular Hooks

```typescript
// Standard query hooks with loading/error states
const { data, isLoading, error } = useFlowDefinitions();
const { data, isLoading } = useToolOptions();
const { data, isLoading } = useIssueTypes(tool);
const { data, isLoading } = useJiraProjects();
const { data, isLoading } = useUserSearch(query);
```

### Mutation Hooks

```typescript
// Troubleshoot mutation
const { mutate, isPending } = useTroubleshoot();
mutate({ tool, issueType, data }, {
  onSuccess: (result) => { /* handle success */ },
  onError: (error) => { /* handle error */ },
});

// Knowledge search mutation
const { mutate, isPending } = useKnowledgeSearch();
mutate({ tool, query }, { onSuccess, onError });

// Create ticket mutation
const { mutate, isPending } = useCreateTicket();
mutate({ template, data }, { onSuccess, onError });
```

---

## Cache Management

### Manual Refresh

```typescript
// useRefreshData hook
const {
  refreshResources,        // Invalidate all resource caches
  refreshToolData,         // Invalidate specific tool caches
  clearUserSearchCache,    // Clear user search cache
  clearAllCache,           // Nuclear option
} = useRefreshData();

// Usage
refreshToolData("jira");   // Refresh Jira projects and teams
clearUserSearchCache();    // Clear stale user search results
```

### Prefetching

```typescript
// usePrefetch hook
const { prefetchForTool, prefetchForIssueType } = usePrefetch();

// On hover over tool option
onMouseEnter={() => prefetchForTool("jira")}

// On hover over issue type
onMouseEnter={() => prefetchForIssueType("jira", "access")}
```

---

## Selector Patterns

### Granular Subscriptions

```typescript
// GOOD: Subscribe to specific state slices
const { conversation, isInitialized } = useConversationStore(
  useShallow((s) => ({
    conversation: s.conversation,
    isInitialized: s.isInitialized,
  }))
);

// Actions are stable - select individually
const selectTool = useConversationStore((s) => s.selectTool);
const submitAnswer = useConversationStore((s) => s.submitAnswer);
```

### Anti-Pattern

```typescript
// BAD: Subscribing to entire store
const store = useConversationStore();
// This re-renders on ANY state change
```

---

## Persistence

### Zustand Persist Middleware

```typescript
import { persist } from "zustand/middleware";

export const useConversationStore = create<ConversationStoreState>()(
  persist(
    (set, get) => ({
      // ... state and actions
    }),
    {
      name: "it-support-conversation",
      // Default: localStorage
    }
  )
);
```

### Storage Keys

| Store | Key |
|-------|-----|
| conversationStore | `it-support-conversation` |
| resultsStore | `it-support-results` |
| userStore | `it-support-user` |

### Hydration

Zustand persist middleware automatically hydrates state on mount. Components should handle the hydration delay:

```typescript
// Wait for store hydration
const isInitialized = useConversationStore((s) => s.isInitialized);

useEffect(() => {
  if (!isInitialized) {
    initializeConversation();
  }
}, [isInitialized]);
```

---

## React 19 Features

### useOptimistic

```typescript
// Immediate UI feedback before mutation completes
const [optimisticConversation, setOptimisticConversation] = useOptimistic(
  conversation,
  (state, action) => ({
    ...state,
    messages: [...state.messages, action.message],
  })
);

// Usage in action handler
setOptimisticConversation({
  message: { role: "assistant", content: "Processing...", isLoading: true }
});
await mutation();
```

### use() Hook for Context

```typescript
// React 19 use() enables conditional context reading
export function useConversationContext() {
  const context = use(ConversationContext);
  if (!context) {
    throw new Error("useConversationContext must be used within ConversationProvider");
  }
  return context;
}

// Safe variant
export function useConversationContextSafe() {
  try {
    return use(ConversationContext);
  } catch {
    return null;
  }
}
```

---

## Data Flow Examples

### Tool Selection Flow

```
1. User clicks "Jira" button
   ↓
2. ChatPanel.handleToolSelect("jira")
   ↓
3. conversationStore.selectTool("jira")
   - Updates conversation.tool
   - Adds user message: "I need help with Jira"
   - Adds assistant message: "What type of issue?"
   ↓
4. resultsStore.addResult({ type: "selection", description: "Selected Jira" })
   ↓
5. React re-renders ChatPanel (via selector)
   - Shows issue type options
```

### Action Execution Flow

```
1. User completes flow inputs
   ↓
2. Flow reaches step with action: { type: "api-troubleshoot" }
   ↓
3. useChatActions.executeAction("api-troubleshoot")
   ↓
4. conversationStore.setProcessing(true)
   - Adds loading message
   ↓
5. useTroubleshoot.mutate({ tool, issueType, data })
   ↓
6. For each action in result:
   resultsStore.addResult({ type: "action", status: "in-progress" })
   resultsStore.updateResult(id, { status: "completed" })
   ↓
7. If ticket created:
   resultsStore.addResult({ type: "ticket", ticketNumber, url })
   ↓
8. conversationStore.setCompleted(ticketId, ticketUrl)
   ↓
9. React re-renders with completion UI
```
