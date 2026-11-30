---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand managed relational databases on RDS.
* Create a database in a private subnet and connect from EC2.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn RDS: engines, instance classes, Multi-AZ, and backups | 10/26/2026 | 10/26/2026 | <https://000005.awsfcaj.com/> |
| 3 | - Learn DB subnet groups and security groups for RDS | 10/27/2026 | 10/27/2026 | <https://000005.awsfcaj.com/> |
| 4 | - **Practice:** RDS lab - create a database instance | 10/28/2026 | 10/28/2026 | <https://000005.awsfcaj.com/> |
| 5 | - **Practice:** connect to the database from EC2 | 10/29/2026 | 10/29/2026 | <https://000005.awsfcaj.com/> |
| 6 | - Review and take notes | 10/30/2026 | 10/30/2026 |  |

### Detailed Content:

#### Amazon RDS

* **What was done?**
  + Learned RDS: database engines, instance classes, and storage types.
  + Learned DB subnet groups and why the database belongs in private subnets.
  + Created the `rds-vpc` VPC with 2 public subnets and 2 private subnets, and enabled auto-assign public IPv4 for the public subnets.
  + Created the `ec2-sg` security group for EC2 and the `rds-sg` security group for RDS (which only allows `ec2-sg` to connect on the MySQL port).
  + Created the `db-instance` RDS MySQL database (Multi-AZ, `db.m5.large`, 20 GiB gp3) in the private subnets with public access disabled.
  + Created a DB subnet group and an RDS instance following the lab.
  + Connected to the database from the EC2 instance.
  + Ran basic queries and took a manual snapshot.

**Creating the VPC**

Created the `rds-vpc` VPC with the **VPC and more** option using the following settings:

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

![Figure 7.1. Details of the rds-vpc VPC](/images/1-Worklog/1.7-Week7/vpc-details.png)

**Enabling auto-assign public IPv4 for the public subnets**

Enabled **Enable auto-assign public IPv4 address** for the **public subnets**.

![Figure 7.2. Enabling auto-assign public IPv4 address for the public subnets](/images/1-Worklog/1.7-Week7/auto-assign-public-ip.png)

**Creating the security group for EC2**

![Figure 7.3. The ec2-sg security group was created successfully](/images/1-Worklog/1.7-Week7/ec2-sg-created.png)

**Creating the DB subnet group**

![Figure 7.4. The Subnet groups page in RDS with the Create DB subnet group button](/images/1-Worklog/1.7-Week7/db-subnet-group-create.png)

Created the DB subnet group with the following settings:

| **Name**               | rds-subnet-group                |
| ---------------------- | ------------------------------- |
| **Description**        | Subnet group for RDS instances  |
| **VPC**                | rds-vpc                         |
| **Add Subnets**        |                                 |
| **Availability Zones** | Both public subnets             |
| **Subnets**            | Both private subnets            |

![Figure 7.5. The rds-subnet-group DB subnet group was created successfully](/images/1-Worklog/1.7-Week7/db-subnet-group-created.png)

**Creating the security group for RDS**

Created the `rds-sg` security group with the following settings:

| **Name**                | rds-sg                                          |
| ----------------------- | ----------------------------------------------- |
| **Description**         | Security group for RDS MySQL database instances |
| **VPC**                 | rds-vpc                                         |
| **Inbound rules**       |                                                 |
| **MySQL/Aurora Source** | sg-035843674f1ee5310 (ec2-sg)                   |

![Figure 7.6. The rds-sg security group was created successfully](/images/1-Worklog/1.7-Week7/rds-sg-created.png)

**Creating the RDS database**

In **Aurora and RDS**, chose **Databases**, then **Create database**, and selected **Full configuration**.

![Figure 7.7. Choosing Create database and Full configuration in RDS](/images/1-Worklog/1.7-Week7/rds-create-database.png)

Chose the engine and the deployment model:

| **Engine type**                 | MySQL                                         |
| ------------------------------- | --------------------------------------------- |
| **Templates**                   | Production                                    |
| **Availability and durability** | Multi-AZ DB instance deployment (2 instances) |

**DB instance details**

| **DB instance identifier** | db-instance  |
| -------------------------- | ------------ |
| **Master username**        | admin        |
| **Master password**        | ********     |
| **Credentials management** | Self managed |

**Configure instance specifications**

| **Instance class**    | db.m5.large               |
| --------------------- | ------------------------- |
| **Storage type**      | General Purpose SSD (gp3) |
| **Allocated storage** | 20 GiB                    |

**Configure connectivity settings**

| **Compute resource** | Don't connect to an EC2 compute resource |
| -------------------- | ---------------------------------------- |
| **VPC**              | rds-vpc                                  |
| **Subnet group**     | rds-subnet-group                         |

**Configure security settings**

| **Public access**      | No              |
| ---------------------- | --------------- |
| **VPC security group** | Choose existing |
| **Security group**     | rds-sg          |

![Figure 7.8. The db-instance database was created successfully](/images/1-Worklog/1.7-Week7/rds-db-instance-created.png)

**Connecting to the database**

In the **Connectivity & security** tab, under **Connect using**, selected **Endpoints** to get the endpoint for connecting from an IDE or client.

![Figure 7.9. Selecting Endpoints under Connect using](/images/1-Worklog/1.7-Week7/rds-connect-endpoints.png)

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 7 Achievements:

* Understood managed relational databases on RDS: engines, instance classes, Multi-AZ, and automated backups.
* Created a DB subnet group and an RDS instance in private subnets.
* Restricted database access with a security group that only allows the EC2 instance.
* Connected to the database from EC2 and ran basic queries.
* Learned about snapshots and the cost of running a database.
