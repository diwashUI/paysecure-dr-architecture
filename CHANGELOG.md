# Changelog

All notable progress on the PaySecure multi-region DR architecture, day by
day. Dates are December 2026.

## Day 2 - 14 Dec 2026

- Current-state architecture diagram draft in docs/01-current-state/
  (architecture-diagram.drawio + architecture-diagram.png, generated from
  one shared box/edge dataset so both stay consistent): all 12
  microservices, CDE boundary, EKS 24 nodes / ~180 pods across
  ap-south-1a/b/c private subnets, Aurora PostgreSQL 15.4 Multi-AZ
  (writer + 2 readers), DynamoDB, ElastiCache Redis, MSK 6 brokers, S3,
  ALB + WAF, Transit Gateway/VPN, PrivateLink endpoints,
  KMS/Secrets Manager/CloudTrail/GuardDuty, observability stack,
  HTTPS/gRPC/Kafka protocol labels, and failure-domain/SPOF annotations
  (single region, Aurora single writer, no cross-region replicas yet).
- Short diagram reading notes; the full current-architecture.md analysis
  is Day 3 work.

## Day 1 - 13 Dec 2026

- Repository structure created exactly as specified in the brief
  (docs/01 to docs/08, configs/, scripts/).
- README with mandate, targets, and deliverables index.
- Requirements analysis: mandate, simulation data table, current-state
  summary, deliverables checklist with minimum standards.
- Deliberate-error candidate list started from a full brief read-through;
  verification against AWS, RBI, PCI DSS, and NPCI sources scheduled Days 2-3.
