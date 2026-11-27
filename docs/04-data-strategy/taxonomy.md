# Incident and road hazard taxonomy

**Owner: operations with research review · Version 1**

A *report* is a first-party submission alleging a condition. A *hazard* is a staff-verified persistent condition on public road infrastructure. A *crash incident* is an event involving at least one road vehicle under the applicable source definition. Separate objects and statistical series prevent infrastructure observations from converting automatically into crashes.

| Pilot category key | Arabic label | Include | Exclude or redirect |
| --- | --- | --- | --- |
| `surface_damage` | تلف في سطح الطريق | Persistent potholes or broken road surface affecting travel | Rainwater accumulation alone, moving debris, description of a crash |
| `lighting_failure` | عطل في إنارة الطريق | Failed or persistently inadequate existing road lighting reported as observable condition | Personal security allegation, report of a person |
| `crossing_defect` | مشكلة في معبر مشاة | Damaged crossing markings, missing safe connection where a marked crossing exists, broken crossing accessibility feature | General request for an unstudied new crossing, transient parked vehicles |
| `sign_signal_defect` | عطل في علامة أو إشارة مرورية | Missing, obscured or defective fixed signage or traffic control | Allegation about another driver's conduct |
| `road_design_obstruction` | عائق ثابت في الطريق | Persistent infrastructure obstruction within a road user path | Active emergency, moving objects, private property complaints |
| `other` | مشكلة تانية | Infrastructure concerns without a clear category | Review-only, never published without reclassification |

Use one primary category per submission. Triage unrelated issues as separate staff-reviewed observations where the workflow permits. Store original and normalized categories explicitly and log corrections. Never expose resident prose as the public label. Include “unknown” as a valid research data value for fields absent at source. Do not assume an unknown value means none.

## Future crash taxonomy

Maintain separate dimensions for occurrence date precision, road-user mode, source event identifier, source severity labels, harmonized severity, recording period, clinical follow-up and evidence source. Use fatalities, serious injury, other injury, property damage and unknown as proposed harmonized labels. Vendor and institutional data must map through a versioned crosswalk with source definitions, including day-window for death and injury thresholds. Deduplicate events and people separately where authorization and approved lawful linkage allow, and audit accuracy against a consented or lawfully available reference. Public release is aggregate and tested for disclosure risk. No pilot endpoint accepts crash or victim records.

## Change policy

Stable codes survive label changes. Add a new version before combining categories or changing meaning, preserve raw source codes privately, and document dashboard comparability. Pilot reviewers use fixture cases including a dark signal confused with area lighting and damaged crossing surfacing where the main effect is pedestrian access. Resolve borderline cases in an adjudication log before updating instructions.
