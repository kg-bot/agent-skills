# Artifact Location Rules

1. Persistent ArchSpec artifacts live under `.archspec/`.
2. Do not use the project's `docs/`, `documentation/`, `wiki/`, `rfcs/`, or similar directories unless the user explicitly asks.
3. Do not add `.archspec/` to `.gitignore`.
4. Feature-local work lives under `.archspec/features/<feature-id>-<slug>/`.
5. Global decisions live under `.archspec/decisions/`.
6. Consolidated architecture lives under `.archspec/architecture/`.
7. Independent review artifacts live under `.archspec/reviews/` unless they are feature-local.
8. Temporary scratch files should live outside the repository where possible.
9. If `.archspec/.scratch/` is used, it may be ignored; the rest of `.archspec/` must remain tracked.
10. Never overwrite unrelated project documentation merely to centralize information.
