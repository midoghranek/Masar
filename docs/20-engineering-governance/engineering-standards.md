# Engineering standards and repository conventions

**Status:** Proposed for implementation. Reconcile current repository conventions before introducing paths. Keep project documentation under `docs/`, code beside its related tests where practical, local fixtures in test support, and migration files in a single versioned location selected by the database toolchain. Add a directory only when the first concrete use lands.

| Concern | Convention | Review evidence |
| --- | --- | --- |
| Domain ownership | Modules own business operations and enforce invariants at transaction boundaries. Access other module internals through documented server-side calls | Module boundaries and their tests are visible in diffs |
| Type system | Use strict TypeScript; validate runtime input at network, job and import boundaries. Keep stable IDs and enum values in one governing contract | Build and schema tests pass; no unchecked casts across trust boundaries |
| Data serialization | Project explicit allowlists for responses. Centralize database access where it protects invariants, with deny-by-default privileges | Anonymous/staff permission fixtures and response schema checks |
| Error handling | Stable machine codes and user-safe localized text. Structure operational errors and omit secrets, bodies and coordinates | Known failure map, retry behavior and redacted test logs |
| Caching | Public and staff caches isolated. Treat status receipts, intake and staff responses as private and exclude them from service worker caching | Cache control and safe fallback tests |
| Dependencies | Prefer supported, small, well-understood dependencies; lock versions and document dependencies carrying licensing, privacy or operational impact | Dependency audit, licence manifest and owner for critical runtime dependencies |
| Time and geography | Persist UTC instants, use Egypt-local rendering where relevant, preserve explicit CRS and coordinate ordering at interfaces. Write unit-bearing names for measured distances | Timezone-boundary and rotated coordinate fixture tests |
| Localization | Use stable keys for user-facing text and review Arabic RTL and English layouts intentionally | Bilingual and logical-navigation QA |
| Commits | One coherent unit, existing tooling preserved, concise intent and affected ticket in history or delivery record | Trace from ticket to diff and validation |
| Operability | Emit actionable, redacted signals with a runbook and designated owner for paging | Trigger and recovery demonstrated outside production |

## Review thresholds

An implementation touching publishing, access rules, PII, provider regions, emergency wording or research metrics requires the relevant domain owner and a second human reviewer before live rollout. Use the least-complex supported architecture satisfying the acceptance criteria. Require a decision record for new services, cross-border processors, irreversible schema changes and public-release policy changes. Manage performance by measured regression budgets and documented field conditions rather than unverified benchmarks.
