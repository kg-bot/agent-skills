# Implementation Handoff Rules

ArchSpec architecture work stops before implementation until explicitly approved.

After approval:

- implementation tasks must reference the relevant ADRs/design artifacts;
- serial foundations should be completed before dependent parallel waves;
- parallel tasks require clear file/module ownership;
- delegated agents must receive explicit invariants and acceptance criteria;
- architecture/security/money/concurrency changes must escalate to the lead reviewer;
- implementation deviations must update ArchSpec documentation rather than becoming undocumented reality;
- each wave should end with adversarial review, quality checks, and a stop point before the next wave.
