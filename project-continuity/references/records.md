# Portable project records

## Choose a home

Treat these as default roles. Keep existing equivalents, including lowercase paths and established project-specific folders. Avoid parallel copies. Create only records with useful content.

| Default location | Contents and update pattern |
|---|---|
| docs/HANDOFF.md | Replace the active summary with a dated checkpoint and one next action. Keep earlier evidence in durable history. |
| docs/PROJECT_STATE.md | Maintain current scope, components, owners if relevant, environment status and stable links for larger projects. |
| docs/DECISIONS.md | Append dated decisions with reasons, alternatives, consequences and links to superseding decisions. Reuse existing ADRs. |
| docs/ROADMAP.md | Track agreed priorities, dependencies, blockers and completion criteria separately from suggestions. |
| docs/VALIDATION.md or docs/validation/ | Point to experiments, cohorts, denominators, uncertainty and outcomes. Separate hypothetical intent from paid use. |
| docs/LESSONS_LEARNED.md | Record transferable observations, limits and future checks. |
| AGENTS.md or CLAUDE.md | If authorized, add a brief pointer to the shared handoff. Keep changing status in the handoff. |

For non-code projects use a private project note with stable document names and dates. For a read-only conversation supply the same fields inline. For multiple repositories give each a revision and record integration dependencies separately.

## Checkpoint template

Omit irrelevant fields. Replace all placeholders with evidence or an explicit unknown. Aim for fewer than 400 words, plus links. Record the revision inspected before writing. Do not keep updating a document to reference its own commit.

```md
# [Project] — handoff
Updated [date and time zone] · [scope and audience]
Baseline [repository and branch or document, inspected revision, source of truth]

## Objective and boundaries
[Current outcome, constraints, exclusions and explicit permissions]

## Verified
- [Completed result — evidence, revision, environment, date]
- [Checks run, result and what remains unverified]

## In progress and local changes
- [Open work, location, dependencies, review status, local-only files]

## Decisions and risks
- [Accepted choice, why, alternative rejected and when to revisit]
- [Blocker or conflicting evidence, who can resolve it and how]

## Next action
[First safe step and target]
Done when [specific observable check].
If blocked [safe fallback or exact missing decision].

## Read next
[Only essential paths, issues or sanitized links]
```

For decisions retain an immutable identifier, date, status, alternatives, rationale, evidence, consequence and supersession link. Correct outdated current summaries without erasing the historical record. Keep proposed changes distinct from accepted decisions.

## Copy-ready continuation prompt

Adapt this to the next agent's access. Provide the actual project identifiers and agreed action. Never require a new session to find a previous chat.

```text
Continue [project] on [branch or document version]. Start with [handoff path or included summary] and [essential sources]. The last inspected baseline was [revision/date]. The goal is [outcome]. Preserve [constraints and decisions]. Check [possible drift or missing evidence] before editing. [Local-only work] may be unavailable here. If [next task] remains open, complete it within [scope] and verify [success check]. Otherwise report what changed and proceed only to an agreed open item. Keep [excluded actions] out of scope. Update the checkpoint after meaningful progress if authorized.
```

## Worked recovery example

A note says “publish the new quote form.” A later instruction permits staging checks only. The feature merged at revision B. CI passed at A. The staging dashboard still shows A. A draft translation exists only on a laptop.

Record the form as merged at B, tests at B unverified, staging last observed at A and production unknown. Check CI for B and the staging revision. Defer the staging acceptance test until the environment serves B. Preserve the translation as a local dependency. Do not repeat the implementation or deploy from the old note.
