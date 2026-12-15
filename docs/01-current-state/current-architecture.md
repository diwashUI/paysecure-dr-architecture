# Current-State Architecture: PaySecure Gateway in ap-south-1

Day 3 deliverable, 15 Dec 2026. Diagram:
[architecture-diagram.png](architecture-diagram.png), editable source
[architecture-diagram.drawio](architecture-diagram.drawio), reading notes in
[diagram-reading-notes.md](diagram-reading-notes.md). All figures are the
brief's simulation data, used consistently across every deliverable:
3.2 million transactions per day, 500 crore INR per day, 45,000 merchants,
peak 1,200 TPS, average about 250 TPS in business hours, P99 latency
180 ms, current uptime 99.92% (about 7 hours of downtime a year). The
mandate this design must reach is 99.99% uptime (at most 52.6 minutes of
downtime a year), RPO under 1 minute, and RTO under 5 minutes. The NPCI
UPI ceiling is 300 ms end to end, so the current 180 ms P99 leaves only
120 ms of latency budget for anything the DR design adds to the hot path.

## 1. Shape of the platform today

Everything runs in one AWS region, ap-south-1 (Mumbai), across three
Availability Zones (ap-south-1a, ap-south-1b, ap-south-1c). Compute is
Amazon EKS: 24 worker nodes, 8 per AZ, running about 180 pods for 12
microservices. Pods sit in private subnets; the only public entry points
are an Application Load Balancer behind AWS WAF for merchant and NPCI/UPI
traffic over HTTPS, and VPN connections through a Transit Gateway for
corporate and partner-bank traffic. Service-to-service calls inside the
cluster run over gRPC with Istio mutual TLS. PrivateLink endpoints keep
calls to S3, KMS, and Secrets Manager off the public internet.

The data layer has four stores, each with a different job. Aurora
PostgreSQL 15.4 Multi-AZ is the system of record: one writer
(db.r6g.2xlarge) and two readers, holding transactions, merchant
configurations, tokenised card data, and settlement batches. DynamoDB
(10,000 RCU / 5,000 WCU provisioned) holds sessions and idempotency keys,
the two things that must be checked fast and exactly once. ElastiCache
Redis in cluster mode caches merchant configuration, holds rate-limit
counters, and serves transaction lookups. MSK Kafka, 6 brokers at about
50,000 messages per second peak with 7-day retention, carries transaction
events, settlement triggers, webhook deliveries, and audit events. S3
holds settlement files, reports, and backups.

Security and observability wrap the whole region. KMS encrypts data at
rest, Secrets Manager rotates credentials every 90 days, CloudTrail
records API activity, and GuardDuty watches for threats. The PCI DSS
Cardholder Data Environment (CDE) boundary contains payment-api,
transaction-processor, tokenisation-service, fraud-detection, and Aurora
(because it stores tokenised card data); the other eight services sit
outside it. Prometheus and Grafana collect about 2,400 metrics, ELK holds
logs, Jaeger traces requests, and 350 alerts page through PagerDuty and
CloudWatch. Horizontal Pod Autoscaling scales on CPU at 60% plus a
custom TPS-per-pod metric.

## 2. The 12 microservices and how they interact

| Service | In CDE | Talks to | Protocol | Job |
| --- | --- | --- | --- | --- |
| payment-api | Yes | transaction-processor, rate-limiter, DynamoDB | HTTPS in, gRPC out | Public entry point; validates requests, checks idempotency keys |
| transaction-processor | Yes | fraud-detection, tokenisation-service, Aurora, MSK | gRPC, SQL/TLS, Kafka | Core payment state machine; writes the transaction record |
| settlement-engine | No | Aurora, MSK, S3 | Kafka consume, SQL/TLS | Batches settled transactions, produces settlement files |
| fraud-detection | Yes | Redis, Aurora (read) | gRPC, RESP | Scores transactions in the hot path before authorisation |
| notification-service | No | MSK, external SMS/email | Kafka consume, HTTPS | Merchant and customer notifications |
| merchant-portal | No | Aurora (read), Redis | HTTPS, SQL/TLS | Merchant dashboard, configuration, reports |
| reconciliation-worker | No | Aurora, S3, partner-bank files | SQL/TLS, S3 API | Matches internal records against bank/NPCI settlement files |
| audit-logger | No | MSK, S3 | Kafka consume | Immutable audit trail for PCI DSS and RBI evidence |
| tokenisation-service | Yes | Aurora, KMS | gRPC | Exchanges card numbers for tokens; only service that touches raw PAN briefly |
| webhook-dispatcher | No | MSK, merchant endpoints | Kafka consume, HTTPS out | Delivers signed webhooks with retries |
| rate-limiter | No | Redis | gRPC, RESP | Per-merchant and per-IP limits backed by Redis counters |
| health-monitor | No | All services, PagerDuty | HTTPS probes | Synthetic checks and alert routing |

