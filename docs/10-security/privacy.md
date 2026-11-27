# Privacy by design

Minimize collection at the form. Ask for an infrastructure category, a location tied to the physical hazard and a short observation. No reporter account, background location, journey history, photos, vehicle plates, victim details, contact details or marketing analytics are needed for pilot intake. Precise geolocation is prompted only upon request and manual placement remains available. Anonymous submission means an account is unnecessary. Technical signals, raw geography, and accidental identifiers in notes still warrant privacy protection.

| Data | Why collect | Access and disposal design |
| --- | --- | --- |
| Raw report position and notes | Assign and verify the infrastructure observation | Restricted case access, structured canonical hazard only, purge according to the signed schedule |
| Receipt digest | Prove status access for this submission | Lookup-only, deletion and revocation supported, never add to telemetry |
| Rate-limit signal | Reduce coordinated abuse and protect availability | Transient and purpose-specific, short expiry, approved cache and no enrichment or cross-site tracking |
| Staff profile and audit | Accountability and safe operations | Named accounts, internal access and limited retention, segregated from public data |
| Public hazard projection | Communicate verified infrastructure conditions | Generalized geometry and structured text, expiry enforced, revocable centrally |
| Rights or complaint correspondence | Assess a request and record outcome | Separate restricted channel and storage, separate expiry and redaction |

Candidate pilot defaults for review are 30 calendar days after case closure capped at 90 days from ingestion for raw reports and receipt digests, up to 24 hours for throttling signals, 180 days for restricted audit and 30 days for backup roll-off after backup creation. Cases still pending at 90 days need a documented closeout before purge unless an authorized legal hold applies. Public hazard expiry follows verification freshness and removal policy separately. The privacy lead resolves any conflict with statutory requirements before live collection. Make the signed schedule deployment configuration with a version, legal-review date, data class, purpose, deletion deadline and owner. Run automated expiry daily and alarm on overdue records. Apply removal to queues, indexes, materialized projections and caches. Keep a minimally identifying tombstone only if necessary to prevent data resurrection. Reapply approved deletions before a restored database becomes queryable. Log completion using aggregate counts and internal case references.

Provide Arabic and English notice with controller identity, purpose per field, disclosures, provider location classes, retention and rights contact. For requests, privacy staff use the receipt as proof of submission control within its limited scope, or ask for proportionate alternative proof. A receipt provides no rights to other individuals’ data and no access to raw fields through the status API. Do not solicit national ID by default. Record response and reason for any denial or scoped legal hold, limit holds to authorized records, and review them at set expiry.

Prepilot test: submit synthetic identifiable text and coordinates; prove the public surface contains neither; then remove the record and prove subsequent lookup, background retries and isolated recovery do not resurrect it. Obtain sign-off for provider transfers before collecting real data. See [legal review](../11-legal-ethics/egypt-legal-review.md).
