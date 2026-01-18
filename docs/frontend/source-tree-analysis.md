# Source Tree Analysis

> Generated: 2026-01-15 | Project: GTO Agile Tooling Portal Frontend

## Directory Structure

```
gto-agile-tooling-portal-frontend/
├── public/                    # Static assets
│   └── favicon.svg
├── src/                       # Main source code
│   ├── components/            # React components
│   │   ├── chat/              # Chat interface components
│   │   │   ├── ChatPanel/     # Main chat container
│   │   │   │   ├── ChatPanel.tsx
│   │   │   │   ├── useChatActions.ts
│   │   │   │   └── actions/   # Action handlers
│   │   │   ├── MessageBubble/
│   │   │   ├── MessageWithInput/
│   │   │   └── ChatPanelSkeleton/
│   │   ├── results/           # Activity feed components
│   │   │   ├── ResultsPanel/
│   │   │   ├── CategorySection/
│   │   │   ├── ResultItemCard/
│   │   │   └── StatusIcon/
│   │   ├── input/             # Form input components
│   │   │   ├── Dropdown/
│   │   │   ├── TextInput/
│   │   │   ├── TextArea/
│   │   │   ├── UserSearch/
│   │   │   ├── ButtonGroup/
│   │   │   └── BotDisplay/
│   │   ├── layout/            # Layout components
│   │   │   ├── Header/
│   │   │   └── Footer/
│   │   ├── ui/                # Shadcn/ui primitives
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── label.tsx
│   │   │   ├── select.tsx
│   │   │   └── textarea.tsx
│   │   ├── ErrorBoundary/
│   │   ├── BackgroundRefreshIndicator/
│   │   ├── PendingIndicator/
│   │   └── Skeleton/
│   ├── constants/             # Configuration constants
│   │   ├── config.ts          # ServiceNow URLs, helpdesk
│   │   └── actions.ts         # Action type enums
│   ├── contexts/              # React contexts
│   │   └── index.tsx          # ConversationContext, ThemeContext
│   ├── data/                  # Data definitions
│   │   ├── flows.ts           # Aggregator for all flows
│   │   ├── jira/              # Jira-specific flows
│   │   │   ├── jiraIssueTypes.ts
│   │   │   └── jiraDefinitions.ts
│   │   ├── align/             # Jira Align flows
│   │   │   ├── alignIssueTypes.ts
│   │   │   └── alignDefinitions.ts
│   │   ├── confluence/        # Confluence flows
│   │   │   ├── confluenceIssueTypes.ts
│   │   │   └── confluenceDefinitions.ts
│   │   ├── miro/              # Miro flows
│   │   │   ├── miroIssueTypes.ts
│   │   │   └── miroDefinitions.ts
│   │   └── mock/              # Mock data & simulation
│   │       ├── jira.ts        # Mock Jira projects/teams
│   │       ├── confluence.ts  # Mock Confluence spaces
│   │       ├── miro.ts        # Mock Miro teams
│   │       ├── users.ts       # Mock users
│   │       ├── knowledge.ts   # Mock KB articles
│   │       ├── helpers.ts     # Result generators
│   │       └── errorSimulation.ts
│   ├── hooks/                 # Custom React hooks
│   │   ├── useConversationContext.ts
│   │   ├── usePrefetch.ts
│   │   └── useScrollRestoration.ts
│   ├── lib/                   # Utilities & API
│   │   ├── api/               # API layer
│   │   │   ├── functions.ts   # Mock API implementations
│   │   │   ├── hooks.ts       # TanStack Query hooks
│   │   │   └── endpoint-utils.ts
│   │   ├── validators.ts      # Zod schemas
│   │   ├── logger.ts          # Structured logging
│   │   ├── navigation.ts      # Type-safe routing
│   │   └── utils.ts           # CSS utilities
│   ├── routes/                # TanStack Router routes
│   │   ├── __root.tsx         # Root layout
│   │   ├── index.tsx          # Home page (/)
│   │   ├── ticket.$ticketId.tsx  # Masked route
│   │   ├── -index.styles.ts
│   │   └── assistant/         # Chat routes
│   │       ├── index.tsx      # /assistant
│   │       ├── ticket.$ticketId.tsx
│   │       └── -index.styles.ts
│   ├── stores/                # Zustand stores
│   │   ├── conversationStore.ts
│   │   ├── conversationStore.test.ts
│   │   ├── resultsStore.ts
│   │   └── userStore.ts
│   ├── styles/                # Global styles
│   │   └── (tailwind styles)
│   ├── types/                 # TypeScript types
│   │   ├── api.ts             # API response types
│   │   ├── flow.ts            # Flow definition types
│   │   ├── conversation.ts    # Conversation state types
│   │   ├── results.ts         # Result item types
│   │   └── tools.ts           # Tool/IssueType types
│   ├── main.tsx               # App entry point
│   ├── routeTree.gen.ts       # Auto-generated routes
│   ├── global.css
│   └── setupTests.ts
├── dist/                      # Build output
├── spec/                      # Git submodule → specs repo
├── .claude/                   # Claude Code config
├── .env.example
├── .env.local                 # Local env (gitignored)
├── package.json
├── tsconfig.json
├── vite.config.ts
├── components.json            # Shadcn/ui config
├── CLAUDE.md                  # AI assistant instructions
└── biome.json                 # Biome linter config
```

## Critical Directories

### `/src/components/` - UI Components

Organized by feature domain:
- **chat/** - Conversation interface (ChatPanel is the main container)
- **results/** - Activity feed showing troubleshooting progress
- **input/** - Reusable form controls
- **layout/** - Page structure (Header, Footer)
- **ui/** - Low-level primitives from Shadcn/ui

### `/src/stores/` - State Management

Three Zustand stores with persistence:
- **conversationStore** - Chat flow state, messages, current step
- **resultsStore** - Activity feed items, expandable sections
- **userStore** - Current user context

### `/src/lib/api/` - API Layer

- **functions.ts** - Mock API implementations (all requests simulated)
- **hooks.ts** - TanStack Query hooks with SWR patterns
- **endpoint-utils.ts** - Endpoint routing logic

### `/src/data/` - Flow Definitions

Each tool has:
- `{tool}IssueTypes.ts` - Available issue categories
- `{tool}Definitions.ts` - Flow scripts with steps and actions

### `/src/routes/` - Page Routes

TanStack Router file-based routing:
- `/` - Home page with tool quick links
- `/assistant` - Main chat interface
- `/assistant/ticket/$ticketId` - Internal ticket route
- `/ticket/$ticketId` - Masked user-facing URL

## Entry Points

| File | Purpose |
|------|---------|
| `src/main.tsx` | Application bootstrap, router setup, QueryClient config |
| `src/routes/__root.tsx` | Root layout with accessibility features |
| `src/routes/index.tsx` | Home page component |
| `src/routes/assistant/index.tsx` | Chat interface with route loader |

## Key Integration Points

```
User Input (Chat)
      ↓
ConversationStore (Zustand)
      ↓
ChatPanel (reads via selectors)
      ↓
useChatActions (orchestrates mutations)
      ↓
TanStack Query Mutations
      ↓
Mock API Functions
      ↓
ResultsStore (activity feed)
```

## Configuration Files

| File | Purpose |
|------|---------|
| `vite.config.ts` | Build config, plugins, code splitting |
| `tsconfig.json` | TypeScript strict mode settings |
| `biome.json` | Linter/formatter rules |
| `components.json` | Shadcn/ui component config |
| `.env.example` | Environment variable templates |
