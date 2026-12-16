# Region Selection Rationale: Mumbai, Hyderabad, and the Singapore Question

Day 4 output, 16 Dec 2026. Diagram:
[active-passive-diagram.png](active-passive-diagram.png) (editable source:
[active-passive-diagram.drawio](active-passive-diagram.drawio), generated
from the same box/edge dataset as the PNG, as on Day 2). Service
availability evidence: [ap-south-2-research-notes.md](ap-south-2-research-notes.md)
(Day 3). The full active-passive design (sizing, failover mechanics,
operational model) is Day 5 work in `active-passive-design.md`; this
document only defends *where* the regions are and why.

## Decision in one paragraph

Primary stays in ap-south-1 (Mumbai), where the platform already runs.
The disaster-recovery region is ap-south-2 (Hyderabad), the only other
AWS region in India, at a brief-stated 15-25 ms round-trip time (RTT)
from Mumbai. ap-southeast-1 (Singapore), at 50-80 ms RTT, is analysed
as a tertiary compute-only option and rejected as the DR region: it
fails the data-residency constraint for stored payment data and spends
most of the latency headroom the NPCI ceiling leaves us. It is kept on
the table only for future non-payment compute overflow, under the
conditions in section 5.

## 1. The constraints that decide this

Three fixed numbers from the brief do most of the work. PaySecure's P99
transaction latency is 180 ms and the NPCI UPI end-to-end ceiling is
300 ms, which leaves **120 ms of headroom** for anything the DR design
adds to the hot path. The mandate is RPO under 60 seconds and RTO under
5 minutes at 99.99% uptime (52.6 minutes of downtime a year), against
today's 99.92% (about 7 hours). And payment data for Indian
transactions must be stored exclusively in India under RBI data
localisation, with processing abroad allowed only if the data returns
to India within 24 hours. Any candidate region is tested against
latency, residency, and service availability, in that order, because a
region that fails residency is not a candidate at all.

| Candidate | Role considered | RTT from Mumbai (brief) | Residency | Verdict |
| --- | --- | --- | --- | --- |
| ap-south-1 Mumbai | Primary (existing) | n/a | India | Keep: platform, partner connectivity and PCI scope already live here |
| ap-south-2 Hyderabad | DR / hot standby | 15-25 ms | India | **Select**: only in-country alternative; latency fits the budget |
| ap-southeast-1 Singapore | Tertiary compute | 50-80 ms | Outside India | Reject as DR; compute-only overflow at most |

RTT figures are brief assumptions, not measurements; no AWS account
exists in this project to measure from. They are used consistently
across all deliverables until a real deployment replaces them.

## 2. Latency: why 15-25 ms works and 50-80 ms does not

In the active-passive topology, replication is asynchronous, so the RTT
does not sit directly on the merchant's request path in normal
operation. It still matters twice. First, it sets a floor under
replication lag: an asynchronous replica cannot be fresher than
roughly one one-way trip plus apply time, so 15-25 ms RTT makes a
sub-60-second RPO comfortable, while a longer, more variable path makes
lag spikes under load (peak 1,200 TPS, MSK at about 50,000 messages a
second) harder to bound. Second, it decides what synchronous options
remain open later. If any component ever needs a synchronous
cross-region acknowledgement, one round trip costs 15-25 ms from
Hyderabad, leaving about 95-105 ms of the 120 ms headroom; two
sequential synchronous hops cost 30-50 ms and still fit. From
Singapore, one round trip costs 50-80 ms and two hops cost 100-160 ms,
which can exceed the entire headroom on its own. Choosing Hyderabad
keeps the synchronous option available for the few writes that might
justify it (the per-component decision is Day 8-9 work); choosing
Singapore forecloses it.

Latency also matters after failover, when Hyderabad or Singapore would
be serving Indian merchants and the NPCI switch directly. The brief
gives no merchant-to-region latency figures, so no number is claimed
here; the judgement, labelled as such, is that an in-country region
keeps post-failover latency closest to today's Mumbai baseline, while
an offshore region adds international transit to every transaction for
as long as the failover lasts. A DR region that makes the platform
slow enough to breach the 300 ms ceiling during the incident has not
really recovered the service.

## 3. Residency: the constraint Singapore cannot meet

