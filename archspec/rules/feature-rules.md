# Feature Design Rules

- Feature work owns its `.archspec/features/<feature>/` directory by default.
- Read existing global ADRs and architecture before designing the feature.
- Reuse existing domain concepts rather than creating feature-local duplicates.
- Do not update global ADRs or architecture just to make the feature easier.
- If the feature requires a global invariant or boundary change, mark `ARCHITECTURE IMPACT DETECTED` and propose the change explicitly.
- Keep migration/rollout/backwards compatibility in scope for existing systems.
- Define authorization, tenant scoping, failure behavior, idempotency, and observability where applicable.
- Produce a task plan that can be executed without rediscovering the architecture.
