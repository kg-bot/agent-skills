# Tenancy Checklist

- [ ] Tenant identity is explicit
- [ ] Cross-tenant relationships are modeled deliberately
- [ ] Every tenant-facing query has an effective tenant/context
- [ ] Permissions do not imply cross-tenant visibility
- [ ] Route binding cannot expose foreign-tenant resources
- [ ] Imports/exports obey tenant scope
- [ ] Background jobs carry enough tenant context
- [ ] Caches/search indexes/files preserve tenant boundaries
- [ ] Platform/global views are explicitly authorized rather than achieved via fake impersonation
