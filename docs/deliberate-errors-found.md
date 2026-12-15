# Deliberate Errors Found in the Project Brief

The brief states it contains 5 deliberate errors (Part D, Day 1-3; Appendix
E). Each confirmed error is documented with: (a) what the error is, (b) where
it appears, (c) the correct information with a reference source, and (d) the
impact on the architecture if the error were propagated.

Status key: **Candidate** = suspicious on first read, not yet verified.
**Confirmed** = verified against an official source, cited inline.
Nothing is asserted as an error without a source.

## Candidates from Day 1 read-through (13 Dec 2026)

Verification scheduled Days 2-3 against AWS documentation, RBI circulars,
PCI DSS v4.0, and NPCI specifications.

### Candidate 1: Revenue-per-hour derivation

- (a) The simulation data table derives revenue per hour as
  "500cr * 1.8% / 24hrs" giving ~37.5 lakh INR/hour. The 1.8% factor is never
  explained; it implies daily revenue of 9 crore INR on 500 crore of volume,
  an unstated take-rate assumption. The figure may be intended, but the
  derivation as printed does not follow from any stated input.
- (b) Part B, Section B6, simulation data table.
- (c) To verify: check internal consistency with the downtime figures
  (20.83 crore blocked volume/hour is volume, not revenue; the two are used
  interchangeably in places, e.g. Executive Summary vs cost framework).
- (d) Impact: ROI and downtime-loss calculations shift by an order of
  magnitude depending on whether volume or revenue is used.

### Candidate 2: DynamoDB Global Tables replicated write cost

- (a) Part E service reference states replicated WCU costs "1.5x normal WCU
  cost". DynamoDB Global Tables pricing bills replicated writes at the
  replicated write capacity unit (rWCU) rate, which is not a flat 1.5x of
  standard WCU in all modes (provisioned vs on-demand differ).
- (b) Part E, Section E.7, DynamoDB row.
- (c) To verify against the DynamoDB pricing page.
- (d) Impact: cost model line item for DynamoDB across all 4 DR tiers.

### Candidate 3: Aurora Global Database "RPO = 0 (sync forwarding)"

- (a) The replication table lists Aurora Global Database consistency as
  "Eventual (async) or RPO=0 (sync forwarding)". Aurora Global Database
  replication is asynchronous at the storage layer; write forwarding does not
  make cross-region commits synchronous or guarantee RPO = 0 on an unplanned
  regional failure. Managed planned failover can achieve RPO 0, unplanned
  failover cannot be guaranteed to.
- (b) Part A, Section A3.3, component replication table.
- (c) To verify against Aurora Global Database documentation (replication
  lag, failover types).
- (d) Impact: believing RPO = 0 removes the need for the reconciliation and
  idempotency design the mandate actually requires; RPO < 1 minute must be
  engineered, not assumed.

### Candidate 4: AWS Shield Advanced price

- (a) Part E lists Shield Advanced at "$3,000/month". The published price
  has historically been $3,000/month per organization with a 1-year
  commitment, but current pricing and data-transfer overage terms need
  confirmation before the cost model uses it.
- (b) Part E, Section E.7, Shield Advanced row.
- (c) To verify against the AWS Shield pricing page.
- (d) Impact: security line item; at $3,000/month it is ~30 lakh INR/year,
  material against an 8 crore base and the 1.4x budget challenge.

### Candidate 5: SEBI circular applicability

- (a) The regulatory table applies the SEBI Technology Risk Management
  circular (BCP, twice-yearly DR drills) to PaySecure. SEBI regulates
  securities-market entities; a payment aggregator's BCP obligations come
  from RBI and NPCI, not SEBI, unless it also operates a regulated securities
  business, which the profile does not state.
- (b) Part A, Section A1.2 regulatory table; Part E regulatory resources.
- (c) To verify against SEBI circular scope and RBI payment aggregator
  guidelines.
- (d) Impact: compliance matrix would cite an inapplicable regulator while
  the binding RBI/NPCI drill obligations need the attention.

### Candidate 6: RBI RTO requirement framing

- (a) The brief states the RBI Master Direction requires "RTO < 4 hours for
  Tier-1 processors; near-zero RPO". Whether the Master Direction on Payment
  and Settlement Systems specifies these exact figures for payment
  aggregators, versus the separate RBI directions on outsourcing/IT risk for
  regulated entities, needs checking; the 5-minute RTO in this project is
  presented as a mandate but may be an internal target stricter than the
  regulation.
- (b) Part A, Section A1.2; Appendix C (Section 34 reference).
- (c) To verify against the RBI Master Direction text.
- (d) Impact: compliance narrative to the BCRB; overstating a regulatory
  requirement undermines credibility with the Compliance Head and auditor.

### Editorial note (probably not one of the five)

Case Study 4 (AWS ap-south-1 power event, April 2021) is printed twice,
word for word, in Part C. Recorded here so it is not mistaken for a technical
error; it also means the "four case studies" occupy five slots.

