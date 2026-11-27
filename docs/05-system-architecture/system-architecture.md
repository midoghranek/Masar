# System architecture

**Status:** v1.0 baseline for one pilot. Provider selection remains subject to Phase 1 validation.

One TypeScript modular monolith serves the public PWA and staff console. Next.js handles localized server-rendered pages and the HTTP API. Application modules own business transactions. PostgreSQL/PostGIS stores private submitted observations, verification decisions and separately approved public projections. Supabase Auth supplies staff identity. MapLibre renders the base map and a first-party public hazard overlay. Staff can run the review console without the tile service. No processing depends on privileged external incident data.

```mermaid
flowchart TD
  A["Public browser or PWA"] --> B["Next.js application"]
  C["Staff browser"] --> B
  B --> D["Staff identity"]
  B --> E["PostgreSQL and PostGIS"]
  F["Scheduled maintenance"] --> E
  A --> G["Approved base map tiles"]
  C --> G
```

| Module | Responsibilities | Write boundary |
| --- | --- | --- |
| Intake | Validate location, category and timestamp, apply throttles, issue receipt, register report | Reports, receipts and intake limits |
| Review | Queue, duplicate proposals, verification evidence, transitions, staff actions | Decisions in the same transaction as a status change |
| Publication | Approve segment-safe projection, expiry, suppression, public lookup | Public hazard projection and publication audit |
| Geography | Versioned pilot boundary and public segment reference | Controlled offline imports via maintenance role |
| Identity | Staff role checks, assurance and revocation | Staff membership, application audit |
| Maintenance | Retention, expiry and health checks | Narrow procedure grants, bounded batches |

Route handlers parse input and translate transport errors. Domain services normalize observation time, enforce state transitions and choose transactions. Repository code uses explicit field lists and parameterized queries. Publication cannot use the report repository as a public read path. Use a dedicated least-privileged public database role and read an allowlisted projection with an active-only filter. Staff access is scoped to a pilot and a named permission.

The exact point lives in the private report and is never joined into public responses. Approving a segment copies its version and generic label into an independently reviewable projection. Staff use a same-origin view and fetch base tiles only after maps have passed the provider data-flow review. Static public educational pages and an accessible list comprise a degraded mode.

Deploy the app and database close together after transfer approval. Configure a pooler and cap total server-side connections. Each release pairs a backwards-compatible migration with an immutable app build. The initial pilot has one database primary. Portability comes from standard PostgreSQL schema and exports, migration rehearsal and ownership of domain rules in the repository.

- [Decisions and stack alternatives](architecture-decisions.md)
- [Schema and authorization](../06-database/schema.md)
- [API contracts](../07-api/api-contracts.md)
- [Deployment](../13-infrastructure/deployment.md)
