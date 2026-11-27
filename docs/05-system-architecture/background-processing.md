# Background processing

**Baseline:** PostgreSQL scheduler and narrowly scoped stored procedures. Scheduled tasks run in UTC and emit aggregate health signals only. Public reads enforce expiry directly even when scheduler activity stops.

| Schedule | Transaction and limits | Recovery condition |
| --- | --- | --- |
| Every 5 minutes | Mark due active hazards expired by indexed expiry order, up to 500 per invocation, append one event per actual change | Next run retries untouched rows. Public reads already exclude rows past expiry. |
| Daily | Remove expired receipt/idempotency material, anonymize overdue report payloads, prune abuse counters; process chunks of 500 rows per class, no cascade to public summaries | Retry idempotently. Halt any stage that errors and page if a 24-hour grace bound is exceeded. |
| Daily | Recompute non-public operational counters by pilot and UTC date, version transformations and replace the last two days atomically | Backfill a bounded day range explicitly after outage. |
| Daily | Monitor backup and dependency objectives; validate freshness of the encrypted independent backup | Backup orchestration credentials are separate from app runtime. Fall through to restore runbook if freshness exceeds RPO. |

Each scheduler job obtains a transaction-scoped advisory lock keyed by job name, fails fast if another instance holds it, sets a statement timeout and writes outcome, duration and processed count to a redacted maintenance summary. Record failures outside the rolled-back work transaction or read scheduler job history. Distinguish lock skip from failure. Avoid IDs, raw geometry, hashes or report content in logs.

Any later integration job uses a persisted job row keyed by idempotency identifier and written in the domain transaction. Claim bounded eligible rows via a lease and `FOR UPDATE SKIP LOCKED`; check expiry and reclaimer semantics before use. Record attempt, available time, lease and safe error code, use backoff and jitter, cap attempts and require operator disposition. A consumer must tolerate replay after timeout or failover. Defer this queue layer until an integration requires it.

Async media is excluded from the pilot. A later change requires segregated quarantine and egress controls, decode limits, metadata stripping, manual redaction verification and approved derivative publication. Do not let a media service read staff notes, identities or raw report geometry.

- [Job and provider evidence](technology-sources.md)
- [Metrics and thresholds](observability-and-capacity.md)
- [Recovery and drills](../13-infrastructure/backup-and-recovery.md)
