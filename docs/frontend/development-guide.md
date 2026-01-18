# Development Guide

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Node.js | See `.nvmrc` | Use nvm for version management |
| pnpm | Latest | Package manager |
| Git | Any | Version control |

---

## Quick Start

```bash
# Clone and enter directory
cd gto-agile-tooling-portal-frontend

# Install dependencies
pnpm install

# Start development server
pnpm dev

# Open browser
# http://localhost:3000
```

---

## Available Scripts

| Command | Purpose |
|---------|---------|
| `pnpm dev` | Start dev server on port 3000 |
| `pnpm build` | Production build (TypeScript + Vite) |
| `pnpm preview` | Preview production build |
| `pnpm test` | Run unit tests (Vitest) |
| `pnpm test:coverage` | Run tests with coverage report |
| `pnpm typecheck` | TypeScript type checking |
| `pnpm lint` | Biome lint check with auto-fix |
| `pnpm format` | Biome format |

---

## Environment Variables

Create `.env.local` from `.env.example`:

```env
# ServiceNow Configuration
VITE_SERVICENOW_URL=https://powerfulfinancial.service-now.com

# IT Help Desk Extension
VITE_HELPDESK_EXT=x1234

# Development Options
VITE_HIDE_DEVTOOLS=false
```

**Note:** All env vars must be prefixed with `VITE_` for client-side access.

---

## Project Structure

```
src/
├── components/     # React components (by feature)
├── constants/      # Configuration constants
├── contexts/       # React contexts
├── data/          # Flow definitions and mock data
├── hooks/         # Custom React hooks
├── lib/           # Utilities and API layer
├── routes/        # TanStack Router pages
├── stores/        # Zustand state stores
├── styles/        # Global styles
├── types/         # TypeScript type definitions
├── main.tsx       # Application entry point
└── global.css     # Global CSS
```

---

## Coding Conventions

### TypeScript

```typescript
// Strict mode enabled - never use `any`
// Use `unknown` when type is truly unknown
const parseData = (input: unknown): Data => { ... }

// Prefer interface for objects
interface UserProps {
  name: string;
  email: string;
}

// Use type for unions/intersections
type Status = "pending" | "completed" | "failed";
```

### React Components

```tsx
// Functional components only
// Always destructure props
// Props interface named [Component]Props

export interface TaskCardProps {
  task: Task;
  onUpdate: (task: Task) => void;
}

export default function TaskCard({ task, onUpdate }: TaskCardProps) {
  return (
    <div>
      {/* Component content */}
    </div>
  );
}
```

### File Naming

| Type | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `TaskCard.tsx` |
| Hooks | camelCase with use prefix | `useScrollRestoration.ts` |
| Utilities | kebab-case | `endpoint-utils.ts` |
| Tests | .test suffix | `validators.test.ts` |
| Styles | .styles suffix | `TaskCard.styles.ts` |

### State Management

```typescript
// Server state: TanStack Query
const { data, isLoading } = useJiraProjects();

// Global client state: Zustand
const selectTool = useConversationStore((s) => s.selectTool);

// Local client state: useState
const [isOpen, setIsOpen] = useState(false);

// URL state: Search params
const { tool } = useSearch({ from: "/assistant" });
```

---

## Git Workflow

### Commit Messages

**Required prefix:** `[TOOLS-112] `

```bash
# Good
git commit -m "[TOOLS-112] Add user search debounce"

# Bad
git commit -m "Add user search debounce"
```

### Branch Strategy

- Never commit directly to `main`
- Create feature branch for each task
- Use descriptive branch names

```bash
git checkout -b feature/TOOLS-112-user-search-debounce
```

---

## Testing

### Unit Tests

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test:coverage

# Watch mode
pnpm test -- --watch
```

### Test Location

- Colocate tests with source: `ComponentName.test.tsx`
- Or use `__tests__/` directory

### Testing Libraries

- **Vitest** - Test runner
- **@testing-library/react** - Component testing
- **@testing-library/jest-dom** - DOM matchers

### Example Test

```typescript
// src/stores/conversationStore.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { useConversationStore } from "./conversationStore";

