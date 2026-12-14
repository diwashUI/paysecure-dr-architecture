# Current-State Diagram: Reading Notes

Day 2 draft, 14 Dec 2026. Diagram:
[architecture-diagram.png](architecture-diagram.png), editable source
[architecture-diagram.drawio](architecture-diagram.drawio). The full
800+ word current-state analysis (interactions, data flows, failure
domains, SPOFs, FMEA) lands in `current-architecture.md` on Day 3; these
notes only explain how to read the picture.

## How to read it

- Top to bottom is the request path: merchants and the NPCI/UPI switch
  enter over HTTPS through WAF and the ALB; corporate and partner-bank
  traffic arrives privately over VPN through the Transit Gateway.
- The big red dashed box is the whole platform today: one region,
  ap-south-1 (Mumbai). Everything inside it shares that region's fate.
- The three green strips are the Availability Zones (ap-south-1a/b/c)
  with private subnets and 8 EKS worker nodes each (24 nodes, ~180 pods
  total). Pods are spread across AZs, so the service grid below is
  logical, not a per-AZ placement map.
- The red dashed box inside EKS is the PCI DSS Cardholder Data
  Environment: payment-api, transaction-processor, tokenisation-service
  and fraud-detection. Aurora below it is also inside the CDE because it
  holds tokenised card data. The other eight services sit outside.
- Arrows are labelled with the protocol on that hop: HTTPS at the edge,
  gRPC with Istio mTLS between CDE services, Kafka produce/consume for
  events, SQL/TLS to Aurora, RESP to Redis. Only the load-bearing flows
  are drawn; drawing every service-to-service call would hide the shape.
- The footer states the failure-domain conclusion the DR design has to
  fix: an AZ can fail and the platform survives, but the region is a
  single failure domain with no automated failover, which is why uptime
  is 99.92% today against the 99.99% mandate.

## Figures used (brief simulation data, used consistently everywhere)

3.2M transactions/day, 500 crore INR/day, 45,000 merchants, peak
1,200 TPS, P99 latency 180 ms, NPCI UPI ceiling 300 ms, uptime 99.92%
(~7 h downtime/year), MSK ~50,000 msg/s peak with 7-day retention,
DynamoDB 10,000 RCU / 5,000 WCU, ~2,400 metrics and 350 alerts.
