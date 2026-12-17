# Active-Passive Design: Mumbai Active, Hyderabad Hot Standby

Day 5 deliverable, 17 Dec 2026. Diagram:
[active-passive-diagram.png](active-passive-diagram.png) (editable source:
[active-passive-diagram.drawio](active-passive-diagram.drawio)). Region choice
is defended in [region-selection-rationale.md](region-selection-rationale.md);
service availability evidence is in
[ap-south-2-research-notes.md](ap-south-2-research-notes.md) and, for
replication mechanisms, in
[replication-research-notes.md](../03-data-replication/replication-research-notes.md).
This document designs one of the two candidate topologies in full. It does
not decide between them: the active-active design, the comparison matrix,
and the recommendation are later work, and nothing here should be read as
that decision made early.

All company figures are the brief's fixed simulation data, used identically
in every deliverable: 3.2 million transactions per day worth 500 crore INR,
45,000 merchants, peak 1,200 TPS, average about 250 TPS in business hours,
P99 latency 180 ms, current uptime 99.92% (about 7 hours of downtime a
year) from a single region, annual infrastructure spend about 8 crore INR,
42 engineers of whom 8 are platform/infra. The mandate is 99.99% uptime (at
most 52.6 minutes of downtime a year), RPO under 1 minute, and RTO under
5 minutes. One hour down blocks about 20.83 crore INR of transaction volume
and puts roughly 37.5 lakh INR of revenue at risk; those are different
numbers (volume versus revenue) and are kept separate throughout.

## 1. The topology in one paragraph

ap-south-1 (Mumbai) serves all production traffic. ap-south-2 (Hyderabad)
runs a hot standby: the same 12 microservices pre-deployed on EKS, the same
WAF and ALB shape, and a continuously replicated copy of every data store,
receiving no production traffic until failover. One writer rule governs
everything: Mumbai writes, Hyderabad replicates. There are no dual writes,
so there are no write conflicts to resolve and no split-brain write path in
normal operation. Route 53 failover routing for `api.paysecure.in` points
at Mumbai while its health checks pass and at Hyderabad when they do not.
On failover, Hyderabad's Aurora secondary and Redis secondary are promoted,
the EKS standby scales to full capacity, MSK consumers resume on the
standby cluster, and payments are validated end to end, all inside the
5-minute RTO budget in section 6. Singapore (ap-southeast-1) is not in this
path at all; section 9 explains why it stays a compute-only option.

The attraction of this topology for a payment aggregator is that its failure
semantics are boring. Money state changes in exactly one region at a time,
settlement batches are produced by exactly one settlement-engine, and the
question "which region's copy of this transaction is true?" always has a
one-word answer. The price is also clear: Hyderabad's capacity is paid for
and mostly idle, failover is a discrete event with a detection and
propagation delay rather than a non-event, and during those minutes
merchants see errors or retries. Sections 6 and 11 quantify both sides
instead of asserting them.

## 2. What runs where

Mumbai is unchanged from the current state
([current-architecture.md](../01-current-state/current-architecture.md)):
EKS with 24 worker nodes and about 180 pods across ap-south-1a/b/c, the 12
microservices with the same PCI DSS cardholder data environment (CDE)
boundary (payment-api, transaction-processor, tokenisation-service, and
fraud-detection inside; the other eight outside), Aurora PostgreSQL 15.4
Multi-AZ with a db.r6g.2xlarge writer and two readers, DynamoDB at
10,000 RCU / 5,000 WCU for sessions and idempotency keys, ElastiCache Redis
in cluster mode, MSK with 6 brokers at about 50,000 messages per second
peak and 7-day retention, S3 for reports, exports, and backups, and the
existing WAF, Istio mTLS, Transit Gateway, PrivateLink, KMS, Secrets
Manager, CloudTrail, GuardDuty, and observability stack. Active-passive
adds a second region around this platform; it does not redesign the
platform, which keeps the migration risk and the PCI DSS re-scoping work
bounded.

