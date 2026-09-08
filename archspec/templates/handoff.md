# Implementation Handoff

## Approved baseline

- Project context:
- ADR range / feature design:
- Architecture revision / commit:
- Approved by:

## Current wave

- Wave / milestone:
- Goal:
- Dependencies already satisfied:
- Explicitly out of scope:

## Implementation rules

- Follow accepted ADRs and architecture.
- Escalate contradictions rather than silently redesigning.
- Keep task and file/module ownership explicit.
- Do not cross module boundaries casually.
- Keep transaction and external-IO boundaries explicit.
- Run required tests/checks continuously.
- Update ArchSpec documentation for approved implementation deviations.

## Model-routing policy

When multiple models or delegated agents are available:

### Lead / strong reasoning model

Use for architecture, cross-module integration, domain invariants, security, tenancy, privacy, financial correctness, concurrency/transactions/idempotency, ambiguous requirements, difficult multi-system debugging, and final integration/review.

### Capable faster/cheaper models

Use where appropriate for well-scoped migrations/persistence, CRUD, validation, routine UI, factories/fixtures, repetitive tests, mechanical refactors, documentation, repository exploration, and other isolated tasks with explicit contracts.

### Escalate to lead when

- architecture or an approved contract must change;
- requirements are ambiguous or conflicting;
- an unexpected module boundary must be crossed;
- security, tenancy, privacy, financial, concurrency, or data-integrity risk appears;
- required tests/checks cannot be satisfied.

The lead model remains responsible for reviewing and integrating delegated work. If model identity is available, report significant delegated task → model → routing rationale.

If model routing is unavailable, execute sequentially with the current model.

## Tasks

For each task record:

- ID:
- Owner/module/files:
- Relevant ADR/design references:
- Dependencies:
- Invariants:
- Acceptance criteria:
- Required tests/checks:
- Parallel-safe: yes/no
- Suggested model class: lead/strong reasoning | capable routine | current model only
- Escalation triggers:

## Quality gate

Before the wave is complete:

- run the required test/static-analysis/build suite;
- perform a fresh/adversarial review when available;
- fix blockers and meaningful major findings;
- verify no undocumented architecture deviation remains.

## Completion report

Report:

- implementation completed;
- significant delegated tasks and model-routing rationale when available;
- implementation decisions/deviations;
- review findings and fixes;
- exact checks/tests run;
- unresolved issues;
- commits/checkpoint when applicable.

## Stop condition

Stop after the approved wave. Do not begin the next wave until explicitly approved.
