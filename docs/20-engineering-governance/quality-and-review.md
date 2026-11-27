# Quality gates and engineering review

The assigned ticket owner collects evidence, an independent reviewer verifies private/public boundaries and the release owner accepts remaining risks. Use the [pilot gates](../17-roadmap/pilot-gates.md) for live collection and release approval.

## Definition of Ready

- Ticket names the user impact, phase, responsible owner, prerequisites and observable pass conditions.
- Governing spec, API/database assumptions and relevant decisions are linked. Examples use synthetic data and explicit locale and connectivity assumptions.
- Service-level, access and abuse expectations are measurable. High-risk legal, safety and research questions have owners and recorded acceptance gates.
- Test environments, required data permissions, existing behavior and planned recovery are understood. Work that depends on unconfirmed institutional access is gated explicitly.

## Definition of Done

- Normal feature entry points implement the traceable scope, including error behavior, permissions, translation and operational recovery.
- CI verifies lint/type check, unit, integration and contract checks for affected behavior. Access matrix, race conditions, migrations and public disclosure regression tests are included when relevant.
- Preview or staging evidence covers required screen and infrastructure states, including low bandwidth and unavailable maps where applicable.
- Monitoring, suppression, recovery, ownership and public wording are reviewed. Documentation and decisions are updated with reviewed evidence.
- No private data or secrets are in packages, fixtures or history. Production release authorization is recorded independently of code completion.

## Security review checklist

| Review area | Required check |
| --- | --- |
| Authorization | Identify every public/staff operation. Prove unauthenticated and insufficient-role calls fail closed, including direct database/storage access and revoked sessions |
| Intake and jobs | Validate untrusted input, apply scoped rate limits and idempotency, test timeouts and failure queues without leaking payloads |
| Sensitive data | Trace receipts, text and locations through handlers, logs, errors, monitoring, backups, cache and exports. Verify retention and restoration deletion replay |
| Publication | Require reviewed evidence, current approved scope, generalized geometry and allowed public fields. Verify cache purge and stable behavior under stale network |
| Staff action | MFA, audit attribution, separation of publication roles where required and a recovery drill |
| Dependencies | Scan changed packages, secrets and CI workflows. Review provider-side access and regions as applicable |
| Abuse and safety | Model coordinated spam, misleading reports, unsafe reporting prompts and re-identification near sensitive sites; rehearse intake pause and public suppression |

Assign defects severity, owner and retest date. A potential PII exposure, bypassed public verification, unsupported safety claim or absent emergency boundary blocks release. Any accepted lower-severity issue has an owner, compensating control and reopening trigger.
