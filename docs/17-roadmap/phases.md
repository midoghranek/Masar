# Delivery roadmap

**Status:** Recommended sequencing for v1.0. Estimates are planning ranges in person-weeks across engineering, research, design and operations. Calendar duration depends on staffing and external reviews. Each phase requires a documented owner, available budget and signed evidence for its gate. Failed gates pause advancement. Read the [pilot gate checklist](pilot-gates.md), [implementation backlog](implementation-backlog.md) and [future backlog](future-backlog.md).

| Phase | Deliverables and priority | Dependency | Effort | Principal risk | Go/no-go evidence |
| --- | --- | --- | --- | --- | --- |
| 0 · Research and validation | Source inventory and terms register, user interviews and accompanied field workflow tests while stationary, candidate pilot shortlist, operating model and baseline definitions | Founder appoints research, privacy and operations leads | 3–5 person-weeks | Unlicensed data, weak verification access or convenience-sampled feedback | One candidate passes site selection, analyst signs source fitness, lead produces viable verification roster and counsel decision path |
| 1 · Product and technical foundation | Signed MVP scope, taxonomy, segment publication rules, Arabic usability prototype, threat review, hosting/provider assessment, architecture and fixtures | Phase 0 gate | 4–6 person-weeks | Map coverage, privacy controls or transfer terms infeasible | Prototype completes stationary reporting and mapless browsing; production data flows approved before any live intake |
| 2 · MVP development | Anonymous intake and opaque receipt, private review with staff MFA, independently verified public hazard list/map, moderation and expiry, operational controls | Phase 1 gate | 12–18 person-weeks | Private data leaks or verification throughput is too low | Contract, access, accessibility and recovery checks pass with synthetic data; staff rehearse stop and rollback |
| 3 · Limited geographic pilot | Recruited audience in one approved area, staffed queue, structured field verification, evaluation and public limitations | Phase 2 gate and signed live readiness | 6–10 person-weeks across 12 calendar weeks, including 8 weeks of intake | Volume spikes, overrepresentation and unsafe behavior | All safety gates pass; process metrics reach agreed minimums with credible sample coverage; otherwise repeat or stop |
| 4 · Road safety intelligence | Validated source ingestion, reproducible descriptive analytics, uncertainty maps and separate exposure research | Phase 3 gate plus source rights and analyst sign-off | 8–14 person-weeks | Observed reports confused with underlying incidence | Independent replay of indicators and explicit disclosure of coverage; exposure metric remains gated where denominators fail |
| 5 · Institutional collaboration | Scoped agreements, controlled exports, partner research evaluation and accountability process | Phase 4 reproducibility and signed lawful data terms | 8–16 person-weeks excluding negotiation delays | Pressure to disclose private data or publish weak comparisons | Partner demonstration uses authorized aggregate data, audit and tested revocation; preserve independent public service |
| 6 · National observatory expansion | Multiple calibrated pilots, supported governance, open aggregate catalogue and evidence review process | Phase 5 controls plus recurring funds and geographically diverse replication | 16–28 person-weeks for initial expansion plan and implementation | Geographic bias, unstaffed moderation or funding interruption | Evidence demonstrates service can operate safely across multiple regions; publish explicit coverage and expand incrementally |

## Milestone order

```mermaid
flowchart TD
  Validate["Validate one pilot area"] --> Foundation["Approve product and technical foundations"]
  Foundation --> Build["Build and rehearse with synthetic data"]
  Build --> Pilot["Run limited pilot and evaluate"]
  Pilot --> Intelligence["Validate analytical releases"]
  Intelligence --> Collaborate["Run scoped collaborations"]
  Collaborate --> Expand["Replicate and expand"]
```

A pilot is the first field milestone. Phases 4–6 are conditional investments. Signed institutional access is neither a Phase 0 assumption nor a Phase 3 dependency. Keep feature deployment, permission to collect live data and permission to publish as separate release decisions.

## Planning and review

Review effort weekly against ticket throughput, queue staffing and provider costs. Replan if a safety gate fails, a source changes terms or projected moderation exceeds available staffed hours. Record owner, input evidence, blocked ticket IDs, revised estimate and date for each change. During the pilot the operations lead can pause intake independently. The research lead reviews publication claims and the privacy lead can order immediate suppression when exposure is suspected.