## Verification pass 1 (15 Dec 2026, Day 3)

Each candidate checked against sources found via web search on 15 Dec
2026. Statuses are honest about source quality: official AWS docs where
found, secondary summaries of AWS price lists where the official page
content was not retrieved in this pass.

### Candidate 1: Revenue-per-hour derivation — UNVERIFIED (internal)

Arithmetic checks out (500 crore x 1.8% / 24 = 37.5 lakh), but the 1.8%
take rate is still unexplained by any stated input, and no external
source can confirm a fictional company's revenue. Stays a candidate;
the design uses 37.5 lakh/hour revenue and 20.83 crore/hour blocked
volume as separate, labelled figures everywhere.

### Candidate 2: DynamoDB replicated WCU "1.5x" — SUPPORTED (outdated)

The 1.5x ratio was real before 1 Nov 2024 (rWCU $0.000975/hour vs WCU
$0.00065/hour; rWRU $1.875 vs $1.25 per million, us-east-1). AWS then
cut replicated-write prices (on-demand up to 67%, provisioned 33%),
bringing replicated writes to the same unit price as normal writes.
So the brief's flat "1.5x" is outdated at current pricing. Sources:
secondary summaries of the AWS price list accessed 15 Dec 2026
(https://tablux.app/guides/dynamodb-pricing,
https://dynobase.dev/dynamodb-global-tables/,
https://wring.co/blog/aws-dynamodb-pricing-guide for the pre-cut rates).
Official DynamoDB pricing page figures for ap-south-1/ap-south-2 to be
pulled on cost day before this is called fully confirmed.
Impact stands: cost model must use current rWCU pricing, billed in
every replica region.

### Candidate 3: Aurora Global "RPO = 0 (sync forwarding)" — CONFIRMED

Official AWS documentation: Aurora Global Database replication is
asynchronous; RPO is typically measured in seconds; unplanned failover
RPO is typically non-zero and depends on replication lag at failure
time; RPO 0 applies to planned switchover, which synchronises
secondaries first. Write forwarding does not change this. Sources
accessed 15 Dec 2026:
https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database-disaster-recovery.html
and https://docs.aws.amazon.com/prescriptive-guidance/latest/aurora-replication-options/compare-solutions.html
(replication type: asynchronous, lag typically under 1 second).
Moved to Confirmed errors below.

### Candidate 4: Shield Advanced $3,000/month — NOT AN ERROR

Verified correct: AWS Shield pricing page (accessed 15 Dec 2026,
https://aws.amazon.com/shield/pricing/) shows a $3,000 monthly fee per
payer account/organization, 1-year commitment, plus data-transfer-out
usage fees. The brief figure is right; the cost model adds the usage
fees and counts the subscription once for the organization, not per
region. Candidate closed.

### Candidate 5: SEBI applicability — SUPPORTED, official text pending

Secondary regulatory summaries accessed 15 Dec 2026 consistently scope
SEBI's Cybersecurity and Cyber Resilience Framework (CSCRF, circular
20 Aug 2024) to SEBI-regulated securities entities (brokers, mutual
funds, depositories, exchanges, etc.), while payment aggregators answer
to RBI as non-bank payment system operators
(https://nivasik.com/services/rbi-and-sebi-cyber-security-rules/,
https://www.bitscore.in/resources/india-cyber-security-regulations).
That supports the candidate, but the official SEBI circular text was
not read directly in this pass, so it is not yet marked confirmed.
Compliance mapping (Day 10) will cite RBI/NPCI as binding and treat
SEBI as not applicable unless a securities business is stated.

### Candidate 6: RBI RTO framing — UNVERIFIED

No source confirming or refuting the exact "RTO < 4 hours Tier-1,
near-zero RPO" wording was found in this pass. Stays a candidate;
check against the RBI Master Direction text before the compliance
mapping day. The project mandate (99.99%, RPO < 1 min, RTO < 5 min)
is used as the design target regardless.

## Confirmed errors

### Error 1: Aurora Global Database "RPO = 0 (sync forwarding)"

- (a) The brief's replication table presents Aurora Global Database
  consistency as "Eventual (async) or RPO=0 (sync forwarding)",
  implying zero data loss is available on regional failure.
- (b) Part A, Section A3.3, component replication table.
- (c) Correct information: replication is asynchronous at the storage
  layer, typical lag under 1 second; unplanned failover RPO is
  typically non-zero (seconds, set by lag at failure); RPO 0 is only
  guaranteed for planned switchover. AWS Aurora documentation,
  accessed 15 Dec 2026 (URLs in verification pass above).
- (d) Impact if propagated: the design would skip reconciliation,
  idempotency replay, and lag monitoring, and would promise the BCRB
  zero data loss that an unplanned regional failure cannot deliver.
  The mandate RPO < 1 minute is achievable with typical sub-second
  lag, but it must be engineered and alarmed, not assumed.
