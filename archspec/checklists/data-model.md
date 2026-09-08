# Data Model Checklist

- [ ] Primary IDs and human-readable IDs distinguished where useful
- [ ] Uniqueness invariants have DB support where possible
- [ ] Foreign-key behavior is intentional
- [ ] Status/lifecycle data is not casually soft-deleted
- [ ] Financial/audit/history records are immutable where required
- [ ] Money precision/rounding is defined where applicable
- [ ] Timezone/serviceDate/effective-date semantics are explicit
- [ ] Indexes match critical access patterns
- [ ] JSON is not used to avoid modeling core domain data
- [ ] Sensitive data retention is defined or gated
- [ ] Historical snapshots contain enough provenance to explain outcomes
