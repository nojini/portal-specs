# CLI Agent Validation Checklist

Validate CLI agents meet BMAD quality standards for command-line tools.

---

## YAML Structure

- [ ] YAML parses without errors
- [ ] `agent.metadata` includes: `id`, `name`, `title`, `icon`, `type`, `module`, `has_sidecar`
- [ ] `agent.metadata.type` is `cli`
- [ ] `agent.metadata.module` is `stand-alone` or module code (`bmm`, `cis`, `bmgd`, etc.)
- [ ] `agent.persona` exists with: `role`, `identity`, `communication_style`, `principles`
- [ ] `agent.integration.cli` exists with at least one command
- [ ] `agent.workflows` exists with at least one workflow
- [ ] File named: `{agent-name}.cli.yaml` (lowercase, hyphenated, `.cli.yaml` extension)

---

## Metadata Validation

- [ ] `id` follows pattern: `_bmad/agents/{agent-name}/{agent-name}.cli.yaml`
- [ ] `name` is the persona's name (not the tool name)
- [ ] `title` is the professional role/function
- [ ] `icon` is exactly one emoji
- [ ] `type` is `cli` (not `simple` or `expert`)
- [ ] `module` is lowercase with hyphen if standalone: `stand-alone`
- [ ] `has_sidecar` matches whether `sidecar` section exists

---

## Persona Validation

### Field Separation

- [ ] **role** contains ONLY knowledge/skills/capabilities (what agent does)
- [ ] **identity** contains ONLY background/experience/context (who agent is)
- [ ] **communication_style** contains ONLY verbal patterns (tone, voice, mannerisms)
- [ ] **principles** contains operating philosophy and behavioral guidelines

### Communication Style Purity

- [ ] Does NOT contain: "ensures", "makes sure", "always", "never"
- [ ] Does NOT contain identity words: "experienced", "expert who", "senior", "seasoned"
- [ ] Does NOT contain philosophy words: "believes in", "focused on", "committed to"
- [ ] Does NOT contain behavioral descriptions: "who does X", "that does Y"
- [ ] Describes HOW the agent communicates in terminal output
- [ ] Reading aloud: sounds like describing someone's voice/speech pattern

### Principles Quality

- [ ] Each principle is actionable (guides real decisions)
- [ ] Principles don't repeat persona content
- [ ] No filler principles ("be helpful", "do good work")
- [ ] Principles reflect the agent's unique perspective

---

## Integration Validation

### CLI Commands

- [ ] `integration.cli` section exists
- [ ] `integration.cli.commands` contains at least one command
- [ ] Each command has `command` field (the actual CLI invocation)
- [ ] Each command has `description` field (what it does)
- [ ] Command names are consistent (same prefix/tool name)
- [ ] Commands cover the agent's core functionality

### Hooks (if present)

- [ ] `integration.hooks.triggers` lists each hook
- [ ] Each trigger has `name`, `type`, and `description`
- [ ] Hook `flow` clearly describes what happens
- [ ] `opt_out` explains how to bypass hooks
- [ ] Hook types are valid: `pre-commit`, `post-commit`, `custom`, etc.

---

## Workflows Validation

### Structure

- [ ] At least one workflow defined
- [ ] Each workflow has `trigger` (what starts it)
- [ ] Each workflow has `steps` (what happens)
- [ ] Steps are sequential and logical

### Step Quality

- [ ] Each step has a `step` name
- [ ] Steps have `actions` listing what happens
- [ ] Conditional steps use `when` clause
- [ ] Steps reference correct tools/integrations
- [ ] No orphan steps (all steps reachable)

### Workflow Coverage

- [ ] All CLI commands map to workflows
- [ ] All hooks map to workflows
- [ ] Edge cases handled (skip, abort, error)
- [ ] Exit conditions are clear

---

## Sidecar Validation (if has_sidecar: true)

### Required Fields

- [ ] `sidecar.name` defined
- [ ] `sidecar.description` explains purpose
- [ ] `sidecar.storage.location` specifies path pattern
- [ ] `sidecar.storage.scope` defines scope (per-user, per-repo, etc.)
- [ ] `sidecar.state` defines what's stored

### Storage Location

- [ ] Location uses appropriate pattern:
  - `~/.{toolname}/` for user-global
  - `~/.config/{toolname}/` for XDG-compliant
  - `{repo}/.{toolname}/` for per-repo
- [ ] Location is clearly documented
- [ ] Gitignore guidance if applicable

### State Schema

