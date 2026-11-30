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

### Nội dung chi tiết:

#### AI Exam Maker: Thiết lập hạ tầng

* **Những việc đã làm?**
  + Chốt kiến trúc và ngân sách 200 USD cho dự án AI Exam Maker.
  + Thiết lập Cognito user pool, SPA app client và các nhóm vai trò.
  + Tạo hàng đợi SQS kèm dead-letter queue.
  + Tạo IAM role và S3 bucket lưu artifact phát hành.
  + Triển khai phiên bản đầu tiên của ứng dụng.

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
