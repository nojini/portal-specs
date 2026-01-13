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
| frontend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-frontend | frontend | PRD, UI/UX, API-contracts, frontend-stories | never | pending-init |
| backend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend | backend | PRD, Architecture, API-contracts, data-models, backend-stories | never | pending-init |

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
Consumer repos are currently empty - awaiting initial spec distribution.
