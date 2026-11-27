---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- Understand the core principles and operational value of Infrastructure as Code (IaC).
- Explore how AWS CloudFormation automates the provisioning and lifecycle management of cloud infrastructure.
- Master the anatomy and primary sections of a CloudFormation Template.
- Gain proficiency in reading and writing YAML and JSON syntax to model AWS resources.
- Learn the end-to-end workflow for creating, updating, previewing, and deleting CloudFormation Stacks.
- Gain hands-on experience deploying and troubleshooting AWS resources using CloudFormation.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the core concepts of Infrastructure as Code (IaC).<br>- Analyze the operational benefits of defining infrastructure declaratively in code rather than configuring resources manually.<br>- Examine the role of AWS CloudFormation in automating AWS resource provisioning.<br>- Compare manual console deployments against repeatable IaC workflows. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Examine the standard layout of a CloudFormation Template.<br>- Study key template sections including `Parameters`, `Resources`, `Outputs`, and `Mappings`.<br>- Practice reading and structuring YAML and JSON syntax used in templates.<br>- Analyze how AWS resource types and properties are declared inside the `Resources` block. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Practice declaring interdependent AWS resources within a CloudFormation Template.<br>- Use intrinsic functions such as `Ref` and `Fn::GetAtt` to pass values and attributes between resources.<br>- Configure `Parameters` to make templates reusable across different input values.<br>- Define `Outputs` to surface important resource endpoints or identifiers once a Stack deploys. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Study the lifecycle of creating and administering CloudFormation Stacks.<br>- Interpret Stack status transitions during provisioning, updates, and rollbacks.<br>- Learn how to update existing infrastructure safely using revised templates.<br>- Use `Change Sets` to preview proposed modifications and assess impact before execution. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |
| 2 | - Author a functional CloudFormation Template in YAML.<br>- Provision target AWS resources automatically via CloudFormation.<br>- Practice launching Stacks, monitoring deployment events, and applying configuration updates.<br>- Validate deployed resources and review techniques for diagnosing Stack rollback errors.<br>- Clean up environments properly by deleting Stacks after completing lab exercises. | 26/10/2026 | 26/10/2026 | [AWS CloudFormation Workshop](https://000037.awsfcaj.com/) |

### Week 7 Achievements:

During the seventh week, I focused on **Infrastructure as Code (IaC)** and **AWS CloudFormation**, AWS's native service for modeling, provisioning, and managing cloud resources automatically through declarative templates.

I began by examining the core philosophy of Infrastructure as Code and why modern cloud teams rely on it. Rather than clicking through management consoles to configure each component manually, defining infrastructure in code ensures consistent deployments, simplifies version control, and allows entire environments to be replicated reliably whenever needed.

Moving into template design, I studied the anatomy of a **CloudFormation Template**, focusing on four essential sections: **`Parameters`**, **`Resources`**, **`Outputs`**, and **`Mappings`**. Understanding how `Resources` declares the underlying AWS infrastructure, how `Parameters` injects customizable inputs at runtime, and how `Outputs` exposes key values after deployment—while working comfortably in both **YAML** and **JSON**—provided a clear blueprint for authoring reusable templates.

Managing dependencies between cloud components formed another critical part of the week's study. By practicing with intrinsic functions such as **`Ref`** and **`Fn::GetAtt`**, I learned how to dynamically pass resource IDs and runtime attributes across declarations so CloudFormation can determine the proper creation order automatically.

Beyond writing templates, I explored operational lifecycle management through **CloudFormation Stacks**. Tracking Stack status transitions, applying template updates, and generating **Change Sets** to preview proposed additions, modifications, or deletions before executing them highlighted how IaC protects live environments from unintended disruptions.

Finally, I put these concepts into practice by authoring YAML templates to deploy AWS resources, monitoring Stack creation events, troubleshooting configuration errors, and tearing down Stacks cleanly upon completing the exercises.

By the end of Week 7, I had built a solid foundation in declarative infrastructure management with AWS CloudFormation—equipping me with repeatable, error-resistant deployment practices for complex cloud architectures in subsequent weeks.