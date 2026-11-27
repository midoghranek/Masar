# Technology evidence register

**Access date:** 27 November 2026 for each source. Vendor documentation and policy pages are primary for their own product/service, terms or published behavior. They do not verify Egypt-specific performance, contractual eligibility or MASAR procurement. “Undated” means no publication date is asserted; capture a dated snapshot or SKU quote at procurement.

| ID | Source and publication/update date | Evidence and remaining verification |
| --- | --- | --- |
| TECH-01 | [Next.js deployment guide](https://nextjs.org/docs/app/getting-started/deploying), 16 March 2026; [self-hosting guide](https://nextjs.org/docs/pages/guides/self-hosting), 27 February 2026 | First-party docs for portable Node deployment and reverse proxy guidance. Verify Arabic SSR, client performance and tested version. |
| TECH-02 | [Supabase pricing](https://supabase.com/pricing), undated live rates; [database-only plan example](https://supabase.com/kb/faqs/platform/database-only-cost), undated | First-party rates for initial comparison. Confirm second-project compute, staging, tax, egress and spend restrictions with an account quote. |
| TECH-03 | [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) and [MFA](https://supabase.com/docs/guides/auth/auth-mfa), undated living docs | First-party assurance and policy guidance. Prove role scope, bypass behavior, revocation and traffic placement. |
| TECH-04 | [Supabase backups](https://supabase.com/docs/guides/platform/backups) and [Cron](https://supabase.com/docs/guides/cron), undated living docs | First-party backup availability and scheduler support. Confirm independent export/restore compatibility and test account recovery. |
| TECH-05 | [Vercel pricing](https://vercel.com/pricing), undated live rates; [function usage](https://vercel.com/docs/functions/usage-and-pricing), 14 January 2026; [Hobby conditions](https://vercel.com/docs/plans/hobby), 7 January 2026 | First-party public pricing and metering. Confirm usage bound, invites/seats, region and eligibility independent of marketing claims. |
| TECH-06 | [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/), undated living reference | First-party vector map renderer documentation. Test against lower-end Android devices and Arabic labels in candidate styles. |
| TECH-07 | [OpenStreetMap license](https://www.openstreetmap.org/copyright), undated; [OSMF raster tile policy](https://operations.osmfoundation.org/policies/tiles/), [vector tile policy](https://operations.osmfoundation.org/policies/vector/) and [Nominatim policy](https://operations.osmfoundation.org/policies/nominatim/), undated living policies | Primary service-owner rules. Data and tile/lookup access have distinct conditions. Procurement must review derivative licensing, credit and public attribution. |
| TECH-08 | [PostGIS ST_DWithin](https://postgis.net/docs/ST_DWithin.html), undated versioned reference; [PostgreSQL SELECT](https://www.postgresql.org/docs/current/sql-select.html), rolling release reference | Maintainer documentation for meter-based geography, candidate index checks and concurrency syntax. Recheck against deployed versions. |
| TECH-09 | [Neon PostGIS](https://neon.com/docs/extensions/postgis), undated living docs | First-party evidence of PostGIS availability; comparative Auth, compliance and production costs are unresolved. |
| TECH-10 | [MapTiler cloud pricing](https://www.maptiler.com/cloud/pricing/), undated live rates | First-party plan limits for sessions and requests. Illustrative candidate, no agreement implied. Determine billing model, placement, Arabic coverage, quotas and terms before selecting. |

- [Decision analysis](architecture-decisions.md)
- [Pilot cost model](../13-infrastructure/costs.md)
