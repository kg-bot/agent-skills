# Architecture Synthesis Rules

- Read all accepted/provisional ADRs together before designing structure.
- Resolve contradictions explicitly.
- Prefer clear ownership over shared mutable models.
- Keep module boundaries aligned to business behavior, not merely database tables.
- Separate mutable intent/configuration from committed historical facts when the domain requires history.
- Treat time, effective dates, service dates, and timezones as domain concerns when relevant.
- Prefer database constraints for invariants the database can reliably enforce.
- Keep transaction boundaries explicit and short.
- External network/mail/provider IO should not occur inside database transactions.
- Model retry/idempotency behavior for asynchronous and externally triggered work.
- Authorization is not a substitute for tenant query scoping.
- Avoid generic abstractions until more than one concrete use demonstrates the need.
- Do not introduce distributed systems without an operational reason.
- Define failure and operator-recovery paths, not only happy paths.
- Ensure historical outputs can be explained from persisted facts rather than current configuration.
