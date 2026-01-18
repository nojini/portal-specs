# Repo Registry

## Specs Repository (Source of Truth)

| Property | Value |
|----------|-------|
| Name | gto-agile-tooling-portal-specs |
| Path | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-specs |
| Type | specs |
| Branch | main |

## Consumer Repositories

| Name | Path | Type | Consumes | Last Sync | Status |
|------|------|------|----------|-----------|--------|
| frontend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-frontend | frontend | PRD, UI/UX, API-contracts, frontend-stories | 2026-01-18 | synced (089b584) |
| backend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend | backend | PRD, Architecture, API-contracts, data-models, backend-stories | 2026-01-18 | synced (089b584) |

## Remote URLs

| Repo | GitHub URL |
|------|------------|
| specs | https://github.com/nojini/portal-specs.git |
| frontend | https://github.com/nojini/portal-frontend.git |
| backend | https://github.com/nojini/portal-backend.git |

## Spec Consumption Matrix

| Spec Type | frontend | backend |
|-----------|----------|---------|
| PRD | Y | Y |
| Architecture | - | Y |
| UI/UX Design | Y | - |
| API Contracts | Y | Y |
| Data Models | - | Y |
| Stories (frontend) | Y | - |
| Stories (backend) | - | Y |
| Stories (shared) | Y | Y |
| Domain Glossary | Y | Y |

## Submodule Configuration

- **Submodule path**: `./spec`
- **Strategy**: Sparse checkout (only relevant specs per consumer)
- **Update mode**: Manual via orchestrator sync command

## Configuration Notes

Registered: 2026-01-13
Registrar: Orchestrator Agent
Initialized: 2026-01-17
- Submodules configured with GitHub remote URLs
- Frontend: brownfield codebase committed
- Backend: empty, ready for implementation
