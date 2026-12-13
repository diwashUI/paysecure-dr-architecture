# Requirements Analysis

Day 1 orientation output. This document fixes the mandate, the numbers every
deliverable must use, the current-state baseline, and the acceptance criteria
each deliverable will be checked against. Source: project brief Parts A-D.

## 1. The client and the mandate

PaySecure Gateway Private Limited is a fictional mid-tier payment aggregator
(RBI-regulated, PCI DSS Level 1, ISO 27001, SOC 2 Type II). It sits between
45,000 merchants, acquiring banks, card networks, and issuing banks,
processing UPI, cards, net banking, wallets, and BNPL. All production
infrastructure runs in one AWS region, ap-south-1 (Mumbai). Trailing
12-month uptime is 99.92%, about 7 hours of downtime a year, with no
automated failover.

The RBI mandate requires multi-region disaster recovery by Q3 2026:

- **Uptime 99.99%** (maximum 52.6 minutes of downtime per year).
- **RPO under 1 minute**: at most 60 seconds of transaction data may be lost
  in a regional failure.
- **RTO under 5 minutes**: full service restored in the surviving region
  within 5 minutes of a complete primary-region failure.

Non-compliance exposure: licence suspension, fines up to 5 crore INR,
disconnection from the UPI network, and merchant attrition. One hour of
downtime blocks about 20.83 crore INR of transaction volume (500 crore over
24 hours), so the DR investment case is made against roughly 37.5 lakh INR
of revenue at risk per hour plus fines, SLA credits, and churn.

The design must answer one question: how does a single-region gateway recover
from complete regional failure in under 5 minutes with under 60 seconds of
data loss, without double-spending, settlement discrepancies, or data
sovereignty violations during the failover itself?

## 2. Fixed simulation data (use everywhere, no exceptions)

Inconsistent figures across deliverables attract a coherence penalty, so this
table is the single source for every number quoted in this repository.

| Data point | Value |
| --- | --- |
| Daily transaction volume | 3.2 million |
| Daily transaction value | 500 crore INR (~60M USD) |
| Peak TPS | 1,200 (festival sales) |
| Average TPS (business hours) | ~250 (3.2M / 16 h / 3600 s) |
| Revenue per hour | ~37.5 lakh INR |
| Blocked volume per downtime hour | ~20.83 crore INR |
| P99 transaction latency | 180 ms |
| NPCI UPI end-to-end ceiling | 300 ms (latency budget headroom: 120 ms) |
| Mumbai-Hyderabad RTT | 15-25 ms |
| Mumbai-Singapore RTT | 50-80 ms |
| Active merchants | 45,000 |
| Engineering team | 42 total, 8 platform/infra |
| Current annual infra spend | ~8 crore INR |
| Current uptime | 99.92% (~7 h/year) |
| Target uptime | 99.99% (52.6 min/year) |
| DDoS scenario load | 150,000+ rps (125x peak TPS) |

## 3. Current-state baseline (to be diagrammed Days 2-3)

- **Compute**: EKS, 24 worker nodes across ap-south-1a/b/c, ~180 pods,
  12 microservices: payment-api, transaction-processor, settlement-engine,
  fraud-detection, notification-service, merchant-portal,
  reconciliation-worker, audit-logger, tokenisation-service,
  webhook-dispatcher, rate-limiter, health-monitor. HPA on CPU (60% target)
  and transactions-per-second-per-pod.
- **Database**: Aurora PostgreSQL 15.4 Multi-AZ, writer db.r6g.2xlarge plus
  2 readers; transaction records, merchant configurations, tokenised card
  data, settlement batches. DynamoDB for sessions and idempotency keys
  (10,000 RCU / 5,000 WCU provisioned). ElastiCache Redis cluster mode for
  merchant config cache, rate-limit counters, transaction lookups.
- **Streaming**: MSK Kafka, 6 brokers, ~50,000 messages/second at peak,
  7-day retention; transaction events, settlement triggers, webhook
  deliveries, audit ingestion.
- **Networking**: VPC, private subnets in 3 AZs, ALB with WAF, Istio service
  mesh with mTLS, Transit Gateway to corporate network and partner bank
  VPNs, PrivateLink endpoints for S3, KMS, Secrets Manager.
- **Security**: KMS encryption, Secrets Manager with 90-day rotation,
  CloudTrail, GuardDuty, PCI DSS cardholder data environment (CDE) boundary
  with strict segmentation.
- **Observability**: Prometheus/Grafana, ELK, PagerDuty with CloudWatch
  alarms, Jaeger tracing; ~2,400 metrics, 350 active alerts.

Known structural weakness: every layer above is single-region. Multi-AZ
protects against an AZ event, not a regional one, and there is no automated
failover, no cross-region replication, and no tested recovery procedure.

## 4. Regulatory constraints that shape the design

