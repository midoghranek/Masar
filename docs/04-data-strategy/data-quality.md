# Data quality framework and checks

**Owner: data steward · Review cadence: weekly pilot**

| Dimension | Check | Proposed pilot trigger / response |
| --- | --- | --- |
| Validity | accepted records with routable category, coordinates inside pilot and sane timestamps / accepted records | Any invalid row blocks import promotion and creates a reason-coded quarantine record |
| Lineage | public records with auditable evidence, dataset version and publication actor / all public records | 100%; if any are missing, hide those entries and investigate release path |
| Spatial quality | sampled segment assignments consistent with surveyed road and level / sampled assignments | Target 95%; halt the affected zone when stacked geometry or private exposure is involved |
| Freshness | active hazards with verification within expiry rule / active hazards | 100%; expire stale entries and review failed job or outdated evidence |
| Consistency | paired reviewer category agreements / double-coded sample | Target 85%; retrain for recurring boundary cases and repeat a paired test |
| Uniqueness | duplicate hazards in audited canonical sample / sampled canonical records | Target under 5%; investigate candidate recall and repair affected aggregates |
| Coverage | audited eligible segments observed / baseline eligible segments, by stratum | Publish coverage and changes. Plan outreach or survey coverage gaps |
| Privacy | public payload scans and human sample reviews | Any suspected disclosure triggers unpublish and incident response |

Targets are proposed acceptance thresholds, not achieved measurements. Show numerator, denominator, time window, scope and version each week. Return “insufficient observations” for zero or tiny denominators when percentages would mislead. Use stable fixture sets that include unknown values and conflicting sources. Compare sources and data generations separately before aggregation.

## Repair workflow

Open a reason-coded steward ticket when a trigger fires. Identify the impacted release and records without pasting raw text or coordinates into issue trackers. Quarantine imports or hide projections before correcting underlying mappings. Perform a scoped replay and compare expected counters. Steward signs off and records public correction if a release already escaped. Promote revised thresholds only after review by research and operations.
