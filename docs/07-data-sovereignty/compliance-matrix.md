# Data Sovereignty Compliance Matrix (started Day 4, completed Day 10)

Status: **started 16 Dec 2026 (Day 4), not yet complete.** This first
pass fixes the six data categories, their residency and replication
rules, and the framework skeleton so the region design (Day 4-7) and
replication design (Day 8-9) build on stated rules instead of
assumptions. Clause references below come from the project brief via
the requirements analysis; they have **not** yet been verified against
the primary RBI, PCI DSS, and NPCI texts. That verification, the
800+ word narrative, and data-flow diagrams land on Day 10, alongside
the DNS failover specification. Anything marked "verify" must not be
quoted as settled until then.

## 1. Data categories: residency and replication rules

Both production regions (ap-south-1 Mumbai, ap-south-2 Hyderabad) are
in India. The default rule is simple: regulated data is stored and
replicated only inside India, and Singapore (ap-southeast-1) stores
none of it. See
[region-selection-rationale.md](../02-multi-region-design/region-selection-rationale.md).

| Category | Examples in this platform | Stored where | Replicated to | Encryption | Singapore |
| --- | --- | --- | --- | --- | --- |
| Cardholder | Tokenised card data in Aurora; tokenisation-service state | India only (Mumbai primary) | Hyderabad only (Aurora Global secondary) | KMS at rest (regional keys per region), TLS 1.2+ and Istio mTLS in transit; CDE segmentation | Never stored or processed in this design |
| Transaction | Transaction records, settlement batches, MSK transaction events, idempotency keys | India only | Hyderabad only (Aurora Global, DynamoDB Global Tables, MSK replication) | KMS at rest, TLS/mTLS in transit | Never stored; no payment-path processing |
| Merchant | Merchant configurations (Aurora, Redis cache), merchant-portal data | India only | Hyderabad only (Aurora Global, ElastiCache Global Datastore) | KMS at rest, TLS/mTLS in transit | Never stored |
| Operational | Audit logs, application logs, metrics, traces (ELK, Prometheus, Jaeger, audit-logger) | India (both regions) | Mirrored Mumbai to Hyderabad; audit trail must survive region loss | KMS at rest, TLS in transit; log integrity controls to specify Day 10 | Aggregated, non-identifying metrics only, if ever; not in initial design |
| Configuration | Service config, WAF rules, secrets references, IaC state | India; secrets in regional Secrets Manager | Config pre-deployed to Hyderabad via IaC; secrets pre-provisioned per region, never copied mid-incident | Secrets Manager with 90-day rotation; KMS-encrypted state; no plaintext secrets in Git | Non-sensitive config only; no secrets |
| Analytics | Reports, exports, aggregated settlement analytics in S3 | India (S3 buckets both regions) | Hyderabad via S3 Cross-Region Replication (15-minute RTC class, off payment path) | KMS at rest (SSE-KMS), TLS in transit | Anonymised/aggregated extracts only, future option, separate approval |

Notes and judgement calls, labelled as such:

- Operational data is treated as India-resident by default even where a
  framework might allow export, because logs and traces routinely
  contain transaction identifiers. Relaxing this needs a redaction
  design first (Day 10).
- Analytics is the only category with a plausible future Singapore
  path, and only after anonymisation is defined and evidenced. Until
  then it stays in India like everything else.
- Backups follow the category of their source data. A backup of
  cardholder data is cardholder data for residency purposes, including
  cross-region backup copies and snapshots.

## 2. Framework skeleton (clause verification pending)

| Framework | Requirement as stated in brief | Design response so far | Evidence artefact | Status |
| --- | --- | --- | --- | --- |
| RBI Master Direction on Payment Systems (2024) | Mandatory DR site; RTO under 4 h for Tier-1; near-zero RPO for transaction data | Hyderabad hot standby; targets RTO under 5 min, RPO under 60 s, stricter than the stated floor | This repo: design, runbooks, drill plan | Verify clause text Day 10; brief RTO framing is a deliberate-error candidate |
| RBI Data Localisation (2018, updated 2023) | Payment data for Indian transactions stored exclusively in India; processing abroad only if data returns within 24 h | Both regions in India; Singapore compute-only and out of the failover path | Category table above; region rationale | Verify 2023 update scope Day 10 |
| PCI DSS v4.0 Req 12.10 | Incident response plan with roles, communications, recovery procedures; annual testing | 12 runbooks with comms templates; annual drill plan; CDE replicated as a segmented boundary in Hyderabad | Runbooks RB-01 to RB-12; drill plan | Verify requirement wording Day 10; drill-evidence timing is BCRB Challenge 6 |
| NPCI UPI Technical Standards | 99.95% uptime for UPI participants; automated failover within 5 minutes; 300 ms transaction ceiling | Design targets 99.99% and RTO under 5 min; latency budget keeps 120 ms headroom | Region rationale latency maths; DNS timing budget Day 10 | Verify figures Day 10 |
| SEBI Technology Risk Management | BCP with DR drill at least twice annually; documented, tested RPO/RTO | Quarterly full-failover drills exceed twice-yearly floor | Annual drill plan (Day 14) | Verify applicability to a payment aggregator; deliberate-error candidate, support found Day 3, official text pending |
| IT Act 2000 Section 43A | Reasonable security practices; unprotected data during disaster treated as negligence | Encryption and access controls maintained in standby region, not just primary; pre-provisioned keys and secrets | Security design in replication and runbook docs | Verify Day 10 |
| DPDP Act 2023 | Cross-border transfer restrictions (emerging) | No cross-border storage in the design; Singapore option gated on anonymisation | Category table above | Verify current rules Day 10 |

## 3. Open items for Day 10 completion

1. Verify every clause reference against primary sources; correct or
   remove anything the brief overstated, and cross-check against the
   deliberate-errors list.
2. Add the 800+ word narrative: how residency is proven during
   failover (BCRB Challenge 5), key-management residency, and what an
   auditor is shown.
3. Add data-flow diagrams (`data-flow-diagrams.md`) showing each
   category's path in normal operation and during failover.
4. Define log redaction rules before any operational data leaves India,
   and anonymisation criteria before any analytics extract does.
5. Confirm retention and deletion rules per category; the brief does
   not state them, so they are recorded as open questions rather than
   invented.
