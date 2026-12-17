# Data Replication Research Notes (started Day 5)

Day 5 research start, 17 Dec 2026. This file collects per-component
replication mechanisms, ap-south-2 (Hyderabad) availability, and the
questions the replication strategy must answer on Days 8-9. It is research
notes, not the strategy: no sync/async decision, conflict policy, or
monitoring threshold is finalised here, and the strategy document
(`replication-strategy.md`, with `sequence-diagrams.md`) supersedes this
file where they differ. Availability evidence from Day 3 is in
[ap-south-2-research-notes.md](../02-multi-region-design/ap-south-2-research-notes.md);
this pass verifies and extends it against sources accessed 17 Dec 2026,
cited inline. Where a claim rests on a secondary source or could not be
verified, that is stated.

Fixed context for every component: Mumbai ap-south-1 primary, Hyderabad
ap-south-2 secondary, brief RTT 15-25 ms (unmeasured), peak 1,200 TPS,
average about 250 TPS, P99 180 ms against the NPCI 300 ms ceiling (120 ms
headroom), RPO under 60 seconds, RTO under 5 minutes. A mechanism that
cannot plausibly hold lag well inside 60 seconds at peak load, or that
spends the latency headroom without a stated reason, fails the brief before
it fails technically.

## 1. Aurora PostgreSQL: Aurora Global Database

- **Mechanism.** One primary cluster with a single writer (Mumbai,
  db.r6g.2xlarge plus two readers today), read-only secondary clusters in
  other regions, replication at the storage layer rather than by replaying
  SQL. AWS describes typical cross-region lag as under a second and RPO as
  typically measured in seconds; unplanned failover RPO is typically
  non-zero and set by lag at failure, while planned switchover synchronises
  first and gives RPO 0. Sources accessed 17 Dec 2026:
  https://docs.aws.eu/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html
  and
  https://aws.amazon.com/blogs/database/part-1-scale-applications-using-multi-region-amazon-eks-and-amazon-aurora-global-database/
  (secondary-region replica lag typically under a second;
  `AuroraGlobalDBReplicationLag` is the CloudWatch metric to alarm on).
