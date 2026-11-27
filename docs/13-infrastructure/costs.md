# Operating cost and capacity scenarios

All amounts are monthly USD planning estimates for infrastructure as of 27 November 2026, before tax, FX, country-specific charges and support. These figures exclude staffing, moderator shifts, moderation training, field survey costs, accessibility testing, partner engagement, research counsel and emergency reserves. Fund those as distinct costs before launching.

| Component | Public pilot estimate | Basis |
| --- | ---: | --- |
| Vercel Pro core web hosting | $20 | Provider baseline; assumes one paid deployment seat and included usage. Confirm additional seats and regional charges. |
| Supabase Pro core database and staff Auth | $25 | Provider baseline for one database project before extras. Verify approved region, runtime usage and any extra authentication features. |
| Staging compute and delivery | $10–25 | Assumption for an isolated synthetic staging setup. Approve an actual quote. |
| Map tile plan/egress | $5–60 | Planning allowance only. Model 12k map sessions or 240k–480k tile requests and obtain map terms/minimum spend for a candidate. Mapless mode may materially lower costs. |
| Independent encrypted backups, operational monitoring and domain allowance | $5–25 | Budget assumption, with buyer/vendor approval pending. |
| **Total** | **$65–155** | $45 core baseline plus additional allowances. Further budget needed if terms, usage or privacy reduce free allocation. |

- Pre-pilot proof of concept with only synthetic data can target $0–45 per month, if demonstrably within provider terms and without claiming durability from free quotas.
- An illustrative 5× pilot audience needs capacity tests, 60k map sessions and roughly 1.2–2.4m tile requests at the same browsing mix. No credible dollar total follows until provider billing basis, cache rate and traffic distribution are measured. Model each vendor charge independently.
- Keep vendor spend alerts at 60% and 85% of approved monthly envelopes and a named budget owner. Check usage daily during launch week. A completed cost drill demonstrates safe tile disablement while preserving the pilot list and free safety guidance. A budget outage must not expose stale or unverified map content.
- Treat volunteer review and verification as bounded operational capacity. For 1,000 reports/month and eight median minutes of triage, plan roughly 133 reviewer-hours/month before duplicates/field checks, coverage, breaks, language support or appeals. Measure actual distribution during closed pilot and adjust intake cap and geography to match funded review coverage.

- [Technology sources and rates](../05-system-architecture/technology-sources.md)
- [Traffic, database and performance assumptions](../05-system-architecture/observability-and-capacity.md)
