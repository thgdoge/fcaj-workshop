+++
title = "Week 10 Worklog"
date = 2026-11-16
weight = 10
chapter = false
pre = "<b> 1.10. </b>"
+++

# Week 10: Exploring Serverless Architecture on AWS

## 1. Work Objectives

- Grasp the core principles and defining characteristics of Serverless Computing.
- Understand how AWS Lambda executes event-driven code without requiring manual server administration.
- Learn the end-to-end workflow for creating, configuring, and managing Lambda Functions.
- Examine Amazon API Gateway and its role in building, exposing, and managing HTTP APIs.
- Learn how to integrate API Gateway with AWS Lambda to handle incoming client requests.
- Explore Lambda event triggers, execution permissions, and runtime monitoring capabilities.
- Analyze a full Serverless application pattern combining AWS Lambda, Amazon S3, and Amazon DynamoDB.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Study the fundamentals of Serverless Computing, its execution model, and its advantages in modern cloud application development. | 16/11/2026 | 16/11/2026 |
| 2 | Examine AWS Lambda, covering Function creation, Runtime selection, Handler entry points, and core configuration parameters. | 16/11/2026 | 16/11/2026 |
| 3 | Study the Lambda execution lifecycle, IAM Execution Roles, Timeout thresholds, memory allocation, and concurrency/resource limits. | 16/11/2026 | 16/11/2026 |
| 4 | Explore Amazon API Gateway, core API routing structures, and endpoint setup for accepting external requests. | 16/11/2026 | 16/11/2026 |
| 5 | Learn how to connect API Gateway with AWS Lambda to process incoming HTTP requests and return structured responses. | 16/11/2026 | 16/11/2026 |
| 6 | Examine Lambda event triggers, focusing on synchronous invocations via API Gateway and asynchronous events from Amazon S3. | 16/11/2026 | 16/11/2026 |
| 7 | Analyze an end-to-end Serverless architecture integrating Lambda, S3, and DynamoDB, alongside observability via Amazon CloudWatch. | 16/11/2026 | 16/11/2026 |

## 3. Achievements

- Built a clear understanding of the Serverless Computing paradigm, where the cloud provider abstracts and manages the underlying server infrastructure.
- Clarified the role of **AWS Lambda** in running event-driven business logic without provisioning or maintaining virtual machines.
- Mastered the core building blocks of a Lambda Function, including Runtime, Handler, Execution Role, Timeout, and Memory settings.
- Understood how **Amazon API Gateway** acts as a managed front door enabling clients and frontend applications to interact with backend services via APIs.
- Learned how API Gateway integrates seamlessly with Lambda to route HTTP requests and deliver responses back to callers.
- Recognized how Lambda Functions can be invoked across diverse event sources, such as API Gateway endpoints and Amazon S3 object events.
- Gained a cohesive architectural overview of Serverless applications built by combining Lambda, S3, and DynamoDB.
- Understood how **Amazon CloudWatch** captures Lambda execution Logs and Metrics to streamline monitoring and error diagnosis.

## 4. References

- [AWS Cloud Journey – Serverless with Lambda, S3, and DynamoDB](https://000078.awsfcaj.com/)
- [AWS Cloud Journey – Frontend and API Gateway](https://000079.awsfcaj.com/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)