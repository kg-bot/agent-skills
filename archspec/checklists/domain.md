# Domain Checklist

- [ ] Core concepts have clear ownership
- [ ] Mutable intent is separated from committed facts where needed
- [ ] Lifecycles/state machines are explicit
- [ ] Invalid transitions are defined
- [ ] Cancellation/amendment behavior is defined
- [ ] Historical facts are not recomputed from mutable configuration
- [ ] Effective dates are explicit where rules change over time
- [ ] Cross-module behavior has a clear owner
- [ ] Generic shared models have not swallowed domain behavior
- [ ] Non-goals prevent accidental scope expansion
