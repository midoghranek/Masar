# Social impact measurement framework

**Version** v1.0 · **Status** Proposed targets to freeze before pilot · **Owner** Research lead

MASAR tests whether residents can submit observations safely, whether verification produces useful public information, and whether shared priorities prompt action. Remediation is an observed infrastructure outcome. Reduced injury risk and fewer crashes are long-term hypotheses with separate evidence requirements. The WHO and UN Global Plan provides the broader Safe System context ([evidence bibliography](../01-research/bibliography.md)).

## Indicator contract

Weeks use Africa/Cairo cutoffs. Store event timestamps in UTC and include the cohort window, extract date and rule version in reports. Count unique reports after protocol retry/idempotency and exclude load tests, demos and confirmed automation abuse from process cohorts. Retain distinct counts for reports and hazards. Public aggregates undergo disclosure review.

| Metric and dimension | Numerator and denominator | Proposed pilot target or interpretation |
|---|---|---|
| Core task usability | Participants who safely submit a synthetic report unaided ÷ participants attempting the scripted task | ≥80%, with sample size and completion by relevant accessibility group reported where disclosable |
| Safe-use comprehension | Participants who can explain safe stopping and emergency handling ÷ participants asked | ≥90% and fix any repeated misunderstanding before expansion |
| Operational turnaround | Eligible submissions receiving a first human decision within 2 staffed shifts and in any case within 2 staffed days ÷ eligible submissions reaching the timing horizon | Target ≥80%, or stricter release threshold from the operational playbook. Separately report elapsed p50 and p90 including nights/weekends and queue censoring |
| Published-hazard corroboration | Public activations independently confirmed to match segment and class ÷ public activations randomly audited | Target ≥90% observed agreement. Separately require every audited publication to pass the evidence and privacy eligibility checks. Keep unresolved cases in the denominator and report a Wilson 95% interval for a simple sample, or design-appropriate uncertainty for weighted samples |
| Coverage | Independently inspected sampled segments ÷ preselected segments, with sampling strata shown | ≥80% overall and within each predefined stratum, or explicitly exclude the incomplete stratum from any broad coverage claim |
| Remediation | Initially confirmed actionable sampled hazards with independent follow-up confirming repair ÷ initially confirmed actionable sampled hazards eligible for follow-up | Publish observed count, unknown/unreachable count, and eligibility. No target before baseline or responsible actors' participation |
| Trust and privacy | Confirmed public disclosure incidents involving private content, exact raw coordinates or personal identifiers | Zero tolerance. Pause affected publication immediately, regardless of evaluation cycle |
| Crash outcomes | Consistently defined fatal or serious injuries and matched exposure, if legally and scientifically available in a later phase | Context only during pilot. Durable changes on credible study designs may support impact claims |

Lead analyst audits event joins each week, documents measurement changes and reruns updated metrics on previously published windows where feasible. Volunteer departure, traffic, seasonality, recruitment and roadworks may affect time comparisons. When a denominator is missing or too small, use “insufficient data” and a reason. Treat outreach, reports, moderation and browsing as activity signals. Show lagged outcomes and attrition side by side.

The allowable release language depends on the evidence. “Staff verified 18 hazards” needs moderated unique hazard records. “Observers confirmed 5 repairs on monitored segments” needs matched reinspection and dates. “MASAR caused fewer injuries” needs a prespecified, credible causal design, outcome coverage and independent review. Any statement that goes beyond the recorded evidence is returned to the research lead before publication.
