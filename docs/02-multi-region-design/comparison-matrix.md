# Comparison Matrix and Recommendation: Active-Passive vs Active-Active

Day 7 deliverable, 21 Dec 2026. This document compares the two candidate
topologies designed in full in
[active-passive-design.md](active-passive-design.md) (Day 5) and
[active-active-design.md](active-active-design.md) (Day 7), with diagrams
[active-passive-diagram.png](active-passive-diagram.png) and
[active-active-diagram.png](active-active-diagram.png), and makes the
final recommendation. Region choice (Mumbai primary, Hyderabad DR,
Singapore compute-only outside the data path) is common to both and is
defended in [region-selection-rationale.md](region-selection-rationale.md);
it is not re-decided here.

All figures are the brief's fixed simulation data: 3.2 million
transactions per day worth 500 crore INR, 45,000 merchants, peak
1,200 TPS, average about 250 TPS, P99 latency 180 ms against the NPCI
300 ms UPI ceiling (120 ms headroom), current uptime 99.92% (about
7 hours a year), annual infrastructure spend about 8 crore INR,
42 engineers of whom 8 are platform/infra. The mandate for both
candidates is identical: 99.99% uptime (at most 52.6 minutes of downtime
a year), RPO under 1 minute, RTO under 5 minutes. One hour down blocks
about 20.83 crore INR of volume and puts roughly 37.5 lakh INR of
revenue at risk, so one minute down is about 34.7 lakh INR of volume and
about 62,500 INR of revenue at average rates. Cost bands are the brief's
DR tiers against the 8 crore INR base; line-item pricing is the cost
model's job and may move both bands, but is not expected to reverse
their order. RTO and RPO values below are planning budgets from the two
design documents, to be replaced by drill measurements; neither
topology is credited with numbers it has not proven.

## The matrix: 10 quantified dimensions

| # | Dimension | Active-passive (Mumbai active, Hyderabad hot standby) | Active-active (both serving) | Edge |
| --- | --- | --- | --- | --- |
| 1 | RTO, loss of Hyderabad | No customer impact; standby is rebuilt, RTO not applicable | About 1-2 min (detection + 60 s DNS drain) while Mumbai absorbs 100% | Active-passive |
| 2 | RTO, loss of Mumbai | About 3-5 min planning budget: detection 30-90 s, Aurora/Redis promotion under 1 min each once initiated, DNS drain and EKS scale-up overlapped | About 2-4 min planning budget: same promotion and fencing, no compute scale-up | Active-active, by roughly 1 min |
| 3 | RPO | Typical sub-second lag on Aurora, DynamoDB, Redis, MSK; budget edge 60 s = up to 72,000 transactions at 1,200 TPS peak | Same links and same lag, in both directions; same 60 s budget edge | Tie |
| 4 | Cost (annual) | Hot tier 1.6-1.8x base = about 12.8-14.4 crore INR; midpoint about 13.6 crore INR | Active-active tier 1.8-2.2x base = about 14.4-17.6 crore INR; midpoint about 16.0 crore INR | Active-passive, by about 2.4 crore INR a year at midpoints |
| 5 | Complexity | One writer, one serving region, one promotion path; failure semantics are sequential | Two serving regions, version skew on every deploy, bidirectional lag, conflict and ordering rules, asymmetric region losses | Active-passive |
| 6 | Data consistency | Single writer for every store; no write conflicts; idempotency window only during failover retries | Aurora/Redis still single-writer; DynamoDB last-writer-wins with about 1 s propagation window in normal operation; no global ordering | Active-passive |
| 7 | Latency impact | Zero in normal operation: replication is async and off the request path; P99 stays 180 ms, full 120 ms headroom unused | Hyderabad-served writes pay one 15-25 ms Mumbai round trip if batched to a single forwarded Aurora transaction, leaving 95-105 ms; chatty write patterns can spend the whole budget | Active-passive |
| 8 | Operational burden | 8 platform engineers run one production region plus a monitored standby; quarterly full-failover drills prove the standby | Same 8 engineers run two production regions: dual paging, dual capacity, one-region-at-a-time deploys, bidirectional lag alarms | Active-passive |
| 9 | Regulatory approval | One writer and one serving region is the simplest story for RBI, PCI DSS v4.0 and NPCI review; Hyderabad evidence is drill records | Both regions in India, so residency is equally clean, but dual-serving CDE, conflict handling and partition behaviour need more evidence; NPCI/partner acceptance of Hyderabad-originated traffic is needed in normal operation, not only in failover | Active-passive, narrowly |
| 10 | Availability headroom | Meets 99.99% if failover is drilled: one 5 min event spends about 10% of the 52.6 min annual budget | Meets 99.99% with more margin per event: one Mumbai loss at about 3 min spends about 6% of the budget, Hyderabad loss about 2-4% | Active-active |

Two dimensions deserve a sentence each beyond the table. On consistency,
the decisive fact is not a preference but a service limit verified on
17 Dec 2026: Aurora Global Database and ElastiCache Global Datastore are
single-writer for Mumbai-Hyderabad, and DynamoDB multi-Region strong
consistency is not available for this pair (Hyderabad is not in its
supported list, it needs exactly three regions, and a witness region
would store replicated write data outside India). Active-active
therefore cannot offer multi-writer money state at any price today; what
it offers is active compute in front of a single-writer ledger. On cost,
both candidates exceed the board-approved 1.4x (about 11.2 crore INR)
in BCRB Challenge 8, so neither can be sold as "within approval"; the
question is which overage buys compliance with the mandate, and the
cost analysis must answer the 1.4x question with line items for the
recommended topology, including what can be trimmed (standby warmth,
replica sizes) and what cannot (payment-path replication,
pre-provisioned keys and connectivity).

