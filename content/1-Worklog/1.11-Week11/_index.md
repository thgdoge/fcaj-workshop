+++
title = "Week 11: Containerizing and Orchestrating Workloads with Docker and Amazon ECS"
date = 2026-11-23
weight = 11
chapter = false
pre = "<b> 1.11. </b>"
+++

# Week 11: Containerizing and Orchestrating Workloads with Docker and Amazon ECS

## 1. Work Objectives

- **Containerization Principles:** Grasp how packaging applications with their dependencies ensures portable, consistent execution across environments.
- **Docker Workflow:** Master core Docker building blocks (Engine, Images, Containers, Dockerfiles) and the end-to-end build-and-run lifecycle.
- **Managed Image Registry:** Understand how Amazon Elastic Container Registry (ECR) stores, versions, and secures container images on AWS.
- **Container Orchestration:** Explore Amazon Elastic Container Service (ECS)—Clusters, Task Definitions, Tasks, and Services—and map out the full Docker-to-ECR-to-ECS deployment pipeline.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Explore the core principles of Containerization and compare container architecture against traditional Virtual Machines (VMs). | 23/11/2026 | 23/11/2026 |
| 2 | Study the Docker ecosystem and its foundational components, including Docker Engine, Docker Images, Containers, and Dockerfiles. | 24/11/2026 | 24/11/2026 |
| 3 | Practice authoring Dockerfiles, building custom Docker Images, launching Containers, and managing container lifecycles. | 24/11/2026 | 24/11/2026 |
| 4 | Examine Amazon ECR, private repositories, and best practices for storing, tagging, and securing container images on AWS. | 25/11/2026 | 25/11/2026 |
| 5 | Study Amazon ECS and its core orchestration constructs, including Clusters, Task Definitions, Tasks, and Services. | 26/11/2026 | 26/11/2026 |
| 6 | Map out the integration workflow between Docker and Amazon ECR to tag, push, and stage container images for ECS deployments. | 26/11/2026 | 26/11/2026 |
| 7 | Analyze the end-to-end deployment and operation of containerized workloads on Amazon ECS, including monitoring Task and Service health. | 27/11/2026 | 27/11/2026 |

## 3. Achievements

- **Portable Application Packaging:** Built a clear understanding of Containerization and how bundling code with its runtime dependencies prevents environment-specific discrepancies.
- **Containers vs. Virtual Machines:** Distinguished the architectural and resource-efficiency advantages of lightweight OS-level containers over full hypervisor-based Virtual Machines.
- **Docker Core Fluency:** Clarified how **Docker Engine**, **Docker Images**, **Containers**, and **Dockerfiles** interact across image creation, packaging, and runtime execution.
- **Hands-on Image Building:** Mastered writing Dockerfiles, compiling custom Docker Images, and running isolated containers locally.
- **Secure Registry Management:** Understood how **Amazon ECR** acts as a private, managed container registry integrated natively with AWS IAM and ECS.
- **Amazon ECS Orchestration:** Gained a solid grasp of **Amazon ECS** components—Clusters, Task Definitions, Tasks, and Services—and how they coordinate container scheduling and availability.
- **End-to-End Container Pipeline:** Connected the full delivery workflow from building a local Docker Image and pushing it to ECR to running it as a managed Service on ECS.
- **Runtime Health Monitoring:** Recognized the importance of tracking Task execution states and Service stability during ongoing container operations.

## 4. References

- https://000015.awsfcaj.com/
- https://000016.awsfcaj.com/
- https://docs.docker.com/
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html