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

### Daily Learning Outcomes:

#### 📌 Monday (11/16/2026) - Architecture, budget, and networking

* **What did we do today?**
  + Finalized the architecture and the USD 200 budget for the AI Exam Maker project.
  + Created the VPC, EC2 instance, and security groups.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Tuesday (11/17/2026) - Amazon Cognito and RDS PostgreSQL

* **What did we do today?**
  + Set up a Cognito user pool, an SPA app client, and role groups.
  + Created an RDS PostgreSQL 16 database in private subnets.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Wednesday (11/18/2026) - Amazon SQS and SSM Parameter Store

* **What did we do today?**
  + Created the SQS queue with a dead-letter queue.
  + Stored configuration and secrets in SSM Parameter Store.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Thursday (11/19/2026) - IAM roles, S3 artifacts, and CI/CD

* **What did we do today?**
  + Created IAM roles and the S3 bucket that stores release artifacts.
  + Set up GitHub Actions with OIDC for deployment.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Friday (11/20/2026) - First deployment

* **What did we do today?**
  + Deployed the first version of the application.
  + Checked that the application runs on the EC2 instance and wrote the worklog.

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
