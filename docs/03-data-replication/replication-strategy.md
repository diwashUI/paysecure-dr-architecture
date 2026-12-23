# Data Replication Strategy

Complete, Days 8-9, 22-23 Dec 2026: Aurora PostgreSQL, DynamoDB,
ElastiCache Redis, MSK Kafka, and S3, plus the CAP theorem analysis
and split-brain fencing procedure in section 8. The companion
[sequence-diagrams.md](sequence-diagrams.md) draws the normal,
failover, and reconciliation flows decided here.
This strategy implements the topology recommendation in
[comparison-matrix.md](../02-multi-region-design/comparison-matrix.md)
(active-passive hot standby in Hyderabad, built active-active-ready)
and builds on the evidence in
[replication-research-notes.md](replication-research-notes.md), which
cites the AWS sources accessed on 17 Dec 2026. Where a service fact
could not be verified from those sources, it is labelled unverified
rather than smoothed over.

Fixed figures used throughout, from the brief's simulation data:
3.2 million transactions per day worth 500 crore INR, 45,000
merchants, peak 1,200 TPS, average about 250 TPS in business hours,
P99 latency 180 ms against the NPCI 300 ms UPI ceiling, Mumbai
(ap-south-1) primary and Hyderabad (ap-south-2) secondary at a brief
figure of 15-25 ms round-trip time (RTT, unmeasured), mandate of
99.99% uptime (at most 52.6 minutes of downtime a year), RPO under
1 minute, and RTO under 5 minutes. The average transaction value
implied by the brief is 500 crore INR divided by 3.2 million, about
1,562 INR; it is used below only to size exposure, never as a claim
that exposed transactions are lost revenue.

## 1. The decision in one table

| Component | Mechanism | Mode | Hyderabad state | Conflict rule |
| --- | --- | --- | --- | --- |
| Aurora PostgreSQL 15.4 (transactions, merchant configs, tokenised card data, settlement batches) | Aurora Global Database, storage-level replication | Asynchronous, typical lag under 1 second | Read-only secondary cluster until promoted | None: single writer in Mumbai |
| DynamoDB (sessions, idempotency keys; 10,000 RCU / 5,000 WCU today) | Global Tables, multi-Region eventual consistency | Asynchronous, usually propagated within about 1 second, no replication-latency SLA | Full replica, writable in principle, unused while Mumbai serves | Last writer wins at item level, made harmless by item design |
| ElastiCache Redis cluster mode (merchant config cache, rate-limit counters, transaction lookups) | Global Datastore | Asynchronous, typically under 1 second | Read-only secondary until explicitly promoted | None: single writable primary in Mumbai |
| MSK Kafka, 6 brokers, about 50,000 msg/s peak, 7-day retention (transaction events, settlement triggers, webhooks, audit) | MSK Replicator (MirrorMaker 2 as documented fallback) | Asynchronous, off the payment path | Standby cluster with replicated topics and consumer-group offsets | None: single producer region; consumers idempotent against re-read records |
| S3 (reports, exports, settlement files, backups) | Cross-Region Replication, Replication Time Control on settlement and backup buckets | Asynchronous, 15-minute class even with RTC | Versioned replica buckets, nothing to promote | Versioning retains both copies; delete markers do not replicate |

Three honest limits shape everything below, verified in the Day 5
research and restated here so this document cannot be misread.
First, Aurora Global Database and ElastiCache Global Datastore are
single-writer services for the Mumbai-Hyderabad pair: Hyderabad
cannot accept ledger or cache writes until it is promoted, so there
is no multi-writer money state to design conflict resolution for.
Second, DynamoDB multi-Region strong consistency is not available
for Mumbai-Hyderabad: as checked on 17 Dec 2026 Hyderabad is not in
its supported region list, it requires exactly three participating
regions, and a witness region would store replicated write data
outside India, which collides with data localisation for idempotency
keys. Third, asynchronous replication means unplanned-failover RPO
is typically non-zero, set by lag at the moment of failure; RPO 0
applies to planned switchover between healthy clusters, not to
losing Mumbai. The design goal is therefore not zero loss. It is
lag held orders of magnitude inside the 60-second RPO, alarmed
early enough to act, with reconciliation for the small tail that
can still be in flight.

## 2. Synchronous versus asynchronous: the latency arithmetic

The NPCI ceiling is 300 ms end to end. PaySecure's P99 today is
180 ms, leaving a 120 ms budget for anything the DR design adds to
the request path. The question per component is what synchronous
cross-region acknowledgement would cost against that budget, and
what it would buy.

A synchronous commit to Hyderabad costs at least one Mumbai-Hyderabad
round trip, 15-25 ms on the brief's unmeasured figure, plus
secondary-side processing before the acknowledgement returns. That
processing time is not in the brief; assuming 5-15 ms for durable
apply and acknowledgement (labelled assumption, to be measured in
drills), one synchronous commit adds roughly 20-40 ms. For a payment
that commits exactly once, P99 would move from 180 ms to about
200-220 ms, leaving 80-100 ms of headroom. That fits, and it is
important to say so plainly: at 15-25 ms RTT, synchronous
replication between Mumbai and Hyderabad is not ruled out by the
NPCI ceiling for a single commit.

It is ruled out, or at least not chosen, by three other facts.
First, payments rarely commit once. A transaction that writes the
ledger row, updates merchant state, and records settlement intent
as separate sequential commits (assumption: 2-3 sequential commits
on the hot path, to be confirmed against the transaction-processor
code) would pay 40-120 ms, moving P99 to 220-300 ms and spending
the entire budget at the bad end, before any jitter. Second, the
15-25 ms figure is a typical RTT, not a P99 RTT; synchronous
acknowledgement puts the tail of the inter-region link, including
congestion and retransmission, directly into the tail of every
payment, and a Hyderabad or link failure then forces a choice
between blocking payments in a healthy Mumbai or silently dropping
to asynchronous behaviour. Third, for two of the three components
the synchronous option does not exist to buy: Aurora Global
Database and ElastiCache Global Datastore replicate asynchronously
by design, and DynamoDB strong consistency is unavailable for this
pair as shown above. Write forwarding from an Aurora secondary
does not change this; it forwards the write to the primary and does
not make cross-region commits synchronous or give RPO 0 on
unplanned failure.