describe("conversationStore", () => {
  beforeEach(() => {
    useConversationStore.getState().resetConversation();
  });

  it("should initialize conversation", () => {
    const store = useConversationStore.getState();
    store.initializeConversation();

    expect(store.isInitialized).toBe(true);
    expect(store.conversation?.messages.length).toBeGreaterThan(0);
  });
});
```

---

## Development Tools

### TanStack Devtools

- React Query Devtools (bottom-left)
- Router Devtools (bottom-right)
- Hide with `VITE_HIDE_DEVTOOLS=true`

### Browser Extensions

- React Developer Tools
- Redux DevTools (works with Zustand)

---

## Adding New Features

### 1. Adding a New Flow

```typescript
// src/data/{tool}/{tool}Definitions.ts
export const newFlow: FlowDefinition = {
  id: "tool-new-issue",
  tool: "tool",
  issueType: "new-issue",
  steps: [
    {
      id: "step-1",
      message: "What information do you need?",
      input: {
        id: "user-input",
        type: "text",
        label: "Description",
      },
      nextStep: "step-2",
    },
    // ... more steps
  ],
  ticketTemplate: {
    summary: "New Issue - {userEmail}",
    description: "User reported: {userInput}",
    configurationItem: "Tool Name",
    assignmentGroup: "Support Team",
    priority: "3",
  },
};

// Export in src/data/{tool}/{tool}IssueTypes.ts
export const toolIssueTypes: IssueTypeOption[] = [
  // ... existing types
  { value: "new-issue", label: "New Issue", icon: HelpCircle },
];
```

### 2. Adding a New Component

```bash
# Create directory
mkdir -p src/components/feature/NewComponent

# Create files
touch src/components/feature/NewComponent/NewComponent.tsx
touch src/components/feature/NewComponent/NewComponent.styles.ts
touch src/components/feature/NewComponent/NewComponent.test.tsx
```

```tsx
// NewComponent.tsx
export interface NewComponentProps {
  title: string;
  onAction: () => void;
}

export default function NewComponent({ title, onAction }: NewComponentProps) {
  return (
    <div className={styles.container}>
      <h2>{title}</h2>
      <button onClick={onAction}>Action</button>
    </div>
  );
}
```

### 3. Adding a New API Hook

```typescript
// src/lib/api/hooks.ts

// Query options factory
export const newDataQueryOptions = queryOptions({
  queryKey: ["newData"],
  queryFn: getNewData,
  staleTime: STALE_TIMES.MEDIUM,
});

// Suspense hook
export function useNewDataSuspense() {
  return useSuspenseQuery(newDataQueryOptions);
}

// Regular hook
export function useNewData() {
  return useQuery(newDataQueryOptions);
}
```

---

## Common Patterns

### Zustand Selector Pattern

```typescript
// Subscribe to specific state
const { conversation } = useConversationStore(
  useShallow((s) => ({ conversation: s.conversation }))
);

// Actions are stable references
const selectTool = useConversationStore((s) => s.selectTool);
```

### Suspense Boundary Pattern

```tsx
<ErrorBoundary fallback={<ErrorFallback />}>
  <Suspense fallback={<Skeleton />}>
    <Component />
  </Suspense>
</ErrorBoundary>
```

### Route Loader Pattern

```typescript
export const Route = createFileRoute("/page")({
  loader: async ({ context }) => {
    const { queryClient } = context;

    // Critical data - await
    await queryClient.ensureQueryData(criticalQueryOptions);

    // Background - don't await
    void queryClient.prefetchQuery(secondaryQueryOptions);
  },
  pendingComponent: PageSkeleton,
  component: PageComponent,
});
```

---

## Troubleshooting

### Common Issues

**1. Type errors after dependency update**
```bash
pnpm typecheck
# Fix errors or update types
```

**2. Stale cache issues**
```typescript
// Clear TanStack Query cache
queryClient.clear();

// Or clear specific queries
queryClient.invalidateQueries({ queryKey: ["jira"] });
```

**3. Zustand state not persisting**
```bash
# Clear localStorage
localStorage.removeItem("it-support-conversation");
localStorage.removeItem("it-support-results");
localStorage.removeItem("it-support-user");
```

**4. Route not found**
```bash
# Regenerate route tree
pnpm dev
# TanStack Router auto-generates routeTree.gen.ts
```

---

## Things to Avoid

From CLAUDE.md:

- Do not install new dependencies without discussion
- Do not commit `.env` files or secrets
- Do not use `@ts-ignore` to skip TypeScript errors
- Do not use `useEffect` for data fetching (use TanStack Query)
- Do not include Co-Authored-By in commit messages
- Do not commit to `main` branch directly

---

## Resources

### Documentation

- [React 19 Docs](https://react.dev)
- [TanStack Query](https://tanstack.com/query/latest)
- [TanStack Router](https://tanstack.com/router/latest)
- [Zustand](https://docs.pmnd.rs/zustand)
- [Zod](https://zod.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Radix UI](https://www.radix-ui.com)

### Internal Docs

- `CLAUDE.md` - AI assistant instructions
- `docs/REQUIREMENTS.md` - Product specifications
