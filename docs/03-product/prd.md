# Master product requirements document

**Version** v1.0 specification · **Decision** run a limited pilot · **Owner** product lead

## Outcome

MASAR turns local observations of persistent road infrastructure hazards into reviewed, privacy-preserving records that residents and institutions can act on. The pilot tests whether valid observations can be collected, independently verified, explained to the public, and revisited at manageable cost. Adoption and remediation signals inform expansion. Changes in injuries or deaths require a separate evaluation design.

## Audience and workflow

Residents submit a short observation while safely stopped. A staff moderator screens it, links overlapping submissions to a case, and requests independent evidence when needed. Authorized staff publish a verified, current hazard at generalized road-segment precision after a separate privacy review. Public visitors find it through a map or equivalent list. Staff recheck and remove resolved, outdated, or disputed entries. MASAR provides asynchronous reporting and education. It is not an emergency service.

## Pilot requirements

| Priority | Capability | Pilot outcome |
|---|---|---|
| P0 | Arabic-first public web experience with English equivalent | Browse hazards and understand coverage, verification and age |
| P0 | Anonymous report and protected receipt | Submit a category, observation date and time, location and optional short text without creating an account |
| P0 | Moderation, independent verification, expiry and withdrawal | Staff can apply one repeatable policy and correct public data rapidly |
| P0 | Location separation and minimum public projection | Only eligible hazard records reach public interfaces |
| P0 | Safety education and misuse prevention | No driving interaction, real-time warning, or emergency dispatch affordance |
| P1 | Pilot operational analytics | Staff can review throughput and coverage from safe aggregates |

The authoritative requirement and release-test mapping is in [Requirements](requirements.md). [MVP scope](mvp-scope.md) defines launch boundaries and [module specifications](modules.md) describe future product decisions.

## Pilot success criteria

Pre-register the pilot geography, evaluation period, staffing coverage, verification sampling, and denominators. Use the [measurement framework](../18-social-impact/measurement-framework.md) for decision thresholds and denominators. Initial targets are at least 80% unassisted usability completion, 90% safety comprehension and 80% of eligible submissions receiving a first human decision within two staffed shifts and no more than two staffed days. Public surfaces must have zero known exposures of exact coordinates or personal information. Review verification yield, queue age, deduplication errors, and survey coverage by area. Any confirmed private-data publication pauses publishing until containment, review and sign-off.

## Instrumentation and impact claims

Capture minimal server-side counts by week and broad pilot zone. Track accepted submissions, eligible unique cases, independent verifications, published cases, repeat checks and confirmed resolutions. Keep a denominator and uncertainty description with each rate. Record map/list failures through sanitized error classes. Do not use location-level tracking, third-party analytics pixels in the report flow, or page views as evidence of safer roads.
