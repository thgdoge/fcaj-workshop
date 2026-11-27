---
title: "Week 6 Worklog"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Understand the core architecture and traffic-distribution role of Elastic Load Balancing (ELB).
- Compare AWS Load Balancer types, with a primary focus on Application Load Balancer (ALB).
- Master how Target Groups and Health Checks monitor backend instance availability.
- Understand dynamic capacity management through EC2 Auto Scaling.
- Configure Launch Templates and metric-driven Scaling Policies.
- Gain hands-on experience deploying a scalable EC2 architecture integrated with ALB and Auto Scaling.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the fundamentals of Elastic Load Balancing (ELB) and how it distributes incoming traffic across multiple backend targets.<br>- Survey the Load Balancer offerings available on AWS and examine their distinct use cases.<br>- Compare Application Load Balancer (ALB), Network Load Balancer (NLB), and Gateway Load Balancer (GWLB). | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Examine the architecture and request-routing workflow of Application Load Balancer (ALB).<br>- Study Listeners, Listener Rules, and Target Groups.<br>- Understand how ALB routes HTTP/HTTPS traffic to backend EC2 Instances.<br>- Practice configuring a Target Group and registering EC2 Instances as Targets. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Study Target Group Health Checks and how periodic probes evaluate backend readiness.<br>- Review target health states and failover behavior.<br>- Understand how Load Balancers isolate unhealthy instances to prevent failed client requests.<br>- Practice verifying the Health Check status of registered EC2 Instances. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Study the core concepts of EC2 Auto Scaling.<br>- Analyze Auto Scaling Group capacity settings, including Minimum Capacity, Desired Capacity, and Maximum Capacity.<br>- Explore Launch Templates and how they standardize EC2 instance provisioning.<br>- Map out the integration between Auto Scaling Groups and Elastic Load Balancers. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |
| 2 | - Examine Scaling Policies and the metrics that trigger scale-out and scale-in events.<br>- Study Target Tracking Scaling and CloudWatch alarm thresholds.<br>- Practice integrating an Auto Scaling Group with an Application Load Balancer.<br>- Validate automated instance scaling and traffic distribution under changing load conditions. | 19/10/2026 | 19/10/2026 | [AWS Auto Scaling & Load Balancing Workshop](https://000006.awsfcaj.com/) |

### Week 6 Achievements:

During the sixth week, I focused on **Elastic Load Balancing (ELB)** and **EC2 Auto Scaling**—two foundational AWS services for distributing network traffic evenly and dynamically adjusting compute capacity to match demand.

I began by studying how Elastic Load Balancing routes incoming client requests across multiple backend servers to prevent single points of failure. Comparing **Application Load Balancer (ALB)**, **Network Load Balancer (NLB)**, and **Gateway Load Balancer (GWLB)** clarified how each operates at different layers of the OSI model and serves distinct workload requirements.

Diving deeper into **Application Load Balancer (ALB)**, I examined how it handles Layer 7 HTTP/HTTPS traffic through **Listeners, Listener Rules, and Target Groups**. Practicing the creation of Target Groups and registering EC2 Instances demonstrated how incoming requests are evaluated and forwarded to appropriate backend targets.

Reliability at the routing layer led into **Target Group Health Checks**. Understanding how periodic health probes track target states—and how ALB automatically stops routing traffic to unhealthy instances until they recover—highlighted how load balancing directly improves application fault tolerance.

Alongside traffic distribution, I explored **EC2 Auto Scaling** and its capacity boundaries: **Minimum Capacity, Desired Capacity, and Maximum Capacity**. Studying **Launch Templates** also showed how standardized instance configurations (AMIs, instance types, key pairs, and security groups) enable consistent, automated instance launches whenever an Auto Scaling Group scales out.

Finally, I examined **Scaling Policies**, focusing on **Target Tracking Scaling**, to see how monitoring metrics automatically drive scale-out and scale-in actions. Integrating an Auto Scaling Group with an Application Load Balancer in hands-on exercises tied these concepts together, showing how new instances automatically register with the Target Group to absorb traffic spikes and terminate cleanly when demand subsides.

By the end of Week 6, I had built a solid understanding of how to architect load-balanced, elastically scalable environments on AWS—providing essential patterns for maintaining high availability across cloud workloads.