The decision is therefore asynchronous replication on all three
links, spending 0 ms of the 120 ms budget in normal operation and
keeping P99 at 180 ms, in exchange for an RPO exposure equal to
replication lag. Sized at peak load, that exposure is: about
1,200 transactions inside a 1-second lag window (about 18.75 lakh
INR of volume at the brief's average value), 6,000 at 5 seconds,
18,000 at 15 seconds, and 72,000 at the full 60-second RPO edge.
Exposure is not loss: most of those transactions are recoverable
from idempotency records, NPCI and partner-bank records, and
reconciliation, as sections 3-5 describe. But the arithmetic is
why lag is treated as a paging SLO in section 5 rather than a
dashboard curiosity. A link quietly drifting from 1 second to
30 seconds of lag has consumed half the RPO before anything has
failed.

## 3. Aurora PostgreSQL: Aurora Global Database

### 3.1 Mechanism and justification

Aurora is the system of record for money state: transactions,
merchant configurations, tokenised card data, and settlement
batches, on a db.r6g.2xlarge writer with two readers in Mumbai
today. The mechanism is Aurora Global Database: one primary cluster
with a single writer in Mumbai, a read-only secondary cluster in
Hyderabad, and replication at the storage layer rather than by
replaying SQL statements. AWS describes typical cross-region lag
as under a second and RPO as typically measured in seconds.
Hyderabad as a Global Database secondary is officially evidenced
(AWS announcement of 6 Mar 2023 and an AWS blog post specifically
on Mumbai-Hyderabad Global Database for India data sovereignty;
sources in the research notes). This is the right mechanism
because the alternative shapes are worse for a ledger: logical
replication would need conflict handling the business does not
want, backup-and-restore cannot meet RPO under 1 minute, and a
self-managed standby would put storage replication correctness on
8 platform engineers.

Secondary sizing is a deliberate choice, not a default. The
Hyderabad cluster runs provisioned instances able to take the full
1,200 TPS peak write load immediately on promotion, not a headless
or minimal cluster that must scale during the RTO window, because
promotion plus scale-up serialised inside 5 minutes is exactly how
RTO budgets die. The cost of that warmth is priced in the cost
model; the replication decision is that RTO under 5 minutes is
bought with a warm secondary. Two items remain unverified and are
carried as open questions, not assumptions: db.r6g instance-class
availability and pricing in ap-south-2, and Aurora PostgreSQL
15.4 engine-version compatibility for a global database. Both must
close before Terraform for this component is finalised.

### 3.2 Sync versus async, and the RPO bound lever

Replication is asynchronous, per section 2: 0 ms added to the
180 ms P99, typical lag under 1 second against a 60-second RPO.
Aurora PostgreSQL also offers the `rds.global_db_rpo` parameter,
which bounds RPO by blocking primary commits when a secondary lags
beyond a configured target (minimum 20 seconds per secondary
summaries of the AWS documentation; exact semantics unverified and
to be confirmed before any use). This is a real lever and the
decision is to leave it disabled at launch, for a stated reason:
it converts a Hyderabad or link degradation into payment failures
in a healthy Mumbai, trading the 99.99% availability mandate
(52.6 minutes a year) for a harder RPO bound, at exactly the
moment the business can least afford blocked payments. Instead,
lag is alarmed at 5 and 15 seconds (section 5), settlement batch
load is shed first when lag grows, and the parameter is revisited
after drills produce a measured lag distribution. The honest
consequence is stated plainly: RPO under 1 minute is an SLO held
by typical sub-second lag plus operator response, not a hard
guarantee the database enforces. If the BCRB wants the hard bound,
the price is blocked commits during link trouble, and that trade
should be made knowingly.

### 3.3 Conflict resolution and consistency model

There are no write-write conflicts to resolve: one writer, in
Mumbai, serialises all ledger commits, so committed transaction
state has a total order. Consistency is strong at the writer:
read-your-write holds for any read routed to the Mumbai writer
endpoint. Reads from Hyderabad's secondary are eventually
consistent, stale by the current replication lag, typically under
1 second. That split drives a routing rule that application code
must obey: any read that decides money movement (checking a
just-written transaction before a refund, reading merchant
configuration before applying new limits, settlement state before
paying out) goes to the writer or waits for a lag check, while
reporting and merchant-portal reads may use the secondary and
accept sub-second staleness. After promotion, Hyderabad becomes
the single writer and the same rules apply with regions swapped;
at no point do both clusters accept writes, and fencing the old
writer during a partition is the section 8 procedure, referenced
here so the dependency is explicit.

### 3.4 Failure modes

- **Lag spike under settlement batch load.** Batch writes compete
  with the replication stream; lag grows from under 1 second
  toward the alarm thresholds. Response: shed or defer batch work
  first (settlement is regenerable and deferrable, payments are
  not), page at 15 seconds, and treat sustained lag above
  30 seconds as an RPO incident even if nothing has failed.
- **Hyderabad secondary unavailable.** Mumbai keeps serving;
  replication queues and catches up on recovery. The risk is a
  Mumbai failure during the catch-up window, which is why
  secondary health is alarmed as a DR-readiness signal, not a
  background detail.
- **Mumbai loss with an unreplicated tail.** Promotion makes
  Hyderabad the writer with the last lag-window of commits
  missing, typically under 1 second (about 1,200 transactions at
  peak). Those transactions are resolved by reconciliation against
  DynamoDB idempotency records and NPCI/partner-bank records:
  committed-and-replicated, committed-not-replicated (merchant
  outcome resolved from external records, never guessed), or never
  committed (safe to retry under the same idempotency key).
- **Logical corruption replicates faithfully.** Storage-level
  replication copies a bad migration or accidental delete to
  Hyderabad within about a second; Global Database is not a
  corruption defence. Point-in-time restore and the runbook for
  database corruption carry that risk, and delayed-restore
  options are evaluated there, not here.
- **Promotion without fencing.** If Mumbai is partitioned rather
  than dead and both clusters accept writes, the ledger forks.
  Promotion procedure therefore requires the fencing checks in
  the Day 9 split-brain section before Hyderabad accepts writes.

### 3.5 Monitoring

Primary metric: `AuroraGlobalDBReplicationLag` (CloudWatch),
evaluated per secondary. Warn at 5 seconds sustained for 2 minutes
(operator investigates, sheds batch load); page at 15 seconds
sustained for 1 minute (RPO incident, incident commander engaged);
page immediately at 45 seconds on any single evaluation, because
15 seconds of margin to the 60-second RPO is the last point where
response can still change the outcome. Supporting metrics: writer
CPU and connections in both regions (a hot secondary that cannot
take peak load is a failed standby), secondary reader lag within
Hyderabad, and promotion-drill timings recorded against the
RTO under 5 minutes budget. Thresholds are design choices sized
from the exposure arithmetic in section 2, to be tuned against
drill measurements, not AWS defaults.

## 4. DynamoDB: Global Tables for sessions and idempotency keys

### 4.1 Mechanism and justification

DynamoDB holds sessions and idempotency keys at 10,000 RCU /
5,000 WCU provisioned today. The mechanism is Global Tables in
multi-Region eventual consistency mode: each region holds a
replica table, applications use the regional endpoint, replication
is asynchronous with a newly written item usually propagated
within about a second, conflicts resolve by last writer wins at
item level, and there is no SLA on replication latency (sources in
the research notes). Mumbai-Hyderabad Global Tables availability
was evidenced on Day 3 and nothing since contradicts it. Capacity
planning must cover replicated writes landing in Hyderabad on top
of the current provisioned shape, at current replicated-write
pricing; the brief's 1.5x replicated-WCU figure is outdated since
the November 2024 price cut (see deliberate-errors-found.md), and
exact ap-south-1 and ap-south-2 unit prices are cost-model work.

Global Tables is the right mechanism for idempotency specifically
because it is the only one of the three stores that is writable in
both regions without promotion. During a Mumbai loss, Hyderabad
services use their local replica immediately; there is no
promotion step in the RTO critical path for this component, and
merchant retries landing in Hyderabad find the keys Mumbai wrote
seconds earlier. The price is the propagation window analysed
below, and the design pays it knowingly because the alternative,
keeping idempotency only in Aurora, would put a ledger-database
write on every payment attempt including rejected ones, and would
still need cross-region replication of that state.

### 4.2 Sync versus async, and the one-second window

There is no synchronous option to evaluate for this pair.
Multi-Region strong consistency would give zero RPO for
acknowledged writes by synchronously replicating to at least one
other region, but as checked on 17 Dec 2026 it requires exactly
three participating regions from a supported list that includes
Mumbai and Singapore but not Hyderabad, and a witness region
would store replicated write data outside India. It also does not
support TTL, local secondary indexes, or transactions, which
matters for session data. It is recorded as a revisit item if
Hyderabad joins the supported list without an offshore witness;
until then the design runs on eventual consistency and says so.

The residual risk is precise. At peak 1,200 TPS, about 1,200
idempotency writes are inside the roughly 1-second propagation
window at any moment. A duplicate charge needs more than that: the
same merchant must retry the same payment, the retry must land in
Hyderabad (in normal operation it does not, since Mumbai serves;
the realistic path is a failover inside the window), and it must
arrive before the original key replicates. That is a small subset
of a small window, but small is not zero, and duplicate charges
are the failure merchants and regulators remember. Three
mitigations stack. First, item design (section 4.3) makes the
losing write harmless in most interleavings. Second, the Aurora
ledger carries a unique constraint on (merchant, idempotency key)
written in the same state change that records the payment, so the
ledger itself refuses a second execution even if the DynamoDB
item is temporarily wrong; after promotion, Hyderabad's Aurora is
that backstop. Third, every suspected duplicate is a
reconciliation break with a named owner and a merchant-visible
resolution, never a silent auto-adjustment. Latency cost in
normal operation is 0 ms of the 120 ms budget: the conditional
put is local to Mumbai, and replication happens off the request
path.

### 4.3 Conflict resolution and consistency model

Last writer wins is safe only if the item design makes the losing
write harmless. The rules, consistent with the active-active
design, are:

- **Idempotency items are write-once in effect.** The key is a
  hash of merchant identity plus the client's idempotency key.
  The first writer creates the item with a conditional put
  (`attribute_not_exists`) in state `IN_PROGRESS`, storing a hash
  of the request payload. Completion updates the same item to
  `COMPLETED` with the transaction reference. State only moves
  forward, `IN_PROGRESS` to `COMPLETED`, never back, and a
  completed item is never deleted inside its retention window, so
  last writer wins can never resurrect a spent key or reopen a
  completed payment. A retry that finds `COMPLETED` replays the
  stored response; a retry that finds `IN_PROGRESS` waits briefly
  and re-reads, then returns a retryable error rather than
  executing in parallel. If two regions somehow both execute, the
  payload hash and transaction reference mismatch is detected as
  a reconciliation break, and the Aurora unique constraint is the
  backstop that stops money moving twice.
- **Sessions are disposable.** A session written in Mumbai and
  read in Hyderabad may be missing for about a second; the
  merchant portal re-authenticates rather than failing. Sessions
  carry no payment authority, so last writer wins on session
  attributes is acceptable, and session loss on failover is a
  user-experience event, not a data-loss event.
- **No counters in DynamoDB.** Anything that increments (rate
  limits, velocity checks) stays out of last-writer-wins storage,
  because two concurrent increments collapse into one. Counters
  live in Redis (section 5) or are derived from Aurora state.

Consistency is eventual across regions, with read-your-write
inside the writing region for the conditional-put flow. No
cross-region read is ever treated as authoritative for money
movement; DynamoDB decides who may attempt execution, Aurora
decides what actually happened.

### 4.4 Failure modes

- **Propagation lag beyond about 1 second.** There is no
  replication-latency SLA, so lag can grow under load or during
  an AWS-side event. The idempotency window widens linearly:
  5 seconds of lag at peak puts about 6,000 keys in flight.
  Alarming is in section 4.5; the operator response is to treat
  sustained lag as elevated duplicate-charge risk, tighten retry
  handling, and avoid voluntary failover until lag recovers.
- **Capacity throttling in Hyderabad.** Replicated writes consume
  Hyderabad capacity; if the replica is under-provisioned,
  replication itself throttles and lag grows silently. Replica
  capacity is sized for peak replicated writes plus failover
  serving load, and throttling in either region pages.
- **Hot partition on a large merchant.** A single merchant's
  retry storm concentrates on few keys. Conditional puts remain
  correct, but latency on those items rises; per-merchant rate
  limiting in Redis is the first defence.
- **Failover inside the propagation window.** Covered in
  section 4.2: mitigated by item design, the Aurora unique
  constraint, and reconciliation, not eliminated. The runbook
  for primary-region failure includes comparing DynamoDB state
  against Aurora transactions and NPCI/bank records for the
  affected window before honouring retries at full speed.
- **TTL and retention mistakes.** Idempotency items must outlive
  any plausible merchant retry horizon; a TTL shorter than that
  reopens duplicate execution after expiry. Retention is set
  deliberately (assumption: at least 24 hours, to be confirmed
  against merchant retry behaviour) and expiry of `COMPLETED`
  items inside the window is alarmed as a configuration error.

### 4.5 Monitoring

Primary metric: `ReplicationLatency` in CloudWatch, per
region pair and table. Warn at 5 seconds sustained for 2 minutes;
page at 15 seconds sustained for 1 minute, on the same exposure
logic as Aurora (15 seconds at peak is about 18,000 keys in
flight, a quarter of the 60-second RPO spent on this link alone).
Supporting metrics: consumed read/write capacity against
provisioned limits in both regions, throttled requests (any
sustained throttling pages, because it directly manufactures
replication lag), and conditional-put failure rate, where a
spike means either a retry storm or duplicate attempts and either
way a human should look. Session-table lag uses the same
thresholds for operational simplicity, with the understanding
that its impact is re-authentication, not money.

## 5. ElastiCache Redis: Global Datastore

### 5.1 Mechanism and justification

Redis in cluster mode holds three things with very different loss
tolerances: merchant config cache (rebuildable from Aurora, the
system of record), rate-limit counters (losing the last second of
increments is tolerable, losing the counters entirely during an
attack is not), and transaction lookups (a cache miss falls
through to Aurora). The mechanism is ElastiCache Global
Datastore: one writable primary cluster in Mumbai, a read-only
secondary in Hyderabad, fully managed asynchronous replication
with latency typically under 1 second. Promotion of the secondary
is explicit, there is no automatic cross-region failover, and it
typically completes in under a minute once initiated. Hyderabad
support is official and recent: the 29 Apr 2025 AWS announcement
added Global Datastore in 15 additional regions including
Hyderabad, and current documentation lists both Mumbai and
Hyderabad (sources in the research notes).

Constraints that bind the design: all clusters in a global
datastore should match on primary node count, node type, engine
version, and shard count; supported instance families are a
listed set (M5, M6g, M7g, M8g, R5, R6g, R7g, R8g, C7gn, C8gn in
size large and above, with documentation lists varying slightly
by revision); clusters must run in a VPC; IPv6 and cross-account
deployments are not supported. The current Redis engine version
and node family are not stated in the brief, so matching them
against the supported list in both regions is an open verification
item, and the Hyderabad cluster is sized identically to Mumbai
rather than smaller, because a secondary that must reshard or
resize during promotion spends RTO it does not have. Global
Datastore is justified over a self-managed Redis replication link
because cache correctness under failover is exactly the kind of
quiet, stateful problem that breaks at 3 a.m.; managed
replication plus an explicit promotion step is operable by
8 platform engineers.

### 5.2 Sync versus async, and fail-open versus fail-closed

Replication is asynchronous, typically under 1 second, spending
0 ms of the 120 ms latency budget. A synchronous cache would be
the worst latency trade of the three components even if it were
offered: a payment touches Redis several times (merchant config,
rate-limit check and increment, transaction lookup; assumption:
3-6 cache operations per payment), so per-operation
cross-region acknowledgement at 20-40 ms each would add
60-240 ms and breach the NPCI 300 ms ceiling on cache traffic
alone, to protect data that is mostly rebuildable. Async is not a
compromise here; it is the correct design.

The decision this component does force is what rate limiting does
while Hyderabad Redis is promoting, and if counters arrive stale.
The choice is fail-open with a floor, stated explicitly because
the current-state FMEA flags exactly this decision. During the
promotion window (typically under a minute once initiated, inside
the RTO under 5 minutes budget), payment-api applies a static,
conservative per-merchant ceiling from local configuration rather
than either unlimited traffic (fail fully open, inviting abuse
during the exact window attackers would choose) or rejecting all
payments (fail closed, converting a cache promotion into a
self-inflicted outage against the 99.99% mandate). Once promoted,
counters resume from replicated state missing at most the last
lag window of increments, typically under 1 second, which
slightly under-counts recent traffic and is accepted. Merchant
config cache misses during warm-up fall through to Aurora reads,
which is why Aurora secondary read capacity in Hyderabad is sized
for a cold-cache surge, not only steady state.

### 5.3 Conflict resolution and consistency model

No write-write conflicts exist: one writable primary in Mumbai,
read-only secondary in Hyderabad, promotion moves the single
writer. Consistency is read-your-write at the primary and
eventually consistent, stale by replication lag, at the
secondary. Application rules follow the data classes: rate-limit
decisions in Mumbai use the primary only; Hyderabad reads before
failover are for standby validation and synthetic checks, never
for live enforcement; transaction lookups tolerate staleness
because a miss or stale hit is verified against Aurora before any
money decision. After promotion, Hyderabad is the primary and
Mumbai, when it returns, rejoins as a secondary and resynchronises;
counters written in Hyderabad during the incident are the
surviving values, and Mumbai's pre-failure counter state is
discarded rather than merged, because merging counters from two
epochs double-counts. That discard is safe precisely because
counters are enforcement hints, not ledger state.

### 5.4 Failure modes

- **Promotion delay or failure.** No automatic cross-region
  failover exists; a missed or failed promotion leaves Hyderabad
  read-only while compute is ready. Promotion is therefore an
  explicit, timed step in the failover runbook with a named
  owner, rehearsed in drills, and its typical under-a-minute
  duration is measured, not assumed.
- **Cold or stale cache after promotion.** Merchant config cache
  may be warm (replicated) but transaction lookups churn fast;
  a miss storm hits Aurora. Mitigation is the Aurora read
  headroom above plus request coalescing in payment-api
  (assumption: to be confirmed in code), and synthetic warm-up
  of top-merchant configs during failover validation.
- **Evictions or memory pressure in Hyderabad.** A secondary
  sized identically but holding replicated data plus failover
  load can evict under pressure, silently degrading hit rate.
  Eviction rate in Hyderabad is alarmed as a readiness signal.
- **Lag growth under write-heavy load.** Counter increments at
  1,200 TPS peak are small writes but numerous; lag beyond a
  few seconds means promoted counters under-count materially
  and config changes propagate slowly. Thresholds below.
- **Split-brain promotion.** Promoting Hyderabad while Mumbai
  still accepts cache writes forks counter state. As with
  Aurora, fencing checks from the section 8 split-brain procedure gate
  promotion; the consequence here is miscounted rate limits, not
  forked money, which is why Redis promotion may proceed on a
  lower certainty threshold than Aurora promotion in the
  runbooks, a deliberate asymmetry.

### 5.5 Monitoring

Primary metric: `GlobalDatastoreReplicationLag` (CloudWatch;
metric name as recorded in the research notes, to be confirmed
against the live console at implementation). Warn at 5 seconds
sustained for 2 minutes; page at 15 seconds sustained for
1 minute, matching the other links so operators learn one set of
numbers. The impact at those thresholds is lower than Aurora or
DynamoDB (stale counters and config, not money), and the page is
justified by what lag signals about link or cluster health
generally, since all three links share the Mumbai-Hyderabad path.
Supporting metrics: evictions and memory utilisation in both
regions, connected clients and command latency at the primary,
cache hit rate for merchant config, and promotion duration in
every drill against the under-a-minute typical figure.

## 6. MSK Kafka: MSK Replicator, MirrorMaker 2 as fallback

### 6.1 Mechanism and justification

MSK carries transaction events, settlement triggers, webhook
dispatch, and audit ingestion at about 50,000 messages per second
peak on 6 brokers with 7-day retention. None of that is on the
synchronous payment path (the merchant response does not wait for
a consumer), but losing the tail of it on failover loses
settlement triggers and audit evidence, so it replicates.

The mechanism is MSK Replicator from the Mumbai cluster to a
standby cluster in Hyderabad. Replicator is the managed option:
it scales its own replication resources and replicates topic
configurations, ACLs, and consumer-group offsets alongside the
records. Hyderabad availability is evidenced, not assumed: the
AWS announcement of 18 Nov 2025 added MSK Replicator in Hyderabad
and also lists Mumbai (source in the research notes). That date
matters and is stated plainly: the service has been available in
the DR region for about a month at design time, so limits at this
cluster shape are an open verification item below, not a fact
this document invents.

MirrorMaker 2, Apache Kafka's Connect-based replicator (source,
checkpoint, and heartbeat connectors, topic prefixing by default,
translated offsets when offset sync is enabled), is the documented
fallback, not a co-equal choice. It would run on infrastructure
PaySecure operates, including MSK Connect, and buys control
Replicator does not offer, at the cost of owning connector
scaling, upgrades, and failure recovery with 8 platform
engineers. AWS guidance positions Replicator as generally
preferred for same-account MSK-to-MSK replication, and nothing in
PaySecure's topic set needs MirrorMaker-only control. The
fallback triggers are stated now so the choice can be revisited
on evidence: Replicator cannot sustain the throughput envelope
below, its offset-sync conditions cannot support the failback
design in section 6.4, or a required topic feature is
unsupported. Until one of those is shown, Replicator is the
design and MirrorMaker 2 is not built.

