# Implementation Handoff Rules

ArchSpec architecture work stops before implementation until explicitly approved.

After approval, generate an implementation handoff before coding begins. The handoff must be provider-neutral and must not assume a specific model vendor.

## Baseline and task discipline

- reference the approved architecture/feature baseline and commit/revision when known;
- every implementation task must reference relevant ADRs/design artifacts;
- serial foundations must be completed before dependent parallel waves;
- parallel tasks require clear, non-overlapping file/module ownership or explicit integration contracts;
- delegated agents must receive explicit invariants, acceptance criteria, expected tests, and a prohibition on unrelated changes;
- architecture/security/money/concurrency/tenancy/privacy changes must escalate to the lead reviewer;
- implementation deviations must update ArchSpec documentation rather than becoming undocumented reality;
- each wave should end with adversarial review, quality checks, Git checkpointing when appropriate, and a stop point before the next wave.

## Adaptive model routing

When the runtime supports multiple models or delegated agents, the implementation coordinator must deliberately route work based on risk and reasoning needs rather than using the lead model for every task.

### Keep the lead/strong reasoning model for

- architecture decisions and deviations;
- cross-module contracts and integration;
- domain invariants and lifecycle/state-machine changes;
- security, authentication, authorization, tenancy, and privacy;
- financial/pricing/billing correctness;
- transactions, concurrency, locking, retries, and idempotency;
- ambiguous requirements and difficult multi-system debugging;
- final integration and adversarial review.

### Prefer capable faster/cheaper models for

- straightforward migrations/models/persistence;
- conventional CRUD and validation;
- ordinary UI/components;
- factories/fixtures/seed data;
- repetitive tests;
- mechanical refactoring;
- documentation updates;
- repository exploration;
- isolated tasks with explicit contracts and acceptance criteria.

### Escalation

A delegated task must return to the lead model if it discovers ambiguity, requires an approved contract to change, crosses unexpected module boundaries, exposes security/data-integrity risk, or cannot satisfy required tests/checks.

Do not use a weaker model solely to reduce cost when the task carries meaningful architecture, security, financial, tenancy, privacy, concurrency, or data-integrity risk.

The lead model remains accountable for review and integration of all delegated work. If the runtime exposes model identity, final wave reports should list significant delegated tasks, the model used, and why that routing was appropriate.

If model routing is unavailable, perform the same plan sequentially with the current model.
