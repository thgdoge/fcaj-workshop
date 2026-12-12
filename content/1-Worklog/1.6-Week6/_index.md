---
title = "Week 6: High Availability and Elasticity with ELB and EC2 Auto Scaling"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- **Traffic Distribution:** Understand how Elastic Load Balancing (ELB) spreads incoming workloads across backend targets and compare ALB, NLB, and GWLB.
- **Layer 7 Routing & Health:** Master Application Load Balancer (ALB) components—Listeners, Listener Rules, Target Groups, and Health Checks.
- **Dynamic Capacity:** Learn how EC2 Auto Scaling adjusts compute resources automatically using Launch Templates and Scaling Policies.
- **Hands-on Architecture:** Deploy and validate a resilient, scalable EC2 environment integrating ALB with an Auto Scaling Group.

### Weekly Task Schedule:

| Day | Focus Area & Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | **ELB Fundamentals & Types:**<br>- Explore how Elastic Load Balancing distributes incoming traffic across multiple backend targets.<br>- Survey AWS Load Balancer offerings and their respective use cases.<br>- Compare Application Load Balancer (ALB), Network Load Balancer (NLB), and Gateway Load Balancer (GWLB). | 19/10/2026 | 19/10/2026 | https://000006.awsfcaj.com/ |
| Tuesday | **Application Load Balancer (ALB):**<br>- Study ALB architecture and Layer 7 HTTP/HTTPS request routing.<br>- Examine Listeners, Listener Rules, and Target Groups.<br>- Practice creating a Target Group and registering EC2 Instances as targets. | 20/10/2026 | 20/10/2026 | https://000006.awsfcaj.com/ |
| Wednesday | **Health Checks & Failover:**<br>- Study how periodic Target Group Health Checks monitor backend readiness.<br>- Review target health states and automated traffic isolation for unhealthy instances.<br>- Practice verifying Health Check statuses for registered EC2 Instances. | 21/10/2026 | 21/10/2026 | https://000006.awsfcaj.com/ |
| Thursday | **EC2 Auto Scaling & Launch Templates:**<br>- Understand Auto Scaling Group capacity boundaries (Minimum, Desired, and Maximum Capacity).<br>- Explore Launch Templates for standardizing EC2 instance provisioning.<br>- Map out how Auto Scaling Groups integrate with Elastic Load Balancers. | 22/10/2026 | 22/10/2026 | https://000006.awsfcaj.com/ |
| Friday | **Scaling Policies & Integration Lab:**<br>- Study metric-driven Scaling Policies, including Target Tracking Scaling and CloudWatch alarm thresholds.<br>- Integrate an Auto Scaling Group with an Application Load Balancer.<br>- Validate automated scale-out/scale-in behavior and traffic distribution under varying loads. | 23/10/2026 | 23/10/2026 | https://000006.awsfcaj.com/ |

### Key Takeaways & Achievements:

- **Load Balancer Selection:** Clarified how ALB, NLB, and GWLB operate at different OSI layers, making it easier to match the right load balancer to specific application protocols and performance needs.
- **Layer 7 Routing Mastery:** Gained hands-on clarity on how ALB evaluates HTTP/HTTPS traffic via Listeners and Listener Rules before forwarding requests to registered EC2 targets.
- **Automated Fault Tolerance:** Saw how Target Group Health Checks continuously probe backend instances and automatically isolate unhealthy nodes to prevent failed user requests.
- **Standardized Elasticity:** Learned how Launch Templates ensure consistent EC2 configurations while Auto Scaling Groups enforce Minimum, Desired, and Maximum capacity limits.
- **End-to-End Scalable Architecture:** Successfully integrated an Auto Scaling Group with an ALB using Target Tracking Scaling, confirming that new instances register automatically during traffic spikes and terminate cleanly when demand drops.

Overall, Week 6 built a strong practical grasp of designing load-balanced, elastically scalable architectures on AWS—key patterns for keeping cloud applications resilient and highly available.