Topic scope is decided by loss tolerance, not by convenience:

| Topic class | Replicate | Loss tolerance and reason |
| --- | --- | --- |
| Settlement triggers | Yes | A lost trigger delays merchant payout; a duplicated trigger must never pay twice (section 6.3) |
| Transaction events | Yes | Downstream reconciliation and reporting rebuild from these; gaps become reconciliation breaks |
| Audit ingestion | Yes | Audit evidence must survive the region it describes; gaps are a compliance finding, not just data loss |
| Webhook dispatch | Yes | Merchants act on webhooks; duplicates are absorbed by merchant-side idempotency keys, loss is not recoverable |
| Notification and other regenerable events | Yes, lower priority | Regenerable from Aurora state; replicated because the marginal cost is small, shed first under replication pressure |

The brief does not give a per-topic message split or payload
sizes, so throughput is sized as an envelope with labelled
assumptions: at 50,000 messages per second peak and an assumed
0.5-1 KB average record, replication traffic is roughly
200-400 Mbps, consistent with the active-active diagram's
bandwidth envelope. Average load scales down with the roughly
250 TPS business-hours average against 1,200 TPS peak, but the
replicator and the Hyderabad cluster are sized for peak plus
catch-up headroom, because a replicator that falls behind at
peak and catches up overnight has already spent the RPO during
the hours that matter. Hyderabad brokers and storage are sized
to serve the full peak as producers after failover, not only to
receive replication; a standby that can receive but not serve
fails the RTO under 5 minutes budget the same way a cold Aurora
secondary would. The 7-day retention is mirrored in Hyderabad,
so a failover does not shorten the replay window consumers and
auditors rely on.

