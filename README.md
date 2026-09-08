# Agent Skills

Provider-neutral reusable skills for AI coding agents.

Skills in this repository follow the open **Agent Skills** `SKILL.md` format and are intended to work across multiple coding agents without tying the skill content to a single model provider.

## Available skills

### ArchSpec

`archspec/`

A structured software-architecture workflow for:

- project discovery
- Architecture Decision Records (ADRs)
- architecture synthesis
- adversarial architecture review
- reconciliation of conflicting decisions
- feature-level technical design
- dependency-aware implementation planning
- implementation handoff

ArchSpec keeps the architecture artifacts it creates inside the target repository under:

```text
.archspec/
```

Those artifacts are intended to be committed to Git alongside the code.

## Install ArchSpec

### Recommended: Agent Skills CLI

The open `skills` CLI supports Claude Code, Codex, Cursor, OpenCode, and many other Agent Skills-compatible tools.

Install ArchSpec globally for every supported agent detected on your machine:

```bash
npx skills add kg-bot/agent-skills --skill archspec --agent '*' --global
```

Install it globally for only one agent:

```bash
# Claude Code
npx skills add kg-bot/agent-skills --skill archspec --agent claude-code --global

# Codex
npx skills add kg-bot/agent-skills --skill archspec --agent codex --global

# Cursor
npx skills add kg-bot/agent-skills --skill archspec --agent cursor --global

# OpenCode
npx skills add kg-bot/agent-skills --skill archspec --agent opencode --global
```

To inspect the repository's available skills before installing:

```bash
npx skills add kg-bot/agent-skills --list
```

To install ArchSpec only for the current project, omit `--global`:

```bash
npx skills add kg-bot/agent-skills --skill archspec
```

### Codex native installer

Codex includes the `$skill-installer` system skill and can install a skill directly from a GitHub directory URL:

```text
$skill-installer install https://github.com/kg-bot/agent-skills/tree/main/archspec
```

If needed, restart Codex after installation so the new skill is discovered.

### Cursor native GitHub import

Cursor supports importing Agent Skills from GitHub through its UI:

```text
Customize
→ Rules
→ Add Rule
→ Remote Rule (Github)
→ https://github.com/kg-bot/agent-skills
```

Cursor scans the repository for compatible skill definitions.

For command-line installation, use the recommended `npx skills` command above.

### Claude Code

Claude Code natively discovers personal skills from:

```text
~/.claude/skills/<skill-name>/SKILL.md
```

and project skills from:

```text
.claude/skills/<skill-name>/SKILL.md
```

Claude Code does not currently document a dedicated raw-GitHub skill-install command for an arbitrary skill directory. Use the `npx skills` command above for this repository.

### OpenCode

OpenCode natively discovers skills from locations including:

```text
~/.config/opencode/skills/<skill-name>/SKILL.md
~/.claude/skills/<skill-name>/SKILL.md
~/.agents/skills/<skill-name>/SKILL.md

.opencode/skills/<skill-name>/SKILL.md
.claude/skills/<skill-name>/SKILL.md
.agents/skills/<skill-name>/SKILL.md
```

OpenCode does not currently document a dedicated command for installing a raw skill directly from an arbitrary GitHub repository. Use the `npx skills` command above for this repository.

## Update

Update installed skills managed by the Agent Skills CLI:

```bash
npx skills update
```

## Remove

Remove ArchSpec from installations managed by the Agent Skills CLI:

```bash
npx skills remove archspec
```

## Using ArchSpec

After installation, explicitly invoke or reference `archspec` using the convention of your agent, or simply ask the agent to use the ArchSpec skill.

Examples:

```text
Use archspec to design the architecture for this project.
```

```text
Use archspec in feature-design mode for the billing reconciliation feature.
```

ArchSpec separates two main workflows:

```text
Project Architecture
Idea / existing system
    ↓
Discovery
    ↓
ADRs
    ↓
Architecture synthesis
    ↓
Adversarial review
    ↓
Reconciliation
    ↓
Implementation DAG
    ↓
Human approval
```

```text
Feature Design
Existing architecture
    ↓
Feature context
    ↓
Feature-local technical design
    ↓
Architecture impact analysis
    ↓
Review
    ↓
Implementation plan
    ↓
Human approval
```

ArchSpec does not begin implementation automatically. Architecture/design work stops for approval before coding starts.

## Repository structure

```text
agent-skills/
├── README.md
└── archspec/
    ├── SKILL.md
    ├── README.md
    ├── templates/
    ├── rules/
    ├── checklists/
    ├── prompts/
    └── examples/
```

Additional skills can be added as sibling directories to `archspec/`.

## Compatibility

ArchSpec intentionally restricts its core `SKILL.md` to provider-neutral Agent Skills concepts. Provider-specific capabilities such as subagents, model routing, plugins, MCP, or cloud sessions may be used when available, but correctness of the workflow must not depend on them.

## Installation references

Installation instructions above were checked against current documentation in September 2026:

- Agent Skills CLI: https://www.npmjs.com/package/skills
- Claude Code skills: https://code.claude.com/docs/en/skills
- Codex skill installer: https://github.com/openai/codex/tree/main/codex-rs/skills/src/assets/samples/skill-installer
- Cursor Agent Skills: https://cursor.com/docs/skills
- OpenCode Agent Skills: https://opencode.ai/docs/skills
