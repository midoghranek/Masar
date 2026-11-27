# Data relationships and transitions

The compact logical ERD shows provenance and publication boundaries. All named relations are private. The public projection is accessible through a dedicated read role. One observation may support a publication only after verification.

```mermaid
erDiagram
  PILOT_AREA ||--o{ REPORT : receives
  PILOT_AREA ||--o{ ROAD_SEGMENT : contains
  ROAD_SEGMENT ||--o{ HAZARD_PUBLICATION : describes
  REPORT ||--o| RECEIPT : issues
  REPORT ||--o{ REVIEW_DECISION : accumulates
  REPORT ||--o{ HAZARD_EVIDENCE : supports
  HAZARD_PUBLICATION ||--|{ HAZARD_EVIDENCE : requires
```

```mermaid
stateDiagram-v2
  [*] --> pending_review
  pending_review --> verified
  pending_review --> rejected
  pending_review --> duplicate
  pending_review --> withdrawn
  verified --> withdrawn
  rejected --> withdrawn
  duplicate --> withdrawn
```

Use `unverified` at ingestion, optionally `corroborated` during pending review, and `verified` only when a trained reviewer validates qualifying independent evidence. Corroborated is not a state transition or a public confidence label. `verified` requires a reviewed observation but can exist without any public projection. Withdrawn is terminal. A disputed determination is handled through supervisor review and correction via an audited replacement decision/work item rather than editing existing audit rows.

```mermaid
stateDiagram-v2
  [*] --> active
  active --> hidden
  active --> resolved
  active --> expired
```

A public hazard begins with an affirmative publication decision on eligible current verified evidence. `resolved` requires verified closure, `expired` follows the policy deadline and `hidden` handles privacy, withdrawal and integrity concerns. Use a newly reviewed publication with a new public ID if evidence later supports republishing. Reads return none of these terminal projections, even when someone has saved an old ID. Public generalized labels and geometry are pinned to immutable segment version at approval.

- [Persistence constraints](schema.md)
- [API contracts](../07-api/api-contracts.md)