Hyderabad mirrors that shape across its own three Availability Zones, with
three deliberate differences. First, compute is pre-deployed but not
pre-scaled to peak: every one of the 12 services runs at minimum replica
count so images, configuration, secrets references, and service discovery
are proven warm, and node capacity is pre-provisioned at a level that can
absorb average load (about 250 TPS) immediately and scale to peak
(1,200 TPS) under HPA during and after failover. That sizing split is a
design assumption, not a brief fact, and it is the main lever between the
hot-standby cost band (1.6-1.8x the 8 crore INR base, i.e. roughly
12.8-14.4 crore INR a year) and the RTO: nodes that must be provisioned
from zero during an incident are the slowest thing in the failover path, so
the design buys node warmth and lets pod scaling, which is faster, do the
rest. The exact node and replica counts are costed on the cost-model day
and proven, or corrected, in drills; if pod scale-up to 1,200 TPS cannot
complete inside the budget in section 6, the honest fix is more pre-warmed
capacity at more cost, not a quieter RTO claim.

Second, Hyderabad's data stores are replicas, not peers. The Aurora cluster
is a Global Database secondary, read-only until promoted. DynamoDB tables
are Global Tables replicas. Redis is an ElastiCache Global Datastore
secondary. MSK is a standby cluster receiving replicated topics. S3 buckets
receive Cross-Region Replication. Section 5 summarises each link; the
per-component sync/async decisions, conflict handling, and monitoring
thresholds are the replication strategy's job and are deliberately not
pre-decided here beyond the overview the failover sequence needs.

Third, everything regional that cannot be created mid-incident is
pre-provisioned: KMS keys (regional by nature, so Hyderabad has its own),
Secrets Manager entries with the same 90-day rotation discipline, WAF rules
identical to Mumbai's, TLS certificates, partner-bank VPN paths through a
Hyderabad Transit Gateway, and the mirrored observability stack with
replication-lag alarms. The current-state analysis named regional keys and
secrets as a single point of failure; in this design they exist in both
regions before they are needed, and the drill plan exercises them so
"pre-provisioned" is a tested fact rather than a diagram label.

## 3. Traffic steering: Route 53 failover

`api.paysecure.in` carries a Route 53 failover record pair: PRIMARY to the
Mumbai ALB, SECONDARY to the Hyderabad ALB, with health checks on both
endpoints. AWS guidance for health-checked failover records is a TTL of
60 seconds or less so clients respond quickly to a health change, and this
design adopts 60 seconds as the planning value; the full health-check
specification, including calculated and CloudWatch-alarm checks, TTL
strategy, and the detection-plus-propagation timing proof, is the DNS
failover deliverable and is not duplicated here.

Two properties of DNS failover must be stated plainly because they bound
what this topology can promise. First, DNS is a steering mechanism, not a
switch: resolvers and clients cache answers, some ignore TTLs, and
long-lived connections do not move at all. Failover therefore completes
gradually over the TTL window, and the RTO claim in section 6 is about the
platform accepting and correctly processing payments in Hyderabad, with
merchant retry behaviour carrying the tail. Second, health checks decide,
so health-check design is safety-critical in both directions: a check that
is too shallow fails over late or never, and a check that is too twitchy
fails over on a transient blip and spends the annual downtime budget on a
non-incident. The design intent is a deep check on the payment path (the
endpoint proves it can serve, not merely that a port is open) combined
with alarm-based signals, with thresholds set in the DNS specification and
exercised in drills, including false-positive drills.

Partner and NPCI traffic is the part DNS does not solve. Merchant API
traffic follows `api.paysecure.in`, but partner-bank VPNs and any
allow-listed source ranges for NPCI/UPI connectivity are network
arrangements, not DNS records. Whether partner banks and NPCI accept
failover traffic originating from Hyderabad ranges is an external
dependency the brief does not state; it is recorded as an open question in
section 12, and until it is answered with the counterparties, the design
treats pre-built, drill-tested Hyderabad VPN paths as necessary but not
sufficient evidence.

## 4. The latency budget: spending none of the 120 ms in normal operation