### 6.2 Sync versus async, and what the RPO means for events

Replication is asynchronous and spends 0 ms of the 120 ms
latency budget: producers acknowledge against the Mumbai cluster
only, and no merchant response waits for Hyderabad. A
synchronous cross-region produce is not a real option to weigh
here. It would put the 15-25 ms Mumbai-Hyderabad round trip,
plus target-cluster write time, on every event publish; at
50,000 messages per second that is a throughput and tail-latency
problem before it is a correctness benefit, and the events
themselves are consequences of payments that Aurora has already
committed. The ledger is the record; the event stream is derived
from it. That ordering is what makes asynchronous event
replication safe: any event lost in the replication tail
corresponds to a transaction Aurora either has (regenerate the
event during reconciliation) or does not have (the payment did
not commit, and there is nothing to settle or audit beyond the
attempt records in DynamoDB).

Sized at peak, a 1-second replication lag puts about 50,000
records in flight, 5 seconds about 250,000, and the full
60-second RPO edge about 3 million. Those numbers look alarming
next to the Aurora figures and must not be read the same way:
records are not transactions, one transaction emits several
events, and the recoverable-from-Aurora argument above applies
to nearly all of them. The exceptions are audit records of
actions that exist nowhere else, which is why audit ingestion
replicates in the highest-priority class and why the application
rule is that audit-worthy actions write their record to Aurora
(or an Aurora-backed outbox, assumption: to be confirmed against
the audit-logger design) rather than only to Kafka. Kafka is
never the sole copy of anything the business cannot regenerate.

