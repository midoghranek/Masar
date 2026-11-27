# MASAR | مسار — project documentation v1.0

MASAR is an independent public-good initiative for road safety in Egypt. This edition specifies the project, its evidence and an independent geographic pilot. It reflects planning decisions as of 27 November 2026.

Start with the [master blueprint](00-overview/master-blueprint.md), [PRD](03-product/prd.md), [research bibliography](01-research/bibliography.md), and [implementation backlog](17-roadmap/implementation-backlog.md). The [decision register](19-decisions/decision-register.md) records adopted planning choices. The [open questions register](19-decisions/open-questions.md) identifies unresolved launch gates.

Search by document name, requirement ID, ticket ID or phrase from the index below. Important terms include Safe System, Vision Zero, CAPMAS, road hazards, crowdsourcing, verification, PostGIS, geospatial exposure, privacy, RTL, WCAG, moderation, disaster recovery and impact evaluation.

## Contents

## 00 Overview

- [Executive summary](00-overview/executive-summary.md)
- [MASAR master blueprint v1.0](00-overview/master-blueprint.md)
- [Project principles and terminology](00-overview/principles-terminology.md)
- [Public vision, mission and safety copy](00-overview/vision-mission.md)

## 01 Research

- [Global benchmarking and Safe System](01-research/benchmarks.md)
- [Research bibliography and evidence register](01-research/bibliography.md)
- [Road safety in Egypt](01-research/egypt-road-safety.md)
- [Phase 0 validation plan](01-research/validation-plan.md)

## 02 Strategy

- [Feasibility and planning assumptions](02-strategy/feasibility-and-assumptions.md)
- [Problem and stakeholders](02-strategy/problem-and-stakeholders.md)
- [Risk register](02-strategy/risk-register.md)
- [Theory of change and strategic objectives](02-strategy/theory-of-change.md)

## 03 Product

- [Administrative workflows](03-product/administration.md)
- [Moderation and verification workflow](03-product/moderation.md)
- [Product module specifications](03-product/modules.md)
- [MVP scope and launch boundaries](03-product/mvp-scope.md)
- [Personas and journeys](03-product/personas-journeys.md)
- [Master product requirements document](03-product/prd.md)
- [Functional and non-functional requirements](03-product/requirements.md)
- [User stories and acceptance criteria](03-product/stories-acceptance.md)

## 04 Data Strategy

- [Acquisition, licensing and provenance](04-data-strategy/acquisition-provenance.md)
- [Data quality framework and checks](04-data-strategy/data-quality.md)
- [Duplicate detection and deduplicated counts](04-data-strategy/duplicate-detection.md)
- [Geospatial modeling and segment publication](04-data-strategy/geospatial-model.md)
- [Data governance, retention and open data](04-data-strategy/governance-open-data.md)
- [Data sources registry](04-data-strategy/source-registry.md)
- [Statistical analysis, bias and uncertainty](04-data-strategy/statistical-methodology.md)
- [Incident and road hazard taxonomy](04-data-strategy/taxonomy.md)
- [Data verification and confidence](04-data-strategy/verification.md)

## 05 System Architecture

- [Architecture decisions](05-system-architecture/architecture-decisions.md)
- [Background processing](05-system-architecture/background-processing.md)
- [Integrations and caching](05-system-architecture/integrations-and-caching.md)
- [Observability, performance and capacity](05-system-architecture/observability-and-capacity.md)
- [System architecture](05-system-architecture/system-architecture.md)
- [Technology evidence register](05-system-architecture/technology-sources.md)

## 06 Database

- [Data relationships and transitions](06-database/erd-and-states.md)
- [Geospatial indexing and generalization](06-database/geospatial-indexing.md)
- [Database schema](06-database/schema.md)

## 07 API

- [Authentication and authorization](07-api/access-control.md)
- [API contracts](07-api/api-contracts.md)
- [API contract verification](07-api/contract-verification.md)

## 08 UI and UX

- [Accessibility, Arabic RTL and low bandwidth](08-ui-ux/accessibility-and-resilience.md)
- [UX strategy and navigation](08-ui-ux/experience-and-navigation.md)
- [Map and dashboard interaction specification](08-ui-ux/map-and-dashboard.md)
- [Reporting experience and safe interaction](08-ui-ux/reporting-experience.md)
- [Screen inventory and screen-by-screen specifications](08-ui-ux/screens.md)

## 09 Design System

- [Content guidelines and component states](09-design-system/content-and-components.md)
- [Design system foundations](09-design-system/foundations.md)

## 10 Security

- [Abuse prevention and vulnerability disclosure](10-security/abuse-and-disclosure.md)
- [Media processing and image anonymization](10-security/media-safety.md)
- [Privacy by design](10-security/privacy.md)
- [Security architecture and release checks](10-security/security-controls.md)
- [Threat model](10-security/threat-model.md)

## 11 Legal and ethics

- [Egyptian legal and regulatory review](11-legal-ethics/egypt-legal-review.md)
- [Licensing compliance and attribution](11-legal-ethics/licensing.md)
- [Content moderation and ethical publication](11-legal-ethics/publishing.md)
- [Public safety language](11-legal-ethics/safety-messaging.md)

## 12 Testing

- [Quality gates and verification drills](12-testing/release-gates.md)
- [Testing strategy](12-testing/strategy.md)
- [Risk-based test matrix](12-testing/test-matrix.md)

## 13 Infrastructure

- [Backup, recovery and continuity](13-infrastructure/backup-and-recovery.md)
- [Operating cost and capacity scenarios](13-infrastructure/costs.md)
- [Deployment architecture](13-infrastructure/deployment.md)
- [Release and environment policy](13-infrastructure/release-and-environments.md)

## 14 Operations

- [Continuity and disaster recovery](14-operations/continuity.md)
- [Incident response](14-operations/incident-response.md)
- [Limited geographic pilot launch playbook](14-operations/pilot-playbook.md)
- [Operations runbooks](14-operations/runbooks.md)

## 15 Sustainability

- [Financial sustainability model](15-sustainability/financial-model.md)
- [Funding, grants and sponsorships](15-sustainability/funding.md)

## 16 Partnerships

- [Community engagement and volunteer operations](16-partnerships/community-volunteers.md)
- [Institutional collaboration and data agreements](16-partnerships/institutional-partnerships.md)
- [University and research partnerships](16-partnerships/research-partnerships.md)

## 17 Roadmap

- [Conditional backlog after pilot](17-roadmap/future-backlog.md)
- [MVP implementation backlog](17-roadmap/implementation-backlog.md)
- [Delivery roadmap](17-roadmap/phases.md)
- [Pilot gate checklist](17-roadmap/pilot-gates.md)

## 18 Social Impact

- [Social impact measurement framework](18-social-impact/measurement-framework.md)
- [Pilot evaluation methodology](18-social-impact/pilot-evaluation.md)
- [Public transparency and accountability](18-social-impact/transparency.md)

## 19 Decisions

- [Decision register](19-decisions/decision-register.md)
- [Open questions register](19-decisions/open-questions.md)

## 20 Engineering Governance

- [Instructions for AI coding agents](20-engineering-governance/agent-instructions.md)
- [Documentation maintenance and evidence](20-engineering-governance/documentation-maintenance.md)
- [Engineering standards and repository conventions](20-engineering-governance/engineering-standards.md)
- [Database migration policy](20-engineering-governance/migration-policy.md)
- [Quality gates and engineering review](20-engineering-governance/quality-and-review.md)
