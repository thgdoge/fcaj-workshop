---
title = "Week 2: Identity and Access Management with AWS IAM"
date: 2026-09-21
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Understand the core functions and security model of AWS Identity and Access Management (IAM).
- Build proficiency in provisioning and managing IAM Users, Groups, Roles, and Policies.
- Enforce the Principle of Least Privilege to minimize unnecessary permissions across cloud workloads.
- Harden AWS account security through Multi-Factor Authentication (MFA) and proper Access Key management.
- Gain practical experience creating identities, structuring groups, and assigning granular access controls in AWS IAM.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | - Explore the fundamentals of AWS Identity and Access Management (IAM).<br>- Analyze how IAM handles authentication and granular authorization across AWS services.<br>- Differentiate between IAM Users, Groups, Roles, and Policies. | 21/09/2026 | 21/09/2026 | https://000002.awsfcaj.com/ |
| Tuesday | - Review workflows for creating and administering IAM Users.<br>- Practice provisioning IAM Users and setting up console access credentials.<br>- Study group-based permission management using IAM Groups.<br>- Practice adding users to groups and validating inherited permissions. | 22/09/2026 | 22/09/2026 | https://000002.awsfcaj.com/ |
| Wednesday | - Dive into IAM Policies and their JSON document structure.<br>- Break down core policy components including `Effect`, `Action`, `Resource`, and `Condition`.<br>- Practice attaching policies to both IAM Users and IAM Groups.<br>- Contrast AWS managed policies with customer managed policies. | 23/09/2026 | 23/09/2026 | https://000002.awsfcaj.com/ |
| Thursday | - Study IAM Roles and how they differ from standard IAM Users.<br>- Explore delegating temporary, cross-service permissions via IAM Roles.<br>- Examine the Principle of Least Privilege and its role in reducing security risks. | 24/09/2026 | 24/09/2026 | https://000002.awsfcaj.com/ |
| Friday | - Explore Multi-Factor Authentication (MFA) and how it strengthens AWS account protection.<br>- Assess Access Key lifecycle management and the risks associated with static, long-term credentials.<br>- Review IAM security best practices and audit existing permissions. | 25/09/2026 | 25/09/2026 | https://000002.awsfcaj.com/<br>[AWS MFA Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) |

### Week 2 Achievements:

Throughout the second week, I concentrated on **AWS Identity and Access Management (IAM)**—the core service for governing identities and enforcing access control across AWS environments.

I started by exploring how IAM separates authentication from authorization, gaining a clear understanding of **IAM Users, Groups, Roles, and Policies**. Seeing how these four components work together provided a practical blueprint for organizing access control at scale.

In the hands-on labs, I provisioned IAM Users and grouped them into IAM Groups. Assigning permissions at the group level rather than to individual accounts simplifies ongoing administration and helps prevent configuration inconsistencies. From there, I practiced defining explicit allow and deny rules for specific AWS resources using IAM Policies.

To author and review permissions effectively, I studied the JSON syntax of IAM Policies, paying close attention to **`Effect`**, **`Action`**, **`Resource`**, and **`Condition`**. Comparing **AWS managed policies** with **customer managed policies** also clarified when to rely on pre-configured templates versus crafting custom policies for tighter security.

Another major highlight was working with **IAM Roles** and applying the **Principle of Least Privilege**. Instead of assigning broad permissions that widen the attack surface, access should be restricted strictly to what a task requires. Leveraging IAM Roles allows AWS services to assume temporary credentials securely without hardcoding static user keys.

Lastly, I reviewed account-hardening measures focused on **Multi-Factor Authentication (MFA)** and **Access Key** hygiene—reinforcing the need to secure root and user logins, avoid unnecessary long-term keys, and regularly audit access permissions.

By the close of Week 2, I had developed a solid foundation in AWS identity governance and access management, equipping me with essential security practices for building cloud architectures in the weeks ahead.