### 6.3 Conflict resolution and consistency model

There are no write-write conflicts in normal operation: Mumbai
is the single producer region, Hyderabad topics receive
replication only, and producers switch region only as part of a
declared failover. The consistency problem is not conflict, it
is offset translation. Replicated records land at different
offsets on the Hyderabad cluster, consumer-group offset
replication is asynchronous, and a consumer resuming in Hyderabad
after failover may re-read some records it already processed in
Mumbai, or, if offsets were translated ahead of the records it
actually processed, skip some. The realistic guarantee across
failover is at-least-once delivery with a re-read window, and
the design states it that way rather than promising
exactly-once it cannot deliver.

Three invariants make at-least-once safe. First, every consumer
is idempotent: settlement triggers carry the settlement batch
identity and are applied against Aurora state that refuses a
second payout for the same batch, webhook dispatch carries the
merchant idempotency key, and audit ingestion deduplicates on
the event identity. A re-read record is a no-op, verified in
drills, not a hope. Second, ordering is relied on only within a
partition keyed by merchant or transaction identity; no consumer
assumes a global order across topics or partitions, and
cross-region clock comparison is never used to order events.
Whether Replicator preserves per-partition order into the target
topic is a verification item; consumers are written to tolerate
the answer being no for the failover boundary records. Third,
settlement runs under the single-runner lease with fencing
epoch from the active-active design, so even if both regions'
consumers briefly run during a partition, only the lease holder
pays out, and the epoch rejects work from the fenced side.

### 6.4 Failure modes and failback

- **Replication lag growth at peak.** Lag converts directly into
  event RPO. Response mirrors Aurora: shed the regenerable
  topic class first, page on the thresholds below, and treat
  sustained lag as an RPO incident. Voluntary failover is
  deferred until lag recovers, because failing over into a
  stale event stream manufactures reconciliation work.
- **Hyderabad cluster unavailable or throttling.** Mumbai keeps
  serving; replication backs up against the 7-day retention, so
  catch-up is possible for days, but DR readiness is degraded
  the whole time and alarmed as such. Storage sizing in
  Hyderabad must absorb catch-up bursts on top of live
  replication.
- **Schema or ACL drift.** Replicator copies topic
  configurations and ACLs, but schema registry contents and
  application-level topic creation are PaySecure's
  responsibility (assumption: schema management arrangement to
  be confirmed). A Hyderabad consumer that cannot deserialise
  replicated records fails the failover at the worst moment, so
  schema parity is a drill check, and topic creation is
  infrastructure-as-code in both regions, never console clicks
  in one.
- **Poison records replicate faithfully.** A malformed record
  that crashes a Mumbai consumer will crash the Hyderabad one
  after failover. Dead-letter handling and consumer quarantine
  are application requirements in both regions, and replay
  tooling must be able to skip a named offset range.
- **Failback and bidirectional replication.** Returning to
  Mumbai needs replication in the reverse direction for records
  produced in Hyderabad during the incident, without loops
  (records replicated Mumbai to Hyderabad must not replicate
  back as new). Secondary summaries of the AWS documentation
  describe paired replicators with identical topic names as the
  bidirectional arrangement, with conditions on offset sync;
  this is unverified and is the single most important MSK item
  to confirm before implementation, because the alternative,
  rebuilding Mumbai topics and replaying from Aurora, is a
  different failback runbook. Until verified, the failback
  design in section 8 assumes reverse replication is configured
  and loop prevention is proven in a drill, and says so.
