+++
title = "Week 8: Building Automated CI/CD Pipelines on AWS"
date = 2026-11-02
weight = 8
chapter = false
pre = "<b> 1.8. </b>"
+++

# Week 8: Building Automated CI/CD Pipelines on AWS

## 1. Work Objectives

- **CI/CD Core Concepts:** Grasp the principles of Continuous Integration, Continuous Delivery, and Continuous Deployment, and how they streamline software release cycles.
- **AWS Developer Tools Suite:** Understand the specific roles of AWS CodeCommit, CodeBuild, CodeDeploy, and CodePipeline in automating application delivery.
- **End-to-End Integration:** Learn how individual AWS services connect into a unified, automated release workflow targeting Amazon EC2.
- **Hands-on Validation:** Build, execute, and troubleshoot a functional CI/CD pipeline following the workshop guide.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Explore foundational CI/CD principles and contrast Continuous Integration, Continuous Delivery, and Continuous Deployment. | 02/11/2026 | 02/11/2026 |
| 2 | Study AWS CodeCommit and its role in source code hosting, version tracking, and repository management. | 03/11/2026 | 03/11/2026 |
| 3 | Examine AWS CodeBuild, managed build environments, and how build phases are configured via `buildspec.yml`. | 04/11/2026 | 04/11/2026 |
| 4 | Analyze AWS CodeDeploy and its automated deployment workflow for rolling out updates to Amazon EC2 instances. | 04/11/2026 | 04/11/2026 |
| 5 | Study AWS CodePipeline and how it orchestrates Source, Build, and Deploy stages into an automated delivery workflow. | 05/11/2026 | 05/11/2026 |
| 6 | Follow the lab guide to construct a CI/CD pipeline deploying an application to EC2, monitoring execution and verifying results. | 05/11/2026 | 05/11/2026 |
| 7 | Practice tracking pipeline execution states, inspecting stage logs, and diagnosing root causes when a stage fails. | 06/11/2026 | 06/11/2026 |

## 3. Achievements

- **Automated Delivery Foundations:** Built a clear understanding of CI/CD objectives and how automating build, test, and deployment steps minimizes manual release errors.
- **AWS CI/CD Tooling Roles:** Clarified the distinct responsibilities of **AWS CodeCommit** for version control, **AWS CodeBuild** for compiling and packaging artifacts, and **AWS CodeDeploy** for automating application rollouts.
- **Centralized Orchestration:** Understood how **AWS CodePipeline** acts as the central coordinator connecting Source, Build, and Deploy transitions seamlessly.
- **EC2 Pipeline Architecture:** Mapped out the end-to-end integration linking CodeCommit, CodeBuild, CodeDeploy, and CodePipeline when deploying workloads onto Amazon EC2.
- **Monitoring & Troubleshooting:** Gained practical experience tracking live pipeline runs, inspecting stage outputs, and reading failure logs to pinpoint and resolve broken deployments.
- **Cloud DevOps Readiness:** Strengthened foundational knowledge of automated software delivery workflows on AWS.

## 4. References

- https://000023.awsfcaj.com/
- https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html
- https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html
- https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html