Three interaction patterns matter for DR. First, the synchronous hot path:
payment-api to rate-limiter to transaction-processor to fraud-detection
and tokenisation-service to Aurora. Every hop is inside the 180 ms P99,
so any cross-region call added here spends from the 120 ms budget left
under the NPCI 300 ms ceiling. Second, the asynchronous event path:
transaction-processor publishes to MSK, and settlement-engine,
notification-service, webhook-dispatcher, and audit-logger consume at
their own pace. This path tolerates seconds of lag, which makes it the
natural candidate for cross-region replication. Third, the batch path:
settlement-engine and reconciliation-worker run on schedules against
Aurora and S3; they tolerate minutes, but a missed settlement window is a
regulatory and merchant-trust event, not just a delay.

## 3. Data flows

A UPI payment arrives over HTTPS through WAF and the ALB to payment-api,
which checks the idempotency key in DynamoDB so a retried request cannot
double-charge. rate-limiter checks the merchant's Redis counter.
transaction-processor calls fraud-detection (Redis features, Aurora read
replica for history) and, for card payments, tokenisation-service, which
uses KMS-backed keys and stores only the token in Aurora. The transaction
row commits on the Aurora writer; that commit is the moment money state
changes, and today it exists in exactly one region. An event goes to MSK;
webhook-dispatcher notifies the merchant, notification-service messages
the customer, audit-logger appends to the audit trail in S3, and
settlement-engine later folds the transaction into a settlement batch.
reconciliation-worker compares that batch against partner-bank files and
raises breaks for manual review.

Read flows split by freshness. merchant-portal and transaction lookups
read from Aurora readers and Redis, accepting seconds of staleness.
Anything that decides money movement reads the writer or DynamoDB
strongly consistent checks. Sessions in DynamoDB are read on every
authenticated call, so DynamoDB availability is on the critical path even
though it stores no transaction records.

## 4. Failure domains

The platform survives small failures well and large ones not at all. A
pod failure is invisible: Kubernetes reschedules, HPA replaces capacity.
A node failure costs about 1/24 of capacity briefly. An AZ failure is
the design point of the current setup: EKS nodes, Aurora Multi-AZ, Redis
cluster mode, and MSK brokers are spread across ap-south-1a/b/c, so the
platform keeps serving at reduced headroom while capacity rebalances.
That is how 99.92% is achieved.

Above the AZ, everything shares one fate. The region is a single failure
domain: a regional power, network, or control-plane event takes down all
12 services, all four data stores, the ALB, and the VPN endpoints at
once. There is no second region, no cross-region replica of Aurora,
DynamoDB, Redis, or MSK, and no automated failover of any kind; RPO today
is effectively "whatever the last backup holds" and RTO is manual and
unbounded. At 500 crore INR per day, one hour down blocks about
20.83 crore INR of transaction volume and roughly 37.5 lakh INR of
revenue, and the 99.92% record (about 7 hours a year) is already more
than eight times the 52.6 minutes a year the 99.99% mandate allows.

Softer failure domains hide inside the region. The Aurora writer is a
single point of write availability: Multi-AZ failover inside the region
takes tens of seconds, during which writes queue or fail. DynamoDB
provisioned capacity (10,000 RCU / 5,000 WCU) is a ceiling that a traffic
spike or a retry storm can hit, throttling idempotency checks on the hot
path. Redis is a shared dependency for rate limiting, fraud features,
and lookups, so its loss degrades three services at once and, if
rate-limiter fails open, removes abuse protection exactly when it may be
needed most. MSK consumer lag silently delays settlement and webhooks.
The Transit Gateway and partner-bank VPNs are a single network path to
the banks; losing them stops settlement even if payments still authorise.
KMS and Secrets Manager are regional services: if the region is gone,
the keys and secrets needed to decrypt data and call partners are gone
with it, which is why the DR design must pre-provision keys and secrets
in ap-south-2 rather than copy them during an incident.

## 5. Single points of failure (summary)

1. **The region itself (ap-south-1).** No DR region, no automated
   failover. This is the gap the whole project closes.
2. **Aurora single writer.** All writes serialise through one instance;
   in-region failover is brief but real, and there is no cross-region
   secondary to promote.
3. **Idempotency and session store.** DynamoDB is regional today; losing
   it means retries cannot be deduplicated safely.
4. **Redis as shared dependency.** Rate limiting, fraud features, and
   lookups fail together.
5. **MSK as the only event backbone.** Settlement, webhooks,
   notifications, and audit all stall if the cluster is lost, and
   7-day retention is the only replay window.
