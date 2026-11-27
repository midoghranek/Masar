# Authentication and authorization

User reports do not require account creation. Anonymous actors use high-entropy receipt bearer tokens for status/withdrawal only. Never put receipt values in URL query/path, referrers, clipboard automatically, storage logs, browser analytics, HTML hydration state or a shareable deep link. Users may explicitly copy them. Use a constant-time digest comparison where applicable, throttled unknown lookups and generic failure. Receipt expiry is enforced at the point of use. Trusted browser mode and contact details are excluded from the MVP.

Staff use invited identities and Supabase Auth TOTP. Require authenticated app-owned session handling and verified `aal2` with the Auth subject active in the app's pilot-scoped membership table for every private request. Role changes take effect on the next request, independently of JWT lifetime. Staff sessions expire after 8 hours absolute with a 30-minute idle cap as Phase 1 candidates. Enforce privilege extension only after reauthentication and out-of-band approval. Never grant scope from untrusted mutable user metadata. Server-side auth routes issue secure HttpOnly cookies with same-site restriction; check origin plus CSRF binding on sensitive state-changing actions. Admin recovery requires identity reproof via documented operator procedure. No single normal session may bypass verification and publishing separation of duties.

| Permission | Public | Receipt holder | Reviewer | Publisher | Pilot admin | Maintenance role |
| --- | --- | --- | --- | --- | --- | --- |
| Read active hazard projections | Yes | Yes | Yes | Yes | Yes | No default |
| Submit report | Yes | Yes | Yes | Yes | Yes | No |
| Status/withdrawal | No | Own token only | Via reviewer interface | No default | No default | No |
| Read queue/verification details | No | No | Yes | Reviewed evidence summary only | No default | No |
| Inspect precise report geometry | No | No | Yes, assigned pilot | No | No default | No read export |
| Verify/reject/duplicate | No | No | Yes | No | No default | No |
| Approve public projection | No | No | No | Yes, distinct verifier | No default | No |
| Suppress public item | No | No | Escalate | Yes | Yes | Expiry only |
| Grant/revoke staff role | No | No | No | No | Yes with second approval | No |

Role combinations are possible in a small pilot; each action checks its specific permission and compares actor identifiers against prior decisions. Full technical break-glass is separate from operational roles, time-bounded, audited and requires after-action review. Private notes, raw locations, decision history and reporter receipt digests never appear in publisher evidence summaries; provide a reviewed evidence class/reference indicator and proposed generalized segment.

Use least-privileged DB grants for public, staff, intake and maintenance execution paths. Use explicitly scoped routines and revoked PUBLIC privileges; where definer context is necessary, set search path and fully qualify relations, validate inputs and use dedicated owner without login. The public application connection never acquires private DB privileges. Browser request identities have no direct database table access. Use RLS as a secondary control wherever browser-facing roles might exist, rather than relying on a privileged server SDK to enforce RLS. Test unauthenticated, lower-assurance, revoked, wrong-pilot and valid publisher identities against both route and direct grants in staging.

- [Schema roles and publication boundary](../06-database/schema.md)
- [Platform Auth and RLS references](../05-system-architecture/technology-sources.md)
