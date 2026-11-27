# Release and environment policy

| Environment | Accessible by | Data and controls |
| --- | --- | --- |
| Local | Engineers | Synthetic schema and fixtures, test identity keys, isolated DB. Production credentials forbidden. |
| CI and preview | CI identity and authorized reviewers | Disposable synthetic fixtures; eagerly revoke secrets on completion. Public previews disabled for privileged or unfinished surfaces. Fork jobs have no privileged secrets. |
| Staging | Staff testers and operators | Separate planned vendor projects; synthetic, representative geospatial fixtures; same regional topology, policies and Auth as production. |
| Production | Users and invited staff as permitted | Approved grants, privacy gates, provider agreements and audited access. Sensitive backups restore to dedicated restricted project with expiry. |

### On merge and deployment

1. CI produces an immutable Node artifact and records SHA, dependency lockfile, tested named versions and features. Run linting, typecheck, unit, contract, migration replay, auth-role and accessibility tests; ensure relative docs/diagram links and traffic forecasts are still valid.
2. Rehearse migration with staging synthetic benchmark. Reject destructive changes not separated by expand/contract. Record expected locks and timeouts, row backfill steps, data validation and version compatibility. Do not edit applied migrations.
3. Require approved release checks and deployment identity. Pin secret and role changes through two-person review for production. Choose a staffed rollout window and verify ingress, security flags and alerts using read-only health endpoints.
4. Apply forwards-only compatible schema step, deploy app, smoke both old/new clients and let operators exercise report, staff auth and segment visibility with known synthetic scope. The validation flow must avoid prefilled privileged identifiers in public routes.
5. Observe latency, errors and private field projection for at least 30 minutes, then sign off. Move to write pause/app rollback if an SLO or safety gate fails. Use forward repair for DB migrations, with data restore only following incident command authorization.

### Readiness and promotion criteria

- A local reset reproduces the schema from migrations. Production and staging use separate tokens, cookies, keys, export buckets, tile credentials and operational monitoring scopes.
- Secrets reside in managed stores. Provision revocation/rotation procedures before entering live data; rotate compromised secrets and invalidate affected sessions on suspicious access.
- Rate limiting, CSRF and MFA work at the true network boundary. Test denied paths on the real production topology using synthetic data and log channels.
- Back up tested schema/data, configuration and required key recovery material. Freeze production writes if a destructive or incompatible deployment accidentally reaches live traffic.
- Rollback drill restores a previous compatible app within 30 minutes and documents operator escalation. Database restore must satisfy the separate DR objectives.

- [Backup and restore](backup-and-recovery.md)
- [API tests](../07-api/contract-verification.md)
