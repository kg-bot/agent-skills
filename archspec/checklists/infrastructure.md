# Infrastructure Checklist

- [ ] Runtime topology matches actual scale/availability needs
- [ ] Database is authoritative for persistent domain facts
- [ ] Cache/queue failure does not destroy source-of-truth data
- [ ] Backups and restore testing are defined
- [ ] RPO/RTO are realistic
- [ ] Secrets and production access are controlled/audited
- [ ] Deployments and migrations can be performed safely during critical business windows
- [ ] Monitoring covers technical and business failures
- [ ] Background workers/scheduler have health signals
- [ ] Multi-region/Kubernetes/microservices are not introduced without concrete need
