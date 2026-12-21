# Active-Active Design: Mumbai and Hyderabad Both Serving

Day 7 deliverable, 21 Dec 2026. Diagram:
[active-active-diagram.png](active-active-diagram.png) (editable source:
[active-active-diagram.drawio](active-active-diagram.drawio)). Region choice
is defended in [region-selection-rationale.md](region-selection-rationale.md);
service availability evidence is in
[ap-south-2-research-notes.md](ap-south-2-research-notes.md) and, for
replication mechanisms, in
[replication-research-notes.md](../03-data-replication/replication-research-notes.md).
The other candidate is
[active-passive-design.md](active-passive-design.md); the quantified
comparison and final recommendation are in
[comparison-matrix.md](comparison-matrix.md).

All company figures are the brief's fixed simulation data, used identically
in every deliverable: 3.2 million transactions per day worth 500 crore INR,
45,000 merchants, peak 1,200 TPS, average about 250 TPS in business hours,
P99 latency 180 ms, current uptime 99.92% (about 7 hours of downtime a
year) from a single region, annual infrastructure spend about 8 crore INR,
42 engineers of whom 8 are platform/infra. The mandate is 99.99% uptime (at
most 52.6 minutes of downtime a year), RPO under 1 minute, and RTO under
5 minutes. One hour down blocks about 20.83 crore INR of transaction volume
and puts roughly 37.5 lakh INR of revenue at risk; volume and revenue are
different numbers and are kept separate throughout.

## 1. The honest headline: active-active compute, single-writer money

Both ap-south-1 (Mumbai) and ap-south-2 (Hyderabad) run the full platform
and serve live merchant traffic in normal operation. Route 53 latency-based
routing for `api.paysecure.in`, gated by health checks on both regions,
steers each client to the nearer healthy region; if one region becomes
unhealthy it leaves DNS and the survivor takes 100% of new traffic. There
is no idle standby to wake up, which is this topology's real attraction:
compute failover is a traffic shift, not a scale-up event, and both
regions are proven under real load every day rather than only in drills.

The limit must be stated in the first section, not discovered in the last.
On the services PaySecure actually uses, "active-active" is only partly
multi-writer:

| Store | Multi-writer across Mumbai-Hyderabad? | Consequence |
| --- | --- | --- |
| Aurora PostgreSQL 15.4 (Global Database) | No. One writer cluster; the other region is a read-only secondary | Hyderabad transaction writes are forwarded to the Mumbai writer, or wait for promotion if Mumbai is lost |
| ElastiCache Redis (Global Datastore) | No. One writable primary; secondaries are read-only | Hyderabad cache writes are forwarded, made regional, or dropped as rebuildable |
| DynamoDB (Global Tables) | Yes, eventually consistent | Sessions and idempotency keys are writable in both regions, with last-writer-wins conflicts and about 1 second typical propagation |
| MSK Kafka | Yes, as two active clusters with replication | Events are produced locally in both regions and replicated both ways; ordering is per partition only |
| S3 | Yes, bidirectional Cross-Region Replication | Reports, exports and backups converge asynchronously; S3 stays off the payment path |

So this design is active-active for compute, sessions, idempotency records,
events and objects, and single-writer for the money ledger in Aurora and
for the Redis primary. That is not a defect unique to PaySecure; it is what
Aurora Global Database and ElastiCache Global Datastore offer for this
region pair, as verified in the Day 5 research. But it means the topology
does not deliver the textbook active-active promise of "either region can
do everything, independently, at all times". Losing Hyderabad is a
non-event for writes. Losing Mumbai still requires Aurora and Redis
promotion in Hyderabad, with fencing, before Hyderabad can commit new
ledger writes. The comparison matrix scores the topology on that reality,
not on the label.

DynamoDB multi-Region strong consistency would remove the idempotency
propagation window discussed in section 7, but it is not available for a
Mumbai-Hyderabad pair: as checked on 17 Dec 2026 Hyderabad is not in its
supported region list, it requires exactly three participating regions,
and a witness region would store replicated write data outside India,
which collides with data localisation. This design therefore proceeds on
eventual consistency with reconciliation, and records strong consistency
as a revisit item if Hyderabad is ever added to the supported list.

## 2. What runs where, and how big each region must be

