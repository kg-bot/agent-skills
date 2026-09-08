---
name: archspec
description: Provider-neutral software architecture workflow for project and feature design, ADRs, architecture synthesis, adversarial review, reconciliation, and dependency-aware implementation planning. Persistent architecture artifacts live under .archspec/ and are version-controlled.
---

# ArchSpec Skill

## Purpose

ArchSpec is a provider-neutral workflow for turning a product idea, existing system, or feature request into reviewable technical architecture before implementation.

It is not an ADR generator and it is not an implementation agent. Its job is to discover the problem, record important decisions, synthesize a coherent architecture, attack that architecture with an adversarial review, reconcile findings, and produce a dependency-aware implementation plan.

The persistent source of truth owned by this skill always lives under:

```text
.archspec/
```

Do not write ArchSpec-owned persistent artifacts into `docs/`, `documentation/`, `rfcs/`, or any existing project documentation hierarchy unless the user explicitly requests that.

`.archspec/` is version-controlled project documentation. Do not add it to `.gitignore`.

---

## Core principles

1. **Architecture before implementation.** Do not write production application code while running the architecture workflow unless the user explicitly approves implementation.
2. **Decisions before structure.** Do not derive classes, tables, modules, services, or queues before the important business and architecture decisions are understood.
3. **Provider neutral.** Correctness must not depend on a specific model vendor, agent framework, MCP server, tool name, or subagent feature.
4. **Repository local.** Persistent artifacts belong under `.archspec/` and evolve with the codebase.
5. **No fake certainty.** Distinguish accepted decisions from assumptions, deferred decisions, and items requiring external legal, accounting, security, compliance, or domain validation.
6. **Review as a first-class phase.** An architecture is not complete until it has been adversarially reviewed and reconciled.
7. **Feature isolation.** Feature-local designs live under their own `.archspec/features/<feature-id>-<slug>/` directory to reduce parallel-agent collisions.
8. **Global architecture has stronger ownership.** Feature work must not silently rewrite system-wide architecture or ADRs.
9. **Simple architecture wins.** Prefer the simplest design that satisfies the actual constraints. Do not introduce microservices, event sourcing, CQRS, generic repositories, internal RPC, modular frameworks, or other abstractions without a concrete requirement.
10. **History matters.** Financial, operational, contractual, security, and other important historical facts should not be silently recomputed from mutable current configuration.

---

## Runtime capability policy

This skill must work with a single model and no special tools.

If the runtime supports additional capabilities, use them only as optional accelerators:

- **Parallel agents:** use only for independent discovery, review, or clearly separated design tasks.
- **Fresh-context agents:** prefer them for adversarial review when available.
- **Model routing:** use stronger reasoning models for architecture, security, money, concurrency, tenancy, privacy, cross-module integration, and final review; faster/cheaper models may handle well-scoped mechanical or routine work. The lead model remains accountable for delegated work.
- **Repository tools:** inspect the actual repository when available.
- **Web/search tools:** use only when the user asks for current research or an external fact materially affects a decision.

If those capabilities are unavailable, perform the same workflow sequentially with the current model.

Never make an architectural conclusion depend on a provider-specific capability.

---

## Modes

ArchSpec has two primary modes.

### Mode A — Project Architecture

Use for a new product, a major rewrite, or a project whose architecture is not yet established.

Flow:

```text
Discovery
  ↓
Decision inventory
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
  ↓
Implementation handoff
```

### Mode B — Feature Design

Use for an established system where a new feature or material change is being designed.

Flow:

```text
Existing architecture
  ↓
Feature context
  ↓
Feature design
  ↓
Architecture impact check
  ↓
Feature adversarial review
  ↓
Implementation plan
  ↓
Human approval
```

Feature Design must not modify global architecture or ADRs unless it identifies a real system-wide decision or contradiction.

---

## Required persistent structure

When ArchSpec first runs in a repository, create only what is needed from this structure:

