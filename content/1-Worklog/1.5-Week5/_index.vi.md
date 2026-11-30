---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Cho EC2 truy cập dịch vụ AWS bằng IAM role mà không cần access key.
* Dùng AWS CLI để quản lý tài nguyên.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu IAM role, instance profile và temporary credential | 12/10/2026 | 12/10/2026 | <https://000048.awsfcaj.com/> |
| 3 | - **Thực hành:** lab IAM role cho EC2 - gắn role vào EC2 instance | 13/10/2026 | 13/10/2026 | <https://000048.awsfcaj.com/> |
| 4 | - Tìm hiểu lệnh AWS CLI và các profile cấu hình | 14/10/2026 | 14/10/2026 | <https://000011.awsfcaj.com/> |
| 5 | - **Thực hành:** lab CLI - quản lý tài nguyên từ EC2 bằng role | 15/10/2026 | 15/10/2026 | <https://000011.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 16/10/2026 | 16/10/2026 |  |

### Nội dung chi tiết:

#### IAM Role cho EC2 và AWS CLI

* **Những việc đã làm?**
  + Tìm hiểu IAM role, instance profile và temporary credential.
  + Tạo IAM role với các quyền cần thiết.
  + Tìm hiểu các lệnh AWS CLI thường dùng và cấu trúc lệnh.
  + Chạy lệnh AWS CLI trên EC2 bằng role đã gắn, không cần access key.
  + Kiểm tra role chỉ cho phép các hành động được cấp quyền.
  + Dùng AWS CLI để tạo và quản lý S3 bucket (tạo bucket, upload và xoá object, xoá bucket).
  + Dùng AWS CLI để tạo SNS topic, đăng ký email nhận thông báo và publish message.
  + Dùng AWS CLI để tạo IAM group, user và access key.
  + Dùng AWS CLI để tạo subnet và Internet Gateway cho VPC.

**Kết nối EC2 và kiểm tra AWS CLI**

![Kết nối SSH vào EC2 instance bằng MobaXterm](/images/1-Worklog/1.5-Week5/ec2-ssh-mobaxterm.png)

![Dùng AWS CLI để liệt kê S3 bucket và EC2 instance](/images/1-Worklog/1.5-Week5/cli-describe-instances.png)

**Quản lý S3 bằng AWS CLI**

![Tạo bucket, upload, xoá object và xoá bucket bằng AWS CLI](/images/1-Worklog/1.5-Week5/cli-s3-commands.png)

![Bucket được tạo bằng AWS CLI hiển thị trên S3 console](/images/1-Worklog/1.5-Week5/s3-bucket-console.png)

**Cấu hình SNS bằng AWS CLI**

![Tạo SNS topic, đăng ký email và nhận thông báo](/images/1-Worklog/1.5-Week5/cli-sns-email.png)

**Quản lý IAM bằng AWS CLI**

![Tạo IAM group, user và access key bằng AWS CLI](/images/1-Worklog/1.5-Week5/cli-iam-commands.png)

**Tạo subnet và Internet Gateway bằng AWS CLI**

![Tạo subnet bằng AWS CLI](/images/1-Worklog/1.5-Week5/cli-create-subnets.png)

![Tạo và gắn Internet Gateway vào VPC bằng AWS CLI](/images/1-Worklog/1.5-Week5/cli-internet-gateway.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Sai sót khá nhiều trong việc tạo profile EC2, do các settings của EC2 bị thay đổi khá nhiều, phải sử dụng các công cụ AI để hỗ trợ tạo lại 1 profile EC2 mới

---

### Kết quả đạt được tuần 5:

* Hiểu IAM role, instance profile và temporary credential.
* Gắn IAM role vào EC2 instance để gọi dịch vụ AWS mà không cần access key.
* Cấu hình AWS CLI và dùng các named profile.
* Dùng AWS CLI trên EC2 với role đã gắn để quản lý tài nguyên.
* Hiểu vì sao không nên lưu access key trên instance hoặc trong mã nguồn.
