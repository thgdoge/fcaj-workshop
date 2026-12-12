---
title = "Week 5: Managed Relational Databases with Amazon RDS"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- **Managed Database Architecture:** Understand how Amazon RDS simplifies deploying, operating, and scaling relational databases on AWS.
- **Engine & Instance Configuration:** Explore supported database engines and master key provisioning parameters (Instance Classes, Storage, Multi-AZ).
- **Network Security:** Apply VPC isolation, DB Subnet Groups, and Security Group rules to safeguard database endpoints.
- **Backup & Recovery:** Leverage Automated Backups, Manual Snapshots, and Point-in-Time Recovery (PITR) to ensure data durability.

### Weekly Task Schedule:

| Day | Focus Area & Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | **RDS Fundamentals & Engines:**<br>- Explore the role of Amazon RDS in managing cloud relational databases.<br>- Review supported engines (MySQL, PostgreSQL, MariaDB, Microsoft SQL Server).<br>- Contrast managed RDS deployments against self-hosted databases on Amazon EC2. | 12/10/2026 | 12/10/2026 | https://000005.awsfcaj.com/ |
| Tuesday | **Instance Sizing & High Availability:**<br>- Examine DB Instance Classes, Storage Types, Allocated Storage, and Database Ports.<br>- Learn criteria for choosing an appropriate engine and version.<br>- Compare Single-AZ versus Multi-AZ deployment topologies. | 13/10/2026 | 13/10/2026 | https://000005.awsfcaj.com/ |
| Wednesday | **Networking & Access Control:**<br>- Map out how VPCs, DB Subnet Groups, and Security Groups govern database connectivity.<br>- Configure Inbound Rules to restrict access strictly to the Database Port.<br>- Test and verify client connectivity to the running instance. | 14/10/2026 | 14/10/2026 | https://000005.awsfcaj.com/ |
| Thursday | **Backup & Disaster Recovery:**<br>- Differentiate between Automated Backups, Manual Snapshots, and Point-in-Time Recovery (PITR).<br>- Understand how Backup Retention Periods define recovery windows.<br>- Assess how backup policies uphold data durability and business continuity. | 15/10/2026 | 15/10/2026 | https://000005.awsfcaj.com/ |
| Friday | **Hands-on Deployment & Cleanup:**<br>- Provision an RDS DB Instance with custom engine, class, storage, and network settings.<br>- Connect to the database and validate read/write operations.<br>- Practice modifying parameters, creating Manual Snapshots, and stopping/deleting test resources to prevent idle charges. | 16/10/2026 | 16/10/2026 | https://000005.awsfcaj.com/ |

### Key Takeaways & Achievements:

- **Reduced Operational Overhead:** Saw firsthand how Amazon RDS automates routine database administration—such as hardware provisioning, patching, and maintenance—making it far more efficient than self-managing engines on EC2.
- **High Availability Design:** Gained clarity on sizing DB Instances and how Multi-AZ synchronous standby replication delivers fault tolerance and automatic failover during infrastructure disruptions.
- **Database Network Hardening:** Reinforced best practices for placing RDS instances inside private subnets via DB Subnet Groups and restricting Inbound Security Group rules strictly to authorized application tiers.
- **Resilient Data Protection:** Understood how combining Automated Backups, configurable Retention Periods, Manual Snapshots, and PITR builds a dependable recovery strategy.
- **End-to-End Lab Execution:** Successfully deployed, queried, snapshotted, and cleaned up a live RDS instance, building practical cost-awareness alongside technical proficiency.

Overall, Week 5 established a solid foundation in provisioning, securing, and maintaining managed relational databases on AWS—preparing me to support data-driven cloud applications in upcoming modules.