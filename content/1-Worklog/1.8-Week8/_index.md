+++
title = "Week 8 Worklog"
date = 2026-11-02
weight = 8
chapter = false
pre = "<b> 1.8. </b>"
+++

# Week 8: Exploring CI/CD on AWS

## 1. Work Objectives

- Grasp the core principles of CI/CD (Continuous Integration, Continuous Delivery, and Continuous Deployment).
- Understand how CI/CD streamlines and automates software building, testing, and release cycles.
- Examine the suite of AWS developer tools supporting CI/CD, including CodeCommit, CodeBuild, CodeDeploy, and CodePipeline.
- Learn how to integrate individual AWS services into a cohesive, automated deployment pipeline.
- Complete the hands-on workshop guide and validate end-to-end pipeline execution.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Study core CI/CD concepts and distinguish among Continuous Integration, Continuous Delivery, and Continuous Deployment. | 02/11/2026 | 02/11/2026 |
| 2 | Examine AWS CodeCommit and its role in hosting, versioning, and managing project source code. | 02/11/2026 | 02/11/2026 |
| 3 | Study AWS CodeBuild, build environments, and how build phases are defined using `buildspec.yml`. | 02/11/2026 | 02/11/2026 |
| 4 | Analyze AWS CodeDeploy and its automated application deployment workflow targeting Amazon EC2 instances. | 02/11/2026 | 02/11/2026 |
| 5 | Explore AWS CodePipeline and how it orchestrates Source, Build, and Deploy stages into an automated workflow. | 02/11/2026 | 02/11/2026 |
| 6 | Follow the lab guide to construct a CI/CD pipeline deploying an application to EC2, monitoring execution and verifying results. | 02/11/2026 | 02/11/2026 |
| 7 | Practice tracking pipeline execution states, inspecting stage logs, and diagnosing root causes when a stage fails. | 02/11/2026 | 02/11/2026 |

## 3. Achievements

- Built a clear understanding of CI/CD objectives and how automating build, test, and release steps reduces manual deployment errors.
- Clarified the distinct responsibilities of **AWS CodeCommit** for source control, **AWS CodeBuild** for compiling and packaging artifacts, and **AWS CodeDeploy** for automating application rollouts.
- Understood how **AWS CodePipeline** acts as the central orchestrator coordinating transitions across pipeline stages.
- Mapped out the end-to-end integration connecting CodeCommit, CodeBuild, CodeDeploy, and CodePipeline when deploying workloads onto Amazon EC2.
- Gained practical experience monitoring pipeline runs, inspecting individual stage outputs, and reading failure logs to troubleshoot broken deployments.
- Strengthened foundational knowledge of automated cloud delivery workflows on AWS.

## 4. References

- [AWS Cloud Journey – CodePipeline Workshop for EC2 Deployment](https://000023.awsfcaj.com/)
- [AWS CodePipeline Documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS CodeBuild Documentation](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [AWS CodeDeploy Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)