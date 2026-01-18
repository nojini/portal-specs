# Component Inventory

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Overview

The frontend uses a component architecture organized by feature domain. Components follow a colocated file structure with separate files for styles and tests.

---

## Component Categories

### Chat Components (`src/components/chat/`)

| Component | Path | Purpose |
|-----------|------|---------|
| **ChatPanel** | `ChatPanel/ChatPanel.tsx` | Main conversation interface container |
| **useChatActions** | `ChatPanel/useChatActions.ts` | Hook orchestrating all flow actions |
| **MessageBubble** | `MessageBubble/MessageBubble.tsx` | Individual message display (user/assistant) |
| **MessageWithInput** | `MessageWithInput/MessageWithInput.tsx` | Message + input composite for current step |
| **ChatPanelSkeleton** | `ChatPanelSkeleton/` | Loading state for chat panel |

#### ChatPanel Details

```typescript
// Key dependencies
- useConversationStore (Zustand selectors)
- useResultsStore (activity feed)
- useUserStore (current user context)
- useChatActions (mutation orchestration)
- useScrollRestoration (scroll position management)

// Features
- Auto-scroll to bottom on new messages
- Prefetch on hover for tools/issue types
- Input handlers for tool, issueType, flow steps
- Action execution via useChatActions hook
```

#### Action Handlers (`ChatPanel/actions/`)

| Handler | File | Purpose |
|---------|------|---------|
| troubleshootAction | `troubleshootAction.ts` | Execute troubleshooting API call |
| searchAction | `searchAction.ts` | Execute knowledge base search |
| createTicketAction | `createTicketAction.ts` | Create ServiceNow ticket |
| simpleActions | `simpleActions.ts` | Redirect human, complete, unknown |
| types | `types.ts` | ActionContext interface |

---

### Results/Activity Components (`src/components/results/`)

| Component | Path | Purpose |
|-----------|------|---------|
| **ResultsPanel** | `ResultsPanel/ResultsPanel.tsx` | Activity feed container |
| **CategorySection** | `CategorySection/` | Expandable category with header |
| **ResultItemCard** | `ResultItemCard/` | Individual result item display |
| **StatusIcon** | `StatusIcon/` | Status indicator (pending, in-progress, completed, failed) |

#### ResultsPanel Details

```typescript
// State selectors
const { items, expandedCategories } = useResultsStore(
  useShallow((s) => ({ items: s.items, expandedCategories: s.expandedCategories }))
);

// Categories
- actions: Troubleshooting steps
- tickets: Created ServiceNow tickets
- next-steps: Recommended follow-up actions
```

---

### Input Components (`src/components/input/`)

| Component | Path | Input Type | Features |
|-----------|------|------------|----------|
| **Dropdown** | `dropdown/Dropdown/Dropdown.tsx` | `select` | Radix UI Select, loading state, motion animations |
| **TextInput** | `TextInput/TextInput.tsx` | `text` | Standard text field |
| **TextArea** | `TextArea/TextArea.tsx` | `textarea` | Multi-line text input |
| **UserSearch** | `UserSearch/UserSearch.tsx` | `user-search` | Searchable user autocomplete |
| **ButtonGroup** | `ButtonGroup/ButtonGroup.tsx` | `buttons` | Inline button selection |
| **BotDisplay** | `BotDisplay/BotDisplay.tsx` | N/A | Bot avatar/status display |

#### Dropdown Component API

```typescript
interface DropdownProps {
  label: string;
  placeholder?: string;
  options: OptionItem[];
  value?: string;
  onValueChange: (value: string) => void;
  disabled?: boolean;
  isLoading?: boolean;
}

// Features
- Answered state (disabled) vs active state
- Loading placeholder: "Loading..."
- Motion animations (0.1s fade + slide)
- Accessibility: aria-label, aria-busy
```

#### UserSearch Component API

```typescript
interface UserSearchProps {
  label: string;
  placeholder?: string;
  onUserSelect: (user: ApiUser) => void;
  disabled?: boolean;
}

// Features
- Debounced search (useUserSearch hook)
- Minimum 2 character threshold
- User autocomplete with display name
```

---

### Layout Components (`src/components/layout/`)

| Component | Path | Purpose |
|-----------|------|---------|
| **Header** | `Header/Header.tsx` | Top navigation bar |
| **Footer** | `Footer/Footer.tsx` | Bottom footer |

