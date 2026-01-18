# Spec Index

> Last scanned: 2026-01-15
> Status: Frontend documented (brownfield), awaiting PRD creation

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

## PRDs

| ID | Name | Path | Consumers | Last Modified |
|----|------|------|-----------|---------------|
| - | No PRDs found | - | - | - |

## Architecture Documents

| ID | Name | Path | Consumers | Last Modified |
|----|------|------|-----------|---------------|
| - | No architecture docs found | - | - | - |

## UI/UX Design Specs

| ID | Name | Path | Consumers | Last Modified |
|----|------|------|-----------|---------------|
| - | No UI/UX specs found | - | - | - |

## Epics & Stories

| ID | Name | Epic | Path | Consumers | Last Modified |
|----|------|------|------|-----------|---------------|
| - | No stories found | - | - | - | - |

## API Contracts

| ID | Name | Path | Consumers | Last Modified |
|----|------|------|-----------|---------------|
| - | No API contracts found | - | - | - |

## Dependency Map

```
gto-agile-tooling-portal-specs/
├── docs/
│   └── frontend/          (BROWNFIELD DOCS - COMPLETE)
│       ├── index.md       (master index)
│       ├── architecture.md
│       ├── api-contracts.md
│       └── ... (7 files total)
│
├── _bmad-output/          (spec output location)
│   ├── prd/               (empty - next step)
│   ├── architecture/      (empty)
│   ├── ux/                (empty)
│   ├── epics/             (empty)
│   └── api-contracts/     (empty)
│
├── frontend (consumes: PRD, UI/UX, API, frontend-stories)
│   └── [DOCUMENTED] - existing codebase analyzed
│
└── backend (consumes: PRD, Arch, API, data-models, backend-stories)
    └── [NOT CREATED] - needs design from specs
```

## Next Steps

1. **Create a PRD** using `/prd` workflow
   - Input: `docs/frontend/index.md` as brownfield context
   - Output: PRD defining full system (frontend + backend)

2. **Create Architecture** using `/create-architecture`
   - Focus on backend design to serve existing frontend
   - Reference `docs/frontend/api-contracts.md` for required endpoints

3. **Create UI/UX specs** (optional, frontend already exists)

4. **Generate Epics & Stories** using `/create-epics-and-stories`
   - Backend implementation stories
   - Frontend enhancement stories

5. **Distribute specs** to consumer repos via Orchestrator
