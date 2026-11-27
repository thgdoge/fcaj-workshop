---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Understand the core architecture and object storage capabilities of Amazon Simple Storage Service (S3).
- Master foundational S3 concepts, including Buckets, Objects, Object Keys, Prefixes, and Regions.
- Learn best practices for provisioning S3 Buckets and governing access permissions.
- Explore data protection and security features such as JSON Bucket Policies, Block Public Access, and Versioning.
- Study S3 Lifecycle Management to automate storage tiering and optimize long-term storage costs.
- Gain hands-on experience creating, securing, and configuring S3 Buckets on AWS.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the core concepts of Amazon S3 and its role in cloud object storage.<br>- Understand fundamental S3 components including Buckets, Objects, Keys, and Regions.<br>- Compare Amazon S3 against other AWS storage offerings (such as EBS and EFS). | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Learn procedures for provisioning and administering S3 Buckets.<br>- Review essential configuration parameters when initializing a new Bucket.<br>- Practice uploading, downloading, and deleting Objects.<br>- Organize stored files logically using Object Keys and Prefixes. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Examine access control mechanisms available in Amazon S3.<br>- Analyze the JSON syntax and structure of S3 Bucket Policies.<br>- Understand S3 Block Public Access settings and account-level safeguards.<br>- Evaluate security risks associated with overly permissive public bucket configurations. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Study S3 Versioning and how it preserves multiple variants of an Object.<br>- Explore recovering overwritten or deleted files using version history.<br>- Understand how Delete Markers behave when removing versioned Objects.<br>- Practice enabling and testing Versioning on an S3 Bucket. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |
| 2 | - Study S3 Lifecycle Management and automated data retention rules.<br>- Examine how Objects transition across S3 storage classes over time.<br>- Understand expiration policies for automatically purging outdated data.<br>- Practice configuring Lifecycle Rules and auditing Bucket settings. | 05/10/2026 | 05/10/2026 | [Amazon S3 Workshop](https://000057.awsfcaj.com/) |

### Week 4 Achievements:

During the fourth week, I focused on **Amazon Simple Storage Service (S3)**, AWS's scalable object storage service. Working through the module clarified how S3 stores, organizes, and serves unstructured data reliably across cloud applications.

I began by mastering core S3 terminology—specifically **Buckets, Objects, Keys, and Regions**. Understanding that a Bucket acts as the top-level container while each Object represents an individual data unit uniquely addressed by its Object Key provided a clear mental model, alongside learning how selecting an appropriate AWS Region impacts latency and data governance.

Moving into practical administration, I created and configured S3 Buckets, practicing routine operations such as uploading, retrieving, and removing Objects. I also explored how **Object Keys and Prefixes** simulate folder hierarchies, making large datasets much easier to structure and query.

Security and access governance formed another major focus of the week. By examining **Bucket Policies**, their JSON rule syntax, and **Block Public Access** controls, I gained a clear appreciation for defense-in-depth at the storage layer and how strict access boundaries prevent accidental public data exposure.

To protect against unintended modifications or deletions, I studied **S3 Versioning**. Seeing how Versioning retains historical Object states—and how **Delete Markers** govern soft deletions—demonstrated a straightforward mechanism for rapid data recovery.

Finally, I explored **S3 Lifecycle Management** to automate data retention and cost optimization. Configuring Lifecycle Rules to transition aging Objects into lower-cost storage classes or expire temporary files automatically highlighted how storage policies keep long-term cloud expenses predictable.

By the end of Week 4, I had built a solid foundation in Amazon S3—spanning data organization, access control, version recovery, and lifecycle automation—providing essential skills for designing storage-backed architectures in subsequent weeks.