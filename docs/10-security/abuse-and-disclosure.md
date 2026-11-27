# Abuse prevention and vulnerability disclosure

Apply request quotas separately to intake and status lookup. Use purpose-scoped short-lived counters and avoid permanent device fingerprints. Operator actions must accommodate shared IPs and public networks: reject repeated abusive attempts, preserve read access, and monitor whether ordinary legitimate users cannot submit. Never turn report count into a verification shortcut. Burst activity adds a private queue flag for review, deduplication, and independent verification.

| Trigger | First response | Escalation |
| --- | --- | --- |
| Unusual repeated intake on same segment/category | Apply bounded intake limit and group candidates privately | Moderation lead reviews independence and verifies selected cases manually |
| Backlog exceeds planned staffed capacity | Pause recruitment and display expected review delay | Pause intake if privacy or verification backlog is unsafe, keeping the public safe-use page live |
| Harassing or identifying content | Restrict access and remove any public version | Privacy lead assesses further disclosure, expiry and authorized notice |
| High invalid-receipt activity | Throttle lookups and inspect redacted counts | Security rotates affected dependent secrets only if compromise is suspected; intact receipt secrets remain valid |
| Repeat staff policy violations | Disable risky privilege and preserve sanitized audit | Security and program leads decide access removal, correction and disciplinary review |

Owners tune thresholds from pilot telemetry, including unfair impact on shared networks and geography. Test a representative simulated burst plus normal use from the same shared connection. Where additional human checks are necessary, keep an accessible fallback with the same privacy boundaries.

Before opening the pilot, publish a monitored security contact and plain-language disclosure policy with permitted public or agreed test surfaces, expected report fields, and guidelines to use synthetic data. Public researchers should stop at minimal confirmation, avoid further access, and report privately. Publish an RFC 9116 security contact at the well-known location once the verified inbox exists. Proposed acknowledgement target is two business days. Acknowledge sooner for private-data exposure, assess severity, agree a communication timeline, and support disclosure only after containment. Never request real victim or third-party data as proof. Counsel reviews any safe-harbor language before publication. See [incident response](../14-operations/incident-response.md).
