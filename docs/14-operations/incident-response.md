# Incident response

The program lead names the on-call security lead, privacy lead, operations lead, legal contact and backups before any production pilot. Coverage hours published for routine moderation differ from incident-response arrangements. The operating team monitors for technical and privacy harm, while official emergency agencies remain the point of contact for physical emergencies.

| Severity | Example | Proposed internal response target |
| --- | --- | --- |
| 1 | Public exposure of private coordinates or identifiers, suspected unauthorized access to raw data, release of safety-critical misinformation | Route to incident lead immediately; begin containment within one hour of awareness |
| 2 | Intake or moderation outage, attack affecting new submissions, faulty attribution or stale active listings | Triage within two staffed hours, degrade the affected feature and post safe status |
| 3 | Cosmetic defect or operational metric regression without immediate safety or privacy effect | Triage next staffed day and track corrective action |

1. Create restricted incident ID and record detection, awareness timestamp, reporter, scope and affected systems. Preserve logs and snapshots only through approved channels. In analysis notes use synthetic examples or internal IDs.
2. Disable the affected public layer or intake, revoke suspected credentials, pause affected jobs, and purge relevant caches. Keep bilingual safe-use information available when practical. Validate independently that blocked data is absent from anonymous endpoints, tiles and cached views.
3. Escalate any suspected personal-data incident to counsel and privacy lead immediately. Under Article 7 of Law 151/2020, notification to the Center is generally required within 72 hours of awareness, with immediate notification for incidents implicating national security. Confirm applicability, required contents, affected-person notices and communication workflow with counsel. Severity labels and internal investigation must not delay statutory work.
4. Rotate relevant credentials, remediate root cause, test permission boundaries and deletion/restore behavior, and replay only safe work. Security lead and a second approver sign release. Track recovery clock against [continuity goals](continuity.md).
5. Provide a secure notice with material established impact, effective mitigations and practical steps for affected people. Avoid exposing identifiers in notices. Reconcile logs and anonymize any public postmortem. Schedule corrective actions with owners and verification dates.

With counsel, rehearse a private coordinate leak and a staff-account compromise before pilot. Simulate notice escalation including nights and weekends, current regulator contact details, and an offline backup contact channel. See [legal sources](../11-legal-ethics/egypt-legal-review.md).