PaySecure's P99 is 180 ms and the NPCI UPI end-to-end ceiling is 300 ms,
leaving 120 ms of headroom. The active-passive topology's strongest latency
property is that in normal operation it spends none of that headroom:
replication is asynchronous and off the request path, so a merchant payment
in Mumbai neither waits for Hyderabad nor pays the 15-25 ms Mumbai-Hyderabad
round trip (brief figure, unmeasured; no AWS account exists in this project
to measure from). The hot path stays exactly the current-state path:
payment-api, rate-limiter, transaction-processor, fraud-detection,
tokenisation-service, Aurora writer, all in-region.

The headroom still matters twice. It bounds replication design: any future
synchronous cross-region acknowledgement would cost one 15-25 ms round trip
from Hyderabad, leaving roughly 95-105 ms, which is affordable for a narrow
class of writes if a later decision wants it, whereas Singapore at
50-80 ms RTT would leave 40-70 ms for one hop and could exceed the whole
budget with two. Active-passive does not need that option, but choosing
Hyderabad keeps it open and choosing Singapore would have foreclosed it.
And it bounds post-failover service quality: once Hyderabad is serving,
merchant and NPCI traffic terminates in Hyderabad, and the design judgement
(labelled as such in the region rationale, because the brief gives no
merchant-to-region latency figures) is that an in-country region keeps
post-failover latency closest to today's Mumbai baseline. A DR region that
recovers availability but breaches the 300 ms ceiling has not recovered the
service, which is a further reason Singapore cannot be the failover target.

Under load the async links themselves need headroom. At peak 1,200 TPS and
about 50,000 MSK messages per second, replication traffic is substantial,
and lag, not latency, is the metric that decides whether the RPO holds.
That is a monitoring and capacity problem, addressed per component in the
replication strategy, not a reason to put replication on the request path.

## 5. Replication links overview

Five links keep Hyderabad current. All five are asynchronous; that is the
topology's defining trade, buying zero hot-path latency cost and no write
conflicts at the price of a non-zero, lag-sized RPO.

| Store | Mechanism | Hyderabad state before failover | What failover does |
| --- | --- | --- | --- |
| Aurora PostgreSQL 15.4 | Aurora Global Database, storage-level async replication, typical lag under 1 second | Read-only secondary cluster | Promote to writer; applications reconnect to the Hyderabad cluster endpoint |
| DynamoDB (sessions, idempotency) | Global Tables, async, usually propagated within about a second | Full replica, writable in principle, unused in practice | Nothing to promote; Hyderabad services use the local replica |
| ElastiCache Redis | Global Datastore, async, typically under 1 second | Read-only secondary | Promote to primary (typically under a minute once initiated) |
| MSK Kafka | MSK Replicator (available in Hyderabad since 18 Nov 2025) or MirrorMaker 2; choice is Day 9 work | Standby cluster with replicated topics and translated consumer offsets | Resume consumers in Hyderabad; expect some re-read records, so consumers stay idempotent |
| S3 | Cross-Region Replication, with Replication Time Control as the predictable option | Replica buckets | Nothing to promote; reports and backups read from Hyderabad copies |

Two honesty notes belong in the overview, not buried later. Aurora Global
Database replication is asynchronous, so unplanned failover RPO is
typically non-zero, measured in seconds and set by lag at the moment of
failure; RPO 0 applies to planned switchover between healthy clusters. The
brief's "RPO = 0 (sync forwarding)" framing is one of its deliberate errors
and is documented in
[deliberate-errors-found.md](../deliberate-errors-found.md); this design
does not rely on it. And S3 Replication Time Control replicates 99.99% of
new objects within 15 minutes under its SLA, which is far slower than the
60-second RPO. That is acceptable only because S3 holds reports, exports,
and backups off the payment path. Anything that must survive a region loss
within a minute lives in Aurora, DynamoDB, Redis, or MSK, never only in
S3, and settlement files are regenerable from Aurora state if the newest
copy is still in flight.

