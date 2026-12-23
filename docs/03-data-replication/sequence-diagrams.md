# Replication Sequence Diagrams

Day 9, 23 Dec 2026. Companion to
[replication-strategy.md](replication-strategy.md): that document
decides, this one draws. Figures are the brief's simulation data
throughout: 3.2 million transactions per day, peak 1,200 TPS,
P99 180 ms against the NPCI 300 ms ceiling (120 ms headroom),
Mumbai (ap-south-1) primary, Hyderabad (ap-south-2) secondary at
15-25 ms RTT (brief figure, unmeasured), RPO under 1 minute,
RTO under 5 minutes. Replication on every link is asynchronous
and off the request path, so no arrow below labelled
"replicates" adds latency to a merchant response.

The brief requires five flows (normal write, normal read,
failover write, failover read, reconciliation after failback)
and at least one diagram per component. Diagrams 1-5 are the
five flows; diagrams 6-8 are component close-ups for MSK, S3,
and DynamoDB, the three whose failover behaviour is least
obvious from the flows. Aurora and ElastiCache appear in
diagrams 1-5. A coverage table closes the document.

Conventions: solid arrows are synchronous request-path calls,
dashed arrows are asynchronous replication or events. "Mum" and
"Hyd" suffixes mark the region of each store. Lag figures are
typical values from the strategy document, not guarantees.

## 1. Normal write: a payment in Mumbai

The merchant response waits only for Mumbai-local work: the
DynamoDB conditional put, Redis checks, and the Aurora commit.
All four replication links run behind the response.

```mermaid
sequenceDiagram
    participant M as Merchant
    participant API as payment-api (Mum)
    participant DDB as DynamoDB (Mum)
    participant R as Redis (Mum)
    participant A as Aurora writer (Mum)
    participant K as MSK (Mum)
    participant H as Hyderabad replicas
    M->>API: POST payment with idempotency key
    API->>DDB: Conditional put IN_PROGRESS (attribute_not_exists)
    DDB-->>API: Created, this attempt owns execution
    API->>R: Merchant config lookup, rate-limit check and increment
    R-->>API: Config hit, within limits
    API->>A: Commit transaction (unique merchant plus key)
    A-->>API: Committed
    API->>DDB: Update item to COMPLETED with transaction ref
    API->>K: Publish transaction event, webhook event
    API-->>M: Success response (P99 180 ms, inside 300 ms ceiling)
    Note over A,H: Async, off request path, typical lag under 1 s
    A--)H: Aurora Global storage replication
    DDB--)H: Global Tables propagation, about 1 s
    R--)H: Global Datastore replication, under 1 s
    K--)H: MSK Replicator, records plus consumer offsets
```

If the conditional put finds an existing `COMPLETED` item, the
stored response is replayed and nothing executes twice; if it
finds `IN_PROGRESS`, the retry waits and re-reads rather than
executing in parallel (strategy section 4.3).

## 2. Normal read: transaction lookup and merchant config

Reads that decide money movement go to the Mumbai writer.
Reporting and portal reads may use Hyderabad's secondary and
accept sub-second staleness. Cache misses fall through to
Aurora, never to a guess.

```mermaid
sequenceDiagram
    participant M as Merchant portal
    participant API as payment-api (Mum)
    participant R as Redis (Mum)
    participant A as Aurora writer (Mum)
    participant AH as Aurora secondary (Hyd)
    M->>API: GET transaction status
    API->>R: Transaction lookup
    alt Cache hit, status terminal
        R-->>API: Cached status
        API-->>M: Status response
    else Cache miss or non-terminal status
        R-->>API: Miss
        API->>A: Read transaction from writer (read-your-write)
        A-->>API: Authoritative status
        API->>R: Populate lookup cache
        API-->>M: Status response
    end
    Note over M,AH: Reporting reads only, staleness under 1 s typical
    M->>AH: Daily settlement report query
    AH-->>M: Report data, stale by replication lag
```

## 3. Failover write: Mumbai lost, Hyderabad promoted

Fencing evidence comes before promotion (strategy section 8.3).
DynamoDB and S3 need no promotion; Aurora and Redis promotions
run in parallel and typically complete in under a minute each
once initiated, inside the RTO under 5 minutes budget with
detection and DNS.

