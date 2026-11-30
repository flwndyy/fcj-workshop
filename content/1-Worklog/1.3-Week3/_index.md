---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Understand VPC networking: subnets, route tables, gateways, and security groups.
* Build a VPC with public and private subnets.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn VPC, CIDR, public/private subnets, and route tables | 09/28/2026 | 09/28/2026 | <https://000003.awsfcaj.com/> |
| 3 | - Learn Internet Gateway, NAT Gateway, Security Group, and Network ACL | 09/29/2026 | 09/29/2026 | <https://000003.awsfcaj.com/> |
| 4 | - **Practice:** VPC lab - create a VPC, subnets, and an Internet Gateway | 09/30/2026 | 09/30/2026 | <https://000003.awsfcaj.com/> |
| 5 | - **Practice:** configure route tables and security groups | 10/01/2026 | 10/01/2026 | <https://000003.awsfcaj.com/> |
| 6 | - Review and take notes | 10/02/2026 | 10/02/2026 |  |

### Detailed Content:

#### Amazon VPC

* **What was done?**
  + Learned what a VPC is, CIDR blocks, and how to split a network into subnets.
  + Learned about Internet Gateway, NAT Gateway, and route tables.
  + Created a VPC with public and private subnets following the lab.
  + Configured route tables for the public and private subnets.
  + Configured security groups to control inbound and outbound traffic.

**VPC configuration**

Created the VPC with the **VPC and more** option using the following settings:

| **Resources to create**              | VPC and more |
| ------------------------------------ | ------------ |
| **VPC name**                         | rds          |
| **IPv4 CIDR block**                  | 10.0.0.0/16  |
| **Tenancy**                          | Default      |
| **Number of Availability Zones**     | 2            |
| **Number of public subnets**         | 2            |
| **Number of private subnets**        | 2            |
| **NAT gateways and VPC endpoints**   | None         |
| **DNS resolution and DNS hostnames** | Enabled      |

![Figure 3.1. Details of the rds-vpc VPC](/images/1-Worklog/1.3-Week3/vpc-details.png)

**Security group configuration**

Created the `ec2-sg` security group for EC2 instances that connect to RDS:

| **Name**                          | ec2-sg                                             |
| --------------------------------- | -------------------------------------------------- |
| **Description**                   | Security group for EC2 instances connecting to RDS |
| **VPC**                           | rds-vpc                                            |
| **Inbound rules**                 |                                                    |
| **SSH (Port 22) Source**          | My IP                                              |
| **HTTP (Port 80) Source**         | Anywhere IPv4                                      |
| **HTTPS (Port 443) Source**       | Anywhere IPv4                                      |
| **Custom TCP (Port 5000) Source** | Anywhere IPv4                                      |

![Figure 3.2. The ec2-sg security group was created successfully](/images/1-Worklog/1.3-Week3/ec2-sg-created.png)

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 3 Achievements:

* Understood VPC components: CIDR block, subnets, route tables, Internet Gateway, and NAT Gateway.
* Distinguished public and private subnets and how traffic is routed in each.
* Created a VPC with public and private subnets and attached an Internet Gateway.
* Configured route tables and security groups to control inbound and outbound traffic.
* Understood the difference between Security Groups (stateful) and Network ACLs (stateless).
