# Geospatial modeling and segment publication

**Owner: geospatial lead · Pilot publication protocol**

Maintain separate layers for (1) access-restricted observation points and uncertainty, (2) versioned road network and curated display segments, and (3) approved public hazard records. Public coordinates come from the precomputed segment catalog. Round-tripping a raw pin into a point or a tiny corner of a long road can disclose an identity and is prohibited. A curated segment uses a road label and line geometry feasible to locate using ordinary navigation information. Test a candidate range of 200–500 m for display segments, taking network density, vulnerable landmarks and staff usability into account. See the [geospatial indexing specification](../06-database/geospatial-indexing.md). Suppress publication whenever a privacy-safe segment cannot be chosen.

Store WGS84 using longitude first for GeoJSON and record provenance and angle or level context where available. Persist positional accuracy only where it is needed and lawfully approved. Validate coordinate order and pilot boundaries server-side. Use indexed geographic distance for measurements in meters. Trim fallbacks to an allowed pilot map viewport. An out-of-area device does not expand the permitted geography, and users can enter a location manually.

## Matching procedure

1. Generate bounded road candidates around the private point using declared accuracy, a capped search radius and the pinned version.
2. Show reviewer road names, topology, carriageway divisions and orientation. Never auto-snap ambiguous bridge, frontage road or intersection samples. Mark uncertain to defer publication.
3. Match a generalized segment by road and visible section. Use the same precomputed geometry for all reports on that segment. Check generalization, adjacent sensitive landmarks and possible identity inference.
4. Record selected internal segment version and evidence location accuracy. Store only approved public features in public responses and verify public map and list views separately.

## Basemap gaps and migration

Document absent or topologically broken roads in the network QA report. A missing road does not imply safety or reporting exclusion by default. Offer the manual form and defer publication until lawful mapping and validation can place the hazard. Pin datasets during a pilot round. Compare successor segments using normalized road identifier, geometry overlap and staff review. Re-check all public active hazard placements affected by revised geometry before cutover. Preserve previous releases with access and licensing controls for reproducibility.
