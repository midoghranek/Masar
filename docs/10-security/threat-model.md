# Threat model

Pilot security owns revision at scope changes, after a material incident, and before expansion. Protect reporter and victim privacy, staff authority, publishable road safety information, and the evidence needed to correct a mistake. Classify raw locations, narrative, staff identities, receipts and unpublished evidence as restricted even when no account is required.

```mermaid
flowchart TD
  B["Public browser"] --> A["Application gateway"]
  S["Staff browser with MFA"] --> A
  A --> R["Restricted tables"]
  A --> P["Public hazard projection"]
  R --> V["Staff verification and release"]
  V --> P
  P --> C["Public list and map cache"]
  B --> T["Approved map tile service"]
```

Treat network edges, browser storage, map providers, staff access, background jobs, and data export as separate trust boundaries. The tile service may learn viewing area from requested tiles. It receives no report body, exact report coordinates, receipt token, or internal identifier. Pin placement must work without a third-party request carrying the pin.

| Threat | Prevention and containment | Detection and release evidence |
| --- | --- | --- |
| Public endpoint leaks raw position or notes | Explicit public field allowlist, database role with access only to projection, parameterized queries, strict no-store on private paths | Fixture with identifying content and sentinel coordinates must disappear across map, list, detail, share metadata, logs, cache and error paths |
| Receipt theft, probing or replay | Random bearer secret, store digest only, body-only transport, scoped state response, uniform invalid response and throttling | Test invalid/expired/revoked receipts and look for high invalid-lookup volume without logging credentials |
| Coordinated false submissions | Request budgets, private clustering, independent confirmation, manual publication approval | Burst alert; moderation review confirms retry/reposts count as at most one supporting observation |
| Compromised moderator credentials | Named invite-only MFA, role and geography checks, immediate account revocation, independent review for contentious changes | Alert on unusual decisions and membership changes; demonstrate active session revocation |
| Insider searches sensitive records or bulk exports | Minimal per-case access, audit on privileged reads, no bulk raw export in MVP, separation of approval roles | Sample audit events weekly and investigate access outside assigned geography |
| Stale cache resuscitates a withdrawn location | Commit withdrawal before invalidation, bounded cache TTL, regeneration from sanitized projection, global public disable switch | Simulate failed purge and a restoration from backup, then validate that neither path republishes a suppressed item |
| Abuse form used to place script, defamatory claims or phishing | Store plain text, safely encode moderator renderer, no link previews, no anonymous public comments | Synthetic text fixture tests and complaint drills |
| Provider compromise or misconfiguration | Separate credentials per environment, provider approval and access review, restore from isolated backup | Exercise provider outage and compare vendor audit against internal logs |
| Field verification causes harm | Site safety assessment, legal access, no road sampling from traffic lanes, buddy workflow where required | Operations signs a field safety checklist and closes ineligible cases as unverified |
| Tile outage or budget exhaustion | Provide mapless access to the verified list, usage caps and circuit breaker | Simulate provider failure and verify source/status text remains readable |

A publication feature must fail closed if source verification, geospatial safety, or authorization fails. Capacity failures may pause intake or map tiles while safety copy and other legal public pages stay available. See [response](../14-operations/incident-response.md) and [publishing rules](../11-legal-ethics/publishing.md).