Cardholder, transaction, and merchant data must never leave India,
including mid-failover (requirements analysis, section 4). Hyderabad
satisfies this by construction: both regions sit inside the India
data-residency boundary drawn on the diagram, so replication, backups,
logs, and failover traffic all stay in-country and the compliance
argument is short. Singapore cannot store any of those categories. The
brief permits it only as compute, with data returning to India inside
24 hours. In practice that means a Singapore tier could not hold the
Aurora secondary, the DynamoDB idempotency replica, or the MSK topics,
which are exactly the state a failover needs. A compute tier with no
local state would have to read and write back to India on every
transaction, paying the 50-80 ms RTT on the hot path while Mumbai is
down and Hyderabad is presumably also unavailable. That is the worst
combination: offshore, slow, and still dependent on India being up.

There is also an audit cost. Every system that touches cardholder data
extends the PCI DSS cardholder data environment. A Singapore compute
tier processing payments, even transiently, pulls a third region, a
second jurisdiction, and cross-border transfer evidence into PCI DSS,
RBI localisation, and DPDP Act scope. For an 8-person platform team,
that evidence burden buys very little, as section 5 shows.

## 4. Service availability in Hyderabad (Day 3 evidence)

A DR region is only useful if the managed services the design depends
on exist there. Day 3 research checked each one rather than assuming:
ElastiCache Global Datastore officially lists Hyderabad as a supported
secondary region, and MSK Replicator reached Hyderabad on 18 November
2025, which makes managed Kafka replication a real option for this
region pair instead of only self-managed MirrorMaker 2. Aurora Global
Database, DynamoDB Global Tables, and S3 Cross-Region Replication are
supported Mumbai-to-Hyderabad per secondary sources, with two items
still on the verify list: the official Aurora Global secondary-region
list and db.r6g instance availability and pricing in ap-south-2.
Hyderabad's overall catalogue is narrower than Mumbai's (launched
November 2022, three Availability Zones), so the design rule is to use
only services confirmed in both regions and to pre-provision the
regional pieces that cannot be created mid-incident: KMS keys, Secrets
Manager entries, WAF rules, and partner-bank VPN paths. Pricing is
deliberately not estimated here; unit prices for both regions are
pulled on the cost-model day, and the brief's hot-standby tier
(1.6-1.8x the current 8 crore INR annual spend) is the planning band
until then.

One honest limitation: S3 Cross-Region Replication with Replication
Time Control replicates 99.99% of new objects within 15 minutes, which
is slower than the 60-second RPO. That is acceptable only because S3
holds reports, exports, and backups, off the payment path. Anything
that must survive a region loss within a minute lives in Aurora,
DynamoDB, Redis, or MSK, never only in S3.

## 5. Tertiary Singapore: what it would take to say yes

Singapore's real argument is independence: Mumbai and Hyderabad share
a country, so a country-level event (national power or network
failure, a regulatory shutdown, a cable cut affecting Indian landing
points) could in principle hit both. That correlated-failure risk is
real but, in our judgement, much smaller than the regional-failure risk
the mandate targets, and the brief's own framing treats Singapore as
tertiary, not as the DR answer. If PaySecure later wants that hedge,
the conditions are: compute only, no cardholder, transaction, or
merchant data stored at rest; any processed data returned to India
within the 24-hour window with evidence; workloads limited to things
that tolerate 50-80 ms RTT and offshore processing, such as analytics
on anonymised or aggregated data (category rules in the compliance
matrix); and a separate PCI DSS scoping decision before any payment
traffic touches it. Until those conditions are designed and costed,
Singapore stays out of the failover path, as drawn.

## 6. Assumptions and open questions

- RTT figures (15-25 ms, 50-80 ms) are brief assumptions, unmeasured.
  A real deployment would measure them in the first drill and revisit
  the synchronous-replication options if reality is worse.
- Hot-standby sizing (minimum EKS replicas running in Hyderabad,
  scaling to full capacity on failover) is an assumption marked on the
  diagram; Day 5 sizes it against the 5-minute RTO and the cost tiers.
- Aurora Global Database secondary support and db.r6g availability in
  ap-south-2 rest on secondary sources; both stay on the verify list
  for the replication and cost days.
- Whether partner banks and NPCI accept failover traffic originating
  from Hyderabad IP ranges is an external dependency the brief does not
  state; it is recorded as an open question for the runbooks and drill
  plan, not assumed away.
