# Agent Skills

Provider-neutral reusable skills for AI coding agents.

Skills in this repository follow the open **Agent Skills** `SKILL.md` format and are intended to work across multiple coding agents without tying the skill content to a single model provider.

## Available skills

### Project Continuity

[Read the workflow](project-continuity/SKILL.md) · [Record templates](project-continuity/references/records.md) · [Download project-continuity.zip](https://raw.githubusercontent.com/kg-bot/agent-skills/main/downloads/project-continuity.zip)

Resume projects across conversations, branches and tools. Preserve decisions and their reasons, distinguish local changes from published work, check for stale evidence and give the next session a concrete action. Reuse existing project notes or start with a short `docs/HANDOFF.md`. Without write access the assistant returns a paste-ready checkpoint.

#### Install Project Continuity

For Claude Code and Codex across projects, run with Node.js and npm installed.

```bash
npx skills add kg-bot/agent-skills --skill project-continuity --agent claude-code codex --global
```

Keep one agent name to target just that client. Omit `--global` for the current project. Use `/project-continuity` in Claude Code or `$project-continuity` in Codex.

- **Claude Web and Claude Desktop** — upload the Project Continuity ZIP under **Customize → Skills → Create skill** and enable it. If Desktop lacks the upload option, use [Claude Web](https://claude.ai/customize) in the same workspace.
- **ChatGPT** — in **Plugins → Skills** or **Skills**, select **Add → Upload from your computer** when available. Check for an existing installation before uploading.
- **Manual fallback** — attach both Markdown files to a private project and ask the assistant to follow SKILL.md. Update uploaded copies separately when the source changes.

#### Use across sessions

Before switching chats, try the following.

> Use project-continuity to update the project handoff. Preserve decisions, open risks, verification results and local-only work. Give me a copy-ready continuation prompt.

In a new session, paste the generated prompt and grant access to the project records. The skill cannot see unavailable files or run in the background. For recurring use, add this guidance to your project instructions.

> Use project-continuity when resuming work or reaching a milestone. Reconcile the active handoff with current evidence before editing. Keep authorized checkpoints up to date. Exclude secrets and private tester links.

This skill works independently of ArchSpec and Product Validation. Keep project records in the target project, outside this public skills collection.

### Product Validation

[Read the workflow](product-validation/SKILL.md) · [Download product-validation.zip](https://raw.githubusercontent.com/kg-bot/agent-skills/main/downloads/product-validation.zip)

Decide whether a product deserves more time or money. Test the problem, compare alternatives, plan a private pilot, recruit independent buyers and separate stated interest from real sales. Includes [English and Serbian outreach](product-validation/references/fieldwork.md) and [project records with a worked example](product-validation/references/records.md).

Use it before ArchSpec when the business case is uncertain. The two skills work independently.

#### Claude Code and Codex

With Node.js and npm installed, run this once to install for both agents across projects.

```bash
npx skills add kg-bot/agent-skills --skill product-validation --agent claude-code codex --global
```

For one agent, keep just its name after `--agent`. Omit `--global` for a project install. The [skills CLI](https://github.com/vercel-labs/skills) runs through npm. This repository requires no separate npm package.

- Claude Code — use `/product-validation` followed by your question.
- Codex — use `$product-validation` followed by your question.
- For manual installation, extract the skill folder under `~/.claude/skills/` or `~/.agents/skills/` respectively. Check that `product-validation/SKILL.md` sits directly beneath that location.

#### Claude Web and Claude Desktop

1. Download the single-skill ZIP above. Keep the ZIP intact.
2. Open **Customize → Skills**. Choose **+ → Create skill → Upload a skill** and select the ZIP. Enable it.
3. If Desktop lacks the upload control, use [Claude Web](https://claude.ai/customize) in the same account and workspace, then check the Desktop skills list. Check workspace permission and code execution settings if unavailable. See [Anthropic’s guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

#### ChatGPT

In an account with [Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) enabled, open **Skills** (under **Plugins** in some clients). Choose **Add → Upload from your computer** and select the single-skill archive. Check for an existing copy first. If uploads are unavailable, attach the three Markdown files from the extracted folder to a project and ask ChatGPT to follow SKILL.md. This fallback only applies in that project.

#### Verify and reuse

Start a new conversation and try this prompt.

> Use product-validation. Eight people tried my prototype, three said they would pay and nobody saw a checkout. What can I conclude and what should I test next?

Expect the assistant to separate interest from payment and recommend a bounded test. Natural-language activation depends on the client. For consistent project kickoffs, add this line to your personal instructions or project guidance.

> When evaluating a new product or deciding whether to invest more, use product-validation. Resume from existing evidence and record decisions in docs/validation/ when authorized.

Use `npx skills update` for CLI-managed installations. Update uploaded copies separately. Review local changes before replacing them.

Maintainers can regenerate the upload archive from the repository root with `git archive --format=zip -o downloads/product-validation.zip HEAD product-validation` after committing the skill source. Include the refreshed archive with each change.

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
├── downloads/project-continuity.zip
├── downloads/product-validation.zip
├── project-continuity/
│   ├── SKILL.md
│   └── references/
├── product-validation/
│   ├── SKILL.md
│   └── references/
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
