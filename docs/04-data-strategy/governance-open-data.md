# Data governance, retention and open data

**Owner: data steward · Approval: privacy and security lead**

MVP outputs a public generalized map and methodology. No bulk raw report export, person-level linkage, public API dumps or case-level crash data. Future aggregates need lawful use approval and a release control review. Public information about safety stays freely accessible.

| Role | Decision or action |
| --- | --- |
| Data steward | Approve source purpose, release metadata, definitions and quality monitoring |
| Moderator / publisher | Apply evidence and privacy policy, resolve corrections with reasons inside the protected workflow |
| Privacy lead | Approve access, retention, protected locations and corrections affecting disclosure |
| Research lead | Review methods, uncertainty and report completeness; require approved release cohort |
| Operator | Enforce role restrictions, run expiry and erasure jobs, test deletion through backups |

## Retention and access

Attach an expiry reference per restricted object and implement highest applicable privacy category for copies, exports and caches. Timelines and lawful exceptions are governed by the [privacy specification](../10-security/privacy.md). Apply erasure to request data, precise coordinates and original text when no longer required, retaining only permissible non-identifying operating totals and separately authorized audit entries. Restrict public caches to approved projections. A restoration replays deletion/withdrawal before the restored data is served. Record verification of deletion and loss of receipt access without retaining the original token. Hold exceptions require documented authority, owner and review date.

## Future release checklist

- Steward records the source license and exact artifact, release purpose and permitted fields. Verify publication rights on each input and derivative.
- Aggregate geography and time at safe scales. Select minimum cell threshold through a privacy review. Use complementary suppression or restructure tables to prevent subtraction attacks. Compare successive releases and joins against likely external datasets, including map context.
- Allow only a public-safe artifact to leave controlled storage. Publish bilingual methodology and attribution, provenance, clear issue reporting, version and retrieval dates, completeness metrics, uncertainty notes and change log.
- When an error or rights problem is confirmed, remove access to the affected release and publish a correction notice. Document cache invalidation, affected downstream artifacts and what can be safely recovered. Escalate potentially unauthorized disclosure to privacy incident response.

A future research access program first needs a data use agreement, purpose review and environment tailored to the data. Log access and queries, review outputs for disclosure, revoke access on expiry and maintain an accessible correction channel. This program does not gate the pilot.
