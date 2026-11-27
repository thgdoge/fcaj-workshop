+++
title = "Week 11 Worklog"
date = 2026-11-23
weight = 11
chapter = false
pre = "<b> 1.11. </b>"
+++

# Week 11: Exploring Containerization with Docker and AWS

## 1. Work Objectives

- Grasp the core principles of Containerization and the operational role of containers in modern application deployment.
- Master foundational Docker building blocks, including Images, Containers, Dockerfiles, and the Docker Engine.
- Learn the end-to-end workflow for building Docker Images and running containerized workloads.
- Examine Amazon Elastic Container Registry (ECR) for securely storing, versioning, and managing container images on AWS.
- Explore Amazon Elastic Container Service (ECS) and its core architectural components, including Clusters, Task Definitions, Tasks, and Services.
- Analyze the deployment pipeline for running containerized applications on AWS by integrating Docker, ECR, and ECS.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Study the fundamentals of Containerization and compare the architecture of Containers against traditional Virtual Machines (VMs). | 23/11/2026 | 23/11/2026 |
| 2 | Examine the Docker ecosystem and its core components, including Docker Engine, Docker Images, Containers, and Dockerfiles. | 23/11/2026 | 23/11/2026 |
| 3 | Learn how to author Dockerfiles, build Docker Images, launch Containers, and perform essential container lifecycle management. | 23/11/2026 | 23/11/2026 |
| 4 | Explore Amazon ECR, private repositories, and best practices for storing and managing Docker Images on AWS. | 23/11/2026 | 23/11/2026 |
| 5 | Study Amazon ECS and its core orchestration components, including Clusters, Task Definitions, Tasks, and Services. | 23/11/2026 | 23/11/2026 |
| 6 | Understand the integration workflow between Docker and Amazon ECR to tag, push, and stage container images for ECS deployments. | 23/11/2026 | 23/11/2026 |
| 7 | Analyze the end-to-end deployment and management of containerized workloads on Amazon ECS, including monitoring Task and Service health. | 23/11/2026 | 23/11/2026 |

## 3. Achievements

- Built a clear understanding of Containerization and how packaging applications alongside their runtime dependencies ensures consistent execution across environments.
- Distinguished the key architectural and resource-efficiency differences between Containers and Virtual Machines.
- Clarified the distinct roles of **Docker Engine**, **Docker Images**, **Containers**, and **Dockerfiles** throughout the build, packaging, and runtime lifecycle.
- Mastered the workflow for building custom Docker Images from a Dockerfile and launching isolated Containers.
- Understood how **Amazon ECR** serves as a managed, secure registry for storing and organizing container images on AWS.
- Gained a solid grasp of **Amazon ECS** architecture and how Clusters, Task Definitions, Tasks, and Services coordinate container orchestration.
- Mapped out the end-to-end delivery flow from building a local Docker Image and pushing it to ECR to running it as a managed workload on ECS.
- Recognized the importance of tracking Task execution states and Service stability during ongoing container operations.

## 4. References

- [AWS Cloud Journey – Docker Workshop](https://000015.awsfcaj.com/)
- [AWS Cloud Journey – Amazon ECS Workshop](https://000016.awsfcaj.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)