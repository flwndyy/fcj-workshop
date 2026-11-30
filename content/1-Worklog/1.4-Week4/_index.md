---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Understand EC2: instance types, AMI, EBS, and Elastic IP.
* Launch and manage EC2 instances inside the VPC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn EC2: instance types, AMI, EBS, and key pairs | 10/05/2026 | 10/05/2026 | <https://000004.awsfcaj.com/> |
| 3 | - Learn SSH connection methods and Elastic IP | 10/06/2026 | 10/06/2026 | <https://000004.awsfcaj.com/> |
| 4 | - **Practice:** EC2 lab - launch an instance in the VPC | 10/07/2026 | 10/07/2026 | <https://000004.awsfcaj.com/> |
| 5 | - **Practice:** connect via SSH and attach an EBS volume | 10/08/2026 | 10/08/2026 | <https://000004.awsfcaj.com/> |
| 6 | - Review and take notes | 10/09/2026 | 10/09/2026 |  |

### Detailed Content:

#### Amazon EC2

* **What was done?**
  + Learned EC2 concepts: instance types, AMI, EBS volumes, and key pairs.
  + Learned the ways to connect to an instance via SSH.
  + Launched an EC2 instance in the VPC from the previous week.
  + Connected to the instance via SSH using MobaXterm.
  + Created and attached an EBS volume, then formatted and mounted it.

**EC2 instance configuration**

| Name             | ec2-instance                     |
| ---------------- | -------------------------------- |
| Operating System | Amazon Linux                     |
| Version          | Amazon Linux 2023 AMI (6.1)      |
| Instance type    | t3.micro                         |
| Keypair          | kp-linux (new keypair, RSA type) |

![Figure 4.1. The ec2-instance EC2 instance is in the Running state](/images/1-Worklog/1.4-Week4/ec2-instance-running.png)

**SSH connection with MobaXterm**

![Figure 4.2. Connecting to the EC2 instance via SSH with MobaXterm](/images/1-Worklog/1.4-Week4/mobaxterm-ssh.png)

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 4 Achievements:

* Understood EC2 basics: instance types, AMI, EBS volumes, key pairs, and Elastic IP.
* Launched an EC2 instance inside the VPC built in the previous week.
* Connected to the instance via SSH and attached an EBS volume.
* Learned how to stop, start, and terminate instances and what is billed in each state.
* Associated an Elastic IP and understood when it is charged.
