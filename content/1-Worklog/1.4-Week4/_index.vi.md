---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Hiểu EC2: instance type, AMI, EBS và Elastic IP.
* Tạo và quản lý EC2 instance trong VPC.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu EC2: instance type, AMI, EBS và key pair | 05/10/2026 | 05/10/2026 | <https://000004.awsfcaj.com/> |
| 3 | - Tìm hiểu các cách kết nối SSH và Elastic IP | 06/10/2026 | 06/10/2026 | <https://000004.awsfcaj.com/> |
| 4 | - **Thực hành:** lab EC2 - tạo instance trong VPC | 07/10/2026 | 07/10/2026 | <https://000004.awsfcaj.com/> |
| 5 | - **Thực hành:** kết nối SSH và gắn EBS volume | 08/10/2026 | 08/10/2026 | <https://000004.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 09/10/2026 | 09/10/2026 |  |

### Nội dung chi tiết:

#### Amazon EC2

* **Những việc đã làm?**
  + Tìm hiểu các khái niệm EC2: instance type, AMI, EBS volume và key pair.
  + Tìm hiểu các cách kết nối SSH vào instance.
  + Tạo EC2 instance trong VPC đã dựng ở tuần trước.
  + Kết nối SSH vào instance bằng MobaXterm.
  + Tạo và gắn EBS volume, sau đó format và mount.

**Cấu hình EC2 instance**

| Name             | ec2-instance                     |
| ---------------- | -------------------------------- |
| Operating System | Amazon Linux                     |
| Version          | Amazon Linux 2023 AMI (6.1)      |
| Instance type    | t3.micro                         |
| Keypair          | kp-linux (new keypair, RSA type) |

![EC2 instance ec2-instance đang ở trạng thái Running](/images/1-Worklog/1.4-Week4/ec2-instance-running.png)

**Kết nối SSH bằng MobaXterm**

![Kết nối SSH vào EC2 instance bằng MobaXterm](/images/1-Worklog/1.4-Week4/mobaxterm-ssh.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Chưa phân biệt được cách kết nối thông qua MobaXterm, sử dụng hệ điều hành Arch Linux thuần để kết nối
  + Cách giải quyết: Chuyển về lại Windows, tải MobaXterm để kết nối

---

### Kết quả đạt được tuần 4:

* Hiểu kiến thức cơ bản về EC2: instance type, AMI, EBS volume, key pair và Elastic IP.
* Tạo EC2 instance trong VPC đã dựng ở tuần trước.
* Kết nối SSH vào instance và gắn EBS volume.
* Biết cách stop, start, terminate instance và nắm được chi phí ở từng trạng thái.
* Gắn Elastic IP và hiểu khi nào bị tính phí.
