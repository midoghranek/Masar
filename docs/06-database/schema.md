# Database schema

**Status:** logical v1.0 schema for migration implementation. PostgreSQL with PostGIS. UUID primary keys and UTC `timestamptz` unless specified. Physical names below are canonical. Keep typed state value migrations additive until old readers/writers are retired.

| Relation | Key columns and constraints |
| --- | --- |
| `private.pilot_area` | `id`, unique `slug`, `boundary geometry(MultiPolygon,4326)`, `boundary_version`, `intake_enabled`, `publish_enabled`. Validate polygon simplicity/containment during import and prevent overlapping active pilot configurations in v1.0. |
| `private.road_segment` | `id`, `pilot_id` FK, `source_key`, `source_version`, `generalized_geometry geometry(MultiLineString,4326)`, bilingual `label_ar`/`label_en`, `approved_at`; unique source/version/pilot. Versions are immutable when referenced. |
| `private.report` | `id`, `pilot_id`, `category`, `point geometry(Point,4326)`, `location_source` (submitted_point or selected_segment), nullable `selected_segment_id` FK, nullable `note`, `observed_at`, `received_at`, `status`, `confidence`, `version bigint`, nullable `canonical_report_id` self-FK, `closed_at`, `raw_purged_at`. Consistent pilot and non-self checks on duplicate linkage, nullable payload after purge; precise location and note unavailable to public roles. |
| `private.receipt` | `report_id` PK/FK, unique `token_digest bytea`, `digest_key_id`, `expires_at`. No bearer plaintext in storage. |
| `private.submission_key` | `key_digest` PK, `request_digest`, `report_id`, `key_id`, `expires_at`; volatile retry material expires after 24h or withdrawal, whichever occurs first. |
| `private.staff_membership` | `user_id` (Auth subject), `pilot_id`, `role`, `enabled`, `grant_version`. Composite PK across user, pilot and role. Revocation affects every app request. |
| `private.review_decision` | `id`, `report_id`, `actor_id`, `action`, controlled `reason_code`, restricted `evidence_reference`, nullable `privacy_checklist_version` and `privacy_result` (required and passing on publish), `created_at`, `new_report_version`; unique report and resulting version. Append-only except authorized policy-driven anonymization/pruning. |
| `private.hazard_evidence` | Composite `hazard_id, report_id` PK, `verification_decision_id`; FK verifies decision is associated with this report. Stores lineage independently from public response. |
| `private.hazard_publication` | `id` independently generated, `pilot_id`, `segment_id`, `category`, curated bilingual labels, `state`, `published_at`, `last_verified_at`, `expires_at`, `approved_by`, `publish_decision_id` FK, `version`. Check category is publishable, expiry follows verification and segment belongs to pilot. Do not include notes or raw observations. |
| `private.audit_event` | `id`, `actor_id` or system identifier, `action`, object type and scoped internal ID, `occurred_at`, safe result code, origin request ID. Uniqueness for event kinds that must be emitted once per entity version. |
| `private.rate_bucket` | Purpose-specific short-lived keyed digest, window, counter and expiration. Atomic increment with upper bounds and time-indexed deletion. |

`public_read.active_hazard` is a protected, column-explicit view (or a function returning an identical typed projection) over publication rows and their approved segment versions. It includes opaque hazard ID, category, generalized feature geometry, curated bilingual labels, publication/verification/expiry dates in Africa/Cairo, fixed `verified` confidence and active status. It validates pilot publish flag, active state and server-side expiry. Exclude staff IDs, private evidence references, internal sources, detailed location annotations, counts of linked submissions and all notes. Database role used by public read routes sees this projection only. Supabase's generated Data API must have no grants on application-owned schemas.

### Integrity and transactional writes

Use optimistic report/hazard versions at the API and row locks during validation of decisions. Use composite keys/FKs or transaction checks to prohibit cross-pilot evidence/segments. A new report stores payload, receipt and idempotency mapping together. A moderation decision verifies the existing version, valid state and actor scope before inserting any events. Within publish, lock hazard and all supporting report records, require current verified evidence and distinct verifier/publisher, verify approved segment, sign off privacy checks and set expiry with controlled policy. Publication decision and the projection must commit together. The privacy evidence records checklist version, passing result, publisher actor and decision time. Decline approval if unrestricted content, segment context or timing can identify someone. Retain no raw evidence in the sign-off record. Use consistent lock order with withdrawal and expiry. Roll back all rows on constraint or event write failure.

Duplicate links point only to an eligible canonical report in the same pilot. Prevent cycles and duplicate-of-duplicate chains by locking both and requiring the target to have a null canonical pointer. A canonical target's later change is re-reviewed rather than transferring lineage automatically. Preserve status/lineage metadata only while there is an approved purpose. On withdrawal, lock and hide affected active publications pending independent reapproval, remove or anonymize the withdrawn evidence according to policy, and remove associated retry material. On privacy suspension, hide by hazard ID and set audit entry in one transaction.

Pilot retention candidates are 30 calendar days after closure with a hard 90-day cap from ingestion for raw payload and receipt, subject to approved holds. Compute receipt expiry at submission from the cap and shorten it on closure. Overdue pending cases require audited closeout. Throttling and retry material expire within 24 hours, audit retention is 180 days, and backups roll off within 30 days. Apply the approved schedule from [privacy and retention](../10-security/privacy.md) and mark holds and purges separately.

Phase 1 seeds must be synthetic. Check UTC bounds, common geography, uniqueness, optimistic conflict behavior, privilege isolation via direct SQL roles and privacy filters at the HTTP boundary.

- [ERD and state machines](erd-and-states.md)
- [Spatial indexes and generalization](geospatial-indexing.md)
- [Authorization](../07-api/access-control.md)
