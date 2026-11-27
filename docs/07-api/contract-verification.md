# API contract verification

Use a runtime JSON schema layer in the first implementation milestone and derive typed client requests from the same boundary shape. Maintain executable API examples or an OpenAPI 3.1 artifact during development. Network error paths must follow the same shapes as valid requests. Schema choices in [API contracts](api-contracts.md) are the baseline for fixtures.

| Scenario | Oracle and failure interpretation |
| --- | --- |
| Same key and payload sent concurrently | Exactly one database report and one receipt. Both valid responses resolve to the same bearer value. A different normalized payload with the key produces a conflict without changing the existing record. |
| Response lost after transaction | A retry within 24h can recover the receipt. Neither retry material nor full token appears in route metrics or logs. The client never automatically retries after window expiry. |
| Receipt status and withdrawal race | A serialized transaction leaves withdrawal terminal. Once withdrawal commits, affected public lookup and list requests have zero active exposure. Invalid and expired receipts match generic response shapes. |
| Report submitted just outside pilot | `422`, recorded as safe failure without logging coordinates. Exact valid boundary point follows spatial coverage policy. |
| Privilege denied and stale writes | Unauthenticated and low assurance denied, wrong pilot undisclosed, valid stale version returns conflict, verifier cannot publish their own evidence, and revoked staff role is ineffective immediately. Missing, failed or outdated privacy sign-off must reject publish without committing a public row, while valid approval persists reviewed checklist version and matching decision audit. |
| Public geometry and payload snapshots | Canonical schema never emits submitted point, notes, actor or internal IDs, credentials, timestamps finer than dates, or linked report counts. Expired/hidden resolution tests use consistent server time. |
| Abusive size, headers or rate | Proper `413`, `415` and `429`; database sees no raw payload for rejected bodies. Exhausted buckets and key rotation remain consistent in parallel tests. |
| Map unavailable | Public list succeeds with the approved allowlist and client clears stale map content. No direct tile error substitutes for a safety judgement. |

Use synthetic inputs and deterministic test time. For a non-breaking additive response field, update API examples, allowlist tests and privacy review before exposing it. Changing a field, status semantic, role, retention or violation response requires an ADR/update to product, UX and operational playbooks and compatibility checks for existing deployed clients.

- [Role tests](access-control.md)
- [Load profiles](../05-system-architecture/observability-and-capacity.md)