DynamoDB deserves one sentence of its own because idempotency is where
failover correctness is won or lost. A merchant retry that lands in
Hyderabad after failover must find the idempotency key written in Mumbai
seconds earlier, or the same payment can be processed twice. Global Tables
propagation of about a second makes that true for all but the last second
of writes, and the residual window is handled by reconciliation against
Aurora transaction state, not by pretending the window does not exist.
Multi-Region strong consistency, which would close the window, is not
available for a Mumbai-Hyderabad pair (Hyderabad is not in its supported
region list as checked on 17 Dec 2026; see the replication research notes),
so the design does not assume it.

## 6. How RTO under 5 minutes and RPO under 1 minute are met

RPO first, because it is the simpler claim. In steady state every
payment-path store replicates with typical lag under a second, against a
60-second budget, so the RPO holds with roughly two orders of magnitude of
margin, provided lag is alarmed and acted on before it grows. The exposure
arithmetic at the budget edge shows why the alarm matters: 60 seconds at
peak 1,200 TPS is up to 72,000 transactions whose Mumbai commits might not
exist in Hyderabad, and at average rates 60 seconds is about 34.7 lakh INR
of blocked volume (20.83 crore INR per hour divided by 60) and about
62,500 INR of revenue (37.5 lakh INR per hour divided by 60); peak-hour
value exposure would be higher and the brief does not state it, so no peak
rupee figure is claimed. At typical sub-second lag the exposure is on the
order of 1,200 transactions or fewer. The design therefore treats
replication lag as a first-class SLO with paging thresholds well inside
60 seconds (thresholds per component in the replication strategy), because
an unmonitored async link converts a comfortable RPO into a silent breach.
Mid-transaction region failure, the first BCRB challenge, is handled by
this same machinery: a transaction either committed in Mumbai and
replicated, committed and not yet replicated (recovered by reconciliation
and idempotency checks, with the merchant-visible outcome resolved rather
than guessed), or never committed (safe to retry). There is no fourth
state, and the runbooks spell out the operator procedure for each.

RTO is a budget of parallel tracks, not a serial chain. The planning
budget below uses the brief's targets and the mechanism timings evidenced
in the research notes; the DNS specification and drills replace planning
values with measured ones.

| Track | Planning budget | Notes |
| --- | --- | --- |
| Detection: health checks declare Mumbai unhealthy | 30-90 s | Interval and failure threshold set in the DNS specification; deep checks, false-positive guarded |
| Decision: automated failover trigger, human notified in parallel | Seconds, overlapped with detection | No human approval gate inside the 5 minutes; humans supervise and can abort a false failover |
| DNS steering: Route 53 answers flip, caches drain | Up to 60 s TTL, overlapped | Gradual by nature; merchant retries carry the tail |
| Aurora secondary promotion | Under 1 minute typical | AWS positions Global Database failover RTO in the order of minutes; sub-minute is a drill result to prove, not a promise |
| Redis secondary promotion | Under 1 minute typical once initiated | No automatic cross-region failover exists; promotion is an explicit step |
| EKS standby scale to full capacity | Overlapped, minutes | Pre-warmed nodes absorb average load at once; HPA scales pods toward 1,200 TPS |
| MSK consumers resume in Hyderabad | Overlapped | Offset translation means some records re-read; idempotent consumers absorb duplicates |
| Validation: synthetic payment end to end, error-rate watch | Final minute, overlapped | Failover is not declared complete on infrastructure signals alone |

The critical path is detection plus promotion plus validation, with DNS
drain and compute scale-up running alongside rather than after. On planning
values that fits inside 5 minutes with margin, but the margin is exactly
what drills exist to measure: the honest answer to the BCRB challenge "prove
the real-world RTO" is a quarterly full-failover drill record with timed
tracks, not this table. Until the first drill, every number above is a
budget to be tested, and the design says so wherever the numbers appear.

