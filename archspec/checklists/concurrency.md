# Concurrency and Reliability Checklist

- [ ] Duplicate command execution is safe
- [ ] Concurrent commands cannot violate uniqueness/state invariants
- [ ] Lock acquisition order is documented where multiple rows/resources are locked
- [ ] Transactions are short and explicit
- [ ] External IO is outside DB transactions
- [ ] Outbox/inbox or equivalent reliability pattern is defined where needed
- [ ] Consumers are idempotent
- [ ] Scheduler triggers business commands rather than embedding domain logic
- [ ] Persisted deadlines are authoritative where time-based transitions matter
- [ ] Crash/retry behavior is defined
- [ ] Provider timeout-after-success scenarios are handled
