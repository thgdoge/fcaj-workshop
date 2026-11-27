---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Understand the core architecture and managed capabilities of Amazon Relational Database Service (RDS).
- Explore the relational database engines supported by Amazon RDS.
- Master the workflow for provisioning and configuring an RDS DB Instance.
- Learn network connectivity, access control, and security best practices for cloud databases.
- Examine automated backup, snapshot, and point-in-time recovery mechanisms.
- Gain hands-on experience deploying, connecting to, and managing a relational database on AWS.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the core purpose of Amazon Relational Database Service (RDS) in managing cloud relational databases.<br>- Survey supported Database Engines, including MySQL, PostgreSQL, MariaDB, and Microsoft SQL Server.<br>- Compare managed Amazon RDS deployments against self-hosting a database engine on Amazon EC2. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Analyze key configuration parameters of an RDS DB Instance.<br>- Examine DB Instance Classes, Storage Types, Allocated Storage, and Database Ports.<br>- Learn criteria for selecting an appropriate Database Engine and version.<br>- Contrast Single-AZ and Multi-AZ deployment topologies. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Study network connectivity patterns for an RDS DB Instance.<br>- Understand how VPCs, DB Subnet Groups, and Security Groups govern database access.<br>- Configure Inbound Rules to restrict traffic to the Database Port.<br>- Verify client and application connectivity to the running database. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Explore built-in backup and disaster recovery capabilities in Amazon RDS.<br>- Distinguish between Automated Backups, Manual Snapshots, and Point-in-Time Recovery (PITR).<br>- Understand how Backup Retention Period policies govern recovery windows.<br>- Evaluate the role of backups in preserving data durability and business continuity. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |
| 2 | - Provision an RDS DB Instance hands-on in AWS.<br>- Configure the Database Engine, Instance Class, Storage, and Connectivity parameters.<br>- Connect to the database instance and validate read/write operations.<br>- Practice modifying instance settings, taking Manual Snapshots, and managing instance states.<br>- Stop or delete test resources after completion to avoid unnecessary billing charges. | 12/10/2026 | 12/10/2026 | [Amazon RDS Workshop](https://000005.awsfcaj.com/) |

### Week 5 Achievements:

During the fifth week, I focused on **Amazon Relational Database Service (RDS)**, AWS's fully managed relational database service. Working through this module demonstrated how RDS offloads routine administrative overhead—such as infrastructure provisioning, engine patching, and automated maintenance—allowing teams to deploy and operate relational databases far more efficiently than self-managing database software on EC2 instances.

I started by surveying the database engines supported by RDS, including **MySQL, PostgreSQL, MariaDB, and Microsoft SQL Server**. Comparing managed RDS workflows against manual EC2 database installations clarified the operational trade-offs between administrative control and automated scalability.

Next, I examined the core configuration options of an **RDS DB Instance**, covering **Instance Classes, Storage Types, Allocated Storage, and Database Ports**. Studying the differences between **Single-AZ** and **Multi-AZ** deployments highlighted how synchronous standby replication in Multi-AZ architectures enhances fault tolerance and enables automatic failover during infrastructure disruptions.

Network isolation and access governance formed another key focus of the week. By mapping out how **VPCs, DB Subnet Groups, and Security Groups** interact, I reinforced the importance of placing databases in private subnets and tightly scoping **Inbound Rules** so only authorized application servers or clients can reach the Database Port.

To ensure data durability, I studied RDS backup and recovery mechanisms, specifically **Automated Backups, Manual Snapshots, and Point-in-Time Recovery (PITR)**. Understanding how **Backup Retention Period** settings define recoverable time windows provided a clear framework for designing resilient data protection strategies.

Finally, I applied these concepts by provisioning an RDS DB Instance, establishing client connectivity, testing database operations, creating a Manual Snapshot, and cleanly tearing down the resources afterward to prevent idle costs.

By the end of Week 5, I had built a solid foundation in deploying, securing, and maintaining managed relational databases on AWS—essential skills for supporting data-driven cloud applications in upcoming modules.