# Duplicate detection and deduplicated counts

**Owner: data lead · Heuristics subject to Phase 0 tuning**

Separate retries from multiple observations of one hazard. Transport retries with the same idempotency key and normalized payload return the prior submission outcome under the API contract. Semantic duplicates create provenance links after human adjudication. They never increase the public hazard count or verification level by themselves.

## Candidate retrieval

Search the same pilot for the same normalized category within 75 m of the private reported position and within 30 days of observed time. Treat thresholds as reviewer workload tuning parameters. Sort by distance and observed time, showing shared segment when known. Use indexed geographic distance and time filters. Return at most 20 candidates and provide an internal fallback search for nearby different categories and long-running cases. Retries and bulk submissions never shortcut publication review.

For each candidate check road level, direction or side where relevant, landmark context without storing identifying details, category, date and whether the condition predates a verified repair. Same coordinates can represent a bridge above a ground road or two sides of a divided road. Close proximity alone cannot merge conditions. Reports are never joined using a reporter's hidden identity.

## Mutation and recovery

One transaction records disposition, canonical record, reason, actor, timestamp and current version. Reject self-links, cycles and multiple active parents. If concurrency changes the canonical status, refresh and re-adjudicate. Reversal restores the evidence link and recalculates aggregate counters from source records. Correct any affected aggregate release with a versioned note. Recent public map geometry must contain only canonical approved hazards.

## Calibration protocol

Label 50 candidate pairs before adjusting thresholds. Intentionally include overlapping carriageways, stale reports, recurrence after repair, inconsistent Arabic descriptions and two independent defects near one crossing. Report candidate recall separately from human merge precision and queue cost. When reviewers disagree, prefer distinct records until sufficient evidence establishes duplication.
