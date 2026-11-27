# Security architecture and release checks

| Boundary | Required control | Verification |
| --- | --- | --- |
| Public intake | Server-side schema and pilot polygon checks, size caps, text encoding, body limits, quota checks and stable retry semantics | Oversize, malformed, off-boundary, duplicated and concurrent submissions tested |
| Receipt | At least 128 bits from a cryptographic random source, store only a digest in the receipt registry, no secret in URL, staff screen, analytics or logs | Inspect headers and render paths; ensure unknown and expired secrets share the same response |
| Staff access | Invite-only, named accounts, MFA verified server-side, scoped authorization on every read/mutation, short privileged sessions, immediate access removal | Test denied cross-role and cross-geography access on both API and database paths; demonstrate session revocation |
| Staff writes | Same-origin and CSRF protections for cookie sessions, transactional updates and guard against stale record versions, audit reason | Replay and concurrent moderator tests prove stale edits cannot overwrite decisions |
| Persistent storage | Restricted report schema and public read projection, least-privileged runtime and worker access, encrypted traffic and backups | Public role cannot select source tables, privacy sentinel payloads cannot appear in public outputs |
| Application runtime | Strict transport and content policy including explicit tile origins, clickjacking protection, secret injection from approved stores | Review production policy with map and Arabic/list fallback enabled |
| Private responses | No browser or shared-cache storage, fixed error bodies, redacted operational logging and trace allowlist | Playwright proxy capture confirms headers and no sensitive variables in telemetry |
| Change delivery | Dependency locking, dependency and secret scanning, reviewed migrations and authenticated release account | Audit deployment rights, require sign-off for change in data flow or schema exposure |

Key owners review membership monthly and at staff departure. Revoke tokens before investigating compromised sessions, then inspect access logs. Backup operators receive backup access only, and emergency use requires a recorded reason and post-use review. Production secrets stay on approved servers and must never appear in frontend configuration or CI output. Use separate non-production accounts and synthetic data in previews.

Log clear control outcomes such as timestamp, bounded actor identifier, event type, object identifier and decision code. Preserve audit integrity with append-only application permissions. Keep service logs free of full location, description, token, cookies and unnecessary network identifiers. Record raw access event IDs in a restricted sink.

Incident containment actions have documented owners and an exercise before launch. See [threat model](threat-model.md) and [incident response](../14-operations/incident-response.md).
