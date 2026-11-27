# Integrations and caching

| Dependency | Data sent | Approval and operational fallback |
| --- | --- | --- |
| Approved OSM-compatible base map provider | Public tile coordinates, referrer and client network metadata under its terms. No private report coordinates in URLs, style source requests, analytics or geocoding. | Measure exact tile request fields and legal implications before public enablement. Staff raw-pin view must use vetted local base assets or an approved arrangement where its requested tiles cannot disclose raw points. Use list and textual location selection/access where the map is disabled. |
| Supabase Auth + DB | Staff account metadata and private report/location records at approved DB placement | Provider/subprocessor agreements and placement approved before production. Defer launch if assurance or isolation checks fail. |
| Web delivery and logs | Static app/media assets, rendered routes, explicitly sanitized telemetry | Turn off session replay, route or payload capture near reporting and moderation. Store consent-independent health metrics only after privacy review. |
| External incident feeds | None during MVP | Later integrations land in quarantined versioned staging and require provenance/permission checks. |

Use immutable cache keys for versioned public static content; service worker stores static app shell and bilingual safety pages. Staff, receipts, form, API geolocation assistance and moderation pages are `Cache-Control: no-store` and excluded from service worker cache. Disable route prefetch for private requests. Use public hazard API reads with `no-store` for the pilot so hide/resolve takes effect on the next fetch. Browser clients clear hazard overlays on disconnect or invalid response and refetch while online. Use tiles’ approved cache and attribution behavior only. No prefetch/offline packs from public OSM tile endpoints.

A future shared cache for hazard queries needs versioned keys, bounded normalized filters, immediate revocation plus access-time expiry and demonstrated purge propagation. A hidden record's content must be inaccessible on a new request after the visibility transaction commits. A display already rendered to another user's screen cannot be recalled. Public content includes a last-updated stamp so visible state can be interpreted.

Keep OSM attribution legible across languages and responsive states, with license link and any additional provider attribution. Keep the OSM-derived road layer separated from MASAR reports and record layer provenance and any redistribution rights. Provider substitution is handled with a reviewed MapLibre style and local fallback rather than proxying an external API's raw output into a public "open" dataset.

- [Vendor documentation and source dates](technology-sources.md)
- [Public API](../07-api/api-contracts.md)
