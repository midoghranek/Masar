# Database migration policy

Follow the [database schema](../06-database/schema.md) and [deployment architecture](../13-infrastructure/deployment.md). Treat every migration as live change, including access policies, grants, indexes, extensions, triggers, jobs and projection queries. Apply a migration through the defined release path. Never rely on console-only changes as canonical state.

## Workflow

1. **Prepare.** Document failure modes, table sizes, lock assumptions, backfill cost, privileged operations, sequencing and recovery. Separate database changes from feature exposure if they have different safety reviews.
2. **Expand.** Introduce compatible columns, tables, privileges and indexes before application rollout. Keep new data paths private. Avoid broad grants or public database views over private fields. Assess locking and choose an explicitly supported deployment approach for large indexes.
3. **Backfill and validate.** Process bounded idempotent batches with checkpoint and recovery. Check row counts, uniqueness, null rates, spatial type and index plans, affected permission paths and projection correctness. Avoid exporting private data for tests.
4. **Switch.** Move traffic behind a controlled release and observe application and database error rate, duration and queue lag. Preserve backward compatibility until all deployment roles have moved.
5. **Contract.** Remove legacy interfaces only after consumers are verified, rollback windows and relevant retention rules are addressed, and an owner approves irreversible operations.

| Risk | Gate | Recovery |
| --- | --- | --- |
| Invalid writes or expensive migration statement | Dry run in clean and preceding state; estimate locks and review data constraints | Stop rollout and correct with a forward change; resume from known checkpoint |
| Emerging exposure from policy drift | Test read/write grants with anonymous and staff role fixtures and inspect projection shape | Pause affected public/read or intake paths; restore restrictive policy; investigate access events |
| Partial backfill | Reconcile checkpoint and source counts, validate retries | Restart idempotent batches or restore the isolated prior boundary |
| Recovery reintroduces deleted data | Restore rehearsal includes deletion journal replay before serving | Keep restored data isolated until privacy owner verifies replay and access restrictions |

## Review evidence

Require deterministic version order, decision record for destructive work, fixture-based upgrade test, tested backup or explicit compensating recovery, and proof that API behavior stays compatible during staged rollout. Preserve applied migration history. When production drift is discovered, record it and reconcile with a forward migration and accountable approval.