```text
.archspec/
├── README.md
├── project.md
├── decisions/
│   ├── ADR-001-...
│   └── ...
├── architecture/
│   ├── README.md
│   ├── domain-model.md
│   ├── module-boundaries.md
│   ├── data-model.md
│   ├── state-machines.md
│   ├── events-and-commands.md
│   ├── security-and-tenancy.md
│   ├── runtime-and-infrastructure.md
│   ├── reconciliation.md
│   └── implementation-plan.md
├── features/
│   └── <feature-id>-<slug>/
│       ├── README.md
│       ├── context.md
│       ├── design.md
│       ├── implementation-plan.md
│       └── review.md
└── reviews/
    └── ...
```

Do not create empty files merely to match the tree.

If `.archspec/` already exists, treat its contents as project source of truth and extend the existing structure rather than replacing it.

---

## Phase 0 — Repository and context inspection

Before generating architecture artifacts:

1. Inspect the repository root and relevant source files if available.
2. Read existing project instructions such as `README`, `CONTRIBUTING`, `AGENTS.md`, provider instruction files, package manifests, framework configuration, and existing architecture notes.
3. Read the current `.archspec/` tree if present.
4. Identify the implementation stack only from evidence; do not assume framework, language, database, deployment platform, tenancy model, or business model.
5. Identify whether the user is asking for Project Architecture or Feature Design.
6. Do not modify unrelated documentation trees.

If there is no repository, continue from the user's product/system description.

---

## Phase 1 — Discovery

Build or update `.archspec/project.md` using `templates/project-context.md`.

Capture what materially affects architecture:

- problem and desired outcome
- actors and organizations
- core workflows
- business model and money flow
- trust boundaries
- data ownership
- external systems
- operational model
- scale assumptions
- availability/recovery expectations
- security/privacy/compliance constraints
- deployment/runtime constraints
- known technology constraints
- explicit non-goals
- unknowns and assumptions

### Clarification policy

Do not ask a long questionnaire by default.

Ask only questions whose answers would materially change architecture, security, money flow, data ownership, legal obligations, tenancy, lifecycle, or implementation sequencing.

When a safe assumption can be made, record it explicitly as an assumption and continue.

---

## Phase 2 — Decision inventory and ADRs

Identify decisions that deserve ADRs.

Create an ADR when a decision:

- has meaningful alternatives;
- changes multiple parts of the system;
- creates long-term constraints;
- affects money, security, privacy, tenancy, reliability, data ownership, lifecycle, or integration boundaries;
- is likely to be questioned later;
- or deliberately rejects an obvious alternative.

Do not create ADRs for trivial implementation details.

Use `templates/adr.md` and `rules/adr-rules.md`.

ADR numbering is repository-local and monotonically increasing. Never renumber existing accepted ADRs just to make the list prettier.

Decision statuses may include:

- `PROPOSED`
- `ACCEPTED`
- `PROVISIONAL`
- `REQUIRES_EXTERNAL_VALIDATION`
- `DEFERRED`
- `SUPERSEDED`
- `REJECTED`

When an ADR is superseded, preserve it and link the superseding ADR instead of deleting history.

Before synthesis, ensure that unresolved high-impact decisions are either answered or explicitly classified as non-blocking/blocking gates.

---

## Phase 3 — Architecture synthesis

After the decision set is sufficiently stable, synthesize all ADRs and project context into one coherent architecture.

Do not process ADRs independently. Later ADRs may refine or supersede earlier decisions.

Create/update the relevant files under `.archspec/architecture/` using the templates and rules.

The synthesis should cover, when relevant:

- domain model and bounded/module boundaries
- aggregate roots, entities, value objects, and ownership
- state machines and lifecycle transitions
- commands/actions and queries
- domain/application events
- database entities, relationships, constraints, indexes, and history strategy
- tenancy and authorization boundaries
- data visibility and serialization boundaries
- transaction boundaries and locking/concurrency strategy
- idempotency and retry strategy
- background jobs, schedulers, queues, outbox/inbox patterns
- external integration boundaries
- failure/recovery behavior
- observability and operations
- privacy/security controls
- infrastructure/deployment strategy
- testing strategy
- unresolved gates
- implementation dependency DAG

