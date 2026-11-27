# Operations runbooks

Operations lead maintains command links and production dashboards in approved internal space. Each action below is auditable. Use the incident channel and never paste credentials, tokens, records, private coordinates or personal notes.

| Situation | Diagnose | Contain | Verify recovery |
| --- | --- | --- | --- |
| Bad or private hazard publication | Find public hazard ID and projection revision; check prior responses, tiles and export manifests | Set hidden, stop export, suppress dependent list/map cache, alert privacy lead | Check unauthenticated list, detail, generated metadata and available exports; a second responder confirms clean projection and timestamps |
| Queue delay or reviewer absence | Compare oldest untriaged age, open work by priority, intake rate and planned coverage | Route to backup reviewer; pause outreach and pause form if safe review cannot keep up | Validate new receipt and bounded queue; reopen only after clearance from operations |
| Map provider down | Check tile/error telemetry, vendor uptime, quota, API and list separately | Disable failing basemap/style, serve list and location fallback according to configured pilot options | Verify Arabic list, attribution and safe pinned reporting behavior; restore provider with budget guard |
| Database or write outage | Inspect write failures and read projection age, confirm schema and dependencies | Set intake read-only; retain public data only within safe freshness limits; stop publishing if authority unavailable | Submit one authorized synthetic report and inspect receipt and queue; clean up test record |
| Worker stuck or backlog | Inspect oldest outbox/queue event, attempts, event type and lease expiry | Stop unsafe worker, retry known transient errors with backoff and idempotency; quarantine repeated failure | Replay one synthetic job, reconcile expected side effects; confirm no duplicate release |
| Suspected abusive submission surge | Compare volume to historical time-of-day and corroboration patterns without attaching fingerprints | Apply scoped quota and group cases privately, pause intake if necessary | Legitimate shared-network sample can submit; public data remains independent of volume |
| Expiry or deletion lag | Compare due records with retention job watermark and backup expiry manifest | Pause affected publication/export; run designated bounded replay after access check | Confirm record, indexes, projections, cache and restore tombstone policy, then record counts and sign-off |

Daily checks cover service uptime, aged reports, moderation staffing, projection freshness and expiry job. Weekly checks cover appeal sample, audit access sample, false-positive throttles, provider spend and alternate operation. Monthly checks cover key rotation readiness, membership review, decommissioned access, rights channels, records retention and continuity evidence.
