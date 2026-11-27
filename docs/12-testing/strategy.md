# Testing strategy

**Owner** engineering lead coordinates evidence. Privacy and safety reviewers approve their respective release gates. QA uses generated or synthetic fixtures, including Arabic names and mock plates, without importing identifiable production content.

| Level | Scope | Required execution |
|---|---|---|
| Unit | State transitions, input bounds, precision release policy, taxonomy versioning, TTL, language messages | Every change |
| Database integration | Role isolation, atomic writes, schema constraints, idempotency, release projection, expiry, retention jobs | Every change to storage or sensitive logic |
| Contract | Unknown fields, malformed bodies, status codes, pagination, bounding-box validation, API role boundaries and cache headers | Any endpoint or schema change |
| Browser journey | Valid report, denied GPS, bilingual list, authorized moderation, publisher separation, receipt and withdrawal | Preview before release |
| Accessibility and UX | Keyboard, TalkBack, second screen reader, contrast, RTL, zoom, offline and mapless journeys | Every new screen and release candidate |
| Security and privacy | Negative authorization, MFA claims, data leakage inventory, retention, attribution compliance and minimally necessary fields | Each release candidate, after risk-sensitive changes |
| Operational drills | Map provider outage, publish pause, expiry with worker unavailable, restore and withdrawal | Before pilot, then quarterly or after material incident |

## Fixture rules

Use synthetic points within a documented test boundary, including edge, out-of-boundary, parallel roads, same road different directional segments and urban/higher-speed geographies. Case data should include duplicates, valid corroboration, invalid time, stale evidence, privacy concern and public correction across both languages. Public release fixtures use deliberately obvious synthetic IDs and map to staging-only hosts.

## Ownership and records

A ticket links acceptance tests and requirements. Persist CI output and manual evidence as a release record. Manual records contain build SHA, tester role, locale, device or tool, outcome, tested fixture code and date. Avoid private records and screenshots of production staff tools. Defects must include observable impact and regression coverage when feasible.
