# Quality gates and verification drills

| Gate | Minimum evidence | Approval |
|---|---|---|
| Pull request | Lint, types, relevant unit tests, schema/contract tests, no sensitive fixtures, migration review as applicable | Engineering reviewer |
| Staging readiness | All applicable P0 tests pass and sample publication uses synthetic cases only | Engineering and product |
| Pilot intake activation | MFA and revocation exercised, legal and disclosure review complete, no precise location in analytics, backup restore tested | Operations, privacy and safety leads |
| Pilot publication activation | Independent evidence, distinct publisher and privacy approval tested, public allowlist verified, takedown rehearsal passed | Safety and privacy leads |
| Expansion | Coverage evaluated, operational load within funded staffing, accessible flows validated, incidents and biases reviewed | Project steering group |

## Withdrawal drill

Publish a synthetic staging hazard and fetch list, map and detail from a clean client. Withdraw it while a cached session remains open. Verify all new requests stop serving the record immediately once withdrawal commits. Verify already-open online views refetch within five minutes or immediately upon focus and reconnect. Verify offline overlays hide stale hazards. Confirm a paused worker cannot make expired records appear. Run the kill switch if invalidation fails, verify affected public routes default safe, and record timestamps and device/build evidence.

## Backup and privacy drill

Exercise restoration in a segregated environment. Reconcile deletion and withdrawal events before restored data can serve public or staff traffic. Verify audit metadata is sufficient to reconstruct an authorization decision without preserving prohibited input. Confirm test restore secrets are isolated and cleanup occurs according to recovery policy.

## Irreversible public release decision

Record build SHA, migration revision, evidence date, open P0 defects, on-call coverage and sign-offs. Check public emergency language and source attribution in both locales. If a P0 fails after launch, suspend the affected functionality, open an incident and repeat the gate after remediation.