---

### UI Primitives (`src/components/ui/`)

Shadcn/ui based primitive components:

| Component | File | Base |
|-----------|------|------|
| Button | `button.tsx` | Radix Slot + CVA variants |
| Input | `input.tsx` | HTML input |
| Label | `label.tsx` | Radix Label |
| Select | `select.tsx` | Radix Select |
| Textarea | `textarea.tsx` | HTML textarea |

#### Button Variants

```typescript
const buttonVariants = cva(
  "inline-flex items-center justify-center...",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground...",
        destructive: "bg-destructive text-destructive-foreground...",
        outline: "border border-input bg-background...",
        secondary: "bg-secondary text-secondary-foreground...",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
  }
);
```

---

### Utility Components

| Component | Path | Purpose |
|-----------|------|---------|
| **ErrorBoundary** | `ErrorBoundary/ErrorBoundary.tsx` | Graceful error handling |
| **BackgroundRefreshIndicator** | `BackgroundRefreshIndicator/` | SWR refresh activity indicator |
| **PendingIndicator** | `PendingIndicator/` | Action progress indicator |
| **Skeleton** | `Skeleton/` | Loading placeholder components |

#### Skeleton Variants

| Skeleton | File | Purpose |
|----------|------|---------|
| DropdownSkeleton | `DropdownSkeleton.tsx` | Loading dropdown |
| InputSkeleton | `InputSkeleton.tsx` | Loading input field |
| Skeleton | `Skeleton.tsx` | Generic loading block |

---

## Component Patterns

### 1. Colocated File Structure

```
ComponentName/
├── ComponentName.tsx       # Component implementation
├── ComponentName.styles.ts # Tailwind/CVA styles
├── ComponentName.test.tsx  # Unit tests
└── index.ts               # Re-export (optional)
```

### 2. Props Interface Naming

```typescript
export interface ComponentNameProps {
  requiredProp: Type;
  optionalProp?: Type;
  onAction: (arg: Type) => void;
}
```

### 3. Default Export Pattern

```typescript
// Reusable components use default exports
export default function ComponentName({ prop }: ComponentNameProps) {
  return <div>...</div>;
}

// Types and utilities use named exports
export interface ComponentNameProps {}
export const componentVariants = cva(...);
```

### 4. Zustand Selector Pattern

```typescript
// Subscribe to specific state slices
const { state, action } = useStore(
  useShallow((s) => ({
    state: s.state,
    action: s.action,
  }))
);

// Actions selected individually (stable references)
const doAction = useStore((s) => s.doAction);
```

---

## Component Dependencies

```
ChatPanel
├── useConversationStore
├── useResultsStore
├── useUserStore
├── useChatActions
│   ├── useTroubleshoot (TanStack Query)
│   ├── useKnowledgeSearch
│   └── useCreateTicket
├── useScrollRestoration
├── usePrefetch
├── MessageBubble
├── MessageWithInput
│   ├── Dropdown
│   ├── TextInput
│   ├── TextArea
│   ├── UserSearch
│   └── ButtonGroup
└── PendingIndicator

ResultsPanel
├── useResultsStore
├── CategorySection
│   └── ResultItemCard
│       └── StatusIcon
└── lucide-react icons
```

---

## Design System Integration

### Colors (from CLAUDE.md)

| Token | Value | Usage |
|-------|-------|-------|
| Primary Dark | `#001F45` | Backgrounds, text |
| White | `#FFFFFF` | Backgrounds |
| Accent Blue | `#007BC3` | Interactive elements |

### Tailwind Configuration

- Tailwind CSS 4 with Vite plugin
- `tailwind-merge` for class deduplication
- `clsx` for conditional classes
- `cn()` utility combining both

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

---

## Accessibility Features

| Component | Feature |
|-----------|---------|
| Dropdown | `aria-label`, `aria-busy` |
| UserSearch | `aria-label`, keyboard navigation |
| ButtonGroup | Focus management |
| ResultsPanel | Semantic headings |
| Root Layout | Skip-to-main link |

---

## Component Statistics

| Category | Count |
|----------|-------|
| Chat Components | 5 |
| Results Components | 4 |
| Input Components | 6 |
| Layout Components | 2 |
| UI Primitives | 5 |
| Utility Components | 4 |
| **Total** | **26** |