Each region runs the same 12 microservices on EKS across its three
Availability Zones, with the same PCI DSS cardholder data environment (CDE)
boundary: payment-api, transaction-processor, tokenisation-service and
fraud-detection inside; settlement-engine, notification-service,
merchant-portal, reconciliation-worker, audit-logger, webhook-dispatcher,
rate-limiter and health-monitor outside. Each region has its own WAF and
ALB, VPC private subnets, Istio mTLS, Transit Gateway and partner-bank VPN
paths, PrivateLink endpoints, regional KMS keys, Secrets Manager entries
with 90-day rotation, CloudTrail, GuardDuty, and the mirrored
Prometheus/Grafana, ELK, Jaeger and PagerDuty observability stack. Nothing
regional may be created for the first time during an incident; that rule is
inherited unchanged from the active-passive design.

The sizing rule is the expensive one: each region must absorb the full
1,200 TPS peak alone, because the survivor inherits all traffic when its
peer is lost, and a regional failure at peak is exactly the case the
mandate exists for. In normal operation the two regions share load, but
Route 53 latency routing does not guarantee a 50/50 split; the split
follows merchant geography, which the brief does not state, so no split
ratio is claimed. Capacity planning therefore buys roughly two
peak-capable compute estates to serve one peak of demand. Some of that
headroom is usable day to day (deploys, AZ maintenance and traffic spikes
stop being capacity events), but it cannot be sold twice: any capacity
committed to growth in normal operation is capacity the survivor will not
have. The brief's active-active cost tier, 1.8-2.2x the 8 crore INR base,
is roughly 14.4-17.6 crore INR a year, against 1.6-1.8x (about
12.8-14.4 crore INR) for hot-standby active-passive and a board-approved
1.4x (about 11.2 crore INR) in BCRB Challenge 8. Exact line items are the
cost model's job; the ordering of the tiers is not in doubt.

