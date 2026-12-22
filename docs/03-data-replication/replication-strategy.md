# Data Replication Strategy

Day 8 core, 22 Dec 2026: Aurora PostgreSQL, DynamoDB, and ElastiCache
Redis. MSK, S3, the CAP theorem analysis, split-brain fencing, and the
sequence diagrams are Day 9 work and are marked as placeholders in
section 6; nothing in this document should be read as deciding them.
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
writer during a partition is Day 9 split-brain work, referenced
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