```mermaid
sequenceDiagram
    participant HC as Health checks and Singapore witness
    participant IC as Incident commander
    participant DNS as Route 53
    participant AH as Aurora secondary (Hyd)
    participant RH as Redis secondary (Hyd)
    participant DDB as DynamoDB (Hyd)
    participant KH as MSK (Hyd)
    participant M as Merchant
    participant API as payment-api (Hyd)
    HC->>IC: Mumbai failing two independent signals
    HC->>IC: Singapore cannot reach Mumbai either (not a partition signature)
    IC->>IC: Snapshot replication lag, record epoch increment
    IC->>AH: Promote to writer
    IC->>RH: Promote to primary (parallel)
    IC->>DNS: Shift traffic to Hyderabad
    Note over AH,RH: Each promotion typically under 1 min once initiated
    M->>API: POST payment with idempotency key (retry or new)
    API->>DDB: Conditional put against local replica
    DDB-->>API: Created or existing COMPLETED replayed
    API->>RH: Config lookup, rate-limit (fail-open floor until warm)
    API->>AH: Commit transaction as new single writer
    AH-->>API: Committed
    API->>KH: Publish events, consumers resume idempotently
    API-->>M: Success response
```

The unreplicated tail, typically under 1 second of commits
(about 1,200 transactions at 1,200 TPS peak), is not in
Hyderabad's Aurora. It is resolved by reconciliation
(diagram 5), never by guessing merchant outcomes.

## 4. Failover read: reads while Hyderabad is primary

After promotion the routing rules mirror diagram 2 with regions
swapped. The cold-cache window is the main hazard: merchant
config misses fall through to Aurora, whose Hyderabad read
capacity is sized for that surge.

```mermaid
sequenceDiagram
    participant M as Merchant portal
    participant API as payment-api (Hyd)
    participant RH as Redis primary (Hyd)
    participant AH as Aurora writer (Hyd)
    participant DDB as DynamoDB (Hyd)
    M->>API: GET transaction status
    API->>RH: Transaction lookup
    alt Cache hit
        RH-->>API: Cached status
        API-->>M: Status response
    else Cache miss (cold-cache window)
        RH-->>API: Miss
        API->>AH: Read from writer, populate cache
        AH-->>API: Authoritative status
        API-->>M: Status response
    end
    M->>API: Retry earlier payment, same idempotency key
    API->>DDB: Read idempotency item
    alt Item COMPLETED replicated before Mumbai loss
        DDB-->>API: COMPLETED with transaction ref
        API-->>M: Stored response replayed, no re-execution
    else Item missing (inside about 1 s propagation window)
        DDB-->>API: Not found
        API->>AH: Check ledger unique constraint before executing
        AH-->>API: Existing transaction found or safe to execute
        API-->>M: Stored outcome or single execution
    end
```

## 5. Reconciliation after failback

Failback is a planned switchover in a low-traffic window.
Reverse replication and lag checks come first; the incident
closes only when the reconciliation report closes.

```mermaid
sequenceDiagram
    participant Ops as Platform team
    participant AH as Aurora writer (Hyd)
    participant AM as Aurora (Mum, rejoining)
    participant DDB as DynamoDB both regions
    participant K as MSK both clusters
    participant S3 as S3 buckets both regions
    participant Ext as NPCI and partner-bank records
    Ops->>AM: Rejoin as secondary, resynchronise from Hyderabad
    Ops->>K: Enable reverse replication, verify no loops
    Ops->>S3: Enable reverse CRR, delete markers still off
    Ops->>Ops: Verify all link lag at typical sub-second levels
    Ops->>Ext: Fetch records for the incident window
    Ops->>AH: Compare ledger, idempotency items, events vs external records
    Note over Ops,Ext: Classify tail: committed and replicated, committed not replicated, never committed
    Ops->>AH: Merchant-visible adjustments for breaks, named owners
    Ops->>Ops: Brief write pause, synchronise, epoch increment
    AH->>AM: Writer role returns to Mumbai (planned, RPO 0)
    Ops->>DDB: Confirm idempotency state consistent both regions
    Ops->>Ops: Close reconciliation report, then close incident
```

Divergent Mumbai commits from a partition, if any exist, are
extracted and resolved as adjustments in this flow. They are
never merged into the surviving ledger by replay (strategy
section 8.3).

## 6. Component close-up: MSK replication and consumer resume

Offset translation means Hyderabad consumers may re-read records
already processed in Mumbai. Idempotent consumers make re-reads
no-ops; settlement additionally runs under the single-runner
lease and fencing epoch.

