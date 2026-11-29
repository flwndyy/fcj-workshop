---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists the three blogs written during the internship, covering a new AWS security service, the AI Exam Maker project built on AWS, and a frontend deployment alternative for when CloudFront is not available.

### [Blog 1 - AWS Continuum for code vulnerabilities](3.1-Blog1/)

This blog introduces **AWS Continuum for code vulnerabilities**, which became generally available on October 22, 2026. Instead of ranking findings by severity labels alone, the service combines source code with AWS environment context to judge whether a vulnerability is actually exploitable, shows the evidence, and proposes a patch as a pull request for engineers to review. The blog walks through the four-step workflow and the Overview, Issues, Risk assessment, and Remediation screens, and reflects on keeping humans responsible for the final decision.

### [Blog 2 - Introducing AI Exam Maker](3.2-Blog2/)

This blog presents **AI Exam Maker**, a web application that helps Vietnamese high school teachers draft exam questions with generative AI on AWS, within a USD 200 credit budget. It explains the architecture (Next.js static frontend served by Nginx on EC2, a .NET API and worker, RDS PostgreSQL, SQS, Bedrock, and Cognito) and the six-step workflow from AI generation, teacher review, and department approval to exam versioning, publication, and export. It also discusses design trade-offs such as human control over AI output, exam integrity, retry safety, and cost control.

### [Blog 3 - When CloudFront Is Not Yet Available](3.3-Blog3/)

This blog describes a fallback for deploying a static frontend when CloudFront cannot be used yet: **GitHub Actions → Amazon S3 → AWS Systems Manager → EC2 → Nginx**. It covers versioned release artifacts with checksums, switching versions through a `current` symlink for fast rollback, keyless authentication with GitHub OIDC, managing EC2 without SSH through Systems Manager, common errors, and the trade-offs compared with CloudFront.
