# Risk-based test matrix

[Product acceptance](../03-product/stories-acceptance.md) specifies user-level outcomes. Run the corresponding scenarios below in staging before pilot release.

| Area | Positive and negative cases | Evidence |
|---|---|---|
| Intake safety (AT-01, AT-02) | Report screen before permission prompt. Valid no-GPS intake. Invalid date, unapproved category, unsupported media MIME/fields, note beyond limit, boundary outside pilot. | Browser video with test-only data, API asserts |
| Retry (AT-03) | Two identical attempts in flight, response lost after durable accept, same key with changed body. | Row count of one and stable replay outcome |
| Receipt (AT-04, AT-13) | Valid status and withdrawal, invalid/expired token, no history/referrer/log trace, no other report facts. | Route test and browser/cache review |
| Access (AT-05) | Reviewer, publisher, admin and nonstaff sessions, stale/absent MFA, disabled account, direct mutation calls. | Permission matrix results |
| Evidence (AT-06, AT-07) | Correct duplicate link, parallel carriageway stays distinct, insufficient evidence held, verifying actor cannot publish, unchecked generalization blocked. | Audit snapshots and public endpoint asserts |
| Exposure (AT-07, AT-13) | Synthetic exact coordinates and private markers absent from public list, map, detail, telemetry, shared cache, static artifacts and service-worker caches. | Artifact scan, payload comparison |
| Browse (AT-08, AT-15) | Same category and zone filter across map and list, empty filters and no coverage, current source attribution at mobile width. | Browser fixtures and locators |
| Withdrawal (AT-09) | Resolved/stale/privacy withdrawal, already-open map and list plus detail, interrupted invalidation, expired record with worker paused. | Timestamped withdrawal probes |
| Abuse (AT-10) | Capped burst, benign residents on a shared IP, repeated report groups, intake throttling and fairness review. | Threshold and queue traces with synthetic identities |
| Resilience (AT-11, AT-16) | Slow network, map scripts blocked, out-of-order retries, no external institution endpoints, no tile provider. | Controlled outage recording |
| Accessibility (AT-12) | Keyboard, labeled fields, screen-reader errors, long Arabic strings, 320 CSS px reflow, no drag requirement. | WCAG evidence matrix |
| Aggregate safety (AT-14) | Small-area suppression, denominator integrity, coverage-change annotation, no excluded row reconstructable from totals. | Reviewer sign-off and release manifest |

## Priority defects

A privacy leak, false publication, inaccessible primary action, injury-risk interaction, publication that survives safety takedown, or unbounded private-data retention blocks release. Cosmetic changes that do not affect critical journeys may be logged for follow-up. Each accepted exception has an owner, expiry and documented rationale.
