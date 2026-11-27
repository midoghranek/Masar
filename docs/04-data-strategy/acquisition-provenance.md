# Acquisition, licensing and provenance

**Owner: data steward · Applies to pilot and subsequent ingestion**

## Independent acquisition sequence

1. Record sources and owner in the [registry](source-registry.md). The pilot imports a versioned Egypt road extract clipped to the approved pilot polygon and receives reports through the MASAR form. Staff keep structured field observations as internal evidence under the approved procedure.
2. Run a fixture import using licensed or synthetic data. Compute the snapshot hash, validate source timestamp and file type, transform to agreed CRS, quarantine invalid rows and log aggregate counts by reason. Review a sample of intersections, separated carriageways and pedestrian facilities.
3. Compare snapshot metrics with prior run before promotion. Stop on unresolved CRS, license, privacy or topology errors. Keep active segment reference stable while a new version is staged. Review changed overlaps before migrating existing publication labels.
4. Promote approved input atomically and record who approved it, when, reason, limits and the transformation version. Permit rollback to the previous approved snapshot. Never silently change published definitions.
5. Reconcile evidence generated from community reports with staff observations. A report receipt conveys status only. Public map entries are approved structured projections.

## Community intake and survey coverage

Recruit through varied community and accessibility channels inside the same pilot geography. Label invitation cohorts at campaign level rather than tracing individuals. Give volunteers the same category examples and safe reporting rules as residents. Never reward volume, speed or risky image capture. Use a private review queue so participants cannot coordinate confirmations around visible raw submissions.

Before launch, stratify sample segments by travel mode, infrastructure type and geography. Schedule inspections across times when the category can be observed safely, including appropriate lighting windows for lighting defects. Record a completed observation, no defect seen, or skipped with reason for each survey segment. Compare where the survey looked with where submissions arrived. Prioritize coverage gaps in outreach without describing those areas as safer. Review verification cost and queue staffing each week before widening invitations.

## Manifest fields

Track source ID, URL or agreement reference, acquisition time UTC, dataset release date, checksum, license and attribution reference, geographical extent and CRS, expected refresh, parser and schema versions, rows accepted/rejected, validation outputs, derived dataset dependencies, privacy classification, decision and approving steward. A restricted source must retain traceability through internal audit IDs without including raw reporter details in logs or published metadata.

## Rights controls

The data steward records permission for acquisition, internal processing, public display and bulk redistribution as separate fields. Public readability and a map provider subscription do not establish reuse rights. Keep proprietary or private observations distinct from OSM-derived geometry. Assess ODbL attribution and derivative/collective database obligations with a qualified reviewer before publishing a combined export. Public map display must preserve OSM contributors and service-provider attribution where applicable, including in mobile layouts. Do not scrape prohibited endpoints or use the community OSM tile service for offline prefetch. Evidence and official bulletin PDFs remain citation references unless reuse is documented.

## Materialized public release

Publish the method, release date, geographic boundary, limitations and approved attribution. Exclude private observations, staff identifiers and version metadata that can expose linkage keys. Track artifact digest and dependencies so releases can be corrected or withdrawn when inputs change. See [governance and open data](governance-open-data.md).
