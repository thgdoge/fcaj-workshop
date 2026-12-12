+++
title = "Week 10: Building Event-Driven Serverless Applications on AWS"
date = 2026-11-16
weight = 10
chapter = false
pre = "<b> 1.10. </b>"
+++

# Week 10: Building Event-Driven Serverless Applications on AWS

## 1. Work Objectives

- **Serverless Foundations:** Grasp the core principles of Serverless Computing and how event-driven execution eliminates manual server administration.
- **AWS Lambda Configuration:** Master the end-to-end lifecycle of provisioning, configuring, and securing Lambda Functions.
- **API Exposure with API Gateway:** Understand how Amazon API Gateway exposes managed HTTP endpoints and routes client requests to backend Lambda handlers.
- **Full-Stack Serverless Architecture:** Analyze event triggers, CloudWatch observability, and end-to-end application patterns combining Lambda, Amazon S3, and Amazon DynamoDB.

## 2. Tasks Performed

| No. | Task Description | Start Date | Completion Date |
|---|---|---|---|
| 1 | Explore the core concepts of Serverless Computing, its event-driven execution model, and its operational advantages in modern cloud architectures. | 16/11/2026 | 16/11/2026 |
| 2 | Study AWS Lambda fundamentals, covering Function creation, Runtime selection, Handler entry points, and core configuration options. | 17/11/2026 | 17/11/2026 |
| 3 | Analyze the Lambda execution environment, IAM Execution Roles, Timeout limits, memory allocation, and concurrency constraints. | 17/11/2026 | 17/11/2026 |
| 4 | Examine Amazon API Gateway, API routing structures, and endpoint configuration for handling external client requests. | 18/11/2026 | 18/11/2026 |
| 5 | Learn how to integrate API Gateway with AWS Lambda to process incoming HTTP requests and return structured JSON responses. | 19/11/2026 | 19/11/2026 |
| 6 | Study Lambda event sources, comparing synchronous invocations via API Gateway against asynchronous object-event triggers from Amazon S3. | 19/11/2026 | 19/11/2026 |
| 7 | Map out a complete Serverless architecture combining Lambda, S3, and DynamoDB, alongside runtime monitoring via Amazon CloudWatch. | 20/11/2026 | 20/11/2026 |

## 3. Achievements

- **Serverless Paradigm Clarity:** Built a clear understanding of how Serverless Computing abstracts underlying server provisioning, OS patching, and capacity scaling to the cloud provider.
- **Event-Driven Compute with Lambda:** Clarified the role of **AWS Lambda** in executing stateless business logic on demand without managing virtual machines.
- **Function Configuration Mastery:** Gained practical command over essential Lambda settings, including Runtime, Handler, Execution Role, Timeout, and Memory allocation.
- **Managed API Front Door:** Understood how **Amazon API Gateway** acts as a scalable entry point enabling frontend clients to interact cleanly with backend services.
- **Seamless API-to-Lambda Integration:** Learned how API Gateway routes incoming HTTP requests to Lambda Functions and forwards structured responses back to callers.
- **Multi-Source Event Triggers:** Recognized how Lambda reacts to diverse event patterns, including synchronous API Gateway calls and asynchronous Amazon S3 bucket notifications.
- **End-to-End Serverless Blueprint:** Gained a cohesive architectural view of building full-stack Serverless applications by combining Lambda, S3, and DynamoDB.
- **Runtime Observability:** Understood how **Amazon CloudWatch** automatically captures Lambda execution Logs and Metrics to streamline performance tracking and debugging.

## 4. References

- https://000078.awsfcaj.com/
- https://000079.awsfcaj.com/
- https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
- https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html