6. **Partner-bank connectivity.** One Transit Gateway / VPN path.
7. **Regional KMS keys and secrets.** Nothing can be decrypted or
   authenticated elsewhere until these exist in the second region.
8. **Human process.** Failover today is manual, undrilled, and dependent
   on whoever is on call; with 8 platform engineers of 42 total, key
   person risk is real.

## 6. FMEA: 22 failure modes with RPN

Failure Mode and Effects Analysis for the current state. Severity (S),
Occurrence (O), and Detection (D) are scored 1 to 10 (D = 10 means
hardest to detect before impact). RPN = S x O x D. Scores are judgement
calls for prioritisation, recorded so the DR design can show which RPNs
it reduces; they are not measured probabilities.

| # | Failure mode | Effect | S | O | D | RPN |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Complete ap-south-1 region failure | All payments stop; 20.83 crore INR/hour blocked | 10 | 2 | 2 | 40 |
| 2 | Aurora writer failure, slow Multi-AZ failover | Writes stall at peak 1,200 TPS | 9 | 3 | 2 | 54 |
| 3 | Aurora data corruption replicated to readers | Wrong balances/settlement; restore from backup | 10 | 1 | 6 | 60 |
| 4 | DynamoDB throttling at 5,000 WCU during spike | Idempotency checks fail, duplicate-charge risk | 9 | 4 | 3 | 108 |
| 5 | Redis cluster loss | Rate limiting, fraud features, lookups degrade together | 8 | 3 | 2 | 48 |
| 6 | MSK broker loss / consumer lag growth | Settlement and webhooks delayed silently | 7 | 4 | 5 | 140 |
| 7 | Single AZ power failure | 1/3 capacity lost until rebalance | 7 | 3 | 1 | 21 |
| 8 | ALB/WAF misconfiguration | Edge rejects or admits wrong traffic | 9 | 2 | 4 | 72 |
| 9 | DDoS at 150,000 rps (125x peak) | Edge saturation, legitimate TPS starved | 9 | 3 | 2 | 54 |
| 10 | KMS key compromise or accidental disable | Tokenised data undecryptable; PCI incident | 10 | 1 | 5 | 50 |
| 11 | Secrets rotation failure (90-day cycle) | Services lose DB/partner credentials | 8 | 3 | 6 | 144 |
| 12 | TLS certificate expiry on ALB or partner link | Hard outage of a traffic class | 8 | 3 | 4 | 96 |
| 13 | Transit Gateway / VPN failure to partner banks | Settlement stops, authorisations continue | 8 | 3 | 3 | 72 |
| 14 | NPCI/UPI switch outage | UPI rail down; cards unaffected | 7 | 4 | 1 | 28 |
| 15 | Cascading failure: fraud-detection latency | Hot path P99 blows past 300 ms NPCI ceiling | 8 | 4 | 4 | 128 |
| 16 | Bad deploy to transaction-processor | Payment state machine errors at scale | 9 | 3 | 3 | 81 |
| 17 | Ransomware / destructive insider action | Data encrypted or deleted in-region | 10 | 1 | 6 | 60 |
| 18 | DNS failure or poisoning for api.paysecure.in | Merchants cannot reach a healthy platform | 9 | 2 | 5 | 90 |
| 19 | Clock skew across services | Idempotency windows and audit ordering break | 6 | 2 | 7 | 84 |
| 20 | EKS control-plane / node-group failure | Pods cannot reschedule during an incident | 8 | 2 | 3 | 48 |
| 21 | Settlement batch partial failure | Merchants paid late or twice | 9 | 2 | 6 | 108 |
| 22 | Audit-logger gap (events dropped) | PCI DSS/RBI evidence incomplete | 7 | 3 | 7 | 147 |

The highest RPNs are not the region failure itself (severe but rare and
instantly detected) but quiet failures: audit gaps (147), secrets
rotation (144), MSK lag (140), and cascading latency (128). The DR design
must therefore do two jobs: remove the single-region fate (mode 1) and
add detection and replication-lag alarms so the quiet modes surface in
minutes, not at reconciliation time. Modes 3 and 17 also argue for
immutable, cross-region backups, because replication alone faithfully
copies corruption.

## 7. What this means for the DR design

The current state is a competent single-region platform: AZ-resilient,
observable, and PCI-scoped, but with no answer to a regional event and
several shared dependencies that fail together. The multi-region design
(Day 4 onwards) has to keep the hot path inside its 120 ms budget,
replicate the Aurora writer's commits and DynamoDB idempotency keys to
ap-south-2 within the RPO of under 1 minute, pre-provision KMS keys,
secrets, and partner connectivity in Hyderabad, and turn failover from
a manual improvisation into a drilled procedure under 5 minutes.