- **Hyderabad availability: now officially evidenced.** Day 3 had this on
  secondary sources only. This pass found AWS's own announcement of
  6 Mar 2023 extending Global Database disaster-recovery capability to
  additional regions including Hyderabad
  (https://aws.amazon.com/about-aws/whats-new/2023/03/amazon-aurora-cross-region-disaster-recovery-capabilities-additional-regions/),
  and an AWS database blog post specifically on Aurora Global Database
  between Mumbai and Hyderabad for India data sovereignty
  (https://aws.amazon.com/blogs/database/use-amazon-aurora-global-database-to-set-up-disaster-recovery-within-india).
  The Day 3 verify item "official Aurora Global secondary support for
  ap-south-2" is therefore closed. Still open: db.r6g instance-class
  availability and pricing in ap-south-2, and engine-version compatibility
  for Aurora PostgreSQL 15.4 in a global database (configuration
  requirements:
  https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.configuration.requirements.html).
- **RPO bound option.** Aurora PostgreSQL offers the `rds.global_db_rpo`
  parameter to bound RPO by blocking primary commits when secondaries lag
  beyond a target (minimum 20 seconds per secondary summaries of the AWS
  docs; verify the exact semantics on Day 8). For PaySecure this is a
  genuine design lever: it trades hot-path availability during a lag spike
  against a hard RPO ceiling, and the strategy must decide with the 120 ms
  headroom and the 60-second RPO on the table, not by default.
- **Write forwarding** from secondaries exists but does not make
  cross-region commits synchronous and does not give RPO 0 on unplanned
  failure; the brief's contrary framing is the confirmed deliberate error
  in [deliberate-errors-found.md](../deliberate-errors-found.md). In the
  active-passive topology write forwarding has no normal-operation role.
- **Open for Day 8:** secondary instance sizing (headless, serverless, or
  provisioned reader, and the RTO each implies), promotion procedure and
  application endpoint reconnection, lag alarm thresholds, behaviour under
  settlement batch load, and reconciliation of the unreplicated tail after
  unplanned failover.

## 2. DynamoDB: Global Tables (sessions, idempotency keys)

- **Mechanism.** Fully managed multi-region replication; each region holds
  a replica table and applications use the regional endpoint. In the
  default multi-Region eventual consistency mode (MREC), replication is
  asynchronous, a newly written item is usually propagated within about a
  second, conflicts resolve by last writer wins at item level, and there
  is no SLA on replication latency. `ReplicationLatency` in CloudWatch is
  the per-region-pair metric. Source accessed 17 Dec 2026:
  https://docs.aws.amazon.com/prescriptive-guidance/latest/dynamodb-global-tables/overview.html
- **Hyderabad availability.** DynamoDB and Global Tables Mumbai to
  Hyderabad were evidenced on Day 3 (regional endpoint, APS5 billing usage
  codes, secondary sources) and nothing in this pass contradicts them.
  Capacity planning must cover replicated writes in Hyderabad on top of the
  current 10,000 RCU / 5,000 WCU provisioned shape, at current replicated
  write pricing (the brief's 1.5x figure is outdated since the Nov 2024
  price cut; see deliberate-errors Candidate 2). Exact ap-south-1 and
  ap-south-2 unit prices are cost-day work.
- **Strong consistency is not available for this region pair.** Multi-Region
  strong consistency (MRSC), generally available 30 Jun 2025, gives zero
  RPO for acknowledged writes by synchronously replicating to at least one
  other region, but it requires exactly three participating regions from a
  supported list of 15. As checked 17 Dec 2026 that list includes Mumbai
  (ap-south-1) and Singapore (ap-southeast-1) but not Hyderabad
  (ap-south-2), and a witness region would store replicated write data,
  which collides with India data localisation for idempotency keys.
  Sources:
  https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-mrsc.html
  and
  https://aws.amazon.com/about-aws/whats-new/2025/06/amazon-dynamo-db-global-tables-multi-region-strong-consistency-generally-available/
  The strategy therefore designs around MREC's roughly one-second
  propagation window for idempotency keys, with Aurora reconciliation as
  the backstop, and records MRSC as a revisit item if Hyderabad is added
  to the supported list. MRSC also does not support TTL, local secondary
  indexes, or transactions, which the strategy should note before anyone
  proposes it for session data.
- **Open for Day 8:** idempotency-key item design so last writer wins can
  never resurrect a spent key, session behaviour across failover, capacity
  mode (provisioned versus on-demand) per replica, lag alarm thresholds,
  and the duplicate-charge analysis for the propagation window at
  1,200 TPS peak.

## 3. ElastiCache Redis: Global Datastore

- **Mechanism.** One writable primary cluster, read-only secondaries in up
  to two other regions, fully managed asynchronous replication with latency
  typically under one second. Promotion of a secondary is explicit (no
  automatic cross-region failover) and typically completes in under a
  minute once initiated. Sources accessed 17 Dec 2026:
  https://aws.amazon.com/about-aws/whats-new/2025/04/amazon-elasticache-global-datastore-15-additional-regions/
  and
  https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastores-Getting-Started.html
- **Hyderabad availability: official, and recent.** The 29 Apr 2025 AWS
  announcement added Global Datastore in 15 additional regions including
  Hyderabad; the current documentation lists both Mumbai and Hyderabad as
  supported. Day 3's confirmation stands and now has a date. Constraints
  that bind the design: all clusters in a global datastore should match on
  primary node count, node type, engine version, and shard count; supported
  instance families are M5, M6g, M7g, M8g, R5, R6g, R7g, R8g, C7gn, and
  C8gn in size large and above (documentation lists vary slightly by
  revision, including R6gd/R7gd/R8gd in one version, so the exact list is
  re-checked when the node type is chosen); clusters must run in a VPC;
  IPv6 and cross-account deployments are not supported.
- **Design consequence.** Redis holds merchant config cache, rate-limit
  counters, and transaction lookups. Losing the last second of counter
  increments on failover is tolerable; losing merchant config is a cache
  rebuild problem, not data loss, because Aurora is the system of record.
  The strategy must still decide fail-open versus fail-closed for
  rate limiting while Hyderabad Redis promotes, since the current-state
  FMEA flags exactly that choice.
- **Open for Day 8:** current Redis engine version and node family versus
  the supported list in both regions, `GlobalDatastoreReplicationLag`
  alarm threshold, promotion step placement in the failover sequence, and
  cache-warmth expectations on the standby.

## 4. MSK Kafka: MSK Replicator versus MirrorMaker 2

- **Mechanism, managed option.** MSK Replicator provides automatic
  asynchronous replication between MSK clusters in the same or different
  regions, scales its own resources, and replicates topic configurations,
  ACLs, and consumer group offsets. It reached Hyderabad on 18 Nov 2025,
  per the AWS announcement, which also lists Mumbai; Day 3's note is
  confirmed and dated. Source accessed 17 Dec 2026:
  https://aws.amazon.com/about-aws/whats-new/2025/11/amazon-msk-replicator-two-additional-regions/
- **Mechanism, self-managed option.** MirrorMaker 2 is Apache Kafka's
  Connect-based replicator: source, checkpoint, and heartbeat connectors,
  topic prefixing by default, and translated consumer offsets when offset
  sync is enabled. It runs on infrastructure PaySecure would operate
  (including on MSK Connect), in exchange for control Replicator does not
  offer. AWS's own guidance positions Replicator as generally preferred for
  same-account MSK-to-MSK replication. Source:
  https://aws.amazon.com/blogs/big-data/use-msk-connect-for-managed-mirrormaker-2-deployment-with-iam-authentication
- **The hard part is offsets, whichever tool wins.** Replicated records get
  different offsets on the target cluster, translation is asynchronous, and
  consumers resuming in Hyderabad may re-read some records; bidirectional
  offset sync for clean failback has its own conditions (paired replicators
  and identical topic names in the Replicator case, per secondary summaries
  of AWS documentation, to verify Day 9). At about 50,000 messages per
  second peak across transaction events, settlement triggers, webhooks, and
  audit ingestion, with 7-day retention, the strategy must size replication
  throughput, decide which topics replicate (audit and settlement topics
  have different loss tolerances from notifications), and require idempotent
  consumers as a stated invariant, since at-least-once delivery across
  failover is the realistic guarantee.
- **Open for Day 9:** Replicator limits at this cluster shape (6 brokers,
  50,000 msg/s peak), replication lag metric and alarm threshold against
  the 60-second RPO, topic-by-topic replication scope, offset-sync mode and
  failback behaviour, and schema/ACL parity between clusters.

## 5. S3: Cross-Region Replication

- **Mechanism.** Rule-based asynchronous replication of objects, metadata,
  and tags between buckets in different regions, requiring versioning on
  both buckets. Replication Time Control (RTC) is the predictable option:
  most objects in seconds, 99.99% within 15 minutes, backed by an SLA of
  99.9% of objects within 15 minutes in a billing month, with replication
  metrics and event notifications. Sources accessed 17 Dec 2026:
  https://aws.amazon.com/s3/features/replication and
  https://aws.amazon.com/blogs/aws/s3-replication-update-replication-sla-metrics-and-events/
- **Hyderabad availability.** S3 was in Hyderabad at region launch and CRR
  Mumbai to Hyderabad is evidenced from Day 3, including a bi-directional
  walkthrough. No change this pass.
- **Design consequence, stated once and applied everywhere.** Even with
  RTC, S3 replication is a 15-minute-class mechanism against a 60-second
  RPO, so S3 is off the payment path by design: reports, exports, backups,
  and settlement files, with settlement files regenerable from Aurora if
  the newest copy has not landed. What S3 replication does buy is the
  corruption and ransomware restore path: versioned replica buckets in
  Hyderabad that a Mumbai-region destructive event cannot reach, provided
  delete-marker replication and bucket policies are configured so deletion
  does not replicate as faithfully as data. That configuration choice is a
  strategy decision, not a default to accept blindly.
- **Open for Day 9:** which buckets replicate with RTC versus plain CRR
  (cost against predictability), delete-marker and replica-modification
  settings, KMS key arrangement per region for SSE-KMS objects, and
  replication metrics alarming.

## 6. Cross-cutting questions for Days 8-9

1. Lag budgets: every payment-path link claims typical lag under a second
   against a 60-second RPO. The strategy sets per-component alarm
   thresholds (warn and page) and the operator action at each, because the
   RPO is only as real as the response to growing lag at 1,200 TPS.
2. Consistency story per component, in CAP terms, including what each store
   does during a Mumbai-Hyderabad partition and how split-brain is fenced.
3. The unreplicated tail: reconciliation procedure and merchant-visible
   outcomes for transactions, idempotency keys, and events inside the lag
   window when Mumbai is lost.
4. Bandwidth and cost inputs: replication volume per link at peak and
   average load, for the cost model, including DynamoDB replicated writes
   and ElastiCache data-transfer-out.
5. Failback: reverse replication setup per component and the planned
   switchover sequence, since failover without a designed failback is half
   a design.
6. Verify list carried forward: db.r6g availability and pricing in
   ap-south-2; Aurora PostgreSQL 15.4 global-database version compatibility;
   Redis engine version and node family against the Global Datastore list;
   MSK Replicator limits and offset-sync conditions at this scale; exact
   `rds.global_db_rpo` semantics. Anything still unverified when the
   strategy is written is marked unverified there, not smoothed over.
