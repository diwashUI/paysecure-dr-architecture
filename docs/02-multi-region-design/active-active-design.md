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
