# High Availability Architecture - RTO/RPO & BCP

C1300S04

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

## RTO & RPO

Both metrics belong to **BCP (Business Continuity Planning)**. HA and DR are pieces of BCP.

**RTO** - Maximum acceptable downtime after a failure.

**RPO** - Maximum acceptable data loss measured in time.

---

Carlos Roberto | C13
