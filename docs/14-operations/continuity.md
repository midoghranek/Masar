# Continuity and disaster recovery

Pilot objectives are **RPO 24 hours** for committed records and **RTO 8 hours** for restoring core service to a validated state after a declared disruption. These are test targets, subject to provider capabilities and team coverage. Safety copy and a truthful unavailable state are served independently where practical. Keep anonymous read access on a validated public projection during controlled intake outages only while its freshness and provenance remain acceptable.

## Backup and restore drill

1. Use encrypted daily backups in approved storage with restricted identities and access audit. Record snapshot UTC time, database/schema version, backup type, expiry date, manifest checksum and restore owner. 30-day backup roll-off is a candidate subject to counsel. Track backup location and subprocessors as transfers.
2. Restore to a segregated environment with disabled jobs, restricted identities, no public network projection and regenerated secrets as necessary. Record disruption and recovery start times.
3. Verify schema extensions and constraints, compare table-level counts and critical invariants, examine reopened report state, check geometry validity and compare manifest checksum. Recreate projection from authoritative sanitized records. Reconcile outstanding deletion, expiry and withdrawal marks before running jobs or public reads.
4. Run authorization fixtures and synthetic receipt tests. Verify only approved generalized segments public, stale or hidden hazards absent, and safety copy accessible. Validate backups and migration compatibility independent of normal deploy identity.
5. Incident lead and second approver authorize cutover. Check previous public URLs and cache purge status. Measure lost interval relative to the last recoverable point, total core recovery time, and corrective actions. Reopen with stale content suspended until inspection passes.

Prove quarterly that an approved operations responder can restore without reliance on one person's account. Rehearse before pilot, after restore architecture changes and after real incidents. If backup restore fails RPO or RTO, keep write availability gated pending remediation and republish read-only content only after privacy checks. If receipt-bearing reports were lost, provide neutral support guidance without revealing identifiers.
