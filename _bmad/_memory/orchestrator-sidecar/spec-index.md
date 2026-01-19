# Spec Index

> Last scanned: 2026-01-18
> Status: Full planning complete, Epic 1 in progress

## Planning Artifacts

| ID | Name | Path | Consumers | Last Modified |
|----|------|------|-----------|---------------|
| prd | Product Requirements Document | _bmad-output/planning-artifacts/prd.md | frontend, backend | 2026-01-16 |
| architecture | Architecture Decision Document | _bmad-output/planning-artifacts/architecture.md | backend | 2026-01-16 |
| epics | Epic Breakdown | _bmad-output/planning-artifacts/epics.md | frontend, backend | 2026-01-16 |
| product-brief | Product Brief | _bmad-output/planning-artifacts/product-brief-*.md | frontend, backend | 2026-01-15 |

## Implementation Artifacts

| ID | Name | Path | Status | Consumers |
|----|------|------|--------|-----------|
| 1-1 | Project Scaffolding | epic-1/stories/1-1-project-scaffolding-configuration.md | done | backend |
| 1-2 | CamelModel Base | epic-1/stories/1-2-camelmodel-base-core-schemas.md | done | backend |
| 1-3 | Error Handling | epic-1/stories/1-3-error-handling-infrastructure.md | review | backend |
| 1-4 | structlog Logging | epic-1/stories/1-4-structlog-logging-setup.md | review | backend |
| 1-5 | Health Endpoint | epic-1/stories/1-5-health-endpoint.md | review | backend |
| 1-6 | Session Start Endpoint | epic-1/stories/1-6-session-start-endpoint-tool-first.md | ready-for-dev | backend |
| 1-7 | Session Respond Endpoint | epic-1/stories/1-7-session-respond-endpoint.md | review | backend |
| 1-8 | Session Restore Endpoint | epic-1/stories/1-8-session-restore-endpoint.md | review | backend |
| 2a-1 | Bedrock Service Integration | epic-2a/stories/2a-1-bedrock-service-integration.md | review | backend |
| 2a-2 | Issue Classification Tool | epic-2a/stories/2a-2-issue-classification-tool-scoped.md | review | backend |
| 2a-3 | Mock Confluence Adapter | epic-2a/stories/2a-3-mock-confluence-adapter.md | review | backend |
| 2a-4 | Confluence Options Endpoint | epic-2a/stories/2a-4-confluence-options-endpoint.md | ready-for-dev | backend |

## Sprint Status

| Epic | Status | Stories Done | Stories Total |
|------|--------|--------------|---------------|
| Epic 1: Backend Foundation | in-progress | 2 | 8 |
| Epic 2a: Backend Vertical Slice | backlog | 0 | 12 |
| Epic 2b: Frontend Integration | backlog | 0 | 7 |
| Epic 3-6: Expansion | backlog | 0 | 28+ |

## Brownfield Documentation

| ID | Name | Path | Type | Last Modified |
|----|------|------|------|---------------|
| frontend-docs | Frontend Documentation | docs/frontend/index.md | brownfield | 2026-01-15 |

### Frontend Documentation Contents

- `index.md` - Master index for AI-assisted development
- `project-overview.md` - Executive summary
- `architecture.md` - Technical architecture
- `source-tree-analysis.md` - Directory structure
- `component-inventory.md` - UI components catalog
- `api-contracts.md` - Expected backend APIs
- `state-management.md` - Zustand + TanStack Query
- `development-guide.md` - Setup and conventions

## Dependency Map

```
gto-agile-tooling-portal-specs/
├── docs/
│   └── frontend/              (BROWNFIELD DOCS - COMPLETE)
│
├── _bmad-output/
│   ├── planning-artifacts/    (COMPLETE)
│   │   ├── prd.md
│   │   ├── architecture.md
│   │   └── epics.md
│   │
│   ├── implementation-artifacts/  (IN PROGRESS)
│   │   ├── sprint-status.yaml
│   │   └── epic-1/
│   │       ├── epic-1-test-design.md
│   │       ├── pytest-framework-spec.md
│   │       ├── playwright-framework-spec.md
│   │       └── stories/
│   │           ├── 1-1-*.md (done)
│   │           ├── 1-2-*.md (done)
│   │           ├── 1-3-*.md (review)
│   │           ├── 1-4-*.md (review)
│   │           ├── 1-5-*.md (review)
│   │           ├── 1-6-*.md (ready-for-dev)
│   │           ├── 1-7-*.md (review)
│   │           └── 1-8-*.md (review)
│   │
│   └── epic-2a/
│       └── stories/
│           ├── 2a-1-*.md (review)
│           ├── 2a-2-*.md (review)
│           ├── 2a-3-*.md (review)
│           └── 2a-4-*.md (ready-for-dev)
│   │
│   └── project-context.md     (COMPLETE)
│
├── frontend (consumes: PRD, UI/UX, API, frontend-stories)
│   └── [SYNCED] 5b1b8fb
│
└── backend (consumes: PRD, Arch, API, data-models, backend-stories)
    └── [SYNCED] 5b1b8fb
```

## Next Implementation Steps

1. **Stories 1.3-1.5, 1.7, 1.8, 2a.1, 2a.2, 2a.3** — In review (error handling, logging, health, respond/restore endpoints, Bedrock integration, Issue Classification Tool, Mock Confluence Adapter)
2. **Story 1.6** — Session Start endpoint (ready-for-dev)
3. **Story 2a.4** — Confluence Options Endpoint (ready-for-dev)