The 99.99% mandate puts the same point in annual terms. The budget is
52.6 minutes a year against today's roughly 7 hours at 99.92%. One
5-minute failover consumes about a tenth of the annual budget, so the
topology can absorb a small number of real regional events a year and still
comply, but it cannot absorb sloppy operations: false failovers, slow
detection, and un-drilled procedures spend the same budget as real
disasters. Availability here is an operational discipline backed by a
topology, not a topology alone.

## 7. Failure modes this topology does and does not solve

It solves the failure it exists for: complete loss of ap-south-1, the
single-region fate named in the current-state FMEA, with bounded data loss
and a drilled recovery. It also improves several quieter modes: replication
lag alarms surface MSK and store lag in minutes, pre-provisioned Hyderabad
keys and secrets remove the "nothing can be decrypted elsewhere" trap, and
immutable cross-region backups (S3 replica buckets with versioning) give a
restore path that replication alone cannot, because replication faithfully
copies corruption and deletion. Database corruption and ransomware are
therefore backup-and-restore scenarios in the runbooks, not failover
scenarios, and confusing the two would promote corrupted state to
production in Hyderabad.

It does not solve, and must not be sold as solving: a country-level event
affecting both Indian regions (section 9); a bad deploy or configuration
change, which replicates to Hyderabad as faithfully as good data and needs
deployment controls, not a second region; NPCI/UPI or partner-bank outages,
where PaySecure's regions are healthy and the rail is not; DDoS at the
brief's scenario scale of 150,000+ requests per second (125x peak TPS),
which is an edge and capacity problem in whichever region is serving; and
human error during failover itself, which drills and automation reduce but
never remove. Split-brain deserves explicit treatment because the BCRB
will ask for its rupee exposure: in this topology split-brain writes
require Mumbai to keep accepting writes after Hyderabad is promoted, which
the single-writer rule, DNS steering away from Mumbai, and Aurora's
promotion semantics are designed to prevent; the residual risk is a
partition where Mumbai is alive but unreachable from the health checkers,
and the runbook for network partition covers fencing Mumbai before
promotion when there is any doubt. Exposure if it happened would be bounded
by the partition window's transaction value, at average rates about
34.7 lakh INR of volume per minute, and resolved by reconciliation, which
is why reconciliation tooling is part of the design and not an afterthought.

Failback is a planned operation, never an automatic one. When Mumbai
recovers, replication is re-established in reverse, lag is allowed to reach
zero, and a planned switchover (the RPO 0 path, because both clusters are
healthy) returns traffic in a low-traffic window. Automatic failback on
health-check recovery is explicitly rejected: flapping between regions
would spend the downtime budget and risk exactly the dual-writer state the
topology exists to avoid.

## 8. Data residency and compliance posture

Both regions are in India, so cardholder, transaction, and merchant data
are stored and replicated only inside India, including mid-failover, which
is the short compliance argument the region rationale promised. The CDE
boundary is replicated as a boundary in Hyderabad, not dissolved: the same
four services, the same segmentation, regional KMS keys, and audit logging
that survives the region loss it describes. The compliance matrix
([compliance-matrix.md](../07-data-sovereignty/compliance-matrix.md), started
Day 4, completed Day 10) carries the six data categories and framework
mapping; this design's obligation is to make the matrix true, in particular
that backups follow the residency of their source data and that operational
logs, which contain transaction identifiers, stay in India by default. The
evidence an auditor is shown is the drill record, the replication-lag alarm
history, and the failover logs, which is why those artefacts are designed
in from the start rather than reconstructed after an incident. Clause-level
verification against primary RBI, PCI DSS, and NPCI texts is Day 10 work;
nothing in this section quotes a clause as settled before then.

## 9. Singapore: tertiary, compute-only, outside the failover path