Mumbai keeps the Aurora writer (db.r6g.2xlarge plus two readers, Multi-AZ)
and the Redis primary. Hyderabad holds the Aurora Global Database
secondary for local reads, the ElastiCache Global Datastore secondary for
local cache reads, a writable DynamoDB Global Tables replica (sized for
replicated writes on top of today's 10,000 RCU / 5,000 WCU shape), an
active MSK cluster, and S3 replica buckets. MSK replication uses MSK
Replicator, available in Hyderabad since 18 Nov 2025, with MirrorMaker 2
as the self-managed fallback; the choice and its offset-sync conditions
are settled in the replication strategy. Replication bandwidth at peak is
a planning envelope of roughly 250-550 Mbps in aggregate, dominated by
MSK at about 200-400 Mbps (50,000 messages per second at an assumed
0.5-1 KB), with Aurora write-ahead log, DynamoDB and Redis links making
up the rest; payload sizes are labelled assumptions from the Day 6
diagram, to be validated on the replication days, not brief facts.

## 3. Traffic steering and the two different region losses

Route 53 carries one latency record per region for `api.paysecure.in`,
each gated by a health check: a deep `/health` endpoint that proves the
payment path can serve, combined with calculated and CloudWatch-alarm
checks whose thresholds are specified in the DNS failover deliverable.
The planning TTL is 60 seconds, as in active-passive. DNS remains a
steering mechanism, not a switch: caches drain over the TTL window,
long-lived connections do not move, and merchant retries with the same
idempotency key carry the tail. Partner-bank VPNs and any allow-listed
NPCI/UPI source ranges are network arrangements in both regions, not DNS
records; whether NPCI and partner banks accept Hyderabad-originated
traffic in normal operation, not only during failover, is an external
dependency the brief does not state and is carried as an open question.

The two region losses are asymmetric, and the design treats them
differently. Losing Hyderabad: health checks remove it from DNS, Mumbai
absorbs 100% of traffic, the Aurora writer and Redis primary never moved,
and the only losses are in-flight Hyderabad requests and the last
propagation window of Hyderabad-originated DynamoDB and MSK writes.
Recovery time for new payments is bounded by detection plus DNS drain,
planning value about 1-2 minutes, with no promotion step. Losing Mumbai:
Hyderabad compute is already serving, but the Aurora secondary and Redis
secondary must be promoted, Mumbai must be fenced so it cannot resume
writing if it is merely partitioned, and applications must reconnect to
the Hyderabad cluster endpoints. That is the same promotion machinery as
active-passive, minus the compute scale-up. Planning RTO for the Mumbai
loss is therefore better than active-passive but not near zero, and any
claim otherwise would be marketing. Section 10 budgets both cases
against the 5-minute RTO and the 52.6-minute annual downtime budget.

## 4. The latency budget: Hyderabad pays the round trip on writes

PaySecure's P99 is 180 ms and the NPCI UPI end-to-end ceiling is 300 ms,
leaving 120 ms of headroom. Mumbai-served payments spend none of it on
cross-region work in normal operation, exactly as today. Hyderabad-served
payments spend some of it by construction: a ledger write forwarded to
the Mumbai Aurora writer costs one Mumbai-Hyderabad round trip of
15-25 ms (brief figure, unmeasured), leaving about 95-105 ms. One
forwarded write per payment is affordable. The danger is sequential
forwarded writes: two cost 30-50 ms, three cost 45-75 ms, and a chatty
transaction-processor that also forwards Redis counter increments and
does synchronous cross-region reads can spend the whole budget before
NPCI and the issuing bank have had their share.

The design rules follow directly. First, one Aurora transaction per
payment state change, batched so forwarding happens once; no
read-modify-write loops across regions. Second, reads are local by
default: Hyderabad reads its Aurora secondary and Redis secondary,
accepting replication lag typically under a second, and only reads that
must see the latest committed state (for example, checking a just-written
transaction before a refund) are routed to Mumbai explicitly and counted
against the budget. Third, Redis is never forwarded per request:
merchant config is read locally and refreshed by replication, rate-limit
counters are kept regionally and summed for enforcement decisions
(section 6), and transaction lookups tolerate a cache miss falling
through to Aurora. Fourth, DynamoDB idempotency writes are local in
whichever region receives the payment, which is the point of making that
store multi-writer. Under these rules the expected Hyderabad penalty is
one 15-25 ms round trip on the write path, inside the 120 ms budget with
margin; whether real P99 stays at 180 ms for Hyderabad-served traffic is
a load-test and drill measurement, not an assertion this document can
make. Singapore at 50-80 ms RTT would leave only 40-70 ms after one hop
and could exceed the budget with two, which is one reason it stays
compute-only and outside the data path (section 11).

## 5. Conflict resolution: design so conflicts cannot move money

Only DynamoDB and the event/object layers can receive concurrent writes
in both regions, so conflict resolution is scoped to them; Aurora and
Redis have one writer and therefore no write-write conflicts to resolve,
only promotion and fencing to get right. DynamoDB Global Tables resolves
conflicts by last writer wins at item level, using internal timestamps,
with no application-visible merge. Last writer wins is safe only if the
item design makes the losing write harmless. The rules are:

- **Idempotency items are write-once in effect.** The key is a hash of
  merchant identity plus the client's idempotency key. The first writer
  creates the item with a conditional put (`attribute_not_exists`) in
  state `IN_PROGRESS`, storing a hash of the request payload. Completion
  updates the same item to `COMPLETED` with the transaction reference and
  the response to replay. A second writer for the same key, in either
  region, must find the existing item and replay or wait; it must never
  create a parallel execution. A payload-hash mismatch on the same key
  is a client error (HTTP 409), never a new payment.
- **State only moves forward.** `IN_PROGRESS` may become `COMPLETED` or
  `FAILED`; terminal states never revert. Because last writer wins can
  in principle let a stale `IN_PROGRESS` overwrite a `COMPLETED` if
  writes race inside the propagation window, the application also writes
  a monotonically increasing version attribute and treats any regression
  it observes as a reconciliation break (section 8), and the Aurora
  unique constraint in section 7 is the backstop that stops money moving
  twice even if the DynamoDB item is temporarily wrong.
- **Sessions are disposable.** A session written in one region and read
  in the other may be missing for about a second; the merchant portal
  re-authenticates rather than failing. Session items carry no payment
  authority, so last writer wins on session attributes is acceptable.
- **No counters in DynamoDB.** Anything that increments (rate limits,
  velocity checks) is kept out of last-writer-wins storage, because two
  concurrent increments collapse into one. Counters live in regional
  Redis (section 6) or are derived from Aurora state.

MSK conflicts are of a different kind: the same logical event can arrive
twice, once produced locally and once replicated, or be re-read after
offset translation during a region loss. Every event therefore carries a
globally unique event id and the transaction reference, consumers record
processed event ids, and consumer handlers are idempotent by invariant,
not by hope. S3 objects are versioned and named deterministically
(report type, window, cohort), so a bidirectional replication race
produces two versions of the same named object rather than two objects;
the settlement rules in section 8 decide which version may be released.

## 6. Ordering, clocks, and regional counters

There is no global order in this topology, and the design does not fake
one. Ordering guarantees are exactly these: within one Kafka partition,
records are ordered, so events for one transaction are keyed by
transaction reference and land in one partition in the producing region;
within Aurora, the single writer serialises ledger commits, so committed
transaction state has a total order; within one DynamoDB item, last
writer wins gives an eventual single value. Across regions, an event
produced in Hyderabad and a ledger commit forwarded to Mumbai have no
defined order relative to each other until reconciliation compares them.

Wall clocks are not used to order money. Region clocks can skew, and a
timestamp comparison across regions would silently misorder payments.
Instead, each transaction carries a state machine
(`INITIATED`, `AUTHORISED`, `CAPTURED`, `SETTLED`, `REFUNDED`, `FAILED`)
whose transitions are monotonic and enforced in Aurora, a per-transaction
sequence number assigned by the single Aurora writer, and the originating
region recorded for audit. A consumer that receives `SETTLED` before
`CAPTURED` because of replication reordering holds the event and
re-checks state rather than applying transitions out of order. Fraud and
velocity rules that need "recent transactions for this merchant" read
Aurora or a local replica with a stated staleness bound; they never
assume the other region's last second of activity is visible.

Rate limiting shows the regional-counter pattern. Each region's Redis
holds its own counters for the traffic it serves; the rate-limiter
enforces a per-region share of each merchant's limit and periodically
exchanges aggregates over MSK so shares can be rebalanced. The honest
consequence is that a merchant hammering both regions can briefly exceed
a global limit by up to the sum of regional shares, bounded by keeping
shares conservative at peak. For abuse control that is acceptable; for a
hard regulatory cap it would not be, and no such cap is stated in the
brief. Merchant config, by contrast, is written rarely, stored in
Aurora, cached in both Redis secondaries by replication, and read
locally; a config change taking about a second to reach Hyderabad is
operationally invisible.

## 7. Idempotency sharing and the one-second window

Idempotency is where active-active earns or loses trust, because the
failure it prevents, charging a customer twice for one purchase, is the
one merchants and regulators remember. The flow is identical in both
regions. On receiving a payment request, payment-api computes the
idempotency key, does a conditional put in the local DynamoDB replica,
and only the writer that wins the conditional put may call NPCI or the
partner bank. A retry that finds `COMPLETED` replays the stored response;
a retry that finds `IN_PROGRESS` waits briefly and re-reads, then returns
a retryable error rather than executing in parallel. The completed
transaction is inserted in Aurora under a unique constraint on
(merchant, idempotency key) in the same state change that records the
payment, so the ledger itself refuses a second execution.

The residual risk is precise and quantifiable. Global Tables propagation
is typically about a second with no replication-latency SLA. If the
original request lands in Mumbai and the merchant's retry lands in
Hyderabad inside that window, Hyderabad may not yet see the key, its
conditional put may succeed locally, and both regions may believe they
own the execution. At peak 1,200 TPS, about 1,200 idempotency writes are
inside a one-second propagation window at any moment; a duplicate charge
additionally requires the same merchant to retry the same payment,
cross-region, inside that second, which is a small subset, but "small"
is not "impossible" and the brief gives no retry-rate figure to shrink it
further. Three layers bound the damage. First, the Aurora unique
constraint: both executions must insert into the single Mumbai writer
(Hyderabad forwards), so the second insert fails and that execution
aborts before settlement, even if an authorisation was attempted; the
authorisation is voided or refunded by the reconciliation path. Second,
if Mumbai is the region that was lost, promotion fencing (section 9)
means Hyderabad becomes the only writer before accepting ledger writes,
and keys written in Mumbai but not yet replicated are recovered by
comparing DynamoDB state against Aurora transactions and NPCI/bank
records before retries are honoured for the affected window. Third,
every suspected duplicate is a reconciliation break with a named owner
and a merchant-visible resolution, never a silent auto-adjustment.

This window is the concrete price of DynamoDB strong consistency being
unavailable for Mumbai-Hyderabad. If that changes, this section is the
first thing to revisit; until then, no document in this repository
claims exactly-once execution across regions. The claim is at-most-once
settlement, with duplicates detected, reversed and explained.

## 8. Settlement and reconciliation with two serving regions

Both regions accept payments and emit events, but settlement is not
allowed to become a two-writer process. Each settlement window is divided
into merchant cohorts, and each cohort has exactly one active
settlement-engine runner at a time. The runner holds a lease recorded in
Aurora, which is safe because Aurora has one writer: acquiring the lease
is a conditional update that only one runner can win, and the lease
carries a fencing epoch that increments on every takeover, so a stalled
runner that wakes up later finds its epoch stale and cannot release a
payout file. Batch identity is deterministic, derived from window plus
cohort, so re-running a batch is a no-op that finds the existing batch
rather than paying merchants twice. Payout files are released only from
a batch whose reconciliation checks have passed.

Reconciliation is three-way and continuous, not a nightly afterthought:
Aurora transaction state, MSK transaction events from both regions, and
NPCI/partner-bank settlement files are compared by reconciliation-worker,
and every mismatch (missing event, duplicate event, amount difference,
state regression, idempotency break from section 7) goes to a breaks
queue with severity and age alarms. Breaks are resolved by operators
against source records; the system never auto-adjusts money to make
totals match. On region loss mid-window, the survivor takes over only
unstarted cohorts, after fencing the old runner by epoch; in-flight
batches reconcile before any payout file for that window is released,
even if that delays settlement inside the window. A delayed settlement
with an explanation is recoverable; a double settlement is a regulatory
event. At 500 crore INR a day across 45,000 merchants, that ordering of
priorities is the business case in one sentence.

## 9. Partition, split-brain, and fencing

The dangerous failure is not a region dying; it is the Mumbai-Hyderabad
link failing while both regions stay alive and reachable by merchants.
Route 53 health checks may see both regions healthy, both keep serving,
DynamoDB and MSK replication stalls, and Hyderabad's forwarded Aurora
writes start failing because the writer is unreachable. The design
chooses consistency for money and availability for reads in that case:
Hyderabad stops accepting new ledger-committing payments when it cannot
reach the Aurora writer beyond a short, alarmed threshold, returning
retryable errors, while continuing to serve reads, merchant portal
traffic and status checks from local replicas. Mumbai, holding the
writer, keeps serving normally. This is a deliberate CAP choice: a
partition must not create two ledgers that later need merging, because
payment state does not merge.

Promotion is fenced the same way. Hyderabad promotes its Aurora and
Redis secondaries only when Mumbai is confirmed lost or fenced, using
the decision procedure and quantified criteria in runbook RB-05; a
health-check failure alone, which a partition can also cause, is not
sufficient evidence to create a second writer. If both regions ever did
write ledger state independently, exposure is bounded by the partition
window's transaction value, at average rates about 34.7 lakh INR of
volume per minute (20.83 crore INR per hour divided by 60), resolved
transaction by transaction through reconciliation, with the
pre-partition Aurora state as the arbiter. That number is why fencing
exists: it is the rupee answer to the BCRB split-brain challenge.

## 10. RTO, RPO, and the 99.99% budget

RPO under 1 minute is met the same way as in active-passive, with one
improvement and one caveat. Every payment-path replication link is
asynchronous with typical lag under a second against a 60-second budget:
Aurora Global Database storage replication, DynamoDB Global Tables at
about a second, ElastiCache Global Datastore typically under a second,
and MSK Replicator. The improvement is that Hyderabad-originated
DynamoDB and MSK writes replicate to Mumbai continuously, so losing
Hyderabad loses at most the same sub-second-to-seconds tail, not a
standby's worth of state. The caveat is S3, unchanged: Replication Time
Control replicates 99.99% of new objects within 15 minutes, far slower
than 60 seconds, so S3 holds only reports, exports, backups and
regenerable settlement files, never the only copy of anything needed to
survive a region loss. At the 60-second budget edge, exposure would be
up to 72,000 transactions at peak 1,200 TPS, about 34.7 lakh INR of
volume and about 62,500 INR of revenue at average rates (37.5 lakh INR
per hour divided by 60); at typical sub-second lag it is on the order of
1,200 transactions or fewer. Lag is therefore alarmed as a first-class
SLO in both directions, with thresholds in the replication strategy.

RTO under 5 minutes splits by which region was lost, as section 3
explained. Hyderabad loss: detection plus DNS drain, planning value
about 1-2 minutes, no promotion, Mumbai already at full capacity.
Mumbai loss: detection, fencing decision, Aurora and Redis promotion
(each typically under a minute once initiated), endpoint reconnection
and end-to-end validation, with DNS drain overlapped; planning value
about 2-4 minutes, inside the 5-minute budget with more margin than
active-passive because compute scale-up is not on the critical path.
Both are planning budgets to be replaced by quarterly drill timings;
neither is claimed as measured. Against the 99.99% mandate, 52.6 minutes
of downtime a year, one Mumbai-loss event at 3 minutes spends about 6%
of the annual budget and one Hyderabad loss about 2-4%, so the topology
tolerates a small number of real regional events a year. It does not
tolerate operational sloppiness: false health-check removals, a bad
deploy rolled to both regions at once, or an un-drilled promotion spend
the same budget as a disaster. Deploys therefore roll one region at a
time with a soak period, which also means the two regions routinely run
different versions briefly, and every schema and event change must be
backward compatible across that gap.

## 11. Residency, Singapore, and compliance posture

Both serving regions are in India, so cardholder, transaction and
merchant data are stored, replicated and processed only inside India,
including during region loss and partition, which keeps the RBI data
localisation argument short. The CDE boundary exists in both regions
with the same four services and segmentation, regional KMS keys, and
audit logging that survives the loss of the region it describes; the
compliance matrix carries the six data categories and framework mapping,
and this design's job is to make that matrix true. Singapore
(ap-southeast-1, 50-80 ms RTT) is compute-only, outside the data path:
it holds no replicas, serves no payment traffic, stores no cardholder,
transaction or merchant data, and any future offshore processing returns
data to India within 24 hours under a separate scoping decision, for
workloads such as analytics on anonymised or aggregated data. It is not
a third leg, and it is specifically not used as a DynamoDB strong
consistency witness, because that would store replicated write data
outside India. The correlated country-level failure it would hedge is
accepted as a residual risk, as in active-passive.

## 12. Operational burden, failure modes, and open questions

Active-active is the most demanding topology to operate, and the team is
8 platform engineers of 42. Both regions serve production, so both page,
both need capacity headroom, deploys and schema changes must be safe
across version skew, replication lag must be watched in both directions,
and every incident starts with "which region, and is the other one
actually healthy?" The compensating virtue is real: there is no idle
standby to rot, failover of compute is exercised by ordinary traffic
shifts, and Hyderabad's readiness is a daily fact rather than a drill
result. But the money path still has a single writer, so the team pays
active-active operating costs while keeping active-passive promotion
procedures for the ledger. That tension is the centre of the comparison
in [comparison-matrix.md](comparison-matrix.md).

This topology solves complete loss of either region with bounded data
loss, AZ failures inside a region, and capacity events that need the
second region's headroom. It does not solve a country-level event
affecting both Indian regions, a bad deploy or configuration change
(replication copies mistakes faithfully; one-region-at-a-time rollout is
the mitigation), NPCI/UPI or partner-bank outages, DDoS at the brief's
150,000+ requests per second scenario scale (125x peak TPS, an edge
problem in both regions), database corruption or ransomware (backup and
restore scenarios, never promotion scenarios), or human error during
fencing and promotion. Failback after a Mumbai loss is planned, never
automatic: reverse replication is established, lag reaches zero, and a
planned switchover in a low-traffic window returns the writer role,
because automatic failback on health recovery risks flapping and exactly
the dual-writer state section 9 exists to prevent.

Assumptions and open questions, stated rather than smoothed over:
Mumbai-Hyderabad RTT of 15-25 ms and Singapore RTT of 50-80 ms are brief
assumptions, unmeasured, and the Hyderabad latency penalty in section 4
must be re-measured in the first drill. The traffic split between
regions under latency routing is unknown because merchant geography is
not in the brief. Whether NPCI and partner banks accept
Hyderabad-originated traffic in normal operation is unstated and must be
confirmed with the counterparties. db.r6g instance availability and
pricing in ap-south-2, Aurora PostgreSQL 15.4 global-database version
compatibility, Redis node family against the Global Datastore supported
list, and MSK Replicator limits and offset-sync conditions at 6 brokers
and about 50,000 messages per second remain on the verify list from the
research notes. Merchant retry behaviour across 45,000 merchants, which
sets how often the section 7 window is even entered, is unknown and
should be sampled in drills. None of these gaps blocks the design; all
of them block claiming more than the design has proven.
