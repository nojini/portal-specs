# Architecture Documentation

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Technology Stack](#technology-stack)
3. [Architecture Patterns](#architecture-patterns)
4. [Data Flow](#data-flow)
5. [State Management](#state-management)
6. [Routing Architecture](#routing-architecture)
7. [Component Architecture](#component-architecture)
8. [API Design](#api-design)
9. [Type System](#type-system)
10. [Performance Patterns](#performance-patterns)
11. [Error Handling](#error-handling)
12. [Accessibility](#accessibility)
13. [Technical Debt & TODOs](#technical-debt--todos)
14. [Planned Architecture Evolution](#planned-architecture-evolution)

---

## Executive Summary

The Agile Tooling Console is a **React 19 Single Page Application** built with TypeScript, featuring a conversational AI interface for IT support. The architecture follows a **Flow State Machine** pattern where conversations are defined declaratively and executed through a series of typed steps.

### Key Architectural Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| State Management | Zustand + TanStack Query | Separation of server state (Query) vs client state (Zustand) |
| Routing | TanStack Router | File-based, type-safe, with route masking |
| Validation | Zod | Single source of truth for types and runtime validation |
| Styling | Tailwind CSS + Radix UI | Utility-first CSS with accessible primitives |
| Build | Vite | Fast HMR, native ESM, code splitting |

---

## Technology Stack

### Core Libraries

```
react@19.2.3           # UI framework with use() hook, useOptimistic
typescript@5.9.3       # Strict mode, advanced type features
vite@7.3.1             # Build tool with HMR
```

### State & Data

```
@tanstack/react-query@5.90.16  # Server state, SWR, mutations
@tanstack/react-router@1.146.2 # File-based routing
zustand@5.0.9                   # Client state, persistence
zod@4.3.5                       # Validation, type inference
```

### UI & Styling

```
tailwindcss@4.1.18      # Utility CSS
@radix-ui/*             # Headless UI components
motion@12.24.12         # Animations
lucide-react@0.562.0    # Icons
```

### Development

```
@biomejs/biome@2.3.11   # Linter + formatter
vitest@4.0.16           # Unit testing
@testing-library/react  # Component testing
```

---

## Architecture Patterns

### 1. Flow State Machine

Conversations are defined as declarative flow definitions:

```typescript
interface FlowDefinition {
  id: string;              // "jira-access"
  tool: Tool;              // "jira"
  issueType: IssueType;    // "access"
  steps: FlowStep[];       // Ordered steps
  ticketTemplate: TicketTemplate;
}

interface FlowStep {
  id: string;
  message: string;         // Bot message
  input?: FlowInput;       // User input (optional)
  conditions?: Condition[];// Skip conditions
  nextStep?: string;       // Next step ID
  action?: FlowAction;     // Terminal action
}
```

**Benefits:**
- Flows are data, not code - easy to modify
- Type-safe step transitions
- Conditional logic handled declaratively
- Testable flow definitions

### 2. Discriminated Union Types

Used throughout for type-safe narrowing:

```typescript
type FlowAction =
  | { type: "api-troubleshoot"; endpoint: string }
  | { type: "create-ticket" }
  | { type: "ai-search" }
  | { type: "redirect-human" }
  | { type: "complete" };

type ResultItem =
  | { type: "selection"; ... }
  | { type: "api-call"; ... }
  | { type: "action"; ... }
  | { type: "ticket"; ... }
  | { type: "error"; ... };
```

### 3. Zod as Single Source of Truth

Types are derived from Zod schemas:

```typescript
// Schema definition
export const ToolSchema = z.enum(["jira", "align", "confluence", "miro"]);

// Type inference
export type Tool = z.infer<typeof ToolSchema>;

// Runtime validation
export const isTool = (value: unknown): value is Tool =>
  ToolSchema.safeParse(value).success;
```

### 4. Reactive Selectors (Zustand)

Granular subscriptions prevent unnecessary re-renders:

```typescript
// Subscribe to specific state slices
const { conversation, isInitialized } = useConversationStore(
  useShallow((s) => ({
    conversation: s.conversation,
    isInitialized: s.isInitialized,
  }))
);

// Actions are stable references
const selectTool = useConversationStore((s) => s.selectTool);
```

---

## Data Flow

### Request Flow

```
┌─────────────────┐
│   User Input    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ ConversationStore│  Zustand - client state
│   submitAnswer  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  useChatActions │  Orchestrates mutations
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ TanStack Query  │  Mutations with retry
│    Mutation     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Mock API      │  lib/api/functions.ts
│   Functions     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ResultsStore   │  Activity feed update
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   UI Update     │  React re-render
└─────────────────┘
```

### Cache Hierarchy (SWR Pattern)

```
┌──────────────────────────────────────────────────────┐
│                    Cache Layers                       │
├──────────────────────────────────────────────────────┤
│ STALE_TIME_INFINITE    │ Static config, flows        │
│ STALE_TIME_LONG (10m)  │ Teams, org structures       │
│ STALE_TIME_MEDIUM (5m) │ Projects, spaces            │
│ STALE_TIME_SHORT (2m)  │ Search results              │
│ STALE_TIME_FAST (30s)  │ User search                 │
│ STALE_TIME_REALTIME(10s)│ Real-time data             │
└──────────────────────────────────────────────────────┘
```

---

## State Management

### Store Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     State Management                         │
├─────────────────────┬─────────────────┬─────────────────────┤
│  conversationStore  │   resultsStore  │     userStore       │
├─────────────────────┼─────────────────┼─────────────────────┤
│ - conversation      │ - items[]       │ - currentUser       │
│ - isInitialized     │ - expandedCats  │                     │
├─────────────────────┼─────────────────┼─────────────────────┤
│ Actions:            │ Actions:        │ Actions:            │
│ - initConversation  │ - addResult     │ - setUser           │
│ - selectTool        │ - updateResult  │                     │
│ - selectIssueType   │ - toggleCategory│                     │
│ - submitAnswer      │ - clearResults  │                     │
│ - advanceToNextStep │                 │                     │
│ - setProcessing     │                 │                     │
│ - setCompleted      │                 │                     │
│ - setError          │                 │                     │
│ - resetConversation │                 │                     │
├─────────────────────┴─────────────────┴─────────────────────┤
│            Persistence: localStorage via Zustand             │
└─────────────────────────────────────────────────────────────┘
```

### TanStack Query Integration

```typescript
// Query keys hierarchy
const queryKeys = {
  users: ["users"],
  userSearch: (query: string) => ["users", "search", query],
  flows: ["flows"],
  jira: {
    all: ["jira"],
    projects: ["jira", "projects"],
    teams: ["jira", "teams"],
  },
  // ...
};

// SWR pattern configuration
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,           // 1 min default
      gcTime: 300_000,             // 5 min garbage collection
      refetchOnWindowFocus: "always",
      retry: 3,
      placeholderData: (prev) => prev,  // SWR behavior
    },
  },
});
```

---

## Routing Architecture

### Route Structure

```
/                           # Home - tool quick links
/assistant                  # Chat interface (main)
/assistant/ticket/$ticketId # Internal ticket detail route
/ticket/$ticketId           # Masked URL (user-facing)
```

### Route Masking

Internal routes provide structure while users see clean URLs:

```typescript
// Internal routing
navigateToParam<"/assistant/ticket/$ticketId">({
  to: "/assistant/ticket/$ticketId",
  params: { ticketId },
  mask: { to: "/ticket/$ticketId", params: { ticketId } },
});

// User sees: /ticket/INC12345
// Internal route: /assistant/ticket/INC12345
```

### Route Loader Pattern

```typescript
// routes/assistant/index.tsx
export const Route = createFileRoute("/assistant")({
  loader: async ({ context }) => {
    const { queryClient } = context;

    // Critical data - wait for it
    await Promise.all([
      queryClient.ensureQueryData(flowDefinitionsQueryOptions),
      queryClient.ensureQueryData(toolOptionsQueryOptions),
    ]);

    // Background prefetch - don't block
    void queryClient.prefetchQuery(jiraProjectsQueryOptions);
    void queryClient.prefetchQuery(confluenceSpacesQueryOptions);
    void queryClient.prefetchQuery(miroTeamsQueryOptions);
  },
  pendingComponent: AssistantSkeleton,
  component: AssistantPage,
});
```

---

## Component Architecture

### Component Hierarchy

```
__root.tsx (Root Layout)
├── Header
├── <Outlet /> (Route content)
│   ├── index.tsx (Home)
│   └── assistant/index.tsx (Chat)
│       ├── ChatPanel
│       │   ├── MessageBubble
│       │   ├── MessageWithInput
│       │   │   └── Input components (Dropdown, TextInput, etc.)
│       │   └── useChatActions (hook)
│       │       └── Action handlers
│       └── ResultsPanel
│           ├── CategorySection
│           └── ResultItemCard
│               └── StatusIcon
└── Footer
```

### Component Patterns

**1. Colocated Files:**
```
ComponentName/
  ComponentName.tsx       # Component
  ComponentName.styles.ts # Styles (Tailwind variants)
  ComponentName.test.tsx  # Tests
```

**2. Props Interface Naming:**
```typescript
export interface TaskCardProps {
  task: Task;
  onUpdate: (task: Task) => void;
}

export default function TaskCard({ task, onUpdate }: TaskCardProps) {
  // ...
}
```

**3. Default Exports for Components:**
```typescript
// Reusable components use default exports
export default function Button({ ... }: ButtonProps) {}

// Types/utilities use named exports
export interface ButtonProps {}
export const buttonVariants = cva(...)
```

---

## API Design

### Mock API Layer

All API calls currently return mock data with simulated delays:

```typescript
// lib/api/functions.ts
export async function troubleshoot(
  tool: Tool,
  issueType: IssueType,
  data: Record<string, string>
): Promise<TroubleshootResult> {
  await delay(1500);
  return generateTroubleshootResult(tool, issueType, data);
}
```

### Expected Backend Endpoints

| Endpoint | Method | Purpose | Response |
|----------|--------|---------|----------|
| `/api/users/search?q={query}` | GET | User autocomplete | `ApiUser[]` |
| `/api/jira/projects` | GET | Jira project list | `ApiProject[]` |
| `/api/jira/teams` | GET | Jira team list | `ApiTeam[]` |
| `/api/confluence/spaces` | GET | Confluence spaces | `ApiSpace[]` |
| `/api/miro/teams` | GET | Miro team list | `ApiTeam[]` |
| `/api/troubleshoot/{tool}/{issueType}` | POST | Run diagnostics | `TroubleshootResult` |
| `/api/knowledge/search` | POST | KB search | `KnowledgeSearchResult` |
| `/api/tickets/create` | POST | Create ServiceNow ticket | `ServiceNowTicket` |

### TanStack Query Hooks

```typescript
// Query hooks (with Suspense variants)
useFlowDefinitions() / useFlowDefinitionsSuspense()
useToolOptions() / useToolOptionsSuspense()
useJiraProjects() / useJiraProjectsSuspense()
useUserSearch(query)

// Mutation hooks
useTroubleshoot()      // Retry 2x, exponential backoff
useKnowledgeSearch()   // Retry 2x
useCreateTicket()      // Retry 2x
```

---

## Type System

### Core Types

```typescript
// Tools and Issue Types (from Zod schemas)
type Tool = "jira" | "align" | "confluence" | "miro";
type IssueType = "access" | "permissions" | "new-project" | ...; // 30+ types

// Flow Types
interface FlowDefinition { id, tool, issueType, steps[], ticketTemplate }
interface FlowStep { id, message, input?, conditions?, nextStep?, action? }
interface FlowInput { type, label, placeholder?, validation?, options?, apiEndpoint? }
type FlowAction = { type: "api-troubleshoot" | "create-ticket" | ... }

// State Types
interface ConversationState { tool?, issueType?, currentFlowId?, messages[], status }
interface Message { id, role, content, timestamp, input?, inputValue? }
type ResultItem = { type: "selection" | "api-call" | "action" | "ticket" | "error", ... }

// API Types
interface TroubleshootResult { actions[], nextSteps[], ticketCreated, ticket? }
interface ServiceNowTicket { id, number, url, summary, description, state, priority }
interface KnowledgeSearchResult { articles[], aiSummary? }
```

### Type Guards

```typescript
// Zod-based type guards
export const isTool = (value: unknown): value is Tool =>
  ToolSchema.safeParse(value).success;

export const isIssueType = (value: unknown): value is IssueType =>
  IssueTypeSchema.safeParse(value).success;

// Safe parsers
export const safelyParseTool = (value: unknown): Tool | null =>
  ToolSchema.safeParse(value).success ? ToolSchema.parse(value) : null;
```

---

## Performance Patterns

### 1. Prefetching

```typescript
// Hook-based prefetch on hover
export function usePrefetch() {
  const queryClient = useQueryClient();

  const prefetchForTool = useCallback((tool: Tool) => {
    if (tool === "jira") {
      void queryClient.prefetchQuery(jiraProjectsQueryOptions);
      void queryClient.prefetchQuery(jiraTeamsQueryOptions);
    }
    // ...
  }, [queryClient]);

  return { prefetchForTool, prefetchForIssueType };
}
```

### 2. Optimistic Updates

```typescript
// React 19 useOptimistic
const [optimisticConversation, setOptimisticConversation] = useOptimistic(
  conversation,
  (state, action) => ({
    ...state,
    messages: [...state.messages, action.message],
  })
);
```

### 3. Scroll Restoration

```typescript
// Session storage for scroll positions
export function useScrollRestoration<T extends HTMLElement>() {
  const ref = useRef<T>(null);

  // Debounced save
  useEffect(() => {
    const savePosition = debounce(() => {
      sessionStorage.setItem(key, JSON.stringify(position));
    }, 100);
    // ...
  }, []);
}
```

### 4. Code Splitting

```typescript
// vite.config.ts
build: {
  rollupOptions: {
    output: {
      manualChunks: {
        "react-vendor": ["react", "react-dom"],
        "tanstack-vendor": ["@tanstack/react-query", "@tanstack/react-router"],
        "ui-vendor": ["motion", "@radix-ui/*"],
      },
    },
  },
},
```

---

## Error Handling

### Query Errors

```typescript
// Default retry with exponential backoff
retry: 3,
retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
```

### Mutation Errors

```typescript
// Mutations with specific retry
useMutation({
  mutationFn: troubleshoot,
  retry: 2,
  retryDelay: (attemptIndex) => Math.min(500 * 2 ** attemptIndex, 3000),
  onError: (error) => {
    logger.error("Troubleshoot failed", error);
  },
});
```

### Component Errors

```typescript
// Error boundary wrapping
<ErrorBoundary fallback={<ErrorFallback />}>
  <QueryErrorResetBoundary>
    <Suspense fallback={<Skeleton />}>
      <Component />
    </Suspense>
  </QueryErrorResetBoundary>
</ErrorBoundary>
```

### Logging

```typescript
// Structured logging with context
logger.error("API call failed", error, {
  endpoint: "/api/troubleshoot",
  tool: "jira",
  issueType: "access",
});
// TODO: Sentry.captureException() integration planned
```

---

## Accessibility

### Implemented Features

1. **Skip Link** - Root layout includes sr-only skip-to-main link
2. **ARIA Labels** - All inputs have aria-label attributes
3. **ARIA Busy** - Loading states use aria-busy
4. **Keyboard Navigation** - All interactive elements are focusable
5. **Color Contrast** - Tailwind classes ensure WCAG compliance
6. **Screen Reader Support** - Semantic HTML throughout

### Code Example

```tsx
// Root layout skip link
<a
  href="#main-content"
  className="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4
             focus:z-50 focus:px-4 focus:py-2 focus:bg-primary focus:text-white
             focus:rounded focus:outline-none focus:ring-2 focus:ring-ring"
>
  Skip to main content
</a>
```

---

## Technical Debt & TODOs

1. **Backend Integration** - All API calls use mock data
2. **Authentication** - Hard-coded for MVP
3. **Sentry Integration** - Logger has TODO for error tracking
4. **Test Coverage** - Minimal component tests
5. **Error Simulation** - Uses window globals (not production-ready)

---

## Planned Architecture Evolution

> **Status:** Planned | **Target:** Backend + Frontend alignment

### UX Simplification: AI-Driven Intent Routing

The current architecture requires users to navigate through multiple explicit options (~30+ issue types per tool). The planned evolution simplifies this by leveraging AI for intent classification.

#### Current Flow (Explicit Selection)
```
User → Select Tool → Select Issue Type → Follow deterministic flow → Result
         (4 options)   (30+ options)
```

#### Planned Flow (AI-Assisted Routing)
```
User → Select Tool → "Not sure" / "Other" → Describe need → AI classifies intent → Route to deterministic flow → Result
         (4 options)   (2-3 options)         (natural language)
```

### Architecture Changes

#### Frontend Changes
- **Reduce explicit options** per tool to essential categories
- **Add "Not sure" / "Other"** as prominent entry points
- **Natural language input** for ambiguous requests
- **Deterministic flows remain unchanged** - only entry point changes

#### Backend AI Layer (New)
```
┌─────────────────────────────────────────────────────────────────┐
│                    AI Intent Classification                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User Input (natural language)                                   │
│       │                                                          │
│       ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  POST /api/ai/classify-intent                           │    │
│  │  Body: { tool: "align", userInput: "add a new user" }   │    │
│  │  Provider: OpenAI or Amazon Bedrock (configurable)      │    │
│  └─────────────────────────────────────────────────────────┘    │
│       │                                                          │
│       ▼                                                          │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Response: {                                             │    │
│  │    classifiedIssueType: "add-update-user",              │    │
│  │    confidence: 0.95,                                     │    │
│  │    flowId: "align-add-update-user",                     │    │
│  │    followUpQuestions: ["user_email", "role", "program"] │    │
│  │  }                                                       │    │
│  └─────────────────────────────────────────────────────────┘    │
│       │                                                          │
│       ▼                                                          │
│  Route to existing deterministic flow                            │
│  (same FlowDefinition, same steps, same ticket templates)        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Example: Jira Align User Request

**Current UX:**
1. User selects "Jira Align"
2. User must find "Add/Update User" among 30+ options
3. Flow prompts for: user email, role, program assignment
4. Creates ServiceNow ticket

**Planned UX:**
1. User selects "Jira Align"
2. User selects "Not sure" or "Other"
3. User types: "I need to add a new user"
4. AI classifies → routes to "add-update-user" flow
5. Same flow prompts for: user email, role, program assignment
6. Creates ServiceNow ticket

### Implementation Phases

| Phase | Scope | AI Involvement |
|-------|-------|----------------|
| **Phase 1** | Backend deterministic APIs | None - structured workflows |
| **Phase 2** | Authentication (Azure AD) | None |
| **Phase 3** | AI intent classification | OpenAI/Bedrock for routing |
| **Phase 4** | AI-enhanced troubleshooting | AI for diagnostics |

### Benefits

1. **Reduced cognitive load** - Users don't need to know internal terminology
2. **Faster resolution** - Skip option navigation, describe the problem directly
3. **Same reliability** - Deterministic flows still execute; AI only routes
4. **Graceful degradation** - If AI confidence is low, prompt for clarification
5. **Flexibility** - New issue types can be added without UI changes

### Compatibility Notes

- **FlowDefinition structure unchanged** - Same declarative flow definitions
- **Zod schemas unchanged** - Same type validation
- **Existing flows preserved** - AI routes TO existing flows, doesn't replace them
- **Backward compatible** - Explicit options can remain for power users

---

## Dependencies Summary

| Category | Library | Version | Purpose |
|----------|---------|---------|---------|
| Core | react | 19.2.3 | UI framework |
| Core | typescript | 5.9.3 | Type safety |
| State | @tanstack/react-query | 5.90.16 | Server state |
| State | zustand | 5.0.9 | Client state |
| Routing | @tanstack/react-router | 1.146.2 | Navigation |
| Validation | zod | 4.3.5 | Schemas |
| UI | tailwindcss | 4.1.18 | Styling |
| UI | @radix-ui/* | various | Components |
| Build | vite | 7.3.1 | Bundler |
