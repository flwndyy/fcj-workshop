---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Let EC2 access AWS services through IAM roles without access keys.
* Use the AWS CLI to manage resources.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn IAM roles, instance profiles, and temporary credentials | 10/12/2026 | 10/12/2026 | <https://000048.awsfcaj.com/> |
| 3 | - **Practice:** IAM roles for EC2 lab - attach a role to an EC2 instance | 10/13/2026 | 10/13/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Learn AWS CLI commands and configuration profiles | 10/14/2026 | 10/14/2026 | <https://000011.awsfcaj.com/> |
| 5 | - **Practice:** CLI lab - manage resources from EC2 using the role | 10/15/2026 | 10/15/2026 | <https://000011.awsfcaj.com/> |
| 6 | - Review and take notes | 10/16/2026 | 10/16/2026 |  |

### Daily Learning Outcomes:

#### 📌 Monday (10/12/2026) - IAM roles and instance profiles

* **What did we do today?**
  + Learned IAM roles, instance profiles, and temporary credentials.
  + Understood why roles are safer than long-lived access keys.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Tuesday (10/13/2026) - Practice: attach a role to EC2

* **What did we do today?**
  + Created an IAM role with the required permissions.
  + Attached the role to an EC2 instance as an instance profile.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Wednesday (10/14/2026) - AWS CLI commands and profiles

* **What did we do today?**
  + Learned common AWS CLI commands and command structure.
  + Configured named profiles and the default Region.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Thursday (10/15/2026) - Practice: use the CLI with the role

* **What did we do today?**
  + Ran AWS CLI commands on EC2 using the attached role, without access keys.
  + Verified that the role only allows the permitted actions.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

#### 📌 Friday (10/16/2026) - Review and take notes

* **What did we do today?**
  + Summarized what was learned this week and organized notes.
  + Wrote the worklog and cleaned up test resources to avoid unnecessary charges.

*[Insert images here.]*

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 5 Achievements:

* Understood IAM roles, instance profiles, and temporary credentials.
* Attached an IAM role to an EC2 instance so it can call AWS services without access keys.
* Configured the AWS CLI and used named profiles.
* Used the AWS CLI from EC2 with the attached role to manage resources.
* Learned why access keys should not be stored on instances or in source code.
