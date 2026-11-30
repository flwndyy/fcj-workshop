---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Provision the core AWS infrastructure for the AI Exam Maker project.
* Set up authentication, database, queue, configuration, and CI/CD.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Finalize architecture and budget; create the VPC, EC2, and security groups | 11/16/2026 | 11/16/2026 |  |
| 3 | - Set up Amazon Cognito and Amazon RDS PostgreSQL | 11/17/2026 | 11/17/2026 |  |
| 4 | - Set up Amazon SQS with a dead-letter queue and SSM Parameter Store | 11/18/2026 | 11/18/2026 |  |
| 5 | - Set up IAM roles, the S3 artifact bucket, and CI/CD with GitHub Actions | 11/19/2026 | 11/19/2026 |  |
| 6 | - Deploy the first version of the application | 11/20/2026 | 11/20/2026 | <https://app.khaothiai.xyz> |

### Detailed Content:

#### AI Exam Maker: Infrastructure Setup

* **What was done?**
  + Finalized the architecture and the USD 200 budget for the AI Exam Maker project.
  + Set up a Cognito user pool, an SPA app client, and role groups.
  + Created the SQS queue with a dead-letter queue.
  + Created IAM roles and the S3 bucket that stores release artifacts.
  + Deployed the first version of the application.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 10 Achievements:

* Finalized the architecture and budget for the AI Exam Maker project (USD 200 credit).
* Created the VPC, EC2 instance, and security groups for the application.
* Set up Amazon Cognito (user pool, SPA app client, role groups) and Amazon RDS PostgreSQL 16.
* Set up Amazon SQS with a dead-letter queue and centralized configuration in SSM Parameter Store.
* Created IAM roles, an S3 artifact bucket, and a CI/CD pipeline with GitHub Actions using OIDC.
* Deployed the first version of the application.
