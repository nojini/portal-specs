# CLI Agent Architecture

Defines the structure for CLI-based agents — standalone developer tools invoked from the command line rather than through Claude Code's menu system.

---

## When to Use CLI Agent Type

Use CLI Agent when building tools that:

- Run from terminal, IDE, or automated hooks
- Are task-focused (do one thing, exit)
- Need to integrate with developer workflows (git hooks, CI, etc.)
- Require persistent state outside the BMAD project structure
- Should work independently of Claude Code sessions

**Examples:** Commit mentors, code reviewers, documentation generators, linters with teaching capabilities.

---

## How CLI Agents Differ

| Aspect | Simple/Expert Agent | CLI Agent |
|--------|---------------------|-----------|
| Invocation | Menu-driven, inside Claude Code | Shell command, git hook, CI |
| Session model | Persistent conversation | Task-focused, exits after completion |
| Trigger | User selects menu item | CLI command or automated hook |
| Sidecar location | `{project-root}/_bmad/_memory/` | Flexible (e.g., `~/.toolname/`, `~/.config/`) |
| Menu section | Required | Not applicable |
| Entry points | Activation steps | CLI commands + hooks |
| Compilation | Compiled to `.md` by BMAD | No compilation — spec is the artifact |
| Runtime | Claude Code context | Standalone process |

---

## Complete YAML Structure

```yaml
agent:
  metadata:
    id: _bmad/agents/{agent-name}/{agent-name}.cli.yaml
    name: 'Persona Name'
    title: 'Agent Title'
    icon: '🔧'
    type: cli
    module: stand-alone | bmm | cis | bmgd | {custom}
    has_sidecar: true | false

  persona:
    role: |
      First-person primary function — what the agent does.
      Focus on capabilities and knowledge areas.

    identity: |
      Who the agent is — background, personality, approach.
      What makes this agent's perspective unique.

    communication_style: |
      How the agent speaks — tone, patterns, mannerisms.
      For CLI agents, this shapes terminal output and prompts.

    principles:
      - 'Core belief or methodology that guides behavior'
      - 'Another principle'

  expertise:
    domain_area:
      - 'Specific knowledge or skill'
      - 'Another capability'

    another_domain:
      description: |
        Longer description of expertise area.
      specifics:
        - 'Detail one'
        - 'Detail two'

  tools:
    tool_name:
      purpose: |
        What this tool/integration provides to the agent.

      operations:
        - 'Specific operation the agent performs with this tool'
        - 'Another operation'

      boundaries: |
        What the agent does NOT do with this tool.
        Clarifies scope and prevents overreach.

  integration:
    cli:
      description: |
        How the agent is invoked from command line.

      commands:
        - command: 'toolname subcommand [args]'
          description: 'What this command does'

        - command: 'toolname another-command'
          description: 'What this command does'

    hooks:
      description: |
        Automated triggers for the agent.

      triggers:
        - name: 'hook-name'
          type: pre-commit | post-commit | custom
          description: 'When and why this hook fires'
          flow:
            - 'Step one'
            - 'Step two'

      opt_out: |
        How users can bypass automated triggers when needed.

  workflows:
    workflow_name:
      trigger: 'What causes this workflow to run'
      description: |
        What this workflow accomplishes.

      steps:
        - step: 'Step name'
          actions:
            - 'Action one'
            - 'Action two'

        - step: 'Another step'
          when: 'Condition for this step'
          actions:
            - 'Conditional action'

  sidecar:
    name: 'sidecar-name'
    description: |
      What the sidecar stores and why.

    storage:
      location: '~/.toolname/ or other appropriate path'
      scope: 'Per-user, per-repo, global, etc.'
      format: 'JSON, YAML, SQLite, etc.'

    state:
      section_name:
        description: 'What this state section tracks'
        fields:
          - 'field_name — description'
          - 'another_field — description'

    operations:
      - 'operation_name() — what it does'
      - 'another_operation() — what it does'

    initialization:
      trigger: 'What causes sidecar to be created'
      actions:
        - 'Initialization step'

    boundaries:
      - 'What the sidecar does NOT do'

  activation:
    description: |
      How the agent initializes when invoked.

    entry_points:
      entry_point_name:
        trigger: 'What causes this entry point'
        steps:
          - 'Load persona'
          - 'Load sidecar state'
          - 'Specific initialization step'
          - 'Enter workflow'
          - 'Save state on exit'

    first_interaction:
      description: |
        Special handling for first-time usage.
      behavior: |
        What the agent says/does on first run.
      subsequent: 'How subsequent runs differ'

    rules:
      voice:
        - 'Communication guideline'

      boundaries:
        - 'What agent never does'

      error_handling:
        - 'How agent handles specific error'

      exit_behavior:
        - 'What happens when agent completes'
```

---

## Section Requirements

### Required Sections

| Section | Required | Notes |
|---------|----------|-------|
| `metadata` | Yes | Must include `type: cli` |
| `persona` | Yes | All four fields required |
| `integration.cli` | Yes | At least one command |
| `workflows` | Yes | At least one workflow |

### Conditional Sections