```mermaid
sequenceDiagram
    participant P as Producers (Mum)
    participant KM as MSK (Mum)
    participant Rep as MSK Replicator
    participant KH as MSK (Hyd)
    participant C as Consumers (Hyd, standby)
    participant A as Aurora
    P->>KM: Transaction events, settlement triggers, audit (50,000 msg/s peak)
    KM--)Rep: Records, topic configs, ACLs, consumer offsets
    Rep--)KH: Replicated at new offsets, async
    Note over KM,KH: Mumbai lost, failover declared, epoch incremented
    C->>KH: Resume from translated consumer-group offsets
    KH-->>C: Records, including a re-read window
    C->>A: Apply settlement trigger (batch identity check)
    alt Batch already paid
        A-->>C: Already applied, no second payout
    else Batch not yet paid, lease and epoch valid
        A-->>C: Applied once
    end
    C->>C: Webhook and audit handlers deduplicate on event identity
```

## 7. Component close-up: S3 replication and settlement regeneration

S3 is a 15-minute-class mechanism even with Replication Time
Control and is not counted toward RPO under 1 minute. The
settlement file is regenerable from Aurora, which is what makes
that acceptable.

```mermaid
sequenceDiagram
    participant SE as settlement-engine (Mum)
    participant SM as S3 settlement bucket (Mum)
    participant SH as S3 replica bucket (Hyd)
    participant A as Aurora
    participant Ops as Platform team
    SE->>A: Finalise settlement batch state
    SE->>SM: Write settlement file (versioned, SSE-KMS)
    SM--)SH: CRR with RTC, 99.99 percent within 15 min
    Note over SM,SH: Delete markers do not replicate, replica deletes policy-denied
    Note over SE,Ops: Mumbai lost before newest file replicates
    Ops->>SH: Check for latest settlement file version
    alt File present in Hyderabad
        SH-->>Ops: Use replicated file after checksum check
    else File not yet replicated
        Ops->>A: Regenerate file from Hyderabad Aurora settlement state
        A-->>Ops: Regenerated file, reconciled against batches
    end
    Ops->>Ops: Nothing waits on S3 catch-up
```

## 8. Component close-up: DynamoDB idempotency race at failover

The roughly 1-second propagation window is the residual
duplicate-charge risk. Three layers stack against it: item
design, the Aurora unique constraint, and reconciliation.

```mermaid
sequenceDiagram
    participant M as Merchant
    participant APIM as payment-api (Mum)
    participant DDBM as DynamoDB (Mum)
    participant DDBH as DynamoDB (Hyd)
    participant APIH as payment-api (Hyd)
    participant AH as Aurora writer (Hyd)
    M->>APIM: POST payment, idempotency key K
    APIM->>DDBM: Conditional put K as IN_PROGRESS
    APIM->>APIM: Execute payment, commit in Mumbai Aurora
    Note over DDBM,DDBH: Mumbai lost inside the about 1 s propagation window
    M->>APIH: Retry payment, same key K, after DNS failover
    APIH->>DDBH: Conditional put K
    alt K already replicated
        DDBH-->>APIH: Exists, COMPLETED or IN_PROGRESS
        APIH-->>M: Stored response or retryable error, no re-execution
    else K not yet replicated
        DDBH-->>APIH: Created locally
        APIH->>AH: Execute guarded by ledger unique constraint
        alt Transaction already in surviving ledger
            AH-->>APIH: Constraint refuses second execution
            APIH-->>M: Original outcome returned
        else Transaction in unreplicated tail
            AH-->>APIH: Executes once in Hyderabad
            Note over APIH,AH: Possible duplicate vs Mumbai tail, caught as reconciliation break
        end
    end
```

## Coverage

| Component | Diagrams |
| --- | --- |
| Aurora PostgreSQL | 1, 2, 3, 4, 5, 6, 7, 8 |
| DynamoDB | 1, 3, 4, 5, 8 |
| ElastiCache Redis | 1, 2, 3, 4 |
| MSK Kafka | 1, 3, 5, 6 |
| S3 | 5, 7 |

Required flows: normal write (1), normal read (2), failover
write (3), failover read (4), reconciliation after failback
(5). Every component appears in at least one diagram, and the
three components with non-obvious failover behaviour (MSK, S3,
DynamoDB) have dedicated close-ups (6, 7, 8).
