# Data Flow Diagrams: Residency in Normal Operation and Failover

Companion to [compliance-matrix.md](compliance-matrix.md), Day 10
(26 Dec 2026). Each diagram shows where the six data categories
(Cardholder, Transaction, Merchant, Operational, Configuration,
Analytics) live and move. The residency rule throughout: regulated
data is stored and replicated only inside India (ap-south-1 Mumbai,
ap-south-2 Hyderabad); Singapore (ap-southeast-1) stores none of it
and is outside the failover path. Replication mechanisms and lag
thresholds are specified in the
[replication strategy](../03-data-replication/replication-strategy.md);
traffic steering in the
[DNS failover design](../04-dns-failover/dns-failover-design.md).

## 1. Normal operation: Mumbai serving, Hyderabad replicating

```mermaid
flowchart LR
    subgraph IN["India data-residency boundary"]
        subgraph MUM["ap-south-1 Mumbai (primary, writer)"]
            API1["payment-api + 11 services<br/>CDE: tokenisation, fraud,<br/>transaction-processor, audit"]
            AUR1[("Aurora PostgreSQL<br/>Cardholder (tokenised),<br/>Transaction, Merchant")]
            DDB1[("DynamoDB<br/>Transaction: sessions,<br/>idempotency keys")]
            RED1[("ElastiCache Redis<br/>Merchant config cache,<br/>rate-limit counters")]
            MSK1["MSK Kafka<br/>Transaction events,<br/>settlement, webhooks, audit"]
            S31[("S3<br/>Analytics, settlement files,<br/>backups")]
            OPS1["Operational: ELK, Prometheus,<br/>Jaeger, audit-logger"]
            CFG1["Configuration: IaC state,<br/>Secrets Manager (regional KMS)"]
        end
        subgraph HYD["ap-south-2 Hyderabad (hot standby)"]
            API2["12 services, pre-warmed<br/>CDE boundary replicated"]
            AUR2[("Aurora Global secondary<br/>read-only until promoted")]
            DDB2[("DynamoDB Global Tables<br/>replica")]
            RED2[("ElastiCache Global<br/>Datastore secondary")]
            MSK2["MSK replica topics<br/>+ consumer offsets"]
            S32[("S3 replica buckets<br/>CRR + RTC on settlement/<br/>backup buckets")]
            OPS2["Operational mirror<br/>audit trail survives<br/>region loss"]
            CFG2["Configuration pre-deployed<br/>secrets pre-provisioned,<br/>Hyderabad KMS keys"]
        end
        AUR1 -->|"Aurora Global, async, lag alarmed 5/15 s"| AUR2
        DDB1 -->|"Global Tables, async"| DDB2
        RED1 -->|"Global Datastore, async"| RED2
        MSK1 -->|"MSK Replicator, async"| MSK2
        S31 -->|"S3 CRR, 15-min class, off payment path"| S32
        OPS1 -->|"mirrored"| OPS2
        CFG1 -.->|"same IaC applied; secrets never copied"| CFG2
    end
    MERCH["45,000 merchants<br/>3.2M txn/day, peak 1,200 TPS"] -->|"api.paysecure.in<br/>Route 53 PRIMARY"| API1
    API1 --- AUR1 & DDB1 & RED1 & MSK1 & S31
    SG["ap-southeast-1 Singapore<br/>tertiary compute-only<br/>stores NO regulated data"]
    IN -.->|"no replication, no DNS record,<br/>future anonymised analytics only<br/>under separate approval"| SG
```

Reading notes: every arrow that carries regulated data starts and
ends inside the India boundary. Configuration is the one category
that does not replicate as data: the same infrastructure as code is
applied in Hyderabad and secrets are pre-provisioned per region, so
nothing sensitive is copied during an incident. Analytics and
backups move on S3 Cross-Region Replication, a 15-minute-class
mechanism that is honestly outside the 60-second RPO; settlement
files are regenerable from Aurora state.

## 2. Failover: Hyderabad promoted, still inside India

```mermaid
sequenceDiagram
    participant M as Merchants
    participant R53 as Route 53
    participant MUM as Mumbai ap-south-1
    participant HYD as Hyderabad ap-south-2
    participant AUD as Audit trail (Hyderabad copy)

    MUM--xR53: health checks fail (detection 30-60 s)
    R53->>M: api.paysecure.in answers flip to SECONDARY
    Note over HYD: fencing checks first:<br/>no dual writer, epoch increments
    HYD->>HYD: promote Aurora secondary to writer<br/>(Cardholder, Transaction, Merchant)
    HYD->>HYD: promote Redis, resume MSK consumers<br/>idempotency via DynamoDB replica + Aurora constraint
    M->>HYD: retries with same idempotency key<br/>P99 target 180 ms, NPCI ceiling 300 ms
    HYD-->>M: payments processing in Hyderabad
    HYD->>AUD: failover events, promotion actor + time,<br/>lag snapshot recorded for auditor
    Note over M,HYD: no step touches Singapore;<br/>residency proof = IaC regions + replication<br/>config + DNS records + this audit trail
```

The compliance point of the sequence is what is absent: no data
export, no offshore processing, no key material crossing a border.
Hyderabad keys decrypt Hyderabad copies; the audit trail describing
the failover already exists in Hyderabad because operational data
was mirrored before it was needed.

## 3. Category paths at a glance

| Category | Normal path | Failover path | Leaves India? |
| --- | --- | --- | --- |
| Cardholder | Tokenised in Aurora Mumbai, replicated to Hyderabad secondary, CDE-segmented both regions | Hyderabad Aurora promoted; CDE boundary already present | Never |
| Transaction | Aurora + DynamoDB + MSK in Mumbai, all three replicated async to Hyderabad | Promotion + consumer resume; idempotency keys prevent duplicate charges on retry | Never |
| Merchant | Aurora configs, Redis cache, replicated to Hyderabad | Redis promoted, configs already present | Never |
| Operational | Logs, metrics, traces, audit in Mumbai, mirrored to Hyderabad | Hyderabad copy becomes the record; audit trail survives | Not until redaction design exists and is tested |
| Configuration | IaC + regional Secrets Manager in Mumbai | Pre-deployed config and pre-provisioned secrets in Hyderabad; nothing copied mid-incident | Non-sensitive config only; no secrets |
| Analytics | S3 reports/exports in Mumbai, CRR to Hyderabad | Hyderabad buckets serve; settlement files regenerable from Aurora | Future anonymised extracts only, separate approval |

## 4. Failback

Failback is a planned switchover, never automatic: replication is
re-established Hyderabad to Mumbai, lag reaches zero, and traffic
returns in a low-traffic window on the planned (RPO 0) path. Data
residency is unchanged throughout, because both directions of
replication stay inside India. Deletion and retention, when the open
questions in the compliance matrix are answered, must cover both
regions and backups in both regions; a delete that only reaches
Mumbai is not a delete.
