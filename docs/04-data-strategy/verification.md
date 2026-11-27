# Data verification and confidence

**Owner: moderation lead · Protocol v1.0**

Confidence describes the evidence supporting a condition's existence and location. It is separate from potential severity, safety risk, visibility and report queue position. Do not convert an internal confidence label into a probability.

| Internal evidence label | Criteria | Allowed action |
| --- | --- | --- |
| `unverified` | One submission or insufficient reliable evidence | Triage, protect data, request safe verification internally, close with reason if unsupported |
| `corroborated` | Multiple distinct observations that staff consider plausibly independent, or partial documentation | Raise review priority only; anonymous reports cannot prove independent identity |
| `verified` | Current and geographically consistent observation by trained staff/field enumerator under protocol, or attributable permissioned documentary evidence checked by staff | Eligible for separate publication decision once category, segment and privacy conditions pass |

## Procedure

1. Validate input, pilot boundary and supported taxonomies. Queue plausible items as `pending_review`. Suppress suspicious bursts from evidence counts while preserving required audit and separating abuse signals from verification.
2. Reviewer checks wording for personal data, category, location accuracy and indication of urgent danger. Route unsupported emergency reports to the approved disclaimer and close without publication. Never ask a person to approach danger.
3. Surface candidate duplicates using [candidate rules](duplicate-detection.md). Record adjudication, evidenced location, category, date and reviewer decision. Use a field visit only where the route is approved and surveyor can observe without stopping unsafely or entering the road.
4. Set `verified`, `rejected`, `duplicate` or `withdrawn` when the disposition is complete. Verify the condition and active timestamp separately from its submission. A duplicate links to a canonical item without becoming a new condition.
5. Choose an approved generalized segment and no public raw text. A separate publisher checks visible payload, context, current validity and privacy. Keep a hazard hidden when the generalized segment would disclose a protected place or an unsupported match.
6. Recheck stale items and expire them if evidence is not current under the [product moderation workflow](../03-product/moderation.md). Reopening requires refreshed verification and new review, with a journaled reason.

## Quality sampling

Each week sample at least 10 published decisions or all if fewer, plus a sample of rejects and duplicates. Compare category, public segment, evidence freshness and privacy compliance. If a sampled item exposes identifying information, hide it and invoke incident response immediately. Review mismatches by category and reviewer training, never by popularity. Retain audit evidence only for the approved period.
