# DNS Failover and Health Check Specification

Deliverable 4 of the PaySecure multi-region DR architecture, written
Day 10 (26 Dec 2026). This specification implements the traffic
steering promised in the
[active-passive design](../02-multi-region-design/active-passive-design.md):
active-passive hot standby, Mumbai (ap-south-1) primary, Hyderabad
(ap-south-2) secondary, Singapore (ap-southeast-1) tertiary
compute-only and outside the failover path. It is a design
specification, not applied infrastructure: no AWS account is
provisioned for this project, so every timing below is a budget to be
measured in drills, and the companion configs
([health-check-config.yaml](health-check-config.yaml),
[route53-config.json](route53-config.json)) are validated for syntax
and internal consistency only.

## 1. What DNS failover must achieve

PaySecure processes 3.2 million transactions a day worth 500 crore INR
across 45,000 merchants, peaking at 1,200 TPS with P99 latency
180 ms against the NPCI UPI ceiling of 300 ms end to end. The mandate
is 99.99% uptime (a budget of 52.6 minutes a year), RPO under
1 minute, and RTO under 5 minutes. DNS steering is one track of that
RTO, running in parallel with data-layer promotion (Aurora Global
Database, ElastiCache Global Datastore, MSK consumers) as budgeted in
[failover-timing-diagram.md](failover-timing-diagram.md). One hour of
downtime blocks roughly 20.83 crore INR of transaction volume, so a
false failover and a missed failover are both expensive: the first
spends the annual budget on a non-incident, the second leaves
merchants pointing at a dead region. Health-check design is therefore
safety-critical in both directions.

Two limits are stated up front, because they bound every claim in
this document. First, DNS is steering, not a switch: resolvers and
clients cache answers, some ignore TTLs, and established connections
never move. Failover completes gradually over the TTL window, and the
RTO claim is about Hyderabad accepting and correctly processing
payments, with merchant retries carrying the tail. Second, DNS only
steers traffic that resolves names. Partner-bank VPNs and any
allow-listed NPCI/UPI source ranges are network arrangements;
pre-built Hyderabad paths are necessary but, until counterparties
confirm they accept Hyderabad-originated traffic, not sufficient.
That dependency stays an open question for the runbooks and drills,
not something this specification can settle.

## 2. Record design

The public payment endpoint is `api.paysecure.in`. It carries a
Route 53 failover record pair:

| Record | Type | Target | Health check |
| --- | --- | --- | --- |
| `api.paysecure.in` PRIMARY | Alias A/AAAA | Mumbai ALB (`paysecure-primary`, ap-south-1) | Calculated check `paysecure-mumbai-calculated` |
| `api.paysecure.in` SECONDARY | Alias A/AAAA | Hyderabad ALB (`paysecure-secondary`, ap-south-2) | Calculated check `paysecure-hyderabad-calculated` |
| `api-mum.paysecure.in` | Alias A/AAAA | Mumbai ALB directly | None (diagnostics and drills only) |
| `api-hyd.paysecure.in` | Alias A/AAAA | Hyderabad ALB directly | None (diagnostics and drills only) |

Alias records are used because ALB addresses are dynamic; a plain A
record would rot. The regional names exist so operators and synthetic
monitors can probe each region directly during an incident or drill
without touching the failover pair; merchants are told never to
integrate against them, because they bypass failover by design. The
merchant portal follows the same failover pattern on its own name at
lower priority than the payment API; it is not on the payment path
and its failover may lag the API's without affecting RTO.

Route 53 failover semantics give one behaviour worth designing
around explicitly: if both records' health checks report unhealthy,
Route 53 returns the PRIMARY record. That is fail-open toward
Mumbai, which is the right default when the health-checking system
itself is the thing that is broken, but it means a genuinely dead
Mumbai plus a broken Hyderabad check produces no steering at all.
The mitigation is operational, not configurational: the Hyderabad
check is alarmed in its own right (section 5), so a standby whose
health check is failing pages a human long before it is needed.

## 3. Health checks: deep, layered, false-positive guarded

Each region gets three checks, combined by a calculated check. The
failover record references only the calculated check.

**Endpoint check (the deep check).** HTTPS GET
`/health/ready` on the regional ALB, port 443, SNI set to the
regional name, response string matching required (`"ready":true`),
request interval 10 seconds (Route 53 fast interval), failure
threshold 3 consecutive failures. The endpoint is served by the
health-monitor service and returns 200 only when the region can
actually accept payments: payment-api pods ready, Aurora writer
reachable and accepting writes (in Hyderabad before promotion, the
check verifies the secondary cluster is reachable and replication lag
is inside threshold instead, since a read-only secondary is the
correct standby state), Redis reachable, MSK producer metadata
available, and configuration loaded. A shallow TCP or root-path
check is explicitly rejected: it would report healthy for a region
whose database is gone, which is precisely the failure this design
exists to catch. Equally, the check must not depend on external
parties: an NPCI or partner-bank outage must not mark both regions
unhealthy and trigger a pointless failover (that scenario is RB-08,
handled by queuing and communication, not steering). Dependencies
checked are only those inside the region's own boundary.

The endpoint returns no sensitive detail: a boolean and a coarse
component summary, no versions, no internal addresses. WAF rules
allow the health path from Route 53 health-checker source ranges and
rate-limit it from everywhere else, so the endpoint cannot be used
as an unauthenticated probe of internal state.

