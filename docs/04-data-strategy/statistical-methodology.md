# Statistical analysis, bias and uncertainty

**Owner: research lead · Analytical maturity gates**

## A. Pilot descriptions

Publish submission counts, verification disposition and unique verified hazards by approved category, with collection window, pilot coverage and status definitions. Measure verification yield as the share of eligible reports whose disposition is verified after a fixed observation window. Deduplicate retries by idempotency, and report semantic duplicates separately. Follow the [indicator contract](../18-social-impact/measurement-framework.md) to define eligible cohorts and exclusions. Report duplicate, rejected, withdrawn and still-pending totals independently. Calculate time-to-review using received and first reviewed dates, and state how pending reports were handled. Compare subareas using surveyed segments or recruitment reach explicitly and label the result as reporting/verification coverage.

Show coverage gaps on charts. No report or no verified issue means that no eligible instance was observed by that process in that period. High community volume can reflect campaign activity, differential connectivity, louder advocates, commute demand or reviewer capacity. Never label a road dangerous using report volume or present probability from a crowdsourced heat map. Audit report completion and survey coverage by day, place, mode and channel without collecting sensitive demographic information unnecessarily.

## B. Future exploratory analysis

Separate observed crash event counts and outcome counts. Harmonize case definitions and matched denominator/time/geography before calculation. Segment-level motor-vehicle rate example, only when comparable data exist:

`crash rate per million vehicle-km = crash events / (average daily traffic × covered days × segment km) × 1,000,000`.

Use sums of exposure across segments for an aggregate rate. Pedestrian and cyclist estimates require corresponding exposure counts and study-specific protocols. Population rates describe national or regional burden and do not estimate road-level risk. Absent or zero exposure makes the rate unavailable. Never substitute residential population or an OSM road tag as a traffic estimate. Document exposure sampling error and uncertainty and hold publication when denominator coverage is inadequate.

For spatial screening, start with unit-of-analysis testing and network matches, and compare segment lengths and temporal windows. Use clustered points and kernel density only as exploratory diagnostics on appropriate data, with bandwidth, edge effects and mode context disclosed. For future cross-network prioritization compare rates, severe-crash counts and calibrated empirical Bayes metrics only where validation and local crash/exposure histories support them. One abnormal period can regress toward the mean. Publish intervals, consider overdispersion and rely on independent review for rankings and map labels.

## C. Bias and quality controls

Pre-register each metric and its coverage gate, estimate missingness by source and verify linkage precision. Do sensitivity runs with alternative match radii, time windows and minimum eligible coverage thresholds. Report changes in interpretation, model and denominator uncertainty, and subgroup data limitations. Distinguish model intervals such as WHO estimates from administrative reporting gaps and absence of evidence. A descriptive count does not support a causal attribution.

Keep versioned analysis manifests with input hashes where lawful, exact filter rules, output denominators, uncertainty assumptions and method code versions. Invite independent replication with synthetic fixtures before ingesting sensitive data. Follow [data quality controls](data-quality.md) and [open data review](governance-open-data.md) for all release formats. For screening and data systems see E16 and E17 in the [bibliography](../01-research/bibliography.md).