ap-southeast-1 (Singapore) at 50-80 ms RTT remains analysed and rejected as
a DR region, for the residency and latency reasons in the region rationale:
it cannot store cardholder, transaction, or merchant data, a stateless
compute tier there would still depend on India for state on every
transaction, and it would pull a second jurisdiction into PCI DSS, RBI
localisation, and DPDP scope for an 8-person platform team. In this
topology Singapore has no role in failover, holds no replicas, and appears
on the diagram outside the residency boundary precisely so nobody mistakes
it for a third leg. Its only future path is compute overflow for workloads
that tolerate offshore processing, such as analytics on anonymised or
aggregated data, under the conditions in the region rationale and a
separate scoping decision. The correlated country-level failure risk that
Singapore would hedge is real, is judged much smaller than the regional
risk the mandate targets, and is recorded as an accepted residual risk for
the BCRB rather than silently ignored.

## 10. Operational burden for an 8-person platform team

The BCRB challenge on operability is fair: 8 platform engineers of 42 total
must run two regions without the second one rotting. Active-passive's
operational profile is the gentlest of the multi-region options, and the
design leans on that: one writer means one place to debug money state,
deployments roll Mumbai first and Hyderabad second with the same artefacts,
and Hyderabad's idleness is itself monitored (standby health, lag, and
synthetic checks page like production, because a standby that fails
silently is worse than none). The recurring costs are real and budgeted as
work, not wished away: quarterly full-failover drills plus monthly
component drills, dual-region patching and certificate rotation, WAF and
configuration parity checks, and on-call runbooks that assume the person
paged has drilled the procedure. Automation carries the failover trigger
and the promotion sequence; humans supervise, communicate, and decide on
failback. If the team cannot staff the drill cadence, the honest
consequence is that the RTO claim decays, and the design prefers saying
that to discovering it during a regional event.

Cost sits in the same honesty frame. Hot standby is the brief's 1.6-1.8x
tier against the 8 crore INR base, above the board-approved 1.4x in BCRB
Challenge 8. This document does not pretend otherwise or pre-cut the
design to fit: what can be trimmed (standby node warmth, replica instance
sizes, drill cadence trade-offs) and what cannot (replication of
payment-path stores, pre-provisioned keys and connectivity) is quantified
in the cost analysis, where the 1.4x question gets its answer with numbers.

## 11. Scaling headroom and residual risks

At 3x volume (about 9.6 million transactions a day, peak roughly
3,600 TPS if the shape holds; labelled extrapolation, not a brief figure),
the topology scales by widening both regions rather than changing shape:
more EKS nodes, larger Aurora instances, higher DynamoDB capacity, more MSK
brokers, and replication bandwidth to match. The binding constraints would
be replication lag under write load and Hyderabad's pre-warmed fraction,
both measurable in load-tested drills before they bite. Nothing in
active-passive inherently caps at today's 1,200 TPS peak; the cap is
whatever capacity is paid for in the standby, which returns the question to
cost.

Top residual risks, stated for the BCRB: first, an untested or decayed
failover, mitigated only by drill cadence and automation; second, external
dependencies (NPCI and partner-bank acceptance of Hyderabad-originated
traffic) that no amount of internal engineering can settle alone; third,
correlated India-level failure, accepted with Singapore kept as a future
compute hedge. Each has an owner and a next step in the drill plan,
runbooks, or open questions below, rather than a reassurance.

## 12. Assumptions and open questions

- Mumbai-Hyderabad RTT of 15-25 ms and Singapore RTT of 50-80 ms are brief
  assumptions, unmeasured. First drill measures them; synchronous options
  are revisited if reality is worse.
- Standby sizing (minimum replicas running, node capacity pre-warmed for
  average load, HPA to peak) is a design assumption to be costed and
  drill-proven; exact counts are not brief facts.
- db.r6g instance availability and pricing in ap-south-2 remain on the
  verify list from Day 3; the Aurora secondary instance class follows from
  that check.
- Whether partner banks and NPCI accept failover traffic from Hyderabad IP
  ranges and VPN paths is unstated in the brief and must be confirmed with
  the counterparties.
- Merchant retry and DNS-cache behaviour across 45,000 merchants is
  unknown; the RTO claim covers platform readiness, and merchant-visible
  recovery depends on client behaviour the drills should sample.
- Retention, deletion, and log-redaction rules per data category are not
  stated in the brief and are carried as open items in the compliance
  matrix, not invented here.