## What active-active genuinely buys, priced

Active-active's advantages are real and should not be minimised to make
the recommendation easier. Compute failover stops depending on standby
scale-up, Hyderabad's readiness is proven by daily traffic instead of
drills, deploys and AZ maintenance gain a second region's headroom, and
a Hyderabad loss becomes a 1-2 minute traffic shift. Priced against the
mandate, though, the incremental purchase is narrow. Both topologies
meet RPO under 1 minute with the same replication links. Both meet RTO
under 5 minutes on planning budgets. Both meet 99.99% if operated with
drill discipline. What the extra roughly 2.4 crore INR a year at tier
midpoints (16.0 versus 13.6 crore INR) buys is about 1 minute of RTO
on a Mumbai loss, and insurance against standby scale-up being slower
than planned.

The downtime arithmetic does not close that gap. Saving 1 minute in a
regional event saves about 62,500 INR of revenue at average rates
(37.5 lakh INR per hour divided by 60), plus avoided SLA credits and
merchant churn, which the brief does not quantify and this document
does not invent. Even at ten Mumbai-loss events a year, far above any
plausible regional failure rate and already fatal to the 52.6-minute
budget under either topology, the direct revenue saving is about
6.25 lakh INR a year against about 2.4 crore INR of extra annual cost.
The honest justification for active-active would therefore have to be
strategic (growth headroom, merchant-facing latency, future multi-writer
services), not downtime economics at today's 3.2 million transactions a
day. At 3x volume (about 9.6 million transactions a day, peak roughly
3,600 TPS if the shape holds, a labelled extrapolation) the same
calculation should be re-run, because revenue per minute triples while
the cost gap grows more slowly.

The risk side points the same way for this team at this size. The
failure modes active-active adds, last-writer-wins idempotency races in
normal operation, partition behaviour with both regions serving,
settlement runner fencing, version-skew deploys, are exactly the modes
that produce duplicate charges and double settlements when handled
badly, and they would be operated by 8 platform engineers who also owe
quarterly drills, dual-region patching and the rest of the platform.
Active-passive's added failure mode is narrower: a standby that is not
ready when needed, which drills and synthetic checks directly measure.
For a payment aggregator, preferring the topology whose worst day is a
slow failover over the one whose worst day is duplicated money is not
caution for its own sake; it matches where the regulatory and merchant
trust damage actually sits.

## Recommendation

**Adopt active-passive with a hot standby in Hyderabad now, built
active-active-ready, and re-decide active-active on stated triggers
rather than on enthusiasm.**

Concretely: Mumbai serves, Hyderabad runs the pre-deployed, pre-warmed
hot standby exactly as designed on Day 5, with Route 53 failover
routing, asynchronous replication on all five links, automated
promotion with human supervision, planned-only failback, and quarterly
full-failover drills whose timed tracks replace the planning budgets in
this matrix. Singapore stays compute-only and outside the data path
under both topologies. The design deliberately keeps the expensive-to-
retrofit parts of active-active in place from day one: DynamoDB Global
Tables with the write-once idempotency item design, idempotent MSK
consumers with globally unique event ids, deterministic settlement
batch identity with a single fenced runner, regional KMS keys, secrets,
WAF rules and partner-bank VPN paths in Hyderabad, and infrastructure
as code that can raise Hyderabad from hot standby to serving without a
rebuild. That is not a compromise topology with its own failure modes;
it is active-passive whose migration path to active-active has been
paid for where payment is cheap.

Re-decision triggers, any one of which reopens this matrix with fresh
numbers: sustained volume approaching 3x today's 3.2 million
transactions a day or peak approaching 3,600 TPS; drill evidence that
hot-standby scale-up cannot hold RTO under 5 minutes at peak even after
buying more pre-warmed capacity; DynamoDB multi-Region strong
consistency becoming available for Mumbai-Hyderabad without an offshore
witness, or Aurora gaining a true multi-writer mode for this pair,
either of which would change dimension 6 rather than merely its score;
platform team growth well beyond 8 engineers, changing dimension 8; or
a regulatory or merchant requirement for dual-serving that the brief
does not currently state. Until a trigger fires, the roughly
2.4 crore INR a year saved against active-active is better spent on the
things that decide whether either topology meets the mandate in
practice: drill cadence, replication-lag alarming, reconciliation
tooling, and the NPCI/partner-bank confirmation that Hyderabad-
originated traffic will be accepted, which both topologies need and
neither can engineer around alone.

This recommendation is consistent with the prior documents rather than a
reversal of them: the region rationale chose Hyderabad partly because
15-25 ms RTT keeps synchronous options open later, the active-passive
design explicitly took no topology decision, and the active-active
design's own first section states the single-writer limit that drives
dimensions 2, 6 and 7 here. If the BCRB prefers active-active for
strategic reasons, the Day 7 design is buildable as written; the board
should approve it knowing it costs about 14.4-17.6 crore INR a year,
still promotes Aurora and Redis on a Mumbai loss, and carries the
one-second idempotency window in normal operation. What the board
should not approve is active-active sold as multi-writer money state,
because on today's Mumbai-Hyderabad services that product does not
exist.
