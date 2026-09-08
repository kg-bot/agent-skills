# Security Checklist

- [ ] Authentication lifecycle defined
- [ ] Privileged roles and step-up/MFA requirements defined
- [ ] Authorization is server-side
- [ ] Resource scoping is separate from permission checks
- [ ] Tenant isolation has negative tests planned
- [ ] Operator/delegated access preserves real actor identity
- [ ] Sensitive fields have audience-specific visibility
- [ ] Secrets are not stored in logs/audit payloads
- [ ] Session revocation/offboarding behavior defined
- [ ] Service accounts/integrations are distinct from human users
- [ ] High-risk changes have approval/audit strategy where needed
