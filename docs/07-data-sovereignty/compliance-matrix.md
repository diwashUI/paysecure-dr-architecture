# Data Sovereignty Compliance Matrix

Status: **complete, Day 10 (26 Dec 2026)**, started Day 4. This
document is Deliverable 7 with
[data-flow-diagrams.md](data-flow-diagrams.md). One honesty note
carried from Day 4 and still true: clause references below name the
governing instrument and, where the reference is well established,
the requirement family; they have **not** been verified line by line
against the primary RBI, PCI DSS, and NPCI texts inside this
project, because those texts were not available to check here.
Anything marked "verify" must be confirmed against the primary text
before it is quoted to a regulator or auditor as settled. The design
does not depend on the unverified details: it takes the stricter
reading (everything regulated stays in India) wherever the brief or
the instruments leave room for doubt.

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
  contain transaction identifiers. Relaxing this needs the redaction
  rules in section 4 first.
- Analytics is the only category with a plausible future Singapore
  path, and only after anonymisation is defined and evidenced
  (section 4). Until then it stays in India like everything else.
- Backups follow the category of their source data. A backup of
  cardholder data is cardholder data for residency purposes, including
  cross-region backup copies and snapshots.
- Retention periods per category are not stated in the brief and are
  not invented here. They are recorded as an open question in
  section 6; the residency rules above hold for however long each
  category is retained, and deletion must cover both regions and
  backups, not just the primary.

## 2. Framework mapping

| Framework | Requirement as stated in brief | Design response | Evidence artefact | Verification status |
| --- | --- | --- | --- | --- |
| RBI Master Direction on Payment Systems | Mandatory DR site; RTO under 4 h for Tier-1; near-zero RPO for transaction data | Hyderabad hot standby; targets RTO under 5 min, RPO under 60 s, stricter than the stated floor | This repo: design, runbooks, drill plan | Instrument named; exact clause and figures not verified against primary text. Brief RTO framing is a deliberate-error candidate (see [deliberate-errors-found.md](../deliberate-errors-found.md)) |
| RBI Data Localisation (2018 circular, later updates) | Payment data for Indian transactions stored exclusively in India; processing abroad only if data returns within 24 h | Both regions in India; Singapore compute-only, stores nothing, out of the failover path, so the 24 h return question never arises | Category table above; [region rationale](../02-multi-region-design/region-selection-rationale.md); data-flow diagrams | Instrument named; scope of later updates not verified against primary text |
| PCI DSS v4.0 (Req 12.10 family: incident response; Req 3/4 families: stored cardholder data, encryption in transit; Req 10 family: logging) | Incident response plan with roles, communications, recovery procedures; annual testing | 12 runbooks with comms templates; annual drill plan; CDE replicated as a segmented boundary in Hyderabad; tokenised card data only, KMS at rest, TLS/mTLS in transit | Runbooks RB-01 to RB-12; drill plan; category table | Requirement families named from the brief; exact sub-requirement wording not verified. Drill-evidence timing is BCRB Challenge 6 |
| NPCI UPI Technical Standards | 99.95% uptime for UPI participants; automated failover within 5 minutes; 300 ms transaction ceiling | Design targets 99.99% and RTO under 5 min; latency budget keeps 120 ms headroom under the 300 ms ceiling (P99 180 ms) | Region rationale latency maths; [DNS timing budget](../04-dns-failover/failover-timing-diagram.md) | Figures as stated in brief; not verified against NPCI text |
| SEBI Technology Risk Management | BCP with DR drill at least twice annually; documented, tested RPO/RTO | Quarterly full-failover drills exceed a twice-yearly floor | Annual drill plan (Day 14) | Applicability to a payment aggregator is doubtful and is a deliberate-error candidate; design complies with the stricter drill cadence either way, so nothing depends on SEBI applying |
| IT Act 2000 Section 43A | Reasonable security practices for sensitive personal data | Encryption and access controls maintained in the standby region, not just the primary; pre-provisioned regional keys and secrets so disaster recovery never means unprotected data | Security design in replication and runbook docs | Section named from brief; current rules under it not verified |
| DPDP Act 2023 | Cross-border transfer restrictions (emerging) | No cross-border storage or processing of personal data in the design; Singapore option gated on anonymisation and separate approval | Category table above; section 4 gates | Instrument named; current transfer rules and notifications not verified |

