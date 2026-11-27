---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Grasp the core purpose and security architecture of AWS Identity and Access Management (IAM).
- Configure and administer IAM Users, Groups, Roles, and Policies effectively.
- Understand and apply the Principle of Least Privilege across cloud resources.
- Strengthen AWS account protection using Multi-Factor Authentication (MFA) and proper Access Key hygiene.
- Gain hands-on experience creating identities, organizing groups, and assigning granular permissions in AWS IAM.

### Tasks to be completed this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 2 | - Study the core concepts of AWS Identity and Access Management (IAM).<br>- Examine how IAM governs authentication and fine-grained authorization across AWS resources.<br>- Distinguish between IAM Users, Groups, Roles, and Policies. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Learn procedures for provisioning and administering IAM Users.<br>- Practice creating IAM Users and configuring console login credentials.<br>- Explore grouping strategies using IAM Groups.<br>- Practice assigning users to groups and verifying inherited permissions. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Study IAM Policies and their JSON document syntax.<br>- Break down policy elements including `Effect`, `Action`, `Resource`, and `Condition`.<br>- Practice attaching policies to IAM Users and IAM Groups.<br>- Compare AWS managed policies with customer managed policies. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Examine IAM Roles and how they differ from standard IAM Users.<br>- Explore delegating temporary cross-service permissions via IAM Roles.<br>- Study the Principle of Least Privilege and its security impact. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/) |
| 2 | - Study Multi-Factor Authentication (MFA) and its role in hardening AWS accounts.<br>- Evaluate Access Key lifecycle management and the security risks of static, long-term credentials.<br>- Review IAM security best practices and audit configured permissions. | 21/09/2026 | 21/09/2026 | [AWS IAM Workshop](https://000002.awsfcaj.com/)<br>[AWS MFA Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |

### Week 2 Achievements:

During the second week, I focused on **AWS Identity and Access Management (IAM)**—the foundational service responsible for governing identities and controlling access across an AWS environment.

I began by examining how IAM structures authentication and authorization, clarifying the distinct roles of **IAM Users, Groups, Roles, and Policies**. Understanding how these four building blocks interact gave me a clear framework for designing structured access control across cloud workloads.

Moving into hands-on exercises, I created IAM Users and organized them into IAM Groups. Managing permissions at the group level rather than attaching policies to individual accounts streamlines administration and reduces configuration drift. I then practiced defining allowed and denied operations on specific AWS resources through IAM Policies.

To write and evaluate permissions accurately, I analyzed the JSON structure of IAM Policies, focusing on the **`Effect`**, **`Action`**, **`Resource`**, and **`Condition`** elements. Comparing **AWS managed policies** against **customer managed policies** also highlighted when to use pre-built templates versus tailored rules for stricter control.

Another key focus of the week was **IAM Roles** and the **Principle of Least Privilege**. Rather than granting overly broad permissions that expand the attack surface, access should be scoped strictly to what a workload requires. Using IAM Roles enables AWS services to assume temporary credentials securely without embedding static user keys.

Finally, I reviewed account-hardening practices centered on **Multi-Factor Authentication (MFA)** and **Access Key** management—reinforcing the importance of protecting root and user sign-ins, avoiding unnecessary long-term keys, and auditing permissions regularly.

By the end of Week 2, I had built a solid command of identity governance and access control on AWS, providing essential security grounding for deploying cloud architectures in subsequent weeks.