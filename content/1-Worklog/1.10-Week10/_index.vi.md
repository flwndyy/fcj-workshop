---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Dựng hạ tầng AWS cốt lõi cho dự án AI Exam Maker.
* Thiết lập xác thực, cơ sở dữ liệu, hàng đợi, cấu hình và CI/CD.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chốt kiến trúc và ngân sách; tạo VPC, EC2 và security group | 16/11/2026 | 16/11/2026 |  |
| 3 | - Thiết lập Amazon Cognito và Amazon RDS PostgreSQL | 17/11/2026 | 17/11/2026 |  |
| 4 | - Thiết lập Amazon SQS kèm dead-letter queue và SSM Parameter Store | 18/11/2026 | 18/11/2026 |  |
| 5 | - Thiết lập IAM role, S3 artifact bucket và CI/CD với GitHub Actions | 19/11/2026 | 19/11/2026 |  |
| 6 | - Triển khai phiên bản đầu tiên của ứng dụng | 20/11/2026 | 20/11/2026 | <https://app.khaothiai.xyz> |

### Nội dung chi tiết theo từng ngày:

#### 📌 Thứ 2 (16/11/2026) - Kiến trúc, ngân sách và mạng

* **Hôm nay đã làm gì?**
  + Chốt kiến trúc và ngân sách 200 USD cho dự án AI Exam Maker.
  + Tạo VPC, EC2 instance và security group.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 3 (17/11/2026) - Amazon Cognito và RDS PostgreSQL

* **Hôm nay đã làm gì?**
  + Thiết lập Cognito user pool, SPA app client và các nhóm vai trò.
  + Tạo database RDS PostgreSQL 16 trong private subnet.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 4 (18/11/2026) - Amazon SQS và SSM Parameter Store

* **Hôm nay đã làm gì?**
  + Tạo hàng đợi SQS kèm dead-letter queue.
  + Lưu cấu hình và bí mật trong SSM Parameter Store.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 5 (19/11/2026) - IAM role, S3 artifact và CI/CD

* **Hôm nay đã làm gì?**
  + Tạo IAM role và S3 bucket lưu artifact phát hành.
  + Thiết lập GitHub Actions với OIDC để triển khai.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 6 (20/11/2026) - Triển khai lần đầu

* **Hôm nay đã làm gì?**
  + Triển khai phiên bản đầu tiên của ứng dụng.
  + Kiểm tra ứng dụng chạy trên EC2 instance và viết worklog.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

### Kết quả đạt được tuần 10:

* Chốt kiến trúc và ngân sách cho dự án AI Exam Maker (credit 200 USD).
* Tạo VPC, EC2 instance và security group cho ứng dụng.
* Thiết lập Amazon Cognito (user pool, SPA app client, các nhóm vai trò) và Amazon RDS PostgreSQL 16.
* Thiết lập Amazon SQS kèm dead-letter queue và quản lý cấu hình tập trung bằng SSM Parameter Store.
* Tạo IAM role, S3 artifact bucket và pipeline CI/CD với GitHub Actions dùng OIDC.
* Triển khai phiên bản đầu tiên của ứng dụng.
