---
title = "Week 7: Automating Cloud Infrastructure with AWS CloudFormation"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

- **Infrastructure as Code (IaC) Principles:** Grasp the operational advantages of declarative infrastructure modeling over manual console provisioning.
- **Template Architecture:** Master the structure of AWS CloudFormation templates—including `Parameters`, `Resources`, `Outputs`, and `Mappings`—in both YAML and JSON.
- **Resource Dependencies:** Use intrinsic functions (`Ref`, `Fn::GetAtt`) to pass dynamic attributes and manage creation order across interdependent resources.
- **Stack Lifecycle & Deployment:** Safely deploy, preview changes via Change Sets, troubleshoot rollbacks, and tear down CloudFormation Stacks hands-on.

### Weekly Task Schedule:

| Day | Focus Area & Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | **IaC & CloudFormation Fundamentals:**<br>- Explore the core philosophy of Infrastructure as Code (IaC).<br>- Compare declarative code-based provisioning against manual console setup.<br>- Examine how AWS CloudFormation automates resource lifecycle management. | 26/10/2026 | 26/10/2026 | https://000037.awsfcaj.com/ |
| Tuesday | **Template Anatomy & Syntax:**<br>- Analyze the standard layout of a CloudFormation template (`Parameters`, `Resources`, `Outputs`, `Mappings`).<br>- Practice reading and writing valid YAML and JSON template syntax.<br>- Study how AWS resource types and properties are declared inside the `Resources` section. | 27/10/2026 | 27/10/2026 | https://000037.awsfcaj.com/ |
| Wednesday | **Dependencies & Intrinsic Functions:**<br>- Model interdependent AWS resources within a single template.<br>- Apply intrinsic functions such as `Ref` and `Fn::GetAtt` to share IDs and attributes dynamically.<br>- Configure `Parameters` for template reusability and define `Outputs` to expose key endpoints. | 28/10/2026 | 28/10/2026 | https://000037.awsfcaj.com/ |
| Thursday | **Stack Operations & Change Sets:**<br>- Study the full lifecycle of CloudFormation Stacks and interpret status transitions.<br>- Practice updating existing infrastructure safely with revised templates.<br>- Generate and review `Change Sets` to preview modifications and assess impact before execution. | 29/10/2026 | 29/10/2026 | https://000037.awsfcaj.com/ |
| Friday | **End-to-End YAML Deployment Lab:**<br>- Author a functional CloudFormation template in YAML to provision target AWS resources.<br>- Launch the Stack, monitor deployment events, and apply configuration updates.<br>- Validate deployed resources, diagnose Stack rollback errors, and delete Stacks cleanly afterward. | 30/10/2026 | 30/10/2026 | https://000037.awsfcaj.com/ |

### Key Takeaways & Achievements:

- **Repeatable Infrastructure Modeling:** Understood why defining cloud environments as code eliminates manual configuration drift, streamlines version control, and ensures consistent deployments across environments.
- **Template Design Fluency:** Gained a clear command of `Parameters`, `Resources`, `Outputs`, and `Mappings` in both YAML and JSON, enabling the creation of modular, reusable templates.
- **Dynamic Cross-Resource Linking:** Mastered intrinsic functions (`Ref` and `Fn::GetAtt`) to pass runtime values between resources, allowing CloudFormation to orchestrate creation dependencies automatically.
- **Safe Stack Management:** Learned to monitor Stack state transitions and leverage Change Sets to preview additions, modifications, or deletions prior to updating live infrastructure.
- **Hands-on Provisioning & Cleanup:** Authored and deployed functional YAML templates, resolved stack rollback issues, and practiced proper resource teardown to prevent lingering cloud costs.

Overall, Week 7 built a solid foundation in declarative infrastructure management with AWS CloudFormation—equipping me with reliable, repeatable deployment workflows for multi-tier architectures in upcoming modules.