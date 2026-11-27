# MASAR master blueprint v1.0

**Owner** Product lead · **Status** Proposed implementation baseline · **Scope** Egypt, one bounded pilot first · **Edition** 27 November 2026

MASAR is an independent road safety observatory. The first release turns community observations of persistent infrastructure hazards into verified, time-limited evidence that residents can consult and road stewards can investigate. It creates a traceable record of observation, verification, publication and follow-up. A change in crashes or injuries is a long-term evaluation question.

## Operating model

1. Select one pilot area with safe field observation, dated boundary data and enough local review capacity. Sample segments independently of reported hotspots. Record coverage gaps before opening intake.
2. Let a resident submit a category, observed location and optional short description after stopping safely. Return a private status receipt. Avoid accounts, contact details, attachments and requests for identifying information.
3. Review private records, group duplicates and verify hazards using the evidence and safety rules. Require a separately authorized publication decision. Publish only active verified infrastructure hazards at a pre-approved road-segment resolution, with observation date, category and age. Keep raw detail and receipts private.
4. Give people the same public data through a keyboard-accessible list and a map. Show where the pilot operated and whether a result reflects publication limits, dataset staleness or incomplete geographic coverage.
5. Use a time-boxed pilot to test whether people can submit safely, whether staff can verify consistently and whether relevant stewards find the resulting evidence useful. Report denominators and unsupported inferences explicitly.

## Decision sequence

| Gate | Evidence reviewed | Accountable role | If unmet |
| --- | --- | --- | --- |
| Fund planning | Written remit, pilot staffing assumptions and committed runway | Sponsor | Keep public intake disabled |
| Build | Shortlisted geography, evidence model, canonical API and licensing comparison | Product lead | Resolve blockers with synthetic prototypes |
| Open intake | Egyptian legal sign-off, verified safety copy, restoration exercise, staff coverage and negative privacy tests | Pilot lead | Continue synthetic or closed demonstration |
| Publish | Rehearsed suppression, map/list parity, two-person review and generalized geometry acceptance | Publication lead | Run private review only |
| Extend | Published pilot evaluation plus documented decision on equity, workload and costs | Sponsor | Pause, revise or close the pilot |

## Specification ownership

- The [PRD](../03-product/prd.md) owns product behavior and requirements.
- The [research index](../README.md#01-research) and [data strategy index](../README.md#04-data-strategy) own evidence, methods and source access.
- The [architecture](../README.md#05-system-architecture), [schema](../README.md#06-database) and [API](../README.md#07-api) own implementation contracts.
- The [legal and ethics index](../README.md#11-legal-and-ethics) owns legal questions, publication and safety restrictions.
- The [backlog](../17-roadmap/implementation-backlog.md) and [phase plan](../17-roadmap/phases.md) own sequencing. The [measurement framework](../18-social-impact/measurement-framework.md) owns outcome definitions.

MASAR Report and Maps are the first owned capabilities. Safety contributes reviewed static guidance. Intelligence begins as internal verification and pilot measurements. Observatory begins as public methodology and a dated pilot report. Analytics, data exports and institution-facing workflows are expansion proposals contingent on reliable datasets, reviewed releases and funded operations.
