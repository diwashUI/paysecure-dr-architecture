# Failover Timing Analysis: Detection, Decision, Propagation vs RTO

Companion to [dns-failover-design.md](dns-failover-design.md), Day 10
(26 Dec 2026). This document answers BCRB Challenge 2, the timing
challenge: prove the real-world RTO. The honest structure of the
answer is a budget with named assumptions now, and drill measurements
replacing the budget later. A table is not proof; it is the claim the
quarterly full-failover drills exist to test. No AWS account is
provisioned for this project, so nothing below has been measured yet,
and the document says so wherever a number appears.

## The budget

RTO target: under 5 minutes (300 seconds) from Mumbai region failure
to Hyderabad accepting and correctly processing payments, inside the
99.99% mandate (52.6 minutes of downtime a year; one 5-minute
failover spends roughly a tenth of the annual budget). RPO stays
under 1 minute via asynchronous replication lag, alarmed at 5 and
15 seconds per the
[replication strategy](../03-data-replication/replication-strategy.md);
DNS timing does not affect RPO, only how fast traffic arrives at the
promoted region.

Tracks run in parallel, not in series. The critical path is
detection, then promotion, then validation; DNS propagation, cache
drain, and compute scale-up run alongside.

| Track | Budget | Basis |
| --- | --- | --- |
| Detection: endpoint check fails 3x at 10 s intervals, checker locations agree, calculated check flips | 30-60 s | Configured interval and threshold in [health-check-config.yaml](health-check-config.yaml); consensus across checker locations adds the spread |
| Decision: automated failover sequence starts, on-call paged in parallel | Seconds, overlapped with detection | No human approval gate inside the 5 minutes; humans supervise and can abort a false failover |
| DNS propagation: Route 53 authoritative answers flip to Hyderabad | Up to ~60 s after detection, overlapped with promotion | Planning value; authoritative propagation is fast, the tail is resolver caching |
| Cache drain: compliant resolvers expire Mumbai answers | Up to 60 s TTL after the flip, overlapped | TTL strategy in the design doc; non-compliant caches and pooled connections form a tail carried by merchant retries with idempotency keys |
| Aurora secondary promotion | Under 60 s typical, overlapped with DNS tracks | Planning value from the active-passive design; sub-minute is a drill result to prove, not a promise |
| Redis secondary promotion | Under 60 s once initiated, overlapped | Explicit promotion step; no automatic cross-region failover exists |
| EKS standby scale toward 1,200 TPS peak | Overlapped, minutes | Pre-warmed nodes absorb average load (~250 TPS business hours) at once; HPA scales toward peak |
| MSK consumers resume in Hyderabad | Overlapped | Offset translation re-reads some records; idempotent consumers absorb duplicates |
| Validation: synthetic payment end to end, error-rate watch | Final minute, overlapped | Failover is not declared complete on infrastructure signals alone |

Critical-path arithmetic, worst planning case: detection 60 s +
promotion 60 s + validation 60 s, with DNS flip and cache drain
(60 s + 60 s) running inside the same window, gives roughly
180-240 s to Hyderabad processing payments for clients that
re-resolve promptly, inside the 300 s RTO with 60-120 s of margin.
Typical planning case (detection ~35 s, promotion ~40 s) lands near
2 minutes. These are budgets, and the margin is exactly what drills
measure.

## Diagram

```mermaid
sequenceDiagram
    participant M as Merchants (45,000)
    participant R53 as Route 53
    participant HC as Health checks
    participant MUM as Mumbai ap-south-1
    participant HYD as Hyderabad ap-south-2
    participant OPS as On-call (parallel)

    MUM--xHC: region failure, /health/ready stops answering
    Note over HC: 3 failures x 10 s interval<br/>detection budget 30-60 s
    HC->>R53: calculated check unhealthy
    R53-->>OPS: page (supervise, never a gate)
    par DNS track
        R53->>R53: authoritative answers flip to SECONDARY
        Note over M,R53: propagation up to ~60 s,<br/>cache drain up to 60 s TTL,<br/>tail via merchant retries
    and Promotion track
        OPS->>HYD: fencing checks, then promote Aurora + Redis
        Note over HYD: promotion budget under 60 s each,<br/>writes refused until promoted
        HYD->>HYD: MSK consumers resume, EKS scales to peak
    end
    M->>HYD: retries with same idempotency key
    HYD-->>M: payments processing, P99 target 180 ms
    Note over M,HYD: validation synthetic payment + error watch<br/>RTO under 300 s declared only on payment evidence
```

## Where the budget can break, stated plainly

1. **The cache tail is real.** Some resolvers clamp or ignore TTLs;
   some merchant clients pool connections for far longer than
   60 seconds. Those merchants recover when their connections fail
   and retries re-resolve, which can exceed 5 minutes for the worst
   clients. The RTO claim covers the platform; per-merchant recovery
   depends on the integration-guide requirements (short client DNS
   caching, fast-failing timeouts, idempotent retries), and the
   drill plan should measure at least one large merchant's real
   client if a partner agrees.
2. **Detection trades against false positives.** Three failures at
   10-second intervals is the chosen balance. Faster detection
   (threshold 1-2) would flip traffic on transients and spend the
   52.6-minute annual budget on non-incidents; slower detection
   eats the RTO margin. Drills, including false-positive drills,
   are how this threshold earns trust.
3. **Promotion times are planning values.** Aurora and Redis
   promotion under a minute each is the budget from the
   active-passive design, not a measurement. If drills show
   promotion consistently near or over budget, the honest responses
   are automation of the fencing sequence, pre-scaling Hyderabad
   further, or reporting the RTO risk to the BCRB, not quietly
   widening the table.
4. **Both-unhealthy returns PRIMARY.** If Hyderabad's check is also
   failing when Mumbai dies, Route 53 keeps returning Mumbai. The
   defence is the independent standby-decay alarm, tested in drills.
5. **Volume at the moment of failure matters.** At peak 1,200 TPS,
   one minute of detection delay queues or fails roughly 72,000
   transaction attempts; at average business-hours load (~250 TPS)
   roughly 15,000. Blocked volume runs at about 20.83 crore INR per
   hour, so each minute inside the RTO is worth roughly 35 lakh INR
   of volume. That is the arithmetic that justifies fast-interval
   checks and automation over a human decision gate.

## What would count as proof

Per BCRB Challenge 2, proof is a drill record, not this document:
quarterly full-failover drills timing each track above separately
(detection timestamp, answer-flip timestamp from DNS query logs,
promotion completion, first successful synthetic payment, error-rate
return to baseline), plus monthly component drills for the health
checks themselves. Until the first drill, every number here is a
budget to be tested; after it, this table is updated with measured
values and the variance explained. The annual drill plan (Day 14)
carries the schedule and success criteria.
