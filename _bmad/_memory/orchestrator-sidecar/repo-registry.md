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
| frontend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-frontend | frontend | PRD, UI/UX, API-contracts, frontend-stories | 2026-01-19 | synced (4934bad) |
| backend | /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend | backend | PRD, Architecture, API-contracts, data-models, backend-stories | 2026-01-19 | synced (4934bad) |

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

### Local Distribution Procedure (IMPORTANT)

The `.gitmodules` files use GitHub URLs, but GitHub credentials are not available in this environment. **DO NOT** use `git submodule update --remote` or `git config submodule.spec.url` — these will fail.

**Working pattern for local distribution:**

```bash
# For each consumer repo, cd INTO the submodule directory and fetch from local specs path:
cd /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-frontend/spec
git fetch /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-specs main
git checkout FETCH_HEAD

cd /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend/spec
git fetch /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-specs main
git checkout FETCH_HEAD

# Then commit the submodule pointer in each parent repo:
cd /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-frontend
git add spec && git commit -m "chore: sync specs submodule to <commit>"

cd /home/nkemo/projects/gto-agile-tooling-portal/gto-agile-tooling-portal-backend
git add spec && git commit -m "chore: sync specs submodule to <commit>"
```

## Configuration Notes

Registered: 2026-01-13
Registrar: Orchestrator Agent
Initialized: 2026-01-17
- Submodules configured with GitHub remote URLs
- Frontend: brownfield codebase committed
- Backend: empty, ready for implementation
