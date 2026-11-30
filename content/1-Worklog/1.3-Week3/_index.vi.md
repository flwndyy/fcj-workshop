---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Hiểu mạng trong VPC: subnet, route table, gateway và security group.
* Xây dựng VPC với public subnet và private subnet.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu VPC, CIDR, public/private subnet và route table | 28/09/2026 | 28/09/2026 | <https://000003.awsfcaj.com/> |
| 3 | - Tìm hiểu Internet Gateway, NAT Gateway, Security Group và Network ACL | 29/09/2026 | 29/09/2026 | <https://000003.awsfcaj.com/> |
| 4 | - **Thực hành:** lab VPC - tạo VPC, subnet và Internet Gateway | 30/09/2026 | 30/09/2026 | <https://000003.awsfcaj.com/> |
| 5 | - **Thực hành:** cấu hình route table và security group | 01/10/2026 | 01/10/2026 | <https://000003.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 02/10/2026 | 02/10/2026 |  |

### Nội dung chi tiết:

#### Amazon VPC

* **Những việc đã làm?**
  + Tìm hiểu VPC là gì, CIDR block và cách chia mạng thành các subnet.
  + Tìm hiểu Internet Gateway, NAT Gateway và route table.
  + Tạo VPC với public subnet và private subnet theo lab.
  + Cấu hình route table cho public subnet và private subnet.
  + Cấu hình security group để kiểm soát lưu lượng vào và ra.

**Cấu hình VPC**

Tạo VPC bằng tùy chọn **VPC and more** với các thiết lập sau:

| **Resources to create**              | VPC and more |
| ------------------------------------ | ------------ |
| **VPC name**                         | test-vpc          |
| **IPv4 CIDR block**                  | 10.0.0.0/16  |
| **Tenancy**                          | Default      |
| **Number of Availability Zones**     | 2            |
| **Number of public subnets**         | 2            |
| **Number of private subnets**        | 2            |
| **NAT gateways and VPC endpoints**   | None         |
| **DNS resolution and DNS hostnames** | Enabled      |


**Cấu hình Security Group**

Tạo security group `test-sg`

| **Name**                          |test-sg                                             |
| --------------------------------- | -------------------------------------------------- |
| **Description**                   | Security group |
| **VPC**                           |test-vpc                                            |
| **Inbound rules**                 |                                                    |
| **SSH (Port 22) Source**          | My IP                                              |
| **HTTP (Port 80) Source**         | Anywhere IPv4                                      |
| **HTTPS (Port 443) Source**       | Anywhere IPv4                                      |
| **Custom TCP (Port 5000) Source** | Anywhere IPv4                                      |

---

### Kết quả đạt được tuần 3:

* Hiểu các thành phần của VPC: CIDR block, subnet, route table, Internet Gateway và NAT Gateway.
* Phân biệt public subnet và private subnet cùng cách định tuyến lưu lượng của từng loại.
* Tạo VPC với public subnet, private subnet và gắn Internet Gateway.
* Cấu hình route table và security group để kiểm soát lưu lượng vào và ra.
* Hiểu sự khác nhau giữa Security Group (stateful) và Network ACL (stateless).
