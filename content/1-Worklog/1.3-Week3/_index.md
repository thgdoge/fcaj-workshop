---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Grasp the architecture and core networking capabilities of Amazon Virtual Private Cloud (VPC).
- Understand foundational VPC building blocks, including CIDR blocks, Subnets, Route Tables, and Internet Gateways.
- Differentiate between Public Subnets and Private Subnets based on routing behavior and external connectivity.
- Examine traffic filtering mechanisms using stateful Security Groups and stateless Network ACLs (NACLs).
- Gain hands-on experience designing, provisioning, and validating a foundational VPC network on AWS.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the core purpose of Amazon Virtual Private Cloud (VPC).<br>- Examine how VPC isolates cloud resources inside a logically dedicated virtual network.<br>- Understand CIDR notation and plan non-overlapping IP address blocks for a VPC. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Explore Subnets and strategies for segmenting a VPC CIDR range into smaller networks.<br>- Compare Public Subnets and Private Subnets.<br>- Understand how Availability Zone placement improves fault tolerance when creating Subnets. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Analyze how Route Tables direct packet flow across network segments.<br>- Study Internet Gateways (IGWs) and how they enable external Internet access for a VPC.<br>- Map out the relationships connecting Subnets, Route Tables, and Internet Gateways. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Compare network access controls enforced by Security Groups versus Network ACLs (NACLs).<br>- Contrast their scope, connection-tracking behavior (stateful vs. stateless), and rule evaluation logic.<br>- Learn best practices for configuring Inbound and Outbound traffic rules. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| 2 | - Provision a custom VPC hands-on in AWS.<br>- Create Public and Private Subnets distributed across appropriate Availability Zones.<br>- Attach an Internet Gateway and configure custom Route Tables.<br>- Set up Security Groups and Network ACLs.<br>- Verify routing configurations and end-to-end connectivity across VPC components. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |

### Week 3 Achievements:

During the third week, I focused on **Amazon Virtual Private Cloud (VPC)**, the core networking service used to provision isolated virtual networks on AWS. Studying VPC clarified how cloud resources are logically grouped, segmented into tiers, and governed by controlled communication paths.

I started by learning how to allocate IP address ranges for a VPC using **Classless Inter-Domain Routing (CIDR)** notation. Understanding network prefixes and subnet masks helped me plan non-overlapping IP blocks—an essential step for preventing address conflicts when scaling or connecting networks later on.

Next, I examined **Subnets** and how a VPC address space is partitioned into smaller segments. Specifically, I learned to distinguish between **Public Subnets** and **Private Subnets** based on their route entries and Internet accessibility, while also exploring how distributing Subnets across multiple **Availability Zones** strengthens fault tolerance and overall availability.

Traffic routing formed another major part of the week's study, centered on **Route Tables** and **Internet Gateways (IGWs)**. Seeing how Route Tables dictate packet paths and how an Internet Gateway bridges internal VPC resources with the public Internet tied together the architectural relationship among VPCs, Subnets, Route Tables, and IGWs.

On the security side, I compared two complementary traffic-filtering layers: **Security Groups** and **Network ACLs (NACLs)**. Understanding that Security Groups operate at the resource level with stateful connection tracking, whereas NACLs operate at the Subnet boundary with stateless rule evaluation, gave me a practical framework for writing accurate Inbound and Outbound rules.

Finally, I put these concepts into practice by building a custom VPC environment on AWS—provisioning Public and Private Subnets, attaching an Internet Gateway, configuring Route Tables, and applying Security Groups and NACLs. Working through the hands-on deployment reinforced how each networking component interacts in a live environment.

By the end of Week 3, I had established a solid foundation in AWS network architecture and traffic control, providing essential preparation for deploying secure, structured, and scalable cloud workloads in the coming weeks.