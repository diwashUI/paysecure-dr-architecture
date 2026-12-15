# ap-south-2 (Hyderabad) Service and Pricing Research Notes

Day 3 research, checked 15 Dec 2026. Purpose: confirm, do not assume,
that every service the DR design needs actually exists in ap-south-2
before Day 4 region rationale and Day 5-9 replication design build on
it. No AWS account is available; sources are public AWS documentation,
AWS announcements, and clearly labelled secondary sources. Where only a
secondary source was found, that is stated and the item stays on the
verify list for the cost-model day.

## Region basics

- ap-south-2 (Hyderabad) launched November 2022 with three Availability
  Zones; ap-south-1 (Mumbai) launched 2016, also three AZs. Hyderabad
  has a narrower service catalogue than Mumbai (one secondary source
  estimates roughly 144 of 203 tracked services in ap-south-2 as of
  12 Dec 2026, versus near-complete coverage in Mumbai), so per-service
  checks below are necessary, not decorative.
  Sources: AWS News Blog, Hyderabad region launch, 21 Nov 2022
  (https://aws.amazon.com/blogs/aws/now-open-the-30th-aws-region-asia-pacific-hyderabad-region-in-india/?utm_id=FAUN_VarBear348_Link_description);
  aws-region-table-parser data as of 2026-12-12
  (https://github.com/burib/aws-region-table-parser), accessed 15 Dec 2026.
- At launch, Hyderabad already included Aurora, DynamoDB, ElastiCache,
  EKS-adjacent container services (ECS/ECR), S3, KMS, Secrets Manager,
  CloudTrail, GuardDuty-adjacent security services, Route 53, VPC, and
  VPN (AWS launch post above). EKS is now listed in all 38 tracked
  regions including ap-south-2 (aws-region-table-parser, 12 Dec 2026).
- Brief figures used for latency planning until measured: Mumbai to
  Hyderabad 15-25 ms RTT, Mumbai to Singapore 50-80 ms RTT. These are
  brief assumptions, not measurements; no account exists to ping from.

## Per-component availability for the replication design

| Component needed | In ap-south-2? | Evidence (accessed 15 Dec 2026) |
| --- | --- | --- |
| Aurora PostgreSQL + Aurora Global Database secondary | Yes, per secondary sources | Aurora was in Hyderabad at launch (AWS launch post). Two secondary sources state Aurora Global Database works Mumbai to Hyderabad with the secondary in ap-south-2: Thynk Cloud DR comparison (https://thynkcloud.com/blog/aws-mumbai-vs-hyderabad-region-disaster-recovery.html) and PrecisionTech ap-south-2 listing (https://precisiontech.in/cloud/amazon-aws-cloud/aws-rds-databases/aws-rds-databases-in-westregion/). No official AWS region list for Global Database secondaries was found in this pass, so instance-class availability (db.r6g family in ap-south-2) stays on the verify list for pricing day. |
| DynamoDB + Global Tables replica | Yes | DynamoDB endpoint exists in ap-south-2 (AWS General Reference, https://docs.aws.amazon.com/general/latest/gr/ddb.html). Secondary sources state Global Tables work Mumbai to Hyderabad (Thynk Cloud, PrecisionTech, URLs above). DynamoDB billing docs list APS5 (ap-south-2) global tables usage codes (https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-understanding-billing.html). |
| ElastiCache Redis + Global Datastore secondary | Yes, official | AWS ElastiCache docs list Hyderabad among Global Datastore supported regions, primary replicating to up to two secondaries, on M5/M6g/M7g/M8g/R5/R6g/R7g/R8g/C7gn/C8gn families size large and above (https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Redis-Global-Datastores-Getting-Started.html). Design constraint: the Redis node family chosen must be on that list in both regions. |
| MSK + MSK Replicator | Yes, official, recent | MSK itself reached Hyderabad in April 2023 (https://aws.amazon.com/about-aws/whats-new/2023/04/amazon-msk-hyderabad-spain-zurich-regions/). MSK Replicator only reached Hyderabad on 18 Nov 2025 (https://aws.amazon.com/about-aws/whats-new/2025/11/amazon-msk-replicator-two-additional-regions/), so older guidance saying "use MirrorMaker 2" predates managed replication for this region pair. Both options stay in the Day 9 design; Replicator is now a real candidate, not an assumption. |
| S3 + Cross-Region Replication | Yes | S3 was in Hyderabad at launch (AWS launch post). CRR replicates across buckets in different regions; Replication Time Control replicates 99.99% of new objects within 15 minutes under SLA, which is slower than the RPO under 1 minute mandate for anything on the payment path (AWS S3 docs, http://docs.aws.amazon.com/AmazonS3/latest/dev/crr.html). An AWS Builder Center walkthrough configures bi-directional CRR Mumbai to Hyderabad (https://builder.aws.com/content/3Ftr9kRiztbsIFwujXd5lFLelCL/active-active-application-with-near-zero-rtorpo-using-mumbai-hyderabad-regions). |
| EKS, ALB, WAF, Transit Gateway, KMS, Secrets Manager, CloudTrail, GuardDuty, Route 53 | Yes | Launch list plus current regional catalogue (sources above). Route 53 is global; health checks and failover routing are not region-bound. KMS keys are regional, so Hyderabad needs its own keys pre-provisioned, matching the SPOF noted in the current-state doc. |

## Pricing notes (inputs for Day 11-14 cost model, not final figures)

- Cross-region data transfer between Mumbai and Hyderabad is charged;
  replication volume must be estimated early (Thynk Cloud, above).
  DynamoDB Global Tables are an exception: AWS does not charge
  cross-region transfer for global table replication itself, but every
  replica region bills replicated writes (DynamoDB billing docs, above).
- Replicated write pricing changed on 1 Nov 2024: on-demand replicated
  writes cut by up to 67%, provisioned replicated WCU by 33%, bringing
  replicated writes to the same unit price as normal writes in us-east-1
  examples ($0.625 per million rWRU on-demand, $0.00065 per rWCU-hour
  provisioned). These are us-east-1 figures from secondary summaries of
  the AWS price list, accessed 15 Dec 2026
  (https://tablux.app/guides/dynamodb-pricing,
  https://dynobase.dev/dynamodb-global-tables/); ap-south-1/ap-south-2
  rates must be pulled from the AWS pricing pages on cost day. This
  directly affects deliberate-error Candidate 2.
- ElastiCache Global Datastore bills data transfer out per GB
  (ElastiCache-Out-Bytes usage type exists for ap-south-2 as APS5);
  rate to confirm on cost day.
- Shield Advanced is $3,000 per month per payer account/organization
  with a 1-year commitment, plus data-transfer-out usage fees, per the
  AWS Shield pricing page accessed 15 Dec 2026
  (https://aws.amazon.com/shield/pricing/). One subscription covers the
  organization, so DR does not double it. This resolves deliberate-error
  Candidate 4: the brief figure is correct.

## Open verify list for later days

1. Aurora Global Database official secondary-region list and db.r6g
   instance availability/pricing in ap-south-2 (Day 8 replication,
   Day 11 pricing).
2. ap-south-1 and ap-south-2 unit prices for Aurora, DynamoDB rWCU,
   ElastiCache nodes plus Global Datastore transfer, MSK brokers plus
   Replicator, S3 CRR plus RTC, and inter-region transfer (Day 11).
3. Whether the exact Redis engine version in use supports Global
   Datastore in both regions on an allowed node family (Day 8).
4. MSK Replicator limits for 6-broker, 50,000 msg/s peak clusters and
   consumer offset translation behaviour (Day 9).
