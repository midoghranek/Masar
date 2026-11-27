# Moderation and verification workflow

The staff queue handles observations asynchronously during stated operating hours. Never promise emergency response. Report text, exact observations and evidence stay private.

```mermaid
flowchart TD
  Intake["Private intake"] --> Triage["Scope and privacy triage"]
  Triage -->|Eligible| Case["Link or create case"]
  Triage -->|Ineligible| Close["Close with reason"]
  Case --> Verify["Review independent evidence"]
  Verify -->|Insufficient| Hold["Hold for verification"]
  Hold -->|New evidence| Verify
  Verify -->|Sufficient| Privacy["Independent publication review"]
  Privacy -->|Approved| Publish["Publish safe projection"]
  Privacy -->|Rejected| Hold
  Publish --> Recheck["Recheck validity"]
  Recheck -->|Stale, resolved or sensitive| Withdraw["Withdraw public projection"]
  Recheck -->|Evidence renewed| Privacy
```

## Queue triage

Check validity and geography first. For active incidents or personal allegations, close with reason and use the standard receipt state and keep non-emergency guidance available in the public form. Restrict identifying notes to the staff needed for handling or erasure. Flag uncertain categories. A moderator may merge matching submissions into one case without deleting source lineage. Keep separate cases for different sides of a divided road or unrelated issues at one segment.

## Verification and publication

Accept case-specific evidence from a trained independent observer, or a dated authoritative source whose access and license allow the review. Observation independence must be recorded and is not inferred from IP, browser fingerprints, or raw report counts. Record evidence type, date, source provenance and why it supports the condition and location. A separate publisher checks the public generalized segment, safe structured fields, expiry and sufficiency. When unsure, hold privately. Never visit an unsafe site to meet a queue target.

## Recheck, correction and closure

An expiring or disputed record enters reassessment and is removed when evidence no longer supports public visibility. A report withdrawal detaches it as eligible evidence, triggers a case review, and suppresses public visibility if eligibility becomes uncertain. If independent evidence still supports the case, document it separately and publish under a new hazard ID after review. Record correction or withdrawal as an auditable event. Public metadata may describe the dataset revision without showing a prior sensitive record.

## Reason groups

Use controlled reason groups such as out of scope, insufficient evidence, duplicate linked, verified, superseded, resolved and privacy restriction. Only staff see reason groups. The receipt exposes only the report state and must never identify other observations, verifiers or abuse detection criteria. Direct identifiers, abusive texts and safety incidents escalate to the designated privacy or safety lead.
