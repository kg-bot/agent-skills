# Testing Checklist

- [ ] Domain invariants have focused tests
- [ ] Authorization and negative tenant-isolation tests exist
- [ ] Serialization/data-leak tests exist where sensitive projections differ
- [ ] Transaction rollback tests exist for critical multi-step operations
- [ ] Retry/idempotency tests exist
- [ ] Concurrency tests use the production-like database when locking matters
- [ ] Time/date tests cover timezone/DST/weekend/holiday boundaries where relevant
- [ ] Integration contract/failure tests exist
- [ ] Critical end-to-end workflows are identified
- [ ] Load/peak-window tests are planned where needed
- [ ] Serious production bugs become regression tests
