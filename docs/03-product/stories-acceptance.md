# User stories and acceptance criteria

Use synthetic fixtures in pre-production. A requirement passes only when its UI and server controls agree. See the [test matrix](../12-testing/test-matrix.md) for failure and abuse cases.

| Test | User story and acceptance |
|---|---|
| AT-01 | A driver opening Report sees, before location permission or editable fields, bilingual instructions to use MASAR only after safely stopping and a message that it cannot dispatch help. No driving-mode or time-sensitive rewards exist. |
| AT-02 | A resident completes a text-only hazard report by manual location selection with location permission denied. An invalid category, future observation, out-of-coverage point, oversize note or attachment field is rejected with recoverable feedback. |
| AT-03 | A resident who loses connectivity after server acceptance retries with the same key and content. The UI recovers the same receipt outcome. Concurrent identical retries create one submission. A changed body with the same key receives a conflict. |
| AT-04 | A resident can open private coarse status and request withdrawal with the receipt. A wrong, expired or unknown secret shares the same response, and the private endpoint never returns raw data or associated report counts. |
| AT-05 | An operator without the required role or MFA cannot open staff records or mutate a case, including direct API access. Revocation blocks the next privileged request. |
| AT-06 | A trained moderator sees duplicate candidates and records a decision. Multiple reports from one source do not verify a case. Independent dated evidence and a reason are required for verification, and actions are logged. |
| AT-07 | A publisher cannot approve a case they verified. Publication is rejected if verification, reviewed segment, expiry or privacy sign-off is absent. The public response contains only approved projection fields. |
| AT-08 | A visitor can filter and inspect the same eligible hazards in the map and list. The list explains approximate location, freshness, coverage and zero results. |
| AT-09 | An authorized operator withdraws a record with a reason. New list, map and detail requests stop serving it immediately after commit. Open online views refetch within five minutes, including on focus or reconnect. Offline overlays hide stale hazards. An expired hazard is suppressed even with background processing paused. |
| AT-10 | A burst and repeated overlapping claims do not generate public points or verification evidence. Abuse controls preserve normal shared-network use and offer useful retry feedback. |
| AT-11 | A resident on constrained mobile data can use the report form and map-equivalent list, with forms preserved in the current tab across recoverable errors. Offline state never claims a report was sent. |
| AT-12 | Arabic and English journeys work at 320 CSS pixels for controls and content around the map, with visible focus, screen-reader status announcements and no drag-only controls. |
| AT-13 | Public payloads, telemetry, headers, logs and browser history do not expose private GPS, notes, staff notes, identifying information or receipt secrets. |
| AT-14 | A pilot operator can report valid submissions and reviewed cases with time windows and denominators, after aggregation and disclosure checks. |
| AT-15 | Map attribution remains visible at mobile widths and in fullscreen map views. Any approved output preserves required source attribution and licensing information. |
| AT-16 | A rehearsal with all privileged sources disabled still supports submit, review, independently verify, publish, browse and withdraw. |