**CloudWatch alarm check (the corroborating signal).** A Route 53
health check driven by a CloudWatch alarm on the regional ALB:
unhealthy host count above zero sustained, or target 5xx rate above
threshold. This catches failure shapes the endpoint check can miss,
for example the ALB itself failing while a cached health response
still looks fine. Insufficient-data handling is set to last known
status, not unhealthy: at low-traffic hours an alarm with no data
must not be able to flip production traffic on its own. (At
implementation time the alarm's region requirements for Route 53
alarm checks must be confirmed against current AWS documentation;
this specification does not assert them.)

**Calculated check (the decision).** Healthy only if both child
checks are healthy (threshold equals the number of children). The
AND combination is deliberate: either signal alone can declare the
region unhealthy, which biases toward failing over. The
false-positive cost of that bias is controlled by the thresholds
(3 consecutive endpoint failures at 10-second intervals, sustained
alarm conditions) and by Route 53's own design, in which checkers
in multiple locations must broadly agree before an endpoint is
declared unhealthy, so one checker's network problem cannot flip
traffic. The residual false-positive risk is exercised, not assumed
away: the drill plan includes false-positive drills, and the
runbooks include an abort path for a failover declared on a
transient.

Hyderabad's checks run identically and continuously. A hot standby
whose readiness is only discovered during the incident is a cold
standby with better marketing; the secondary calculated check
alarming is a page, not a dashboard curiosity.

## 4. TTL strategy

Planning TTL for the failover pair is 60 seconds, matching the
active-passive design and AWS guidance that health-checked failover
records use a TTL of 60 seconds or less. With alias records the
effective TTL follows the ALB target rather than a value set on the
record itself, so the 60-second figure is verified against the live
ALB DNS behaviour at implementation and in the first drill; the
config files record 60 as the intended value with that caveat
attached, rather than pretending the record sets it.

Shorter was considered and rejected. A 30-second TTL would drain
caches faster in the best case, but resolver behaviour, not the TTL
value, dominates the tail: many resolvers clamp low TTLs upward, and
clients with connection pooling never re-resolve until connections
fail. Meanwhile a lower TTL raises query volume against the hosted
zone at exactly the moment of maximum chaos. Sixty seconds keeps
the worst-case compliant-cache drain inside the RTO budget (see the
timing analysis) without pretending DNS can do better than it can.
The merchant integration guide is part of this strategy, not an
afterthought: short DNS cache lifetimes in HTTP clients, connection
timeouts that fail fast rather than hang, and retries with the same
idempotency key and jittered backoff, so the tail of cached Mumbai
answers converts into successful Hyderabad retries instead of
duplicate charges. Idempotency keys are replicated via DynamoDB
Global Tables and backstopped by an Aurora unique constraint, as
designed in the
[replication strategy](../03-data-replication/replication-strategy.md),
which is what makes aggressive merchant retries safe.

## 5. Monitoring and alerting on the steering layer itself

Route 53 health-check status is published to CloudWatch; alarms fire
on either calculated check going unhealthy, on the Hyderabad check
being unhealthy at any time (standby decay), and on health-check
status flapping (repeated transitions inside an hour), which
indicates a marginal region or a marginal check. DNS query logging
on the hosted zone feeds the incident timeline: during a real
failover, query volume and answer distribution are evidence of how
fast merchants actually moved. PagerDuty notification is parallel to
automation, never a gate inside the 5 minutes: humans supervise and
can abort a false failover, but no human approval is waited on.

## 6. Failover and failback behaviour

On Mumbai calculated-check failure, Route 53 begins returning the
Hyderabad record. Steering alone does not make Hyderabad the writer:
promotion of Aurora and Redis, MSK consumer resume, and the
split-brain fencing checks are gated steps in the replication
strategy and RB-01, sequenced so Hyderabad never accepts writes
while Mumbai might still be doing so. DNS flipping first is safe
precisely because Hyderabad's payment path refuses write traffic
until promotion completes; merchants retrying into that window get
fast, retryable errors rather than incorrect successes.

Failback is never automatic. When Mumbai recovers, its health check
passing does not move traffic back; return is a planned switchover
in a low-traffic window after reverse replication reaches zero lag,
using the planned (RPO 0) path. Automatic failback on health-check
recovery is explicitly rejected: flapping between regions would
spend the 52.6-minute annual budget and risk the dual-writer state
the topology exists to avoid. During planned maintenance in either
region, the relevant health check is disabled through change
control rather than letting maintenance look like a disaster.

## 7. Security of the DNS layer

DNS is an attack surface (RB-03 covers poisoning and DNS failure).
Controls: DNSSEC signing on the hosted zone, registrar lock and
MFA on the registrar and AWS accounts, least-privilege IAM so only
the platform role can change records, CloudTrail alerting on any
Route 53 change, and the record set managed as code (the Terraform
dns module, Day 14) so drift is detectable. Health-check
configuration changes go through the same review as record changes:
weakening a check is equivalent to disabling failover.

## 8. Assumptions, limits, open questions

- No AWS account exists in this project; nothing here has been
  applied or measured. Detection and propagation figures are
  planning budgets derived from the configured intervals and TTL,
  to be replaced by drill measurements.
- Alias-record effective TTL, alarm-check region requirements, and
  current Route 53 health-check pricing are implementation-time
  verifications against AWS documentation; the cost model (Day 14)
  carries the pricing line.
- Merchant resolver and retry behaviour is outside PaySecure's
  control; the integration-guide requirements above are the lever,
  and the drill plan should include at least one large merchant's
  real client behaviour if a partner agrees.
- Partner-bank and NPCI acceptance of Hyderabad-originated traffic
  remains an external dependency, recorded in the active-passive
  design and carried into the runbooks.
