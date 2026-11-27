# Map and dashboard interaction specification

## Public presentation

A hazard is an active, verified infrastructure condition. Show approximate reviewed segment geometry, category, last independent verification date and a plain-language verification explanation. Use accessible non-color symbols and emphasize conditions over risk. Never use heat gradients, traffic-light danger scales, injury imagery, predicted probabilities or map labels that imply a road is safe.

- Map and list share a pilot scope and category filters. The list supports named areas and direct hazard detail access without map movement.
- In keyboard navigation, focus lands on standard controls in logical order. Provide zoom and recenter controls and an equivalent location finder without dragging.
- Use one reasonable pilot extent on load. Do not request device location to start browsing. Cluster when necessary for legibility and disclose that grouping represents eligible displayed records, not severity.
- Refresh online data at least every five minutes and immediately on focus or reconnect. Hide hazard overlays while offline.
- Show source attribution within the frame and reserve space for it in RTL. A tiles failure does not hide the list or attribution required for data shown through it.
- An empty view has separate states for out of coverage, matching filters with no records, and data unavailable. Each shows a clear next action.

## Staff dashboard

Show daily queue health and weekly aggregates. Start with valid intake, cases opened, unique verified cases, publication withdrawals, waiting age and first-review latency. Every count states the time basis and denominator. Missing data is marked unavailable. Elevated users may open role-scoped work queues. Staff dashboards avoid point-level exposures through charts, autocomplete, metric labels or anomaly exports.

## Public dashboard after the pilot

Release only vetted aggregates and methodology. Each graph has a table, visible denominator, date of refresh, definition, coverage notes and any suppression statement. A series with changing geographic coverage carries a visible break. Compare periods only where collection definitions and effort are sufficiently consistent. Explain that community observations capture participation as well as underlying conditions.