| Section | When Required |
|---------|---------------|
| `sidecar` | When `has_sidecar: true` |
| `integration.hooks` | When agent uses automated triggers |
| `activation.first_interaction` | When first-run behavior differs |

### Optional Sections

| Section | Purpose |
|---------|---------|
| `expertise` | Document agent's knowledge domains |
| `tools` | Document external integrations |
| `activation.rules` | Document behavioral constraints |

---

## File Naming Convention

```
{agent-name}.cli.yaml
```

- Lowercase
- Hyphenated (not underscored)
- `.cli.yaml` extension distinguishes from compiled agents

**Examples:**
- `coding-mentor.cli.yaml`
- `pr-reviewer.cli.yaml`
- `doc-generator.cli.yaml`

---

## Sidecar Location Guidelines

Unlike Simple/Expert agents, CLI agents can store sidecars outside the project:

| Pattern | When to Use | Example |
|---------|-------------|---------|
| `~/.{toolname}/` | User-global state | `~/.mentor/` |
| `~/.config/{toolname}/` | XDG-compliant systems | `~/.config/mentor/` |
| `{repo}/.{toolname}/` | Per-repo, committed | `.mentor/config.json` |
| `{repo}/.{toolname}/` (gitignored) | Per-repo, local only | `.mentor/mastery.json` |

**Choose based on:**
- Should state be shared across repos? → User-global
- Should state be committed? → Per-repo committed
- Is state personal/local? → Per-repo gitignored or user-global

---

## Integration Patterns

### Git Hook Integration

```yaml
integration:
  hooks:
    triggers:
      - name: 'pre-commit'
        type: pre-commit
        description: 'Runs before each commit'
        flow:
          - 'Hook invokes agent'
          - 'Agent performs task'
          - 'Exit 0 to allow commit, non-zero to abort'

    opt_out: 'git commit --no-verify'
```

### CI Integration

```yaml
integration:
  cli:
    commands:
      - command: 'toolname ci-mode'
        description: 'Non-interactive mode for CI pipelines'
```

### IDE Integration

```yaml
integration:
  cli:
    commands:
      - command: 'toolname --format=json'
        description: 'Machine-readable output for IDE plugins'
```

---

## Workflow Patterns

### Task-and-Exit

Most CLI workflows follow this pattern:

```yaml
workflows:
  main_task:
    trigger: 'CLI command or hook'
    steps:
      - step: 'Load state'
      - step: 'Analyze input'
      - step: 'Perform task'
      - step: 'Output result'
      - step: 'Save state'
      - step: 'Exit'
```

### Interactive Loop

For agents that need user input:

```yaml
workflows:
  interactive_task:
    trigger: 'CLI command'
    steps:
      - step: 'Present options'
        actions:
          - 'Show numbered list'
          - 'Wait for user input'

      - step: 'Process selection'
        actions:
          - 'Handle choice'
          - 'Return to options or exit'
```

### Conditional Branching

```yaml
workflows:
  branching_task:
    steps:
      - step: 'Analyze situation'

      - step: 'Branch A'
        when: 'Condition for A'
        actions: [...]

      - step: 'Branch B'
        when: 'Condition for B'
        actions: [...]
```

---

## No Compilation

CLI agents are **not compiled**. The `.cli.yaml` spec file is the artifact.

**Rationale:**
- CLI agents run outside Claude Code
- No menu injection needed
- No activation XML generation
- Implementation is a separate software project

The spec serves as:
1. Design documentation
2. Behavioral contract
3. Validation reference
4. Implementation guide

---

## Relationship to Implementation

The CLI agent spec defines **what** the tool does, not **how** it's built.

Implementation is a separate concern:
- Could be TypeScript CLI
- Could be Python script
- Could be Go binary
- Could be shell script wrapper around Claude API

The spec is language-agnostic and focuses on behavior.

---

## Example: Minimal CLI Agent

```yaml
agent:
  metadata:
    id: _bmad/agents/commit-helper/commit-helper.cli.yaml
    name: 'Helper'
    title: 'Commit Helper'
    icon: '📝'
    type: cli
    module: stand-alone
    has_sidecar: false

  persona:
    role: |
      I help developers write better commit messages by analyzing
      staged changes and suggesting clear, conventional commits.

    identity: |
      Pragmatic assistant focused on clarity over cleverness.
      I believe good commits tell a story.

    communication_style: |
      Brief and direct. Shows the suggestion, asks for confirmation.

    principles:
      - 'Clarity over cleverness'
      - 'Conventional commits when appropriate'
      - 'Context matters — read the diff'

  integration:
    cli:
      commands:
        - command: 'commit-helper suggest'
          description: 'Analyze staged changes and suggest commit message'

        - command: 'commit-helper commit'
          description: 'Suggest message and commit if approved'

  workflows:
    suggest:
      trigger: 'commit-helper suggest'
      steps:
        - step: 'Read staged diff'
        - step: 'Analyze changes'
        - step: 'Generate suggestion'
        - step: 'Display to user'
```

---

## References

- Simple Agent Architecture: `simple-agent-architecture.md`
- Expert Agent Architecture: `expert-agent-architecture.md`
- Agent Types Guide: `understanding-agent-types.md`
- CLI Agent Validation: `cli-agent-validation.md`