- **Split-brain producing.** If a partition leads both regions
  to accept producers, both event streams are real and neither
  is discarded. Settlement and audit consumers reconcile by
  identity against Aurora, which is why the fencing procedure
  in section 8 gates producer switch-over on the same certainty
  as Aurora promotion for settlement topics, while webhook and
  notification producers may switch earlier.

### 6.5 Monitoring

Primary signal: replication lag in seconds between the clusters,
per topic class where the tooling exposes it. The exact
CloudWatch metric name for MSK Replicator lag is a verification
item against the live console at implementation; the thresholds
are decided now so the alarm design does not wait on the name.
Warn at 5 seconds sustained for 2 minutes; page at 15 seconds
sustained for 1 minute for settlement, transaction-event, and
audit classes, matching the other payment-path links so
operators learn one set of numbers; page immediately at
45 seconds. At 50,000 messages per second, 15 seconds is about
750,000 records in flight, which is why the page is justified
even though most records are regenerable: lag that large signals
link or cluster trouble that is probably also hurting the Aurora
and DynamoDB links sharing the Mumbai-Hyderabad path.
Supporting metrics: replicator throughput against the
200-400 Mbps envelope, Hyderabad broker storage and under-
replicated partitions, consumer-group lag in Hyderabad for the
standby consumers kept warm for validation, and offset-sync
freshness. Thresholds are design choices to be tuned against
drill measurements, not AWS defaults.

## 7. S3: Cross-Region Replication, deliberately off the payment path

### 7.1 Mechanism and justification

S3 holds reports, exports, settlement files, and backups. The
brief does not enumerate buckets, so the bucket classes below are
a labelled design assumption to be confirmed against the actual
account; the replication decisions attach to the class, not the
bucket name, so renaming buckets does not change the design.

The mechanism is S3 Cross-Region Replication (CRR) from Mumbai
buckets to versioned replica buckets in Hyderabad. Versioning is
enabled on both sides, as CRR requires. S3 was in Hyderabad at
region launch and Mumbai-to-Hyderabad CRR is evidenced from the
Day 3 research, including a bi-directional walkthrough; unlike
MSK Replicator, this is a mature capability in the DR region and
no availability caveat applies.

Replication Time Control (RTC) is enabled selectively, and the
selectivity is the decision. RTC makes replication predictable:
most objects in seconds, 99.99% within 15 minutes, backed by an
SLA of 99.9% of objects within 15 minutes in a billing month,
with replication metrics and event notifications. It also costs
more per object and per gigabyte. Settlement files and backups
get RTC, because after a Mumbai loss the first operational
questions are "where is the latest settlement file" and "what
can we restore from", and a predictable 15-minute bound answers
them. Reports and exports use plain CRR: they are regenerable
from Aurora, nobody's payout waits on them, and paying RTC
prices for predictability nobody needs is exactly the kind of
spend the cost model should reject. Existing objects are brought
across with S3 Batch Replication at setup; CRR alone only
replicates new writes, and a replica bucket missing history is a
restore path that fails on first use.

### 7.2 Sync versus async, and the honest RPO exception

S3 replication is asynchronous, and even with RTC it is a
15-minute-class mechanism against a 60-second RPO. This document
states the consequence without softening it: S3 does not meet
RPO under 1 minute, is not counted toward it, and must never be
the only home of anything needed inside a minute. That is
acceptable only because of where S3 sits. Everything the
payment path needs inside the RPO lives in Aurora, DynamoDB,
Redis, or MSK. Settlement files are regenerable from Aurora
settlement state if the newest copy has not landed in Hyderabad;
reports and exports are regenerable from Aurora and transaction
events; backups are a restore path measured in hours, where a
15-minute replication bound is not the limiting factor. The
application rule that enforces this is simple and auditable: no
code path may write an object to S3 and then depend on reading
it from Hyderabad inside 15 minutes. Any future feature that
needs that must put the data in Aurora or DynamoDB instead, and
the rule is recorded here so a later design cannot quietly break
the RPO story.

Latency cost to payments is 0 ms of the 120 ms budget: nothing
in the request path reads or writes S3 synchronously. If a
future receipt or invoice feature writes to S3 during a payment,
it writes to the Mumbai bucket asynchronously after the merchant
response, or it does not ship.

### 7.3 Conflict resolution, consistency, and the delete decision

S3 is eventually consistent across regions for replicated
objects, with versioning as the conflict mechanism: if the same
key is written in both regions (possible only during a partition
or a failback overlap, since Mumbai is the single writer in
normal operation), both versions are retained in the replica
bucket and neither silently destroys the other. Resolution is by
class: settlement files and reports are regenerable, so the
Aurora-derived regeneration wins and the divergent object is
kept for audit; backups are immutable once written, so a
same-key conflict indicates a process failure and is
investigated, never auto-resolved.

The most consequential S3 decision is what does not replicate.
Delete-marker replication is disabled: a delete in Mumbai,
accidental, malicious, or ransomware-driven, does not propagate
as a delete in Hyderabad. Replica-modification sync is likewise
off, so changes to replicas do not flow back. The reasoning is
the corruption argument from the Aurora section applied to
objects: replication that faithfully copies destruction is not
a backup. The Hyderabad replica buckets are the copy a
Mumbai-region destructive event cannot reach, and that property
exists only if deletion does not replicate and bucket policies
deny delete on the replicas to every principal except a
break-glass role. The cost of this choice is stated too:
legitimate deletions (retention expiry, data-subject erasure)
must be executed in both regions explicitly, tracked as a
two-region operation, or Hyderabad quietly retains data Mumbai
deleted, which is its own compliance problem. Retention and
erasure runbooks therefore name both buckets, and a periodic
reconciliation listing compares them.

Encryption arrangement: SSE-KMS with a separate customer-managed
key in each region (assumption: current buckets use SSE-KMS, as
the current state lists KMS in the security boundary; to be
confirmed). The replication role needs decrypt permission on the
Mumbai key and encrypt permission on the Hyderabad key, and the
classic silent failure of CRR is exactly this permission pair
being wrong, so replication failure metrics are alarmed below
rather than discovered during a restore. Multi-region keys are
the alternative and are rejected for replica buckets: a key
whose material and policy span both regions weakens the
"Hyderabad copy survives a Mumbai compromise" property that
justifies the replica, and the key-compromise runbook assumes
regional keys can be revoked independently.

### 7.4 Failure modes

- **Replication silently failing on KMS or policy.** Objects
  accumulate as pending or failed while buckets look healthy.
  This is the highest-probability S3 failure and is alarmed on
  pending and failed replication metrics, not on bucket health.