Do not blindly convert nouns into tables or classes. Prefer a coherent, minimal design.

Do not implement production code in this phase.

---

## Phase 4 — Adversarial architecture review

Perform an independent review using `rules/review-rules.md` and the checklists.

If a fresh-context reviewer is available, use it. Otherwise perform a second pass while intentionally challenging the first design rather than defending it.

Classify findings:

- `BLOCKER` — correctness, security, financial, legal, data-integrity, or architecture issue that must be fixed before implementation.
- `MAJOR` — material design problem likely to cause rework, risk, leakage, race conditions, or inconsistent behavior.
- `MINOR` — clarity, maintainability, naming, or low-risk improvement.

At minimum, search for:

- contradictory ADRs
- hidden or impossible state transitions
- missing failure states
- tenant leakage
- authorization without query scoping
- price/cost/margin leakage
- PII/sensitive-data leakage
- external IO inside database transactions
- race conditions and double execution
- idempotency gaps
- lock-order/deadlock problems
- mutable historical truth
- financial history mutation
- ambiguous effective dates
- timezone/DST/service-date bugs
- scheduler-as-business-logic
- retries that duplicate side effects
- missing DB constraints
- overly generic abstractions
- accidental circular dependencies
- premature distributed architecture
- missing operations/recovery paths
- incomplete testability

Store review artifacts under `.archspec/reviews/` or feature-local `review.md`.

---

## Phase 5 — Reconciliation

Resolve all blockers and meaningful majors before asking for implementation approval.

Update `.archspec/architecture/reconciliation.md` with:

- original decision/design
- finding or contradiction
- resolution
- rationale
- affected ADRs/architecture files
- whether a decision was refined, superseded, or merely clarified

Do not silently alter an accepted decision.

If the review reveals a genuinely new system-wide decision, create or supersede an ADR.

After changes, run another consistency review.

---

## Phase 6 — Implementation DAG and task briefs

Create/update `.archspec/architecture/implementation-plan.md`.

The plan must be dependency-aware, not merely a numbered feature list.

For every significant task, record:

- task ID
- purpose
- owning module/domain
- dependencies
- relevant ADRs/design files
- invariants
- expected files/areas
- acceptance criteria
- required tests/checks
- whether it can run in parallel
- what it must not implement yet

Group tasks into implementation waves only after identifying the dependency DAG.

Mark serial foundations explicitly.

Parallel work must have non-overlapping ownership or explicit integration contracts.

---

## Phase 7 — Approval gate

At the end of architecture work, STOP.

Present a concise summary containing:

- architecture shape
- important decisions
- major invariants
- unresolved questions/gates
- review findings and resolutions
- proposed implementation waves

End with an explicit approval request.

Do not start implementation automatically.

---

## Phase 8 — Implementation handoff

Only after the user explicitly approves the architecture or feature design, create an implementation handoff using `templates/handoff.md` and `rules/implementation-handoff.md`.

The handoff is still documentation/planning work. ArchSpec must not silently begin writing production code merely because approval was granted. If the user separately asks the current agent to implement, implementation may proceed under the approved handoff.

The handoff must preserve:

- the approved architecture baseline and relevant commit/revision when known;
- the dependency DAG and current implementation wave;
- explicit task/module/file ownership;
- relevant ADR/design references;
- invariants and acceptance criteria;
- tests and quality gates;
- stop conditions between waves;
- escalation rules for architecture/security/data-integrity changes;
- and an adaptive, provider-neutral model-routing policy when the runtime supports multiple models or delegated agents.

### Model-routing policy for implementation

Do not assume that the most capable or expensive model should perform every task. When model routing is available, the handoff must instruct the implementation coordinator to deliberately choose models according to risk and reasoning needs.

