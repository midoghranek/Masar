# MVP implementation backlog

**Status:** Proposed execution order. P0 blocks the corresponding launch gate and P1 is prioritized after MVP safety functionality. Effort estimates appear in the [phase roadmap](phases.md). Dependencies are required evidence or completed work. Technical references include [architecture](../05-system-architecture/system-architecture.md), [schema](../06-database/schema.md) and [API contracts](../07-api/api-contracts.md). Start with synthetic data. The [pilot gates](pilot-gates.md) govern live enrollment.

| Ticket | Phase / priority / owner | Deliverable and acceptance criteria | Depends on | Required verification |
| --- | --- | --- | --- | --- |
| MASAR-001 | 0 / P0 / Research | Log and compare at least two pilot areas using geographic coverage, feasible verification, representation, cost and accessibility. Recommend one with named owner and documented boundary | — | Decision replay from source evidence and site walkthrough |
| MASAR-002 | 0 / P0 / Privacy | Create source provenance and rights register with version, permitted uses, unresolved terms and approval decisions. Unconfirmed sources blocked from production assumptions | — | Analyst and counsel desk review of representative datasets |
| MASAR-003 | 0 / P0 / Operations | Establish verification rubric, staffing plan, coverage hours and escalation ownership. Cadence survives a staff absence without publishing unreviewed material | 001 | Tabletop pending volume spike and independent evidence disagreement |
| MASAR-004 | 0 / P0 / Product | Validate one Arabic stationary intake and mapless browse flow with intended users across capability and connectivity levels. Record tasks, observed failures and remediation | 001 | Moderated accessibility and low-bandwidth sessions with synthetic data |
| MASAR-005 | 1 / P0 / Engineering | Record architecture, data boundaries and threat review. Approve deployment region, mapping provider terms and fallbacks before live data | 002, 003 | Architecture walkthrough and data-flow privacy review |
| MASAR-006 | 1 / P0 / Engineering | Provision isolated environments, fake fixtures, deploy previews from versioned code and restrict production promotion. Preview cannot read live data | 005 | CI pipeline smoke test and test credentials rejected in production |
| MASAR-007 | 1 / P0 / Data | Version bounded pilot segments, hazard taxonomy and synthetic fixtures. Reject out-of-area reports and hold uncertain assignments for review | 001, 002, 005 | Boundary, parallel-road, short-segment and ambiguous-location fixtures |
| MASAR-008 | 2 / P0 / Engineering | Add private report, decisions, public projection and job data model. Ordinary readers have only published fields and no query path to private rows | 006, 007 | Apply migrations to clean and prior schema, query under each role and replay transaction failures |
| MASAR-009 | 2 / P0 / Engineering | Implement anonymous category, location, observation time and optional bounded text intake. Validate schemas, limit abuse, strip sensitive logging and create one report for a successful idempotency scope | 008 | Duplicate and concurrent retries, malformed payloads, retry after interruption, log inspection |
| MASAR-010 | 2 / P0 / Engineering | Issue private opaque status receipt through a narrowly scoped endpoint. No personal account, private coordinates or evidence disclosure in response | 009 | Scope, expiry, key redaction and unauthorized token tests |
| MASAR-011 | 2 / P0 / Engineering | Add staff enrollment, MFA, revocation and role enforcement. Denied requests produce no side effects. Raw location access and decisions use auditable staff operations | 006, 008 | Role and session matrix, suspended staff denial, token leakage checks |
| MASAR-012 | 2 / P0 / Operations and Engineering | Add moderation queue with evidence and duplicate handling. Prevent conflicting concurrent decisions and hold unverifiable reports from public output | 003, 008, 011 | Two-reviewer conflict, evidence downgrade, duplicate linkage, denied state-transition tests |
| MASAR-013 | 2 / P0 / Data and Engineering | Project only verified, approved and active hazards to controlled public segment fields. Withdrawal, expiry, resolution and hide invalidate public data | 007, 008, 012 | Publication boundary fixture set and stale-cache regression suite |
| MASAR-014 | 2 / P0 / Product and Engineering | Implement public area list and optional map with list parity, safe language, provider attribution, freshness and stale-data states | 004, 013 | Arabic RTL and keyboard checks, map tile failure, no precise point shown, screen reader walkthrough |
| MASAR-015 | 2 / P0 / Product and Engineering | Implement usable report and receipt interaction with denied geolocation fallback, directional safety wording, validation and submit confirmation. No background posting | 004, 009, 010 | Slow device and interruption journey, browser cache/private data test, both locales |
| MASAR-016 | 2 / P0 / Privacy and Engineering | Apply lifecycle cleanup, retention enforcement, scoped access audit, public cache purge and user withdrawal process | 002, 008, 010, 011, 013 | Fake clock, backup restore and purge replay, audit redaction, deletion deadline alarm |
| MASAR-017 | 2 / P0 / Operations | Add lag and queue dashboards, intake pause and public suppression controls with staffing and escalation procedures | 011, 012, 013 | Alert delivery drill, rollback, live-like suppression, recovery and handover |
| MASAR-018 | 2 / P0 / QA | Run readiness suite covering abuse controls, private and public transitions, load, accessibility and low-bandwidth constraints. Evidence approved by owners | 014, 015, 016, 017 | Full prelaunch regression, concurrent review, peak ramp, restoration, device matrix |
| MASAR-019 | 3 / P0 / Research | Register pilot windows, process metrics, exclusions, data permissions, coverage and review cadence before enrollment | 001, 003, 004, 018 | Tabletop metric reproducibility and minimum-sample failure handling |
| MASAR-020 | 3 / P0 / Operations | Run staffed pilot with control log and weekly sampling. Publish scope and limitations, evaluate gates and record proceed/repeat/pause decision | 018, 019 | Audit publication sample, privacy events and evidence bundle |
| MASAR-021 | 3 / P1 / Product | Validate resident-facing route to request a correction with no requirement to disclose identity; connect requests to moderation ownership. Required corrections already have a documented staffed channel before pilot opening | 012, 014 | Anonymous safe correction scenario and status copy review |