| Framework | Binding requirement for this design |
| --- | --- |
| RBI Master Direction on Payment Systems (2024) | Mandatory DR site, RTO < 4 h for Tier-1 (our target is stricter: 5 min), near-zero RPO for transaction data |
| RBI Data Localisation (2018, updated 2023) | Payment data for Indian transactions stored exclusively in India; processing abroad only if data returns within 24 h |
| PCI DSS v4.0 Req 12.10 | Incident response plan with roles, comms, recovery procedures; annual testing |
| NPCI UPI Technical Standards | 99.95% uptime for UPI participants, automated failover within 5 minutes, 300 ms transaction ceiling |
| SEBI Technology Risk Management | BCP with DR drill at least twice annually, documented/tested RPO-RTO |
| IT Act 2000 Section 43A | Reasonable security practices; unprotected data during disaster = negligence |
| DPDP Act 2023 | Cross-border transfer restrictions (emerging) |

Consequences: the DR region must be Indian (ap-south-2 Hyderabad, 15-25 ms
RTT). Singapore (ap-southeast-1) may only be a tertiary compute option with
data replicated back to India inside the RBI window. Cardholder, transaction,
and merchant data never leave India, including mid-failover. Every design
decision gets a clause-level mapping in
[07-data-sovereignty/compliance-matrix.md](07-data-sovereignty/compliance-matrix.md).

## 5. Deliverables and acceptance criteria

Minimum word counts are floors, not targets. Full checklist:

1. **Current-state documentation** (diagram .drawio + .png, Markdown 800+
   words): all 12 microservices with connections, 3 AZs, protocol labels,
   CDE boundary, failure domains, single points of failure, FMEA with RPN for
   20+ failure modes.
2. **Multi-region design** (2 diagrams, 2,000+ words per configuration):
   active-active and active-passive in full, comparison matrix with 8+
   quantified dimensions, region rationale with latency numbers, tertiary
   analysis, final recommendation with business justification.
3. **Data replication strategy** (1,500+ words, Mermaid sequence diagrams):
   Aurora, DynamoDB, ElastiCache, MSK, S3; sync/async decision with latency
   arithmetic per component; conflict resolution; CAP and split-brain;
   monitoring thresholds; 5 sequence flows.
4. **DNS failover specification** (800+ words, valid YAML/JSON): Route 53
   health checks, TTL strategy, detection + decision + propagation timing
   budget proving RTO < 5 min including retry-storm behaviour.
5. **12 runbooks** (5,000+ words total): mandatory 10-section template,
   15+ numbered steps each (scenario targets up to 30+), 5+ exact AWS CLI
   commands each, role per step, timing under RTO, decision tree with 3+
   quantified branch points, verification, rollback, comms templates for
   engineering/management/merchants/regulators, post-incident review.
6. **Cost analysis** (spreadsheet + 1,000+ words): 15+ line items, 4 DR tiers
   (Cold 1.05-1.1x, Warm 1.3-1.5x, Hot 1.6-1.8x, Active-Active 1.8-2.2x of
   the 8 crore base), ROI against downtime losses, and a credible cut plan
   from 1.7x to the board-approved 1.4x.
7. **Data sovereignty mapping** (800+ words): all 6 data categories with
   residency, replication scope, encryption, and clause references.
8. **Annual DR drill plan** (1,200+ words): 4 quarterly full-failover drills
   with progressive windows, 12 monthly component drills, 52 weekly
   automated checks, success criteria, post-drill template.
9. **IaC and manifests**: Terraform 1.5+ modules (networking, compute,
   database, dynamodb, cache, messaging, dns, monitoring, security) with
   typed variables, standard tags, S3 backend with DynamoDB locking;
   Kubernetes Deployments/HPA/PDB/NetworkPolicy for payment-api,
   transaction-processor, settlement-engine; operational scripts.
10. **Coherence**: the 10 BCRB challenge questions answered preemptively
    inside the documents (mid-transaction region failure, real-world RTO
    proof, split-brain exposure in rupees, sync replication under batch
    load, cardholder data residency proof, PCI drill evidence within
    90 days, 8-engineer operability, 1.4x budget cut, top-3 risks, 3x volume
    scaling).

## 6. Working constraints

- No AWS account is provisioned and no cloud spend is incurred. IaC,
  manifests, configs, and scripts are validated for syntax and internal
  consistency only.
- Diagrams are authored as Draw.io source with PNG exports; sequence,
  decision-tree, and timing diagrams use Mermaid so they render on GitHub.
- AWS pricing is taken from public pricing pages and the AWS Pricing
  Calculator, with access dates cited in the cost analysis.
- The brief contains 5 deliberate errors. Candidates are tracked in
  [deliberate-errors-found.md](deliberate-errors-found.md) and only asserted
  once verified against AWS, RBI, PCI DSS, or NPCI sources.