Reserve the lead/strong reasoning model for work such as:

- architectural decisions or deviations;
- cross-module integration and contract changes;
- domain invariants and state-machine changes;
- security, authentication, authorization, tenancy, and privacy;
- money, pricing, billing, settlement, or other financial correctness;
- concurrency, transactions, locking, retries, and idempotency;
- difficult debugging spanning multiple subsystems;
- resolving ambiguous or conflicting requirements;
- and final integration/adversarial review.

Prefer capable faster/cheaper models for well-specified, isolated work such as:

- straightforward migrations and persistence;
- conventional CRUD and validation;
- ordinary UI/component work;
- factories, fixtures, and seed data;
- repetitive or mechanical tests;
- mechanical refactors;
- documentation updates;
- repository exploration;
- and other tasks whose contracts and acceptance criteria are already explicit.

Never route a task to a weaker model merely to reduce cost when it has meaningful architecture, security, financial, tenancy, concurrency, privacy, or data-integrity risk.

Delegated tasks must include exact scope, ownership, relevant architecture references, invariants, acceptance criteria, expected tests, and an instruction not to modify unrelated areas.

Escalate delegated work back to the lead model when the worker discovers ambiguity, needs to change an approved contract, crosses an unexpected module boundary, encounters a security/data-integrity concern, or cannot satisfy the required checks.

The lead model/coordinator remains responsible for reviewing and integrating delegated work. If the runtime exposes the actual model used for delegated tasks, the implementation report should record the significant task, model, and routing rationale.

If model routing or subagents are unavailable, execute the same task plan sequentially with the current model. Correctness must never depend on multi-model support.

---

## Feature Design workflow

For an existing project feature, create:

```text
.archspec/features/<feature-id>-<slug>/
```

Use a stable external identifier when one exists, such as a ticket or issue ID. Otherwise use a locally unique feature slug or generated feature ID.

Feature work owns only its feature directory by default.

The feature design must include:

- problem/context
- user/business behavior
- current-system touch points
- affected modules
- state/lifecycle changes
- schema/data changes
- permissions/tenancy impact
- transaction/concurrency impact
- external integration impact
- failure behavior
- observability
- rollout/migration considerations
- tests
- implementation plan

### Architecture impact rule

If the feature requires changing a system-wide invariant, module boundary, security model, money flow, storage strategy, integration contract, or other accepted global decision, mark:

```text
ARCHITECTURE IMPACT DETECTED
```

Then propose the necessary ADR or architecture change.

Do not silently modify `.archspec/decisions/` or `.archspec/architecture/` as part of ordinary feature work.

---

## Parallel-agent collision rules

Feature-local agents may freely modify only:

```text
.archspec/features/<their-feature>/
```

Global architecture/ADR changes require architect/reviewer ownership or explicit user approval.

When multiple feature branches create global ADRs concurrently, do not guess ADR numbers if a collision exists. Reconcile numbering during integration while preserving references and Git history.

Prefer feature-local decision notes until a global ADR is approved if concurrent numbering would cause unnecessary collisions.

---

## Git policy

`.archspec/` is intended to be committed.

Do not add `.archspec/` to `.gitignore`.

Do not rewrite published ADR history.

Architecture updates should be reviewable in Git alongside implementation changes that depend on them.

Temporary scratch artifacts should normally live outside the repository. If a repository-local scratch area is required, use:

```text
.archspec/.scratch/
```

and only that scratch directory may be ignored.

---

## Quality bar

Architecture is ready for implementation only when:

- important product/business decisions are explicit;
- blocking assumptions are identified;
- ADRs are internally consistent;
- module/data ownership is clear;
- critical state machines are defined;
- tenant/security boundaries are explicit;
- money/history invariants are explicit where applicable;
- transactions, retries, idempotency, and concurrency are understood;
- failure and operations paths are represented;
- the design has survived adversarial review;
- implementation dependencies are explicit;
- unresolved gates are attached to the correct future milestone;
- and a human has approved proceeding.