Ticket shorthand such as `007` refers to `MASAR-007`. For implementation, link the governing spec, list known open questions and carry forward acceptance criteria exactly as approved. Stop changes that would extend intake to crash reports or attachments, publish raw points, add notifications aimed at active drivers or introduce privileged data dependencies.

## Requirement traceability

Use [product requirements](../03-product/requirements.md) and [acceptance procedures](../03-product/stories-acceptance.md) as the release assertions. This table connects them to implementation ownership without redefining their behavior.

| Product requirements | Implementation tickets | Release evidence |
| --- | --- | --- |
| P-01, P-02, P-03, P-04, P-05 | MASAR-007, MASAR-009, MASAR-010, MASAR-015, MASAR-016 | AT-01 to AT-04 |
| P-06, P-07, P-08, P-09, P-10 | MASAR-011, MASAR-012, MASAR-013 | AT-05 to AT-07 |
| P-11, P-12, P-15, P-16, P-19 | MASAR-014, MASAR-015 | AT-08, AT-11, AT-12, AT-15 |
| P-13, P-14, P-17 | MASAR-008, MASAR-009, MASAR-010, MASAR-013, MASAR-016, MASAR-017 | AT-09, AT-10, AT-13 |
| P-18, P-20 | MASAR-001, MASAR-002, MASAR-005, MASAR-017, MASAR-019 | AT-14, AT-16 |

Policy tests extend past the application acceptance suite. MASAR-019 and MASAR-020 exercise uncertainty language, claim review and source fitness against a prespecified evaluation. MASAR-022 through MASAR-024 block advanced analysis until provenance, release rights, valid exposure and disclosure controls pass. MASAR-025 and MASAR-028 place future safety messaging and future media behind dedicated release checks.
