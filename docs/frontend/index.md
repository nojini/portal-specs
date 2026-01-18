# GTO Agile Tooling Portal Frontend Documentation

> **Generated:** 2026-01-15 | **Scan Level:** Exhaustive | **Mode:** Initial Scan
>
> This is the master index for AI-assisted development. Point your PRD workflow here.

---

## Project Overview

| Property | Value |
|----------|-------|
| **Name** | Agile Tooling Console |
| **Type** | Web (Single Page Application) |
| **Repository** | Monolith |
| **Primary Language** | TypeScript |
| **Framework** | React 19 |
| **Architecture** | Flow State Machine + Component-Based |

### Purpose

Internal IT support tool for Powerful Financial's Agile Tooling team. Features an AI-powered chat assistant for troubleshooting Jira Cloud, Jira Align, Confluence, and Miro issues.

### Current State

- **MVP Complete** with mock data
- **No Backend** - all API calls simulated
- **Authentication** - hard-coded for MVP

### Planned Evolution

- **UX Simplification** - Reduce explicit options, add "Not sure"/"Other" with AI-driven intent routing
- **See:** [Planned Architecture Evolution](./architecture.md#planned-architecture-evolution)

---

## Quick Reference

### Tech Stack

```
Core:       React 19 + TypeScript + Vite 7
State:      Zustand (client) + TanStack Query (server)
Routing:    TanStack Router (file-based)
Validation: Zod (schemas as source of truth)
UI:         Tailwind CSS 4 + Radix UI + Framer Motion
Testing:    Vitest + Testing Library
```

### Entry Points

| Path | Purpose |
|------|---------|
| `src/main.tsx` | Application bootstrap |
| `src/routes/index.tsx` | Home page |
| `src/routes/assistant/index.tsx` | Chat interface |

### Key Commands

```bash
pnpm dev          # Start dev server (port 3000)
pnpm build        # Production build
pnpm test         # Run tests
pnpm typecheck    # Type check
pnpm lint         # Lint with Biome
```

---

## Documentation Index

### Core Documentation

| Document | Description |
|----------|-------------|
| [Project Overview](./project-overview.md) | Executive summary and classification |
| [Architecture](./architecture.md) | Technical architecture and patterns |
| [Source Tree Analysis](./source-tree-analysis.md) | Annotated directory structure |

### Technical Guides

| Document | Description |
|----------|-------------|
| [Component Inventory](./component-inventory.md) | All React components cataloged |
| [State Management](./state-management.md) | Zustand + TanStack Query patterns |
| [API Contracts](./api-contracts.md) | Expected backend API specifications |
| [Development Guide](./development-guide.md) | Setup and coding conventions |

### Existing Project Documentation

| Document | Location | Description |
|----------|----------|-------------|
| CLAUDE.md | Project root | AI assistant instructions |
| .env.example | Project root | Environment variable template |

---

## Architecture Summary

### Data Flow

```
User Input → Zustand Store → TanStack Query → Mock API → Results Store → UI
```

### State Management

- **conversationStore** - Chat flow state, messages
- **resultsStore** - Activity feed items
- **userStore** - Current user context
- **TanStack Query** - Server state with SWR caching

### Flow System

Conversations defined as typed flow definitions with:
- Steps (message + optional input)
- Conditions (skip logic)
- Actions (API calls, ticket creation)
- Ticket templates (ServiceNow integration)

---

## Integration Points

| System | Status | Notes |
|--------|--------|-------|
| Backend API (FastAPI) | **Mock** | All endpoints simulated |
| ServiceNow | **Mock** | URL patterns ready |
| Azure OpenAI | **Mock** | AI responses planned |
| Knowledge Base | **Mock** | Search implemented |

### Backend Requirements

When implementing the backend, see [API Contracts](./api-contracts.md) for:
- Query endpoints (users, projects, teams, spaces)
- Mutation endpoints (troubleshoot, search, create ticket)
- Error response format
- Authentication expectations

---

## Supported Tools & Issue Types

### Tools

1. **Jira Cloud** - Project management
2. **Jira Align** - Enterprise agile planning
3. **Confluence** - Documentation
4. **Miro** - Visual collaboration

### Issue Categories (30+ types)

- Access issues
- Permission problems
- New project/team requests
- Board configuration
- Enhancement requests
- Q&A
- Other

---

## Getting Started

### For Development

1. Clone the repository
2. Run `pnpm install`
3. Copy `.env.example` to `.env.local`
4. Run `pnpm dev`
5. Open http://localhost:3000

### For Backend Development

1. Review [API Contracts](./api-contracts.md)
2. Implement endpoints matching the mock signatures
3. Update `src/lib/api/functions.ts` to call real endpoints
4. Test with frontend integration

### For Feature Development

1. Review [Architecture](./architecture.md) for patterns
2. Check [Component Inventory](./component-inventory.md) for reusable components
3. Follow conventions in [Development Guide](./development-guide.md)
4. See CLAUDE.md for AI-assisted development rules

---

## Technical Debt & TODOs

1. **Backend Integration** - Replace mock API with FastAPI
2. **Authentication** - Implement real auth (Azure AD)
3. **Error Tracking** - Add Sentry integration
4. **Test Coverage** - Expand component tests
5. **E2E Tests** - Add Playwright tests for critical flows

---

## Brownfield PRD Usage

When creating a PRD for new features, reference this documentation:

```
Input: docs/frontend/index.md

This provides:
- Existing architecture constraints
- Component library to reuse
- API patterns to follow
- State management approach
- UI/UX patterns established
```

---

## File Statistics

| Metric | Value |
|--------|-------|
| Documentation Files | 7 |
| Total Source Files | ~100 |
| Components | 26 |
| Zustand Stores | 3 |
| TanStack Query Hooks | 20+ |
| Flow Definitions | 30+ |

---

*Generated by BMAD Document Project Workflow v1.2.0*
