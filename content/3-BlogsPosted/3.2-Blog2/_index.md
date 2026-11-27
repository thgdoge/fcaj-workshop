---
title: "Blog 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Blog 2 – Automating Penetration Testing for Every CI/CD Deployment with AWS Continuum

## Introduction

While exploring DevSecOps workflows and automated cloud security tooling, I studied the official documentation and technical publications from the **AWS Security Blog** covering **AWS Continuum** (formerly AWS Security Agent). This service leverages autonomous AI agents to simulate realistic adversarial attacks, uncover security weaknesses, and verify whether vulnerabilities are genuinely exploitable in live web and generative AI applications.

This article examines how teams can transition from infrequent, scheduled penetration tests to continuous offensive validation by embedding an automated security gate directly into CI/CD pipelines before code reaches Production, sharing actionable implementation patterns with the AWS Study Group community.

## Research Approach

To structure this engineering guide, I carried out the following steps:

- Studied the official AWS Security Agent / AWS Continuum User Guide covering test setup, permissions, and execution workflows.
- Analyzed the AWS Security Blog publication *"Penetration testing every deployment with AWS Continuum"*.
- Contrasted change-scoped testing (evaluating commit deltas) with traditional full-application security scans.
- Examined keyless authentication using OpenID Connect (OIDC) between CI/CD platforms (GitHub Actions, GitLab CI/CD) and AWS STS to eliminate static, long-lived credentials.
- Reviewed operational prerequisites including domain ownership verification, IAM service roles, private VPC routing, natural-language authentication prompts, and task-hour cost controls.
- Synthesized these architectural patterns into a practical reference for cloud security practitioners.

## Key Technical Highlights

The write-up focuses on five core architectural and operational concepts:

- **Shifting from Periodic Audits to Continuous Pentesting:** Unlike conventional SAST, DAST, or SCA scanners that rely solely on static signatures or pattern matching, AWS Continuum deploys AI agents to autonomously plan, execute, and confirm real-world exploitability against running workloads.
- **Change-Scoped Testing Efficiency:** Instead of scanning an entire application on every commit, Continuum computes the delta between the last approved baseline commit (`base`) and the candidate deployment commit (`head`). Testing only newly introduced changes keeps execution fast and cost-effective inside continuous delivery workflows.
- **Five-Step Penetration Test Configuration Workflow:**
  - *Penetration Test Details:* Defining the target workload type (Web Application or Generative AI Application), specifying verified target URLs, and attaching custom HTTP headers or certificates.
  - *VPC Resources:* Granting secure connectivity to internal, non-public services through designated VPC IDs, private Subnets, and Security Groups.
  - *Credentials & AI Login Prompts:* Providing test accounts alongside natural-language prompts that instruct the AI agent on how to complete login flows and multi-step authentication.
  - *Network Configuration Scope:* Categorizing domains into `Target` (authorized for active testing), `Accessible` (supporting CDNs, IDPs, or APIs that may be traversed without attack payloads), and `Out of scope` (restricted paths and destructive actions).
  - *Additional Configuration:* Supplying architecture diagrams, OpenAPI/Swagger specifications, and GitHub repository access (for automated remediation pull requests), while enforcing maximum task-hour caps and best-effort resource cleanup.
- **Three-Job CI/CD Security Gate (GitHub Actions Pattern):** Deploying candidate builds to a staging environment, invoking AWS Continuum via short-lived OIDC credentials, and automatically gating production promotion based on a defined `severity-threshold` (such as `HIGH` or `CRITICAL`).
- **Phased Rollout & Operational Safeguards:** Beginning in `report-only` mode (`severity-threshold: NONE`) to observe findings without disrupting delivery pipelines—while accounting for how successful runs advance the `base` commit marker—and enabling `fail-on-infrastructure-error: true` when enforcing strict release gates.

## Skills and Takeaways

Through this research and analysis, I strengthened several practical capabilities:

- Designing shift-left offensive security workflows by integrating dynamic AI-driven penetration testing into automated CI/CD pipelines.
- Implementing keyless CI/CD-to-AWS authentication with IAM OIDC trust policies and AWS STS, removing hardcoded secrets from build runners.
- Defining strict network boundaries and attack surfaces to safeguard shared dependencies and sensitive endpoints during automated testing.
- Managing runtime budgets and operational risk through task-hour limits and automated post-test resource cleanup.
- Distilling complex AWS security documentation into clear, reproducible engineering guides.

## Conclusion & References

The completed article was published to the **AWS Study Group** community to highlight modern approaches to automated security governance and agentic AI testing on AWS. Integrating change-scoped penetration testing bridges the gap between rapid release velocity and rigorous security assurance, providing strong preparation for architecting enterprise DevSecOps pipelines and pursuing advanced AWS security certifications.

![AWS Continuum CI/CD Gate Architecture](/images/blog2.png)

### References
- [AWS Documentation – Create a penetration test (AWS Continuum)](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-penetration-test.html)
- [AWS Security Blog – Penetration testing every deployment with AWS Continuum](https://aws.amazon.com/blogs/security/penetration-testing-every-deployment-with-aws-continuum/)