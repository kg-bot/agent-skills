# Integrations Checklist

- [ ] External provider concepts are normalized behind adapters where useful
- [ ] External IDs have explicit mapping
- [ ] Webhooks are authenticated/verified
- [ ] Incoming duplicate events are safe
- [ ] Outgoing retries are safe
- [ ] Provider outages do not corrupt core domain state
- [ ] Critical transactions do not depend on live provider calls unless unavoidable
- [ ] Integration health/staleness is observable
- [ ] Credentials are scoped/rotatable/securely stored
- [ ] Versioning/backwards compatibility is defined for public APIs
