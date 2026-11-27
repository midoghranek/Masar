# Observability, performance and capacity

**Status:** all quantities in this file are pilot planning assumptions and alert objectives. They are neither observed usage nor vendor SLAs.

| Objective | Pilot target | Measurement |
| --- | --- | --- |
| Mapless first page | p75 largest contentful paint ≤2.5 s on defined lab mobile profile; initial JS ≤150 KiB compressed before consented map load | A Phase 1 fixture with one pilot area, mid-range Android and slow 4G emulation. Also report p75 production aggregate analytics if approved. |
| Map bootstrap | Public hazard list available while map initializes; first overlay shows ≤5 s p75 with approved tile service | Synthetic browser check plus documented equipment/network profile. Tiles block map only. |
| API | p95 ≤400 ms for list/detail and ≤800 ms for valid report submission server-side, incl. DB but excluding browser and tile transfer, tested at 20 RPS mixed | Staging k6 or equivalent with per-route latency/error percentiles; realistic pilot polygons and points. |
| Availability | ≥99.5% monthly for public information and eligible report intake when their feature flag is on | Synthetic read and safe no-write intake health probes; track provider error separately. |
| Review | Apply the [pilot turnaround target](../18-social-impact/measurement-framework.md#indicator-contract); escalate unassigned work that approaches the staffed-day limit | Bucketed aggregate age and assigned shifts in Africa/Cairo. |
| Privacy operations | Immediate hide on next API fetch; retention run detected overdue within 24 h | Synthetic hidden/expired fixtures, scheduled maintenance outcomes. |

Pilot scenario: 10,000 monthly users × 3 sessions = 30,000 sessions, with 40% opening the map. At 20–40 tile requests per map session that is 240,000–480,000 tile requests before accounting for repeat cache behavior and styles/fonts. Validate actual provider billing unit separately. Up to 1,000 reports/month × 4 KiB of estimated text+metadata = ~4 MiB/month of raw report rows before indexes, decisions and overhead. Use a 100,000 historical-row fixture to exercise duplicate queries and retention, with 10,000 segments and 5,000 published hazards. Baseline 20 RPS mixed peak, 40 RPS brief burst, 5 concurrent staff. The API should cap collection at 200 items and support mapless listing.

Promote only with typed counters for endpoint class, response class, DB latency, pool utilization, rejected content-type counts, queue age, scheduler freshness and synthetic availability. Alert sustained 5xx >2% for 5 minutes with enough volume to avoid one-off noise; low traffic uses two consecutive failed synthetics. Warn pool utilization >70% for 15 minutes and review if API p95 exceeds targets on repeated weekly tests. Freeze public publish if a test detects private field leakage. Use allowlisted structured fields and coarse metric dimensions. Drop raw URLs, headers, SQL parameters, browser fingerprints and points from traces and logs.

First tune query plans and pool limits, lazy-load maps and cap result sizes. When geometry payloads saturate budgets in measured cohorts, evaluate vector tiles with active-only source and purge verification. Consider read replicas for public projections only if lag cannot undermine visibility gates. Adding a worker or another database requires a documented capacity incident, design review and rollback plan.

- [Load profile cost and assumptions](../13-infrastructure/costs.md)
- [Index plan](../06-database/geospatial-indexing.md)
