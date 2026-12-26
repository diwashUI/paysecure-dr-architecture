# Changelog

All notable progress on the PaySecure multi-region DR architecture, day by
day. Dates are December 2026.

## Day 10 - 26 Dec 2026

- DNS failover specification completed in docs/04-dns-failover/
  (Deliverable 4): dns-failover-design.md (1,896 words against the
  800-word floor) with Route 53 failover pair for api.paysecure.in
  (PRIMARY Mumbai paysecure-primary, SECONDARY Hyderabad
  paysecure-secondary, regional diagnostic names), deep
  /health/ready endpoint checks (10 s interval, failure threshold 3,
  string match, no external-party dependencies) plus CloudWatch
  alarm checks combined in calculated AND checks, 60-second TTL
  strategy with the alias-record TTL caveat stated honestly,
  both-unhealthy returns PRIMARY, no automatic failback, DNSSEC and
  change-control controls. health-check-config.yaml and
  route53-config.json added and validated by YAML/JSON parsing
  (syntax only; no AWS account provisioned, nothing applied).
  failover-timing-diagram.md (1,083 words, Mermaid sequence):
  detection 30-60 s, decision overlapped, propagation and 60 s cache
  drain overlapped with sub-minute promotion budgets, critical path
  roughly 180-240 s worst planning case against RTO under 5 minutes,
  answering BCRB Challenge 2 as a budget quarterly drills must prove,
  with the cache tail and per-minute volume exposure stated plainly.
- Data sovereignty mapping completed in docs/07-data-sovereignty/
  (Deliverable 7): compliance-matrix.md finished (1,840 words) with
  all six categories (Cardholder, Transaction, Merchant,
  Operational, Configuration, Analytics) carrying residency,
  replication scope and encryption, framework mapping (RBI Master
  Direction, RBI Data Localisation, PCI DSS v4.0, NPCI UPI, SEBI,
  IT Act 43A, DPDP Act 2023) with clause-verification status honest
  per row and no invented clause numbers, residency proof during
  failover (BCRB Challenge 5), regional KMS/secrets, redaction and
  anonymisation gates for any future Singapore use, retention
  recorded as an open question. data-flow-diagrams.md added
  (785 words, Mermaid normal-operation and failover flows).
  Deliverable 7 total 2,625 words against the 800-word floor.
  Figures consistent with earlier deliverables (3.2M txn/day,
  500 crore INR/day, peak 1,200 TPS, P99 180 ms, NPCI 300 ms
  ceiling, 99.99%, RPO under 1 minute, RTO under 5 minutes);
  internal links checked, none broken.

## Day 9 - 23 Dec 2026

- Data replication strategy completed in docs/03-data-replication/
  (replication-strategy.md now 9,571 words against the 1,500-word
  floor): MSK Replicator chosen over MirrorMaker 2 (Hyderabad
  availability since 18 Nov 2025 stated, fallback triggers named,
  topic scope by loss tolerance, 200-400 Mbps envelope at
  50,000 msg/s peak with labelled payload assumption, offset
  translation and at-least-once consumer invariants, failback
  bidirectional offset-sync carried as unverified), S3
  Cross-Region Replication with Replication Time Control on
  settlement and backup buckets only, plain CRR for reports and
  exports, S3 stated plainly as a 15-minute-class mechanism not
  counted toward RPO under 1 minute, delete markers not
  replicated, per-region KMS keys, regeneration from Aurora as
  the settlement-file answer. CAP theorem position per component
  (Aurora CP, DynamoDB AP, Redis CP writer with fail-open floor,
  MSK AP producing with CP settlement consumption, S3 AP) and a
  seven-step split-brain fencing procedure gating promotion
  (independent evidence, Singapore compute-only witness, lag
  snapshot, fence before promote, epoch increment, dependency
  order, declare and log), plus failback as planned switchover.
  Consolidated thresholds extended to all five links.
- Sequence diagrams (sequence-diagrams.md, 1,727 words, 8 Mermaid
  diagrams): the five required flows (normal write, normal read,
  failover write, failover read, reconciliation after failback)
  plus component close-ups for MSK consumer resume, S3 settlement
  regeneration, and the DynamoDB idempotency race; coverage table
  confirms at least one diagram per component. Figures consistent
  with the brief throughout (1,200 TPS peak, 180 ms P99, 300 ms
  NPCI ceiling, RPO under 1 minute, RTO under 5 minutes), no
  broken links, assumptions labelled, unverified items carried
  forward (MSK Replicator limits and offset-sync conditions, lag
  metric names, S3 reverse-replication loop behaviour).

## Day 8 - 22 Dec 2026

- Data replication strategy core in docs/03-data-replication/
  (replication-strategy.md, 4,877 words for the three Day 8
  components against the 1,500-word Day 8+9 floor): Aurora Global
  Database, DynamoDB Global Tables, and ElastiCache Global
  Datastore, each with mechanism and justification, sync versus
  async decision with latency arithmetic (180 ms P99, 120 ms budget
  under the NPCI 300 ms ceiling, Mumbai-Hyderabad 15-25 ms RTT,
  async spends 0 ms), conflict resolution, consistency model,
  failure modes, and monitoring metrics with warn/page thresholds
  (5 s warn, 15 s page on all three links, sized from exposure at
  1,200 TPS peak against RPO under 1 minute). Honest limits kept:
  Aurora and ElastiCache single-writer Mumbai to Hyderabad,
  DynamoDB multi-Region strong consistency not available for this
  pair, unplanned-failover RPO non-zero and set by lag,
  rds.global_db_rpo left disabled at launch with the availability
  trade stated. Idempotency write-once item design with Aurora
  unique-constraint backstop, rate limiting fail-open with a floor
  during Redis promotion. MSK, S3, CAP theorem, split-brain
  fencing, failback, and sequence diagrams are marked Day 9
  placeholders, not decided. Assumptions labelled; unverified
  items carried forward (db.r6g in ap-south-2, Aurora 15.4 global
  compatibility, Redis version/family, measured RTT).