## 3. Proving residency during failover (BCRB Challenge 5)

The BCRB challenge is not whether the design says data stays in
India, but how PaySecure proves it mid-incident, when Mumbai is gone
and Hyderabad has just become production. The proof rests on the
failover being a move between two Indian regions with no third
location in the path. Every replication link in the
[replication strategy](../03-data-replication/replication-strategy.md)
terminates in ap-south-2: Aurora Global Database secondary,
DynamoDB Global Tables replica, ElastiCache Global Datastore
secondary, MSK replication target, and S3 Cross-Region Replication
destination buckets are all Hyderabad resources, created in advance
by infrastructure as code. Singapore holds no replicas, appears in
no record set, and is outside the DNS failover pair, so there is no
configuration in which a health-check flip sends payment traffic or
data offshore. That is a stronger guarantee than a procedure: an
operator under pressure cannot accidentally fail over to a region
that was never wired in.

What an auditor is shown, in order: the infrastructure-as-code
definitions proving every data-bearing resource's region; the
replication configuration for each of the five links; DNS records
showing only Mumbai and Hyderabad targets; drill records with
timestamps for detection, promotion, and first successful payment;
replication-lag alarm history covering the incident window; and the
audit-log trail, which is itself replicated to Hyderabad so the
record of the failover survives the region loss it describes.
CloudTrail in both regions records who promoted what and when.
Residency evidence is therefore generated by the architecture as it
runs, not reconstructed afterwards, which is the only kind of
evidence that survives a real disaster.

## 4. Keys, secrets, redaction, and the Singapore gates

Encryption keys are regional. Each region has its own KMS keys;
Hyderabad data is encrypted under Hyderabad keys, pre-provisioned
before they are needed, so recovery never requires exporting key
material across regions or borders, and loss of Mumbai does not mean
loss of the ability to decrypt Hyderabad copies. Secrets follow the
same pattern: regional Secrets Manager entries with 90-day rotation,
pre-provisioned in Hyderabad, never copied mid-incident. The
current-state analysis named regional keys and secrets as a single
point of failure; this design removes that by existing in both
regions in advance and exercising them in drills.

Two future relaxations are gated, not assumed. Operational data
(logs, traces, metrics) stays in India until a redaction design
exists that provably strips transaction identifiers, merchant
identifiers, and any cardholder-adjacent fields before export, with
the redaction itself tested; aggregated metrics with no identifiers
are the only plausible first candidate. Analytics extracts may go to
Singapore compute only after anonymisation criteria are defined and
evidenced (no row-level transaction or merchant data, aggregation
thresholds that prevent re-identification, and a separate approval
decision), and even then the source data remains in India. Until
both gates are passed, the answer for every category is the same:
India only. A design that needs its exceptions on day one has the
exceptions backwards.

## 5. What this mapping deliberately does not claim

It does not claim clause-level legal compliance: the verification
column above is honest that primary texts were not checked inside
this project, and the brief itself contains deliberate errors, at
least one of which (SEBI applicability, possibly the RBI RTO
framing) touches this table. It does not claim retention compliance,
because the brief states no retention periods. And it does not
claim the Singapore tertiary option is approved by anyone; it is
analysed, gated, and outside the failover path. What it does claim
is narrower and defensible: for all six categories, the architecture
as designed stores and replicates regulated data only inside India,
including during failover, with encryption and audit controls
present in the standby region before they are needed.

## 6. Open questions

1. Verify each framework row against the primary text (RBI Master
   Direction and localisation circulars, PCI DSS v4.0, NPCI UPI
   standards, DPDP Act rules as notified) and replace "instrument
   named" with exact clause references; cross-check against the
   deliberate-errors list before submission.
2. Retention and deletion periods per category, including backup
   expiry and deletion proof across both regions; not stated in the
   brief.
3. Whether partner banks and NPCI accept failover traffic
   originating from Hyderabad ranges (shared with the DNS
   specification's open questions); residency is satisfied either
   way, but connectivity is not proven by this document.
4. Redaction design for operational data and anonymisation criteria
   for analytics, if the Singapore option is ever pursued.
