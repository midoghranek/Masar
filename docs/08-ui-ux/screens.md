# Screen inventory and screen-by-screen specifications

| Screen | Required content and actions | Responsive and failure behavior |
|---|---|---|
| Home | Pilot-area label, purpose, browse and report, current coverage, language | Single reading order at mobile widths. Show last confirmed coverage if status data is unavailable. |
| Hazard list | Named-area/category controls, count for result scope, cards with category and check date, next page | Keep list usable with map scripts blocked. Preserve filters on back. |
| Hazard map | Pilot outline, eligible public segment symbols, legend, zoom controls, attribution, list switch | Lazy-load. If tiles fail, direct focus to list shortcut and keep filters. |
| Hazard detail | Category, approximate named segment, verification date, current limitations, correction link | Handle withdrawn and missing records uniformly. Never expose old public payload on history navigation. |
| Report | Safe-stop and non-emergency messages, location entry, structured category/date and optional note, review and submit | Support named segment selection and GPS denial. Show inline warnings and actionable field errors. |
| Receipt | Copyable receipt, review timing, status and withdrawal path | Announce successful submission once. Avoid auto-share, URL state, and persistent storage. |
| Check status | Receipt input, coarse status and withdrawal request | Generic response for invalid or unavailable token. Do not clear input after recoverable network failure. |
| Safety and about | Source-backed guidance, mission, scope and limitations, methodology and privacy links | Render as lightweight bilingual HTML. |
| Staff sign-in | Staff identity and MFA prompt | Fail closed. Explain lost-factor recovery via authorized support. |
| Staff queue | Filter by case status and age, safe summary, claims and next page | Avoid leaking tags or notes to unauthorized roles. Preserve filters on just-in-time reauth. |
| Staff case | Raw location as needed under role, note, candidate duplicates, evidence, version, audited decisions | Explicit conflict when case changes. Surface approved public preview to eligible publisher. |
| Published inventory | Active hazards, expiry, safe projection, withdrawal | Keep bulk operations out of pilot. Ask for reason and visible confirmation. |
| Pilot operations | Staff-only throughput, pending count, review delay, denominators, suppression state | Graphs have tables. Applied windows/hash or revision displayed for reproducibility. |

Browser title and heading express the page task. Each screen exposes one primary action and a clear recovery step for loading, errors and empty results. Test deep links and keyboard focus on navigation from a filtered list.