- **Mumbai loss inside the RTC window.** The newest settlement
  file may exist only in Mumbai. Response is regeneration from
  Hyderabad Aurora state, rehearsed in drills, with the
  regenerated file reconciled against settlement batches before
  use. Nothing waits for S3 to catch up.
- **Ransomware or mass deletion in Mumbai.** Delete markers do
  not replicate and replica deletes are policy-denied, so
  Hyderabad versions survive. Restore is from replica versions,
  and the incident is handled by the ransomware runbook; this
  section's job is only to guarantee the copy exists.
- **Failback overlap.** When Mumbai returns, objects written in
  Hyderabad during the incident need reverse replication.
  Bi-directional CRR is evidenced as possible for this region
  pair, but enabling it permanently reopens the
  deletion-propagation question, so the design enables reverse
  rules as part of the failback procedure with delete markers
  still disabled, verifies counts and checksums, and returns to
  one-way replication once Mumbai is primary again. Whether
  replica objects re-replicate and create loops under this
  arrangement is a drill verification item.
- **Version sprawl and cost.** Versioning plus non-replicating
  deletes means Hyderabad accumulates versions Mumbai has
  expired. Lifecycle rules on replica buckets expire non-current
  versions on a stated schedule, priced in the cost model, so
  the safety property does not become an unbounded storage bill.

### 7.5 Monitoring

Primary metrics: `ReplicationLatency`, `BytesPendingReplication`,
and `OperationsPendingReplication` per replication rule, plus
replication-failure events. Thresholds reflect the 15-minute RTC
class rather than the 60-second payment RPO, and using the
payment-path 5/15-second numbers here would page operators for
behaviour the service never promised. For RTC buckets
(settlement, backups): warn when replication latency exceeds
10 minutes sustained, page when it exceeds 15 minutes or pending
operations grow for 30 minutes, because the SLA bound itself is
being breached. For plain CRR buckets (reports, exports): warn
at 1 hour of pending replication, page at 4 hours or on any
replication-failure event. Any replication failure caused by
KMS or policy pages immediately regardless of bucket class,
because it does not self-heal. Supporting signals: replica
bucket version counts against lifecycle expectations, and a
weekly automated restore check that reads a named object version
from Hyderabad, since an untested replica is a hypothesis.

## 8. CAP theorem position and split-brain fencing

### 8.1 What partition tolerance forces, per component

A Mumbai-Hyderabad network partition is not hypothetical: the
two regions are 15-25 ms apart on a link PaySecure does not
control, and a partition is indistinguishable, from either side,
from the other region having died. CAP says that during such a
partition each store must choose consistency or availability;
it cannot have both. The design choice is made per component,
in advance, because the worst version of this decision is the
one improvised at 3 a.m. The summary:

| Component | During partition | CAP position | Why |
| --- | --- | --- | --- |
| Aurora (ledger) | Mumbai keeps writing; Hyderabad stays read-only and stale until fencing completes | CP: consistency over availability | A forked ledger is worse than a paused one; money state must have one history |
| DynamoDB (idempotency, sessions) | Both replicas accept writes; last writer wins on heal | AP: availability over consistency | Item design plus the Aurora unique constraint make the losing write harmless (section 4.3) |
| ElastiCache Redis (cache, counters) | Mumbai primary serves; Hyderabad read-only until promoted | CP for the writer role, with fail-open floor for enforcement | Counters are hints, not ledger state; promotion on lower certainty than Aurora is deliberate (section 5.4) |
| MSK (events) | Mumbai produces; Hyderabad replication stalls, consumers there see a frozen stream | AP for producing, CP for settlement consumption | Events are regenerable from Aurora; settlement payout stays single-runner under lease and fencing epoch |
| S3 (objects) | Mumbai writes; replication queues | AP, eventual | Off the payment path; versioning retains both sides of any overlap |

Two clarifications keep this table honest. First, CAP applies
during a partition; in normal operation the relevant trade is
latency against consistency (the PACELC extension), and section 2
already made that trade: asynchronous replication everywhere,
0 ms of the 120 ms budget spent, P99 held at 180 ms against the
300 ms NPCI ceiling, in exchange for lag-sized RPO exposure.
Second, "CP" for Aurora does not mean payments stop during a
partition. It means Hyderabad does not become a second writer.
If Mumbai is alive, payments continue there at full 1,200 TPS
peak and only DR readiness degrades. Availability is sacrificed
only in the specific case where Mumbai is unreachable and
Hyderabad cannot yet prove Mumbai is dead rather than
partitioned: then payments pause, inside the RTO under 5 minutes
budget, rather than fork the ledger. Sized against the mandate,
one such pause of up to 5 minutes consumes about a tenth of the
52.6-minute annual 99.99% budget, which is the real price of the
CP choice and the reason the fencing procedure below is timed,
rehearsed, and as automated as the evidence allows.

### 8.2 Split-brain: how it happens here

Split-brain in this architecture has a specific shape. Mumbai
loses connectivity to Hyderabad and to the health-checking path,
but not to merchants, NPCI, or partner banks: a partial
partition. Health checks fail, automation or an operator
concludes Mumbai is dead, Hyderabad promotes Aurora and Redis,
DNS shifts traffic, and now two writers exist. Each ledger
accepts real payments. When the partition heals, there is no
merge: the transactions are individually valid, the balances and
settlement batches derived from them conflict, and reconciliation
becomes a financial and regulatory incident rather than a
technical one. Every control below exists to make that sequence
impossible or, failing that, detectable before money moves twice.

The reverse error is also priced: refusing to promote a
genuinely dead Mumbai because certainty never arrives converts a
5-minute RTO into an unbounded outage, at roughly 20.83 crore
INR of blocked volume per hour and about 37.5 lakh INR per hour
of revenue at risk on the brief's figures. Fencing is therefore
a bounded wait for evidence, not an indefinite one.

### 8.3 Fencing procedure gating promotion

Promotion of Hyderabad Aurora (and, at a lower threshold, Redis
and settlement-topic producers) requires the following checks,
in order, each with a named owner in the runbooks. The sequence
is designed to fit inside the RTO budget alongside detection and
DNS propagation, whose timing is specified in the DNS failover
design; if the checks cannot complete inside the budget, the
incident commander decides explicitly between extending the
pause and promoting on incomplete evidence, and records the
decision. Automation may gather the evidence; the promotion
decision itself stays human until drill data justifies otherwise
(assumption: current automation maturity, to be revisited after
the first quarterly drill).

1. **Independent failure evidence.** At least two independent
   signals say Mumbai is impaired: Route 53 health checks from
   outside both regions, and application-level synthetic payment
   probes. A single signal, especially one that shares the
   Mumbai-Hyderabad path, is treated as a possible partition,
   not a death certificate.
2. **Mumbai writer reachability from a third vantage point.**
   The Singapore tertiary, which holds compute only and no
   payment data, probes Mumbai endpoints. If Singapore can reach
   Mumbai and Hyderabad cannot, that is a partition signature:
   do not promote; treat as the network-partition runbook.
   Singapore's role here is witness, not data holder, so data
   localisation is untouched.
