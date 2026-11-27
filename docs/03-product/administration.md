# Administrative workflows

Staff accounts are invited individually. Operations lead assigns named duties, grants the minimum role, verifies MFA enrollment and records an expiry for temporary staff. Access review occurs monthly during the pilot and immediately on departure. The platform uses separate role checks for review, publication, audit and platform administration.

| Operation | Authorization and behavior | Audit evidence |
|---|---|---|
| Assign queue | Staff lead may assign or reassign open cases. Use role-scoped queue access and avoid exports for volunteer assignment. | Actor, case ID, old and new assignee IDs, time |
| Correct taxonomy | Admin proposes a new taxonomy version. Product owner approves mapping of deprecated categories. Existing records preserve original versions. | Effective date, taxonomy version and approver |
| Change geography | Product and operations approve revised pilot boundary. Refresh segment mapping and assess pending observations against source versions. | Boundary version, activation time and approvals |
| Withdraw publication | Authorized staff may immediately hide a case on safety or privacy concern, then audit and notify the safety lead. | Actor, case ID, reason group, invalidation result |
| Suspend publishing or intake | Ops can disable publishing or submission separately. Emergency withdrawal stays available. Show bilingual status with safe alternatives. | Flag scope, reason, owner, start and recovery time |
| Review privacy request | Authorized reviewer validates receipt ownership where available, coordinates deletion and records only minimum audit facts. | Request ID, checkpoints, deletion job state |
| Restore operations | Operations and safety leads verify containment and assess stale entries before reopening. | Drill results or incident reference, approvers |

## Edge handling

- Concurrent mutations use a case revision and return an explicit conflict. Reload the current state and re-evaluate evidence before retrying.
- No safe segment match means the case stays private even when the underlying observation is plausible.
- Failed invalidation triggers public kill switch and operational incident escalation.
- If verification capacity is unavailable, pause intake or limit geography. Retain previously eligible cases only through their checked validity window.
- A suspected coordinated submission campaign triggers rate and cohort review without overriding manual evidence criteria.
