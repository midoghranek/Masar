# Deployment architecture

**Recommendation:** Vercel Pro for the Next.js PWA and API, approved region next to Supabase Pro PostgreSQL, Supabase Auth for staff, approved base-map asset provider. Confirm current names, quotas, regional placement and approved data flows in Phase 1. Code deploys as a standard Node build if hosting validation fails. No separate microservice or cluster.

```mermaid
flowchart TD
  C["Browser"] --> H["Static and app delivery"]
  H --> R["App region"]
  R --> A["Staff Auth"]
  R --> D["Pooled PostGIS"]
  D --> B["Encrypted independent backup"]
  D --> J["Scheduled DB maintenance"]
```

1. Set up separate vendor projects and credentials per environment. Put public CDN assets and private API routes under a controlled application domain. Turn off browser-facing DB access to application schemas. Require encrypted paired app/DB transport. Only deployment identities can run schema migrations.
2. Pin runtime regions explicitly when selectable. Record Auth, control plane, telemetry, support, backups, edge routes, tile request locations and subprocessors as distinct flows; region flags do not establish end-to-end residency. Require approved Egyptian counsel review and operational evidence before sending real data to any processor.
3. Seed a pilot boundary and segment version using approved data sources. Confirm both /list and map routes have separate flags, and reporting and publication can be independently paused. Record anonymous or PII-minimized real-load baseline following the approved telemetry plan.
4. Configure least privilege, transport HTTPS/HSTS, deployment SSO/MFA, secret rotation, dependency review, environment flags and rollback controls before enabling intake.
5. Operate the scheduler inside the database with restricted procedures. A hard deadline is checked on every public read. Keep provisioning scripts and schema migrations portable; a configuration export identifies vendor-specific pieces before the first restore drill.

### Isolation and degradation rules

- Database timeout means no unsafe fallback synthesis. Public safety/educational pages remain static, while hazard lookups advertise unavailable and clear stale overlays. Intake follows its outage flow and returns a retryable temporary failure.
- A failed tile provider disables dynamic mapping, retains the accessible mapless display/select flows and preserves the approved attribution where data are still shown.
- An Auth incident pauses staff actions immediately. Production operators can disable publication visibility at the app edge while normal staff controls are unavailable.
- A serious privacy incident pauses publication and updates cache/worker behavior. Deployments fail closed if required secret or runtime validation is absent.
- Test automatic database failover behavior before listing it as an availability control. App deployments and the backup database are deployed/restored separately so operators can choose the recovery path.

- [System context](../05-system-architecture/system-architecture.md)
- [Release and environment policy](release-and-environments.md)
- [Restore procedures](backup-and-recovery.md)
