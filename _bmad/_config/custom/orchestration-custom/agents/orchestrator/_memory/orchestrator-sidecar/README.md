# Orchestrator Sidecar

This folder stores persistent memory for the **Orchestrator** Expert agent.

## Purpose

Maintains state for polyrepo spec orchestration:
- Registered repositories (specs + consumers)
- Sync history and distribution records
- Spec index for quick lookups

## Files

| File | Purpose |
|------|---------|
| `memories.md` | Agent learnings, user preferences, edge cases |
| `instructions.md` | Startup protocols, operating guidelines |
| `knowledge/repo-registry.md` | Registered specs repo and consumer repos |
| `knowledge/sync-history.md` | Distribution and sync timeline |
| `knowledge/spec-index.md` | Index of PRDs and stories |

## Runtime Access

After BMAD installation, this folder will be accessible at:
```
{project-root}/_bmad/_memory/orchestrator-sidecar/
```
