# Backup, recovery and continuity

**Pilot objectives:** RPO ≤24 hours and RTO ≤8 hours after declaration of a recoverable single-region failure. These are planning targets pending successful simulation. Lost report receipts cannot be reconstructed from user handles because there are no public accounts. Warn possible affected users via approved status channels without exposing individual submissions.

### Backup design

- Use managed daily backups (published Supabase Pro backup access covers the last seven daily backups) plus encrypted independent regular snapshots sufficient to meet the RPO. Validate exact protected Auth, DB, extensions and grant contents. Export portable schema, data and deployment config; if approved export omits managed metadata, record reconstructible Auth config and staff reinvitation plan separately. The public pilot includes no user media storage.
- Keep independent backups for at most 30 days, subject to reviewed retention and any approved legal hold. Vault key custodian and recovery operator are distinct. Backup identity has limited destination and encryption rights; restoration role is time-bound. Record access and automatic expiry.
- Maintain a policy-compliant list of suppression/deletion events in a separate recovery control store, using necessary internal IDs and deadlines only, to avoid reintroducing removed data on restore. Exercise restoration of key rotations and receipt digest key IDs. Do not republish a pre-withdrawal projection on recovery.
- Monitor freshness independently, register restore time and verify backup integrity without exposing report contents. If provider backups lack the needed coverage, schedule an approved daily export with bounded credentials and prove restore with the least privilege grants.

### Restore playbook

1. Declare incident and start the RTO clock. Disable report intake and all hazard publication if evidence is stale or data integrity is uncertain. Keep static public messaging and operator communications available.
2. Identify compromise scope; rotate credentials and pause scheduled jobs. Select the newest verified, approved restore point. Stand up a private restore target. Restore schema/database roles and data, then apply any compatible migrations and configure Auth and key ring. No real production data in developer previews.
3. Reapply valid suppression and retention records before public traffic. Validate spatial extension and representative snapshots, row counts and version, no raw public fields, MFA and grants, scheduler isolation, private network routing and receipt issue/status. Confirm deliberately hidden fixtures remain hidden and cross-pilot scope stays denied.
4. Record gap from last known durable write and estimate affected writes in aggregate. Switch DNS/app after operator and privacy owner approve the target. Monitor for at least one hour, re-enable jobs progressively, and expire all restore copies and credentials.
5. Document actual RTO/RPO and corrective work. Rehearse before first public pilot and quarterly thereafter, alternating provider backup and independent restore. Pilot launch gate fails until a full restore stays within objectives and withheld content remains withheld.

- [Platform backup evidence](../05-system-architecture/technology-sources.md)
- [Deployment and fail-closed behavior](deployment.md)
