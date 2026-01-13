# Orchestrator Instructions

## Activation Protocol

1. Load repo registry to know the landscape
2. Scan for drift across all registered repos
3. Load spec index for quick reference
4. Validate sidecar integrity
5. Report status: SUCCESS or FAILURE with details

## Operating Guidelines

### Source of Truth
- Specs repo is ALWAYS authoritative
- Never auto-merge changes from consumer repos
- All spec changes must go through proposal workflow

### Distribution Rules
- Push only relevant specs to each consumer
- Use git submodules for distribution
- Record every distribution in sync-history.md

### Impact Classification
- **Minor**: 1-2 files, no active stories affected
- **Moderate**: Multiple files OR touches active story
- **Major**: Breaking change OR multiple stories OR cross-repo impact

### When to Trigger Correct-Course
- Automatically on Major impact proposals
- When drift is detected that affects in-flight work
- When user explicitly requests via *correct-course

## Domain Boundaries

- ONLY read/write within orchestrator-sidecar/
- Can READ from specs repo and consumer repos
- Can TRIGGER workflows in other repos
- Cannot MODIFY files outside sidecar without explicit user action