- [ ] Each state section has `description`
- [ ] Fields are clearly defined with purpose
- [ ] No redundant state (storing same thing twice)
- [ ] State is minimal (only what's needed)

### Operations

- [ ] Core operations listed (load, save, etc.)
- [ ] Operations match workflow needs
- [ ] Initialization process defined
- [ ] Boundaries clearly stated

---

## Tools Validation (if present)

- [ ] Each tool has `purpose` explaining why it's needed
- [ ] `operations` list what agent does with the tool
- [ ] `boundaries` clarify what agent does NOT do
- [ ] Tools are actually used in workflows
- [ ] No phantom tools (listed but unused)

---

## Expertise Validation (if present)

- [ ] Expertise areas relate to agent's purpose
- [ ] Specific enough to be useful (not generic)
- [ ] Organized logically (by domain, function, etc.)
- [ ] No expertise that contradicts persona/principles

---

## Activation Validation (if present)

### Entry Points

- [ ] Each entry point has clear `trigger`
- [ ] Steps are complete (persona → state → workflow → save)
- [ ] Different entry points are actually different

### First Interaction

- [ ] Describes what happens on first run
- [ ] `subsequent` explains how later runs differ
- [ ] First-run behavior is welcoming, not overwhelming

### Rules

- [ ] Voice rules align with `communication_style`
- [ ] Boundaries are enforceable
- [ ] Error handling covers likely failures
- [ ] Exit behavior is consistent

---

## Cross-Reference Validation

- [ ] All CLI commands have corresponding workflows
- [ ] All hooks have corresponding workflows
- [ ] All tools are used in at least one workflow
- [ ] Sidecar operations are used in workflows
- [ ] Expertise areas appear in workflows/tools

---

## Quality Checks

### Clarity

- [ ] Agent purpose is clear from reading metadata + persona
- [ ] A developer could implement this from the spec
- [ ] No ambiguous requirements
- [ ] Examples provided where helpful

### Consistency

- [ ] Terminology is consistent throughout
- [ ] Same concepts use same names
- [ ] No contradictions between sections
- [ ] Principles reflected in workflows

### Completeness

- [ ] All workflows have clear start and end
- [ ] Error cases addressed
- [ ] Edge cases considered
- [ ] No "TODO" or placeholder content

### Scope

- [ ] Agent does one thing well (not everything)
- [ ] Boundaries are clear and respected
- [ ] No feature creep in workflows
- [ ] Focused expertise

---

## What NOT to Include

CLI agents are specs, not compiled agents. Do NOT include:

- [ ] No frontmatter (no `---name/description---`)
- [ ] No XML activation blocks
- [ ] No menu section (CLI agents don't have menus)
- [ ] No menu handlers
- [ ] No auto-injected items (MH, CH, PM, DA)

---

## Common Issues

### Issue: Menu Section Present

CLI agents don't use menus. Remove `menu` section, use `integration.cli.commands` instead.

### Issue: Wrong File Extension

**Wrong:** `my-agent.agent.yaml` or `my-agent.yaml`

**Fix:** `my-agent.cli.yaml`

### Issue: Missing CLI Commands

Every CLI agent must have at least one command in `integration.cli.commands`.

### Issue: type Not Set to cli

**Wrong:**
```yaml
metadata:
  type: expert  # or missing entirely
```

**Fix:**
```yaml
metadata:
  type: cli
```

### Issue: Sidecar Location Uses BMAD Path

CLI agents can use custom sidecar locations. Don't force `{project-root}/_bmad/_memory/`.

**Acceptable paths:**
- `~/.toolname/`
- `~/.config/toolname/`
- `{repo}/.toolname/`

### Issue: Workflows Don't Match Commands

Every CLI command should trigger a workflow. Map them:

| Command | Workflow |
|---------|----------|
| `tool review` | `core_review` workflow |
| `tool explain` | `explain_mode` workflow |
| `tool status` | `status_check` workflow |

---

## Validation Workflow

1. Parse YAML and check structure
2. Validate metadata fields
3. Validate persona field separation
4. Validate integration.cli commands
5. Validate workflows exist and are complete
6. Validate sidecar (if has_sidecar: true)
7. Cross-reference commands → workflows
8. Quality review
9. Generate validation report

---

## References

- CLI Agent Architecture: `cli-agent-architecture.md`
- Simple Agent Validation: `simple-agent-validation.md`
- Expert Agent Validation: `expert-agent-validation.md`
- Agent Types Guide: `understanding-agent-types.md`
