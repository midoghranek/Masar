# Geospatial indexing and generalization

Store all interchange geometry in WGS 84 (SRID 4326), longitude then latitude. Staff placement validates coordinates and explicit boundary coverage with `ST_Covers`, including exact edges. Reject non-finite values, out-of-range values and out-of-scope points. Track positional accuracy only if needed and lawfully approved. Avoid deriving exact points from a text geocoder or inferring the road level from tile data alone.

| Query | Index and validation |
| --- | --- |
| Staff queue | B-tree `(pilot_id,status,received_at,id)` with seek pagination. Keep status and pilot restrictions first. |
| Duplicate candidates | GiST on `(point::geography)` for non-null unpurged points, B-tree on `(pilot_id,category,observed_at)`. Same pilot and category within 75 m and observed time difference ≤30 days. Bound to 20 candidates sorted by distance and observed time. |
| Segment candidates | GiST expression index on segment geography and B-tree on `(pilot_id, source_version)`; bound search radius and candidates. Require trained reviewer to disambiguate opposite carriageways, frontage roads, bridges and tunnels. |
| Public viewport | GiST on generalized segment geometry, index hazard `(pilot_id,state,expires_at,id)` and segment FKs. Execute an indexed bounding test/intersection against the approved generalized geometry. Validate requested bbox limits before query. |
| Expiry and deletion | B-tree on `expires_at` for publication and receipt, partial raw retention indexes on eligible closed/received rows; batch under statement timeout. |

Use `ST_DWithin(a::geography,b::geography,75)` for meter-based candidates in EPSG:4326 and confirm the search expression matches the deployed index. Never calculate street distances in coordinate degrees. Validate query plans using `EXPLAIN (ANALYZE, BUFFERS)` on synthetic fixtures with candidate density similar to the pilot. Verify on parallel streets, flyovers, boundary across tile edges and exactly 75 m cases. An empty road match or more than one plausible road means a manual review choice or withholding.

Publish segments prepared from a separate licensed pilot road layer. Candidate Phase 1 default length is 200–500 m, adjusted for topology, public utility and privacy review. Do not draw a buffer centered on the report point. Select a stable pre-existing segment using local landmarks and known intersections. Suppress sensitive segments when ordinary viewers could localize a household, person or identifiable victim by joining the segment to context. Limit public time granularity, label format and detail even when coordinates are already generalized. Publish no snap distance, trace point or candidate ordering. Keep original data, derived geometry, and public projection provenance distinct.

- [PostGIS reference and source date](../05-system-architecture/technology-sources.md)
- [Schema](schema.md)
