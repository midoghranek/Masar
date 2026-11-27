# Functional and non-functional requirements

P0 gates pilot release. P1 may enter a controlled pilot with a documented manual fallback. Test identifiers and acceptance procedures are in [Stories and acceptance](stories-acceptance.md).

| ID | Priority | Requirement | Verification |
|---|---|---|---|
| P-01 | P0 | Show the safe-stop and non-emergency messages before intake, in Arabic and English | AT-01 |
| P-02 | P0 | Collect minimum structured input without account, media, contact details or compulsory GPS | AT-02 |
| P-03 | P0 | Validate coverage, category version and input bounds server-side | AT-02 |
| P-04 | P0 | Accept a retried identical submission once with stable receipt handling | AT-03 |
| P-05 | P0 | Offer private state-only status and withdrawal via protected receipt | AT-04 |
| P-06 | P0 | Restrict staff surfaces to authorized MFA sessions | AT-05 |
| P-07 | P0 | Triage and deduplicate through logged human decisions | AT-06 |
| P-08 | P0 | Require independent evidence for a verified case | AT-06 |
| P-09 | P0 | Require privacy review and a separate authorized publisher before public visibility | AT-07 |
| P-10 | P0 | Publish only active, verified infrastructure hazards at approved segment precision | AT-07 |
| P-11 | P0 | Provide equivalent map and list filtering with accessible controls | AT-08 |
| P-12 | P0 | Explain freshness, coverage and the meaning of verified | AT-08 |
| P-13 | P0 | Withdraw stale, resolved, disputed or privacy-sensitive records and invalidate public copies | AT-09 |
| P-14 | P0 | Constrain abuse without counting submissions as independent evidence | AT-10 |
| P-15 | P0 | Remain usable under low bandwidth, denied location and map loading errors | AT-11 |
| P-16 | P0 | Meet adopted accessibility and Arabic RTL requirements | AT-12 |
| P-17 | P0 | Prevent restricted data leakage through receipts, logs, analytics, cache and public endpoints | AT-13 |
| P-18 | P1 | Summarize only safe pilot operational counts with denominators | AT-14 |
| P-19 | P0 | Display mapping and data attribution on all applicable views and exports | AT-15 |
| P-20 | P0 | Operate without privileged external records | AT-16 |

## Service expectations

Report acceptance must survive routine retries and cannot depend on background jobs completing first. Public requests reflect withdrawal immediately after commit. Open online views refetch within five minutes and on focus or reconnect. See [Release gates](../12-testing/release-gates.md). List and report flows must function without fetching a map bundle. Accessibility acceptance is WCAG 2.2 AA, measured by automated and manual tests. Expiry is enforced by the public read path even when scheduled processing is delayed.
