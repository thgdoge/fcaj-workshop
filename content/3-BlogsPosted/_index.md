---
title: "Blogs Posted"
date: 2026-11-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---


### [Blog 1 - Exploring and Mitigating PHP2Shell RCE Vulnerabilities (CVE-2026-109618 & CVE-2026-109619) with AWS WAF](3.1-Blog1/)

This article examines the **PHP2Shell (CVE-2024-4577)** exploitation campaign, breaking down how remote code execution (RCE) is triggered and how attackers deliver malicious payloads to exposed servers. Drawing on threat data from AWS Threat Intelligence, it outlines practical steps for tuning AWS WAF rules to identify and intercept active exploit attempts while underscoring the value of proactive cloud defense.

### [Blog 2 - Automating Penetration Testing for Every CI/CD Deployment with AWS Continuum](3.2-Blog2/)

Focused on embedding security directly into delivery pipelines, this write-up explores **AWS Continuum** (formerly AWS Security Agent) and its ability to run automated, scoped penetration tests on every deployment. Key takeaways cover configuring secure deployment gates with IAM OIDC authentication, halting release promotions whenever exploitable high-severity flaws surface, and maintaining continuous validation prior to production rollouts.

### [Blog 3 - Exploring Amazon GuardDuty Investigation Agent: AI-Powered Threat Investigation](3.3-Blog3/)

Here, I dive into **Amazon GuardDuty Investigation Agent**—an AI-driven capability designed to automate finding triage, correlate evidence across AWS resources, and map suspicious activity to the MITRE ATT&CK framework. The discussion highlights how to interpret Risk Level versus Confidence scores, orchestrate automated response pipelines via EventBridge and Lambda, and preserve human-in-the-loop oversight during cloud incident investigations.