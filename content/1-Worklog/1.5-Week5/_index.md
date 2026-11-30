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

### Detailed Content:

#### IAM Roles for EC2 and AWS CLI

* **What was done?**
  + Learned IAM roles, instance profiles, and temporary credentials.
  + Created an IAM role with the required permissions.
  + Learned common AWS CLI commands and command structure.
  + Ran AWS CLI commands on EC2 using the attached role, without access keys.
  + Verified that the role only allows the permitted actions.
  + Used the AWS CLI to create and manage an S3 bucket (create the bucket, upload and delete an object, delete the bucket).
  + Used the AWS CLI to create an SNS topic, subscribe an email address, and publish a message.
  + Used the AWS CLI to create an IAM group, user, and access key.
  + Used the AWS CLI to create subnets and an Internet Gateway for the VPC.

**Connecting to EC2 and checking the AWS CLI**

![Figure 5.1. Connecting to the EC2 instance via SSH with MobaXterm](/images/1-Worklog/1.5-Week5/ec2-ssh-mobaxterm.png)

![Figure 5.2. Listing S3 buckets and EC2 instances with the AWS CLI](/images/1-Worklog/1.5-Week5/cli-describe-instances.png)

**Managing S3 with the AWS CLI**

![Figure 5.3. Creating a bucket, uploading and deleting an object, and deleting the bucket with the AWS CLI](/images/1-Worklog/1.5-Week5/cli-s3-commands.png)

![Figure 5.4. The bucket created with the AWS CLI shown in the S3 console](/images/1-Worklog/1.5-Week5/s3-bucket-console.png)

**Setting up SNS with the AWS CLI**

![Figure 5.5. Creating an SNS topic, subscribing an email, and receiving the notification](/images/1-Worklog/1.5-Week5/cli-sns-email.png)

**Managing IAM with the AWS CLI**

![Figure 5.6. Creating an IAM group, user, and access key with the AWS CLI](/images/1-Worklog/1.5-Week5/cli-iam-commands.png)

**Creating subnets and an Internet Gateway with the AWS CLI**

![Figure 5.7. Creating subnets with the AWS CLI](/images/1-Worklog/1.5-Week5/cli-create-subnets.png)

![Figure 5.8. Creating and attaching an Internet Gateway to the VPC with the AWS CLI](/images/1-Worklog/1.5-Week5/cli-internet-gateway.png)

* **Challenges encountered & solutions:**
  + Could not launch the Windows EC2 instance because of an incorrect IAM configuration.

---

### Week 5 Achievements:

* Understood IAM roles, instance profiles, and temporary credentials.
* Attached an IAM role to an EC2 instance so it can call AWS services without access keys.
* Configured the AWS CLI and used named profiles.
* Used the AWS CLI from EC2 with the attached role to manage resources.
* Learned why access keys should not be stored on instances or in source code.
