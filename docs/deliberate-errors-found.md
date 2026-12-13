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

## Confirmed errors

None yet. Entries move here only with an official source cited.
