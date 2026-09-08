# ArchSpec

ArchSpec is a provider-neutral software architecture skill for turning an idea, an existing system, or a feature request into durable technical documentation before implementation.

It is designed to work with Claude Code, Codex, Cursor, OpenCode, Gemini CLI, other agentic coding environments, or a single general-purpose model. Provider-specific capabilities are optional; the workflow itself is plain Markdown.

## What it produces

ArchSpec owns one repository-local namespace:

```text
.archspec/
```

That directory is intentionally separate from `docs/` and other documentation systems already used by the project.

Typical output:

```text
.archspec/
├── README.md
├── project.md
├── decisions/
├── architecture/
├── features/
└── reviews/
```

`.archspec/` should be committed to Git. It is architecture source of truth, not generated cache.

## Two modes

**Project Architecture** is for a new product or a major redesign:

```text
Discovery → ADRs → Architecture synthesis → Adversarial review
→ Reconciliation → Implementation DAG → Approval
```

**Feature Design** is for an established codebase:

```text
Existing architecture → Feature design → Architecture impact check
→ Review → Implementation plan → Approval
```

Feature designs remain isolated under `.archspec/features/<feature>/`, which makes parallel agent work much less collision-prone.

## Installation

This repository intentionally does not prescribe a vendor-specific installation directory.

Use whichever skill/instruction mechanism your AI environment supports and provide `SKILL.md` as the skill instructions. Keep the companion `templates/`, `rules/`, and `checklists/` available to the agent when possible.

If your environment does not support formal skills, start a session with a prompt such as:

```text
Read and follow the ArchSpec SKILL.md in this repository.
Use Project Architecture mode for this project.
Do not implement code until the architecture approval gate.
```

For a feature:

```text
Read and follow the ArchSpec SKILL.md in this repository.
Use Feature Design mode for issue GH-142: Employee CSV import.
Do not modify global architecture unless architecture impact is detected.
```

## Design goals

- provider-neutral
- repository-local and Git-friendly
- useful for both greenfield and established projects
- strict separation between architecture and implementation
- explicit ADR history
- strong adversarial review
- dependency-aware implementation planning
- safe for parallel agent workflows
- adaptive provider-neutral model routing in implementation handoffs
- minimal assumptions about language/framework/database/cloud

## Repository integration

ArchSpec must not assume that a project's existing `docs/` folder is available or appropriate. It writes persistent artifacts under `.archspec/` unless the user explicitly instructs otherwise.

Do not gitignore `.archspec/`.

## Contents of this skill package

- `SKILL.md` — canonical workflow and behavior
- `templates/` — reusable document templates
- `rules/` — detailed writing and ownership rules
- `checklists/` — adversarial review lenses
- `prompts/` — minimal provider-neutral starter prompts
- `examples/` — example `.archspec/` layout