## Day 7 - 21 Dec 2026

- Active-active design document in docs/02-multi-region-design/
  (active-active-design.md, 4,557 words against the 2,000-word floor):
  Mumbai and Hyderabad both serving with Route 53 latency routing,
  honest per-component limits (Aurora and ElastiCache single-writer
  Mumbai to Hyderabad, DynamoDB multi-Region strong consistency not
  available for this pair, MSK Replicator in Hyderabad since
  18 Nov 2025), Hyderabad write-forwarding latency against the 120 ms
  budget under the NPCI 300 ms ceiling, conflict resolution
  (write-once idempotency items, forward-only state, no counters in
  last-writer-wins storage), ordering without a global order or trusted
  cross-region clocks, idempotency sharing and the about 1 second
  propagation window with Aurora unique-constraint backstop, settlement
  single-runner lease with fencing epoch and three-way reconciliation,
  partition behaviour and split-brain exposure, asymmetric RTO budgets
  (Hyderabad loss about 1-2 min, Mumbai loss about 2-4 min, both inside
  RTO under 5 min; RPO under 1 min from sub-second async lag), 99.99%
  annual budget framing, Singapore compute-only outside the data path,
  operational burden, assumptions and open questions.
- Comparison matrix and recommendation
  (comparison-matrix.md, 1,824 words): 10 quantified dimensions (RTO by
  region lost, RPO, cost, complexity, data consistency, latency impact,
  operational burden, regulatory approval, availability headroom),
  active-active priced at about 2.4 crore INR a year over hot standby
  at tier midpoints for about 1 minute of Mumbai-loss RTO, and the
  final recommendation: adopt active-passive hot standby in Hyderabad
  now, built active-active-ready, re-deciding on stated triggers
  (volume, drill evidence, multi-writer service availability, team
  size, regulatory requirement).

## Day 6 - 18 Dec 2026

- Active-active diagram in docs/02-multi-region-design/
  (active-active-diagram.drawio + .png from one shared box/edge
  dataset): Mumbai and Hyderabad both serving live traffic inside the
  India data-residency boundary, each with WAF/ALB, EKS (12 services,
  PCI DSS CDE marked) and full data layer; Route 53 latency-based
  routing gated by health checks on both regions, survivor takes 100%
  on peer loss. Replication links drawn with direction: DynamoDB
  Global Tables, MSK (Replicator/MirrorMaker 2) and S3 CRR
  bidirectional; Aurora Global and ElastiCache Global Datastore
  Mumbai to Hyderabad only, with the single-writer constraint
  annotated (Hyderabad Aurora/Redis writes forwarded at +15-25 ms
  RTT). Bandwidth planning envelope with labelled payload assumptions
  (MSK ~200-400 Mbps dominates, total roughly 250-550 Mbps at peak,
  to validate Days 8-9), conflict/idempotency annotations (DynamoDB
  last-writer-wins, about 1 s propagation window, Aurora unique
  constraint backstop), settlement single-runner and reconciliation
  annotations, DNS/health-check and partition behaviour, Singapore
  tertiary drawn outside the data path. The active-active design
  document itself is Day 7 work.

## Day 5 - 17 Dec 2026

- Active-passive design document in docs/02-multi-region-design/
  (active-passive-design.md, 4,173 words against the 2,000-word floor):
  Mumbai active / Hyderabad hot standby with the single-writer rule,
  Route 53 failover steering and its DNS limits, replication links
  overview, RTO under 5 minutes as a parallel-track budget and RPO
  under 1 minute from sub-second async lag with exposure arithmetic,
  99.99% annual budget framing, latency budget (180 ms P99, 120 ms
  headroom under the NPCI 300 ms ceiling, none spent in normal
  operation), Singapore tertiary compute-only outside the failover
  path, data residency, failure modes solved and not solved,
  operational burden for the 8-person platform team, BCRB challenges
  addressed preemptively, assumptions and open questions. No topology
  decision taken; active-active and comparison are later days.
- Replication research started in docs/03-data-replication/
  (replication-research-notes.md, 1,876 words): Aurora Global Database,
  DynamoDB Global Tables, ElastiCache Global Datastore, MSK Replicator
  versus MirrorMaker 2, and S3 CRR, each with mechanism, Hyderabad
  availability, and open questions for the Day 8-9 strategy. Aurora
  Global support for Hyderabad now officially evidenced (AWS
  announcement 6 Mar 2023 plus Mumbai-Hyderabad blog post), closing a
  Day 3 verify item; ElastiCache Global Datastore in Hyderabad dated
  29 Apr 2025; MSK Replicator in Hyderabad since 18 Nov 2025
  reconfirmed; DynamoDB multi-Region strong consistency checked and
  found unavailable for a Mumbai-Hyderabad pair (Hyderabad not in the
  supported list as of 17 Dec 2026), so idempotency design proceeds
  on eventual consistency with reconciliation.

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
