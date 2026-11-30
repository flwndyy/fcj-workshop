---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hiểu cơ sở dữ liệu quan hệ được quản lý trên RDS.
* Tạo database trong private subnet và kết nối từ EC2.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu RDS: engine, instance class, Multi-AZ và backup | 26/10/2026 | 26/10/2026 | <https://000005.awsfcaj.com/> |
| 3 | - Tìm hiểu DB subnet group và security group cho RDS | 27/10/2026 | 27/10/2026 | <https://000005.awsfcaj.com/> |
| 4 | - **Thực hành:** lab RDS - tạo database instance | 28/10/2026 | 28/10/2026 | <https://000005.awsfcaj.com/> |
| 5 | - **Thực hành:** kết nối database từ EC2 | 29/10/2026 | 29/10/2026 | <https://000005.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 30/10/2026 | 30/10/2026 |  |

### Nội dung chi tiết:

#### Amazon RDS

* **Những việc đã làm?**
  + Tìm hiểu RDS: database engine, instance class và loại storage.
  + Tìm hiểu DB subnet group và vì sao database nên nằm trong private subnet.
  + Tạo VPC `rds-vpc` với 2 public subnet, 2 private subnet và bật tự động gán public IPv4 cho public subnet.
  + Tạo security group `ec2-sg` cho EC2 và `rds-sg` cho RDS (chỉ cho phép `ec2-sg` kết nối cổng MySQL).
  + Tạo database RDS MySQL `db-instance` (Multi-AZ, `db.m5.large`, 20 GiB gp3) trong private subnet, không cho truy cập công khai.
  + Tạo DB subnet group và RDS instance theo lab.
  + Kết nối database từ EC2 instance.
  + Chạy các truy vấn cơ bản và tạo snapshot thủ công.

**Tạo VPC**

Tạo VPC `rds-vpc` bằng tùy chọn **VPC and more** với các thiết lập sau:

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

![Chi tiết VPC rds-vpc](/images/1-Worklog/1.7-Week7/vpc-details.png)

**Bật tự động gán public IPv4 cho public subnet**

Bật **Enable auto-assign public IPv4 address** cho các **public subnet**.

![Bật Enable auto-assign public IPv4 address cho public subnet](/images/1-Worklog/1.7-Week7/auto-assign-public-ip.png)

**Tạo security group cho EC2**

![Tạo security group ec2-sg thành công](/images/1-Worklog/1.7-Week7/ec2-sg-created.png)

**Tạo DB subnet group**

![Trang Subnet groups trong RDS với nút Create DB subnet group](/images/1-Worklog/1.7-Week7/db-subnet-group-create.png)

Tạo DB subnet group với các thiết lập sau:

| **Name**               | rds-subnet-group                |
| ---------------------- | ------------------------------- |
| **Description**        | Subnet group for RDS instances  |
| **VPC**                | rds-vpc                         |
| **Add Subnets**        |                                 |
| **Availability Zones** | Both public subnets             |
| **Subnets**            | Both private subnets            |

![Tạo DB subnet group rds-subnet-group thành công](/images/1-Worklog/1.7-Week7/db-subnet-group-created.png)

**Tạo security group cho RDS**

Tạo security group `rds-sg` với các thiết lập sau:

| **Name**                | rds-sg                                          |
| ----------------------- | ----------------------------------------------- |
| **Description**         | Security group for RDS MySQL database instances |
| **VPC**                 | rds-vpc                                         |
| **Inbound rules**       |                                                 |
| **MySQL/Aurora Source** | sg-035843674f1ee5310 (ec2-sg)                   |

![Tạo security group rds-sg thành công](/images/1-Worklog/1.7-Week7/rds-sg-created.png)

**Tạo RDS database**

Trong **Aurora and RDS** chọn **Databases**, sau đó **Create database** và chọn **Full configuration**.

![Chọn Create database và Full configuration trong RDS](/images/1-Worklog/1.7-Week7/rds-create-database.png)

Chọn engine và mô hình triển khai:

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

![Tạo database db-instance thành công](/images/1-Worklog/1.7-Week7/rds-db-instance-created.png)

**Kết nối đến database**

Trong tab **Connectivity & security**, ở mục **Connect using** chọn **Endpoints** để lấy endpoint kết nối từ IDE hoặc client.

![Chọn Endpoints ở mục Connect using](/images/1-Worklog/1.7-Week7/rds-connect-endpoints.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Sau khi kết nối vào EC2 thì không thể làm việc được với phần "Backup and Restore" của workshop https://000005.awsfcaj.com/6-backup/

---

### Kết quả đạt được tuần 7:

* Hiểu cơ sở dữ liệu quan hệ trên RDS: engine, instance class, Multi-AZ và backup tự động.
* Tạo DB subnet group và RDS instance trong các private subnet.
* Giới hạn truy cập database bằng security group chỉ cho phép EC2 instance.
* Kết nối database từ EC2 và chạy các truy vấn cơ bản.
* Tìm hiểu snapshot và chi phí khi chạy database.
