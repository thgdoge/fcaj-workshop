---
title = "Week 3: Building Cloud Networks with Amazon VPC"
date: 2026-09-28
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Understand the architecture and core networking capabilities of Amazon Virtual Private Cloud (VPC).
- Master essential VPC components, including CIDR blocks, Subnets, Route Tables, and Internet Gateways.
- Distinguish between Public Subnets and Private Subnets based on routing paths and external Internet access.
- Analyze network traffic filtering using stateful Security Groups and stateless Network ACLs (NACLs).
- Gain practical experience designing, deploying, and testing a foundational VPC network on AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Explore the fundamental purpose of Amazon Virtual Private Cloud (VPC).<br>- Study how VPC isolates cloud workloads within a logically dedicated virtual network.<br>- Learn CIDR notation and design non-overlapping IP address ranges for a VPC. | 28/09/2026 | 28/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| Tuesday | - Examine Subnets and methods for dividing a VPC CIDR block into smaller network segments.<br>- Compare the characteristics of Public Subnets and Private Subnets.<br>- Understand how placing Subnets across Availability Zones enhances fault tolerance. | 29/09/2026 | 29/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| Wednesday | - Study how Route Tables control packet routing across network tiers.<br>- Learn how Internet Gateways (IGWs) provide external Internet connectivity for a VPC.<br>- Map out the architectural links connecting Subnets, Route Tables, and Internet Gateways. | 30/09/2026 | 30/09/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| Thursday | - Compare network access controls enforced by Security Groups and Network ACLs (NACLs).<br>- Contrast their operational scope, state tracking (stateful vs. stateless), and rule evaluation order.<br>- Review best practices for defining Inbound and Outbound traffic rules. | 01/10/2026 | 01/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| Friday | - Build and deploy a custom VPC hands-on in AWS.<br>- Provision Public and Private Subnets distributed across appropriate Availability Zones.<br>- Attach an Internet Gateway and set up custom Route Tables.<br>- Configure Security Groups and Network ACLs.<br>- Validate routing behavior and end-to-end connectivity across VPC resources. | 02/10/2026 | 02/10/2026 | [Amazon VPC Workshop](https://000003.awsfcaj.com/) |

### Week 3 Achievements:

Throughout the third week, I focused on **Amazon Virtual Private Cloud (VPC)**, the core networking service for provisioning isolated virtual networks on AWS. Diving into VPC clarified how cloud workloads are logically grouped, segmented into tiers, and governed by controlled communication paths.

I began by learning how to allocate IP address ranges for a VPC using **Classless Inter-Domain Routing (CIDR)** notation. Grasping network prefixes and subnet masks enabled me to plan non-overlapping IP blocks—a critical step to avoid address conflicts when scaling or peering networks later.

Next, I studied **Subnets** and how a VPC address space is divided into smaller segments. Specifically, I learned to differentiate between **Public Subnets** and **Private Subnets** based on their routing entries and Internet reachability, while also examining how spreading Subnets across multiple **Availability Zones** improves fault tolerance and high availability.

Traffic routing was another key focus, centered on **Route Tables** and **Internet Gateways (IGWs)**. Understanding how Route Tables direct packet flow and how an Internet Gateway connects internal VPC resources to the public Internet brought together the full relationship among VPCs, Subnets, Route Tables, and IGWs.

On the network security front, I compared two complementary filtering layers: **Security Groups** and **Network ACLs (NACLs)**. Recognizing that Security Groups operate at the resource level with stateful connection tracking, while NACLs operate at the Subnet boundary with stateless rule evaluation, provided a clear framework for configuring accurate Inbound and Outbound rules.

Finally, I applied these concepts in a hands-on deployment by building a custom VPC on AWS—creating Public and Private Subnets, attaching an Internet Gateway, setting up Route Tables, and applying Security Groups and NACLs. Working through the live setup solidified my understanding of how each networking component interacts.

By the end of Week 3, I had built a solid foundation in AWS network architecture and traffic control, preparing me to deploy secure, well-structured, and scalable cloud workloads in the upcoming weeks.