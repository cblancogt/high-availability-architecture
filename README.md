# High Availability Architecture - RTO/RPO & BCP

C1300S10

## Overview

Three universal High Availability strategies (data replication, clustering, and log shipping) analyzed as architecture decisions. Applied to SQL Server with STN (high-transactional system) as reference case.

## HA Architecture

High Availability (HA) is an architecture pattern that ensures system continuity when a component fails. It relies on redundant nodes, automatic failover, and quorum-based decision making.

![HA Architecture](docs/diagrams/01_ha_architecture.png)

The pattern is the same across engines: redundant nodes, replication, automatic failover, quorum. The implementation names change, the concept does not.

| Engine | Technology | Failover Mechanism | Quorum |
|---|---|---|---|
| **SQL Server** | Always On AG | Automatic via WSFC | Witness |
| **Oracle** | Data Guard | Fast-Start Failover | Observer |
| **MongoDB** | Replica Sets | Election process | Majority of voting members |

### Implementations

![Always On AG](docs/diagrams/Always%20On%20Availability%20Groups.png)

![Oracle Data Guard](docs/diagrams/Oracle%20Data%20Guard.png)

![MongoDB Replica Sets](docs/diagrams/MongoDB%20Replica%20Sets.png)

## RTO & RPO

Both metrics belong to **BCP (Business Continuity Planning)**. HA and DR are pieces of BCP.

**RTO** - Maximum acceptable downtime after a failure.

**RPO** - Maximum acceptable data loss measured in time.

![RTO vs RPO](docs/diagrams/RTO%20vs%20RPO.png)

## RTO/RPO Matrix

![RTO RPO Matrix](docs/diagrams/RTO%20-%20RPO%20-%20Matrix.png)

## Diagnostics - Lab Results (SQL Server 2022)

Lab executed on SRV-SQL01 (primary) and SRV-SQL02 (secondary) with Always On AG configured for STN_Lab database.

**AG State:** SYNCHRONOUS_COMMIT, AUTOMATIC failover, SYNCHRONIZED, HEALTHY on both replicas.

**Cluster:** C13_CLUSTER_LAB, NODE_MAJORITY, NORMAL_QUORUM.

**Database:** STN_Lab, 1152 MB total (512 MB data + 640 MB log), FULL recovery model.

**RPO validated:** 0 minutes (synchronous commit confirmed on both replicas).

**RTO validated:** Seconds (automatic failover, health_check_timeout = 30000ms, session_timeout = 10s). Must be confirmed with controlled failover test.

**Finding:** When secondary replica entered NOT SYNCHRONIZING / NOT_HEALTHY state, RPO = 0 was no longer guaranteed. RPO fell back to last backup interval. HA without monitoring is a false guarantee.

## Trade-Off Analysis

![Trade-Off AG](docs/diagrams/Trade%20Offs%20Always%20ON.png)

| Benefit | What you gain | Cost / Trade-Off | What you pay |
|---|---|---|---|
| High Availability | Automatic failover, RTO < 30 seconds | Higher Complexity | AG monitoring, failover testing, troubleshooting |
| Data Protection | RPO = 0 with synchronous commit | Licensing Cost | SQL Server Enterprise Edition required |
| Scalable Reads | Readable secondaries for reporting | Infrastructure Cost | Additional servers, storage, networking |
| Transparent Failover | Listener abstracts replica changes | Performance Impact | Synchronous replication adds write latency |
| Ecosystem Integration | Works with backups, monitoring, security | Network Dependency | Requires stable, low-latency network |

For high-transactional systems classified as Tier 1, the benefits of Always On AG outweigh the costs. The licensing and infrastructure investment is justified when the cost of a single extended outage exceeds the cost of the solution.

## Documentation

| Document | Description |
|---|---|
| [ADR - HA Decision](docs/C1300S10_adr.md) | Architecture Decision Record for STN HA strategy |
| [Diagnostics Script](scripts/C1300S10_ha_diagnostic.sql) | SQL Server HA diagnostic with RTO/RPO calculation |

## Related Resources

- [Always On Availability Groups - Microsoft Docs](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server)
- [Failover Cluster Instances - Microsoft Docs](https://learn.microsoft.com/en-us/sql/sql-server/failover-clusters/windows/always-on-failover-cluster-instances-sql-server)
- [Log Shipping - Microsoft Docs](https://learn.microsoft.com/en-us/sql/database-engine/log-shipping/about-log-shipping-sql-server)
- [NIST SP 800-34 - Contingency Planning Guide](https://csrc.nist.gov/publications/detail/sp/800-34/rev-1/final)

---

Carlos Roberto | C13