3. **Replication state snapshot.** Record Aurora, DynamoDB,
   Redis, and MSK lag at decision time. Lag near zero with
   sudden silence suggests abrupt loss; lag growing before
   silence suggests degradation, and the unreplicated tail to
   reconcile is sized from these numbers (section 2 arithmetic).
4. **Fence before promote.** Before Hyderabad accepts writes,
   Mumbai's ability to accept new writes is revoked as far as
   reachable control planes allow: DNS records point away from
   Mumbai, and any reachable Mumbai-side control (security
   groups, writer endpoint access) is closed. Where Mumbai is
   truly unreachable this step is a no-op, and that fact is
   recorded rather than assumed.
5. **Epoch increment.** Promotion increments a fencing epoch
   stored in DynamoDB (writable in Hyderabad without promotion)
   and stamped on settlement runs and webhook dispatch. Any
   Mumbai-side process that later resurfaces with the old epoch
   is rejected by downstream consumers, so a revived old primary
   cannot pay out or dispatch against the new history.
6. **Promote in dependency order.** Aurora first (ledger writer
   established), Redis promotion in parallel (lower certainty
   threshold, fail-open floor covering the window), MSK
   consumers resume with idempotent processing, settlement
   lease acquired under the new epoch. DynamoDB and S3 need no
   promotion.
7. **Declare and log.** The promotion, evidence, lag snapshot,
   and epoch are logged to the audit trail and communicated per
   the runbook protocol, including to regulators where the
   incident class requires it. An unlogged promotion is treated
   as an incident in itself.

If evidence later shows Mumbai was alive throughout (the
partition heals and Mumbai holds commits Hyderabad never saw),
the rule is absolute: Hyderabad's history is the surviving
ledger, because it is the one merchants, NPCI, and settlement
have been acting on since promotion. Mumbai's divergent commits
are extracted, reconciled transaction by transaction against
NPCI and partner-bank records, and resolved as merchant-visible
adjustments with named owners. They are never merged into the
ledger by replay, and Mumbai rejoins only as a secondary,
resynchronised from Hyderabad, after its divergent state is
preserved for audit. This is the concrete meaning of the CP
choice: one history survives, the other is explained.

### 8.4 Failback

Failback is a planned switchover, not a second failover, and is
scheduled in a low-traffic window after Mumbai is proven healthy
and the root cause is understood. Reverse replication is
established first (Aurora secondary in Mumbai catching up from
Hyderabad, Redis secondary resynchronising with Mumbai counter
state discarded per section 5.3, MSK reverse replication per
section 6.4 subject to its verification item, S3 reverse rules
per section 7.4, DynamoDB already bidirectional). Lag on every
link must be at typical sub-second levels before switchover.
Planned switchover between healthy clusters is the one case
where RPO 0 is honestly claimable for Aurora, because writes
pause briefly and synchronise before the writer role moves; the
pause is measured in drills against merchant impact at the
roughly 250 TPS business-hours average, and scheduled outside
peak. The fencing epoch increments again on failback, settlement
lease moves under the new epoch, and the reconciliation report
for the incident window (unreplicated tail, duplicate attempts,
divergent commits if any, webhook redeliveries) is closed with
named owners before the incident is declared over. A failback
without that report is half a recovery.

## 9. Consolidated thresholds and assumptions

One threshold set across the four payment-path links, sized from
the section 2 exposure arithmetic at 1,200 TPS peak, with S3 on
its own 15-minute-class thresholds because it never promised
the 60-second RPO:

| Link | Metric | Warn | Page | First operator action |
| --- | --- | --- | --- | --- |
| Aurora Global Database | `AuroraGlobalDBReplicationLag` | 5 s for 2 min | 15 s for 1 min; 45 s immediately | Shed settlement batch load; declare RPO incident at page |
| DynamoDB Global Tables | `ReplicationLatency` | 5 s for 2 min | 15 s for 1 min | Tighten retry handling; defer voluntary failover |
| ElastiCache Global Datastore | `GlobalDatastoreReplicationLag` | 5 s for 2 min | 15 s for 1 min | Check link/cluster health; verify counter staleness impact |
| MSK Replicator | Replication lag seconds (metric name to confirm) | 5 s for 2 min | 15 s for 1 min; 45 s immediately | Shed regenerable topics; check link/cluster health |
| S3 CRR with RTC (settlement, backups) | `ReplicationLatency`, pending replication | 10 min latency | 15 min latency, or pending growing 30 min; KMS/policy failure immediately | Check replication role and KMS permissions; plan regeneration from Aurora |
| S3 CRR plain (reports, exports) | Pending replication | 1 h pending | 4 h pending, or any failure event | Check replication role and KMS permissions |

At typical sub-second lag the four payment-path links hold RPO
under 1 minute with roughly two orders of magnitude of margin,
and none spends any of the 120 ms latency headroom under the
NPCI 300 ms ceiling, so P99 stays at 180 ms in normal operation.
RTO under 5 minutes is served by removing work from the critical
path: DynamoDB and S3 need no promotion, Aurora and Redis
promotions typically complete in under a minute each once
initiated and run in parallel with DNS and compute tracks, MSK
consumers resume against replicated offsets with idempotent
processing, and warm secondaries avoid scale-up during the
window. The fencing checks in section 8.3 are the one deliberate
addition to that path, and they are there because a fast wrong
promotion is worse than a slower right one. None of these
numbers is credited as proven until drills measure them; they
are planning budgets consistent with the active-passive design.
The companion [sequence-diagrams.md](sequence-diagrams.md)
draws the normal write, normal read, failover write, failover
read, and reconciliation-after-failback flows, with at least
one diagram per component.

**Assumptions and open questions.** Labelled assumptions: 5-15 ms
secondary processing in the synchronous-commit estimate; 2-3
sequential Aurora commits and 3-6 Redis operations per payment;
idempotency retention of at least 24 hours; request coalescing in
payment-api; MSK average record size 0.5-1 KB behind the
200-400 Mbps envelope; audit records backed by Aurora or an
Aurora outbox; S3 bucket classes and SSE-KMS usage; schema
management arrangement for MSK; human promotion decision until
drill data justifies automation. Unverified, carried forward:
db.r6g availability and pricing in ap-south-2; Aurora PostgreSQL
15.4 global-database version compatibility; exact
`rds.global_db_rpo` semantics; current Redis engine version and
node family against the Global Datastore supported list; the
ElastiCache and MSK Replicator lag metric names against the live
console; MSK Replicator limits at 6 brokers and 50,000 messages
per second, per-partition order preservation, and bidirectional
offset-sync conditions for failback; S3 reverse-replication loop
behaviour; measured Mumbai-Hyderabad RTT distribution to replace
the brief's 15-25 ms figure. Each closes by measurement or
documentation check before the corresponding Terraform module is
finalised, and any that cannot close is reported as a gap, not
assumed away.
