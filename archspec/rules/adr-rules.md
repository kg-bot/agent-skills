# ADR Rules

- One ADR should capture one coherent decision area.
- ADRs record *what was decided and why*, not a line-by-line implementation specification.
- State alternatives honestly; do not create strawman alternatives.
- Record important invariants explicitly.
- Separate product/business decisions from uncertain legal/accounting/compliance conclusions.
- Use `REQUIRES_EXTERNAL_VALIDATION` when an external professional or authority must validate a material assumption.
- Keep accepted ADR history immutable in spirit: clarify with amendments or supersede with a new ADR rather than rewriting history to hide previous decisions.
- Later ADRs may refine earlier ones; reconciliation must make precedence explicit.
- Do not create an ADR for every library choice or trivial class design.
- Do create ADRs for security models, tenancy models, money flow, lifecycle/commit semantics, data ownership, history strategy, integration boundaries, major infrastructure decisions, and irreversible trade-offs.
