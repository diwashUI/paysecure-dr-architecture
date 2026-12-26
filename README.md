# PaySecure Gateway: Multi-Region Disaster Recovery Architecture

Multi-region disaster recovery architecture for PaySecure Gateway Private
Limited, a fictional mid-tier payment aggregator processing 3.2 million daily
transactions worth 500 crore INR across 45,000 merchants. The design moves
PaySecure from a single AWS Mumbai region (ap-south-1) at 99.92% uptime to a
multi-region architecture targeting 99.99% uptime with RPO under 1 minute
and RTO under 5 minutes, under RBI, PCI DSS v4.0, and NPCI UPI obligations.

Prepared by Diwash Shrestha, Cloud Architect (project role), December 2026.

## The mandate

| Parameter | Current | Target |
| --- | --- | --- |
| Uptime | 99.92% (~7 h downtime/year) | 99.99% (max 52.6 min/year) |
| RPO | No automated failover | < 1 minute |
| RTO | Manual, unbounded | < 5 minutes |
| Regions | ap-south-1 (Mumbai) only | ap-south-1 + ap-south-2 (Hyderabad), Singapore tertiary for compute |
| Peak load | 1,200 TPS, P99 180 ms | Same, within NPCI 300 ms UPI ceiling |

One hour of downtime at PaySecure's scale blocks roughly 20.83 crore INR in
transaction volume. Non-compliance risks licence suspension and fines up to
5 crore INR.

## What this repository contains

| Deliverable | Location |
| --- | --- |
| Requirements analysis (Day 1) | [docs/requirements-analysis.md](docs/requirements-analysis.md) |
| Current-state architecture | [docs/01-current-state/](docs/01-current-state/) |
| Multi-region design (active-active, active-passive, comparison) | [docs/02-multi-region-design/](docs/02-multi-region-design/) |
| Data replication strategy | [docs/03-data-replication/](docs/03-data-replication/) |
| DNS failover specification and configs | [docs/04-dns-failover/](docs/04-dns-failover/) |
| 12 disaster scenario runbooks (RB-01 to RB-12) | [docs/05-runbooks/](docs/05-runbooks/) |
| Cost analysis and ROI | [docs/06-cost-analysis/](docs/06-cost-analysis/) |
| Data sovereignty compliance mapping | [docs/07-data-sovereignty/](docs/07-data-sovereignty/) |
| Annual DR drill plan | [docs/08-dr-drill-plan/](docs/08-dr-drill-plan/) |
| Deliberate errors found in the brief | [docs/deliberate-errors-found.md](docs/deliberate-errors-found.md) |
| Terraform modules | [configs/terraform/](configs/terraform/) |
| Kubernetes manifests | [configs/kubernetes/](configs/kubernetes/) |
| Monitoring configuration | [configs/monitoring/](configs/monitoring/) |
| Operational scripts | [scripts/](scripts/) |

## Approach in one paragraph

Both candidate topologies are designed in full: active-passive (hot standby
in Hyderabad, single writer, DNS failover) and active-active (both regions
serving, DynamoDB Global Tables for idempotency, conflict and settlement
reconciliation design). Replication is decided per component against the
120 ms latency budget left under the NPCI 300 ms ceiling: Aurora Global
Database, DynamoDB Global Tables, ElastiCache Global Datastore, MSK
replication, and S3 Cross-Region Replication each get a sync/async decision
with the arithmetic shown. Every design decision is mapped to its regulatory
clause, costed across four DR tiers, and stress-tested on paper through 12
runbooks written to command-level precision.

## Status

Day 10 of 15 (26 Dec 2026): DNS failover specification complete
([dns-failover-design.md](docs/04-dns-failover/dns-failover-design.md),
1,896 words: Route 53 failover pair for api.paysecure.in, deep
/health/ready endpoint checks plus CloudWatch-alarm checks combined
in calculated checks, 60-second TTL strategy with the alias-TTL
caveat stated, both-unhealthy and no-automatic-failback behaviour;
[health-check-config.yaml](docs/04-dns-failover/health-check-config.yaml)
and [route53-config.json](docs/04-dns-failover/route53-config.json)
validated for syntax;
[failover-timing-diagram.md](docs/04-dns-failover/failover-timing-diagram.md),
1,083 words, detection plus decision plus propagation budget against
RTO under 5 minutes, answering BCRB Challenge 2 as a budget drills
must prove) and data sovereignty mapping complete
([compliance-matrix.md](docs/07-data-sovereignty/compliance-matrix.md),
1,840 words, all six data categories with residency, replication
scope and encryption, framework mapping with clause-verification
status stated honestly, residency proof during failover for BCRB
Challenge 5; [data-flow-diagrams.md](docs/07-data-sovereignty/data-flow-diagrams.md),
785 words). Earlier: Day 9 replication strategy complete (9,571
words) and sequence diagrams; Day 8 replication core; Day 7
active-active design and comparison matrix recommending
active-passive hot standby in Hyderabad now, built
active-active-ready; Day 6 active-active diagram; Day 5
active-passive design; Day 4 active-passive diagram, region
rationale and compliance matrix started; Day 3 current-state
analysis with FMEA; Day 2 current-state diagram; Day 1 structure
and requirements. Next: disaster scenario runbooks. Deliverables
land day by day; see [CHANGELOG.md](CHANGELOG.md).

## Assumptions and limits

- PaySecure Gateway is fictional; all company figures come from the project
  brief and are used consistently across deliverables.
- No AWS account is provisioned. Terraform, Kubernetes, and script artifacts
  are production-shaped templates validated for syntax and internal
  consistency, not applied infrastructure.
- AWS pricing figures cite public pricing pages with access dates in the cost
  analysis.
