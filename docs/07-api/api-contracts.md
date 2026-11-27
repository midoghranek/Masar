# API contracts

**Status:** implementable v1.0 contract. The app exposes a same-origin API; the hosted database API is not a public interface. Client and server share boundary schemas and use runtime validation. Governance approves contract changes. JSON UTF-8 only (GeoJSON media type optional for hazard collections); UTC RFC 3339 timestamps for private records, calendar-date precision in public payloads. Errors include a stable `code`, human-safe message, `requestId`, and optional `fieldErrors` with allowlisted field names only. Never echo private inputs or tokens.

| Method and route | Request | Response and policy |
| --- | --- | --- |
| `POST /api/v1/reports` | JSON below, with `Idempotency-Key` as header (cryptographically random 128-bit minimum, base64url; 24h scope) | `201` {receiptToken, status, receiptExpiresAt}; exact safe replay returns `200` same receipt and updated status. No-store. |
| `POST /api/v1/report-status` | {receiptToken} | `200` {status}; unknown, invalid-existence or expired token returns generic `404`. No report ID, evidence, reason or location. |
| `POST /api/v1/report-withdrawal` | {receiptToken} | `200` {status: "withdrawn"} after change and precautionary hide transaction; same response on repeated authorized request. No-store. |
| `GET /api/v1/hazards` | Optional validated `bbox=west,south,east,north`, `category`, bounded `limit` (1–200; default 50), signed opaque `cursor` | `200` {type: "FeatureCollection", features, nextCursor, asOf}. Omit bbox for pilot-wide ordered list. No-store. |
| `GET /api/v1/hazards/{id}` | UUID public publication ID | `200` eligible Feature; generic `404` for unpublished, terminal or unknown. No-store. |
| `GET /api/v1/segments` | Signed `cursor`, `query` (max 80 chars), sorted by approved label then ID; `limit` 1–50 | `200` {items: [{id,labelAr,labelEn}], nextCursor}. Pilot-scope mapless segment options, no coordinates in response. |
| `GET /api/v1/staff/reports` | Scope from staff memberships, `status`, opaque `cursor`, `limit` 1–50 | `200` {items: [{id,category,status,confidence,receivedAt,version}], nextCursor}; private no-store. |
| `GET /api/v1/staff/reports/{id}` | UUID private report ID; permission for its pilot | `200` queue fields plus private location, note, observedAt, controlled decision history and ranked duplicate candidates; staff viewers with aggregate-only role cannot access. |
| `GET /api/v1/staff/reports/{id}/publication-review` | UUID private report ID and publisher permission for the pilot | `200` {reportVersion, category, verificationEvidenceClass, candidateSegments, privacyChecklistVersion, publishable}; strict projection without raw report details. |
| `POST /api/v1/staff/reports/{id}/decisions` | {expectedVersion, action, reasonCode, canonicalReportId?, evidenceReference?, segmentId?, privacySignoff?}; see details below | `200` {reportStatus, reportVersion, hazardId?}; stale write returns `409`. |
| `POST /api/v1/staff/hazards/{id}/decisions` | {expectedVersion, action, reasonCode, evidenceReference?}; `hide` or `resolve` | `200` {hazardState, hazardVersion}; audit and change in the same transaction. |

### Intake shape and idempotency

```json
{
  "category": "surface_damage",
  "location": {"type": "point", "longitude": 30.97, "latitude": 30.79},
  "observedAt": "2026-11-27T09:30:00Z",
  "note": "Illustrative observation at the edge of the roadway"
}
```

The point is an illustrative fixture; configured pilot boundaries determine acceptance. The alternate location variant is `{"type":"segment","segmentId":"<approved UUID>"}`. Use the segment for manual verification rather than treating a midpoint as a surveyed observation; keep selected segment provenance private. The server normalizes any representative point for search and marks its origin for moderation. Categories: `surface_damage`, `lighting_failure`, `crossing_defect`, `sign_signal_defect`, `road_design_obstruction`, `other` (review-only). Observe within the last 30 days for pilot intake; tolerate up to five minutes of clock skew. Trim optional note to at most 500 Unicode code points and reject control characters, excessive size and unsupported JSON fields. Manual evidence or a category selection is never alone sufficient for publication. Reject media/multipart with `415`. Enforce a 4 KiB request body cap on public writes.

