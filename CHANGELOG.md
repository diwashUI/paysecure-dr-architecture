# Changelog

All notable progress on the PaySecure multi-region DR architecture, day by
day. Dates are December 2026.

## Day 4 - 16 Dec 2026

- Active-passive diagram in docs/02-multi-region-design/
  (active-passive-diagram.drawio + .png from one shared box/edge
  dataset): Mumbai active, Hyderabad hot standby inside an India
  data-residency boundary, Route 53 failover routing, per-component
  replication links (Aurora Global, DynamoDB Global Tables,
  ElastiCache Global Datastore, MSK, S3 CRR), failover sequence, and
  the Singapore tertiary option drawn outside the failover path.
- Region selection rationale (1,471 words): latency maths against the
  120 ms headroom under the NPCI 300 ms ceiling, residency analysis,
  Day 3 service-availability evidence, tertiary Singapore conditions,
  labelled assumptions and open questions.
- Compliance matrix started in docs/07-data-sovereignty/: six data
  categories with residency, replication scope and encryption, plus a
  framework skeleton (RBI, PCI DSS, NPCI, SEBI, IT Act, DPDP) with
  clause verification explicitly pending Day 10 completion.

## Day 3 - 15 Dec 2026

- Current-state analysis in docs/01-current-state/current-architecture.md
  (2,330 words): all 12 microservices and their interactions, hot/event/
  batch data flows, failure domains, 8 single points of failure, and an
  FMEA table of 22 failure modes with RPN scores.
- ap-south-2 service/pricing research notes in
  docs/02-multi-region-design/ap-south-2-research-notes.md: ElastiCache
  Global Datastore and MSK Replicator officially confirmed for
  Hyderabad, Aurora Global / DynamoDB Global Tables / S3 CRR supported
  with sources and an open verify list; pricing inputs noted for the
  cost model.
- Deliberate errors verification pass 1: Aurora "RPO = 0" confirmed as
  an error against AWS documentation, Shield Advanced $3,000/month
  verified correct (not an error), DynamoDB 1.5x replicated WCU shown
  outdated since the Nov 2024 price cut, SEBI applicability supported
  pending official text, revenue derivation and RBI RTO framing still
  unverified.

## Day 2 - 14 Dec 2026

- Current-state architecture diagram draft in docs/01-current-state/
  (architecture-diagram.drawio + architecture-diagram.png, generated from
  one shared box/edge dataset so both stay consistent): all 12
  microservices, CDE boundary, EKS 24 nodes / ~180 pods across
  ap-south-1a/b/c private subnets, Aurora PostgreSQL 15.4 Multi-AZ
  (writer + 2 readers), DynamoDB, ElastiCache Redis, MSK 6 brokers, S3,
  ALB + WAF, Transit Gateway/VPN, PrivateLink endpoints,
  KMS/Secrets Manager/CloudTrail/GuardDuty, observability stack,
  HTTPS/gRPC/Kafka protocol labels, and failure-domain/SPOF annotations
  (single region, Aurora single writer, no cross-region replicas yet).
- Short diagram reading notes; the full current-architecture.md analysis
  is Day 3 work.

## Day 1 - 13 Dec 2026

- Repository structure created exactly as specified in the brief
  (docs/01 to docs/08, configs/, scripts/).
- README with mandate, targets, and deliverables index.
- Requirements analysis: mandate, simulation data table, current-state
  summary, deliverables checklist with minimum standards.
- Deliberate-error candidate list started from a full brief read-through;
  verification against AWS, RBI, PCI DSS, and NPCI sources scheduled Days 2-3.
