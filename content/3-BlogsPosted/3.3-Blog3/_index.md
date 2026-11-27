---
title: "Blog 3"
date: 2026-11-04
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Blog 3 – When AI Becomes a Cybersecurity "Investigator": Exploring Amazon GuardDuty Investigation Agent

## Introduction

While exploring cloud security operations and AI-assisted defense, I analyzed an announcement from the **AWS Security Blog** introducing the **Amazon GuardDuty Investigation Agent** (released on July 20, 2026). Early in my cloud security studies, I assumed that once a detection service flagged suspicious activity, confirming whether it posed a real threat would be straightforward. In practice, an alert is merely a starting point—Security Analysts frequently spend hours manually sifting through logs, piecing together timelines, and tracing impacted assets across multiple AWS accounts.

This write-up explores how embedding an autonomous AI Agent directly inside GuardDuty automates evidence gathering, correlates scattered signals, and delivers structured threat assessments—compressing triage from hours into minutes—while sharing practical SecOps patterns with the AWS Study Group community.

## Research Approach

To structure this technical guide, I carried out the following steps:

- Studied the official AWS Security Blog release notes alongside the Amazon GuardDuty User Guide covering the Investigation Agent.
- Clarified foundational threat-detection terminology, including Amazon GuardDuty, Security Findings, AI Agents, Threat Investigation, and the MITRE ATT&CK framework.
- Examined the 4-stage automated investigation lifecycle and analyzed how the agent distinguishes between **Risk Level** and **Confidence** ratings.
- Walked through a sample investigation report of a compromised Amazon EKS worker node to see multi-signal correlation in action.
- Evaluated patterns for integrating the Investigation Agent into automated SecOps workflows via Amazon EventBridge, AWS Lambda, and SIEM platforms, noting key IAM and cross-region data considerations.
- Organized the takeaways from the perspective of a student building practical cloud security skills on AWS.

## Key Technical Highlights

The article breaks down six core concepts and operational workflows:

- **Closing the Triage Gap with MITRE ATT&CK Mapping:** An isolated GuardDuty finding (such as anomalous IAM credential usage) rarely tells the full story on its own. The Investigation Agent eliminates manual log-chasing by autonomously collecting context across accounts and mapping adversarial behaviors to the **MITRE ATT&CK** matrix.
- **The 4-Stage Automated Investigation Lifecycle:**
  - *Stage 1 – Scoping the Investigation:* Analysts can launch investigations via the AWS Management Console, CLI, API, or SDK targeting a single Finding ID, an individual AWS account, or all accessible accounts in an AWS Organization—with optional natural-language guidance passed via `--trigger-prompt` (up to 2,048 characters).
  - *Stage 2 – Evidence Collection & Correlation:* Instead of evaluating alerts in isolation, the agent cross-references related GuardDuty findings, CloudTrail API calls, and resource configurations to reconstruct the broader attack chain.
  - *Stage 3 – Structured Threat Assessment:* The agent generates a comprehensive report detailing **Risk Level** (`Info`, `Low`, `Medium`, `High`, `Critical`), **Confidence** (`Unknown`, `Low`, `Medium`, `High`), an executive **Summary**, **MITRE ATT&CK Mapping**, and **Resource Mapping**.
  - *Stage 4 – Prioritized Remediation Guidance:* Alongside root-cause findings, the agent recommends ordered containment steps, complete with ready-to-run AWS CLI commands to accelerate response.
- **Risk Level vs. Confidence – Avoiding False Positives:** **Risk Level** gauges the potential business and security impact of a threat, whereas **Confidence** measures how strongly the gathered evidence supports that finding. For instance, a `High Risk | Low Confidence` verdict flags a potentially severe scenario that still requires human verification before executing disruptive containment actions.
- **EKS Compromise Walkthrough & 3-Step Setup:** Examining an AWS sample case on Amazon EKS (uncovering a root reverse shell, Docker socket exposure, and roughly 500 runtime signals classified as `Critical Risk | High Confidence`), followed by enabling Investigations in GuardDuty, triggering a run (~2–5 minutes for account-wide scope; ~10–12 minutes for a specific finding during preview), and interpreting the report.
- **Event-Driven SecOps Pipeline Integration:** Connecting `GuardDuty -> EventBridge -> AWS Lambda -> Investigation Agent -> SIEM` to automatically triage high-severity alerts and route enriched findings to security teams.
- **Governance Guardrails & Public Preview Quotas:** Preserving human-in-the-loop approval before locking accounts or isolating workloads; enforcing least-privilege IAM permissions (`guardduty:CreateInvestigation`, `guardduty:GetInvestigation`, `guardduty:ListInvestigations`); accounting for Cross-Region Inference data routing; and tracking Public Preview limits (available in 10 Regions, with free usage up to 10 investigations per account per day and 100 total during preview).

## Skills and Takeaways

Completing this study reinforced several essential cloud security capabilities:

- Recognizing that alert generation is only the first phase of defense; effective incident response relies on rapid context correlation and blast-radius assessment.
- Understanding how purpose-built AI Agents offload repetitive log correlation so analysts can focus on validation and strategic containment.
- Interpreting threat severity (`Risk Level`) alongside evidential certainty (`Confidence`) to make balanced, accurate triage decisions.
- Architecting event-driven SecOps automation on AWS without compromising IAM governance or human oversight.

## Conclusion & References

The completed write-up was shared with the **AWS Study Group** community to demonstrate how agentic AI elevates modern cloud security operations—moving beyond raw anomaly alerts to explain what is actually happening and how to remediate it first. Studying Amazon GuardDuty Investigation Agent reinforced how automation amplifies human expertise in incident response, providing strong preparation for upcoming AWS security projects and certifications.

![Amazon GuardDuty Investigation Agent](/images/blog3.jpg)

### References
- [AWS Security Blog – Introducing the Amazon GuardDuty investigation agent: on-demand AI-powered threat assessment](https://aws.amazon.com/blogs/security/introducing-the-amazon-guardduty-investigation-agent-on-demand-ai-powered-threat-assessment/)
- [Amazon GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/)