Validate and canonicalize input before binding the key to its payload fingerprint. Use keyed fingerprints, atomic uniqueness and deterministic receipt re-derivation from the high-entropy idempotency key plus server secret and report ID within the retry window. Store digests only. Different normalized payload with the same key returns `409 IDEMPOTENCY_CONFLICT`. Expire mapping after 24 hours or on withdrawal, and never silently retry a stale key. Client keeps retry state in the open page and discards it after acknowledgement or expiry. If a response is lost after commit, show safe retry instructions; avoid background submission without confirmation. The expiry returned at submission is the latest possible receipt expiry. Case closure may shorten the actual expiry under the approved retention schedule.

### Staff decisions

- `verify` requires qualifying evidence type/source reference with staff validation; `corroborate` records provisional confidence without publishing; `reject` records an allowlisted reason; `duplicate` requires eligible canonical report ID and same-pilot manual validation.
- `publish` requires approved `segmentId`, current verified evidence, a publisher distinct from every verifying actor supporting this decision, controlled timestamps and a suitable public category. Require `privacySignoff: {checklistVersion, generalizedSegmentSafe:true, fieldsSafe:true, timingSafe:true}` matching the active checklist. Confirm no personal identifiers, no identifiable victims or sensitive pinpointing through segment/context or date, and only curated bilingual fields. If missing, stale or failed, return `422 PRIVACY_SIGNOFF_REQUIRED` and create no publication. Persist sign-off version, result, actor and decision time in the publish decision. Display values come from curated segment and category text. A successful publish advances report version for audit and concurrency without changing its `verified` state.
- `hide` is immediate for credible privacy or integrity concern and requires authorized scope. `resolve` adds eligible closure evidence. Neither exposes a tombstone publicly.
- Staff TOTP assurance and current role are validated on reads and writes. Require same-origin cookie protections on all state-changing staff actions. Body schema and version checks also apply to supervisors.

### Hazards and errors

A public Feature uses opaque publication `id`, generalized MultiLineString `geometry`, and `properties` with `category`, `labelAr`, `labelEn`, `state:"active"`, `confidence:"verified"`, `publishedDate`, `lastVerifiedDate`, `expiresDate`, and no arbitrary JSON. Open online clients refetch at most five minutes apart, on focus and on reconnect. Clear stale overlays while offline. Calendar dates use Africa/Cairo. The server checks the precise expiry instant and publication flag separately. Lists are sorted by publication date/time then ID with an opaque cursor bound to filters and bounded lifespan. An empty valid area returns an empty collection, never a safety assessment. Limit bbox extents to the approved pilot bounding rectangle and reject antimeridian/wrapped values; a viewport partly outside the area may be intersected with the pilot bounds before execution if the resulting query stays within cost limits.

Use `400 MALFORMED_REQUEST`, `401 AUTH_REQUIRED` for staff without credentials, `403 NOT_AUTHORIZED` or scoped generic `404`, `409 VERSION_CONFLICT`, `413 PAYLOAD_TOO_LARGE`, `415 UNSUPPORTED_MEDIA_TYPE`, `422 INVALID_OBSERVATION`, `429 RATE_LIMITED` with Retry-After, and `503 TEMPORARILY_UNAVAILABLE` when serving required data is unavailable. On disabled intake, return `503 INTAKE_PAUSED`; clients keep current-session input and explain the safe return path. Every error response is no-store.

- [Database constraints](../06-database/schema.md)
- [Access control](access-control.md)
- [Operational budgets](../05-system-architecture/observability-and-capacity.md)
