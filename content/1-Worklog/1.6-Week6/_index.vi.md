---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Hiểu lưu trữ S3: bucket, object, storage class và kiểm soát truy cập.
* Thực hành S3 với bucket policy và versioning.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu S3: bucket, object và storage class | 19/10/2026 | 19/10/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Tìm hiểu bucket policy, kiểm soát truy cập và versioning | 20/10/2026 | 20/10/2026 | <https://000057.awsfcaj.com/> |
| 4 | - **Thực hành:** lab S3 - tạo bucket và upload object | 21/10/2026 | 21/10/2026 | <https://000057.awsfcaj.com/> |
| 5 | - **Thực hành:** cấu hình bucket policy và truy cập từ EC2 | 22/10/2026 | 22/10/2026 | <https://000057.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 23/10/2026 | 23/10/2026 |  |

### Nội dung chi tiết:

#### Amazon S3

* **Những việc đã làm?**
  + Tìm hiểu các khái niệm S3: bucket, object, key và mô hình độ bền dữ liệu.
  + Tìm hiểu bucket policy và Block Public Access.
  + Tạo bucket và upload object từ console lẫn CLI.
  + Cấu hình bucket policy theo lab.
  + Truy cập bucket từ EC2 thông qua IAM role.

**Tạo S3 bucket**

![Tạo bucket doc-example-bucket-111-fmucfcaj thành công](/images/1-Worklog/1.6-Week6/s3-bucket-created.png)

**Upload object**

![Upload file test.html lên bucket thành công](/images/1-Worklog/1.6-Week6/s3-upload-succeeded.png)

**Truy cập object**

![Truy cập file test.html trong bucket từ trình duyệt](/images/1-Worklog/1.6-Week6/s3-object-access.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Không thể sử dụng được dịch vụ CloudFront do account chưa được verify, case support không hỗ trợ

    ![Lỗi account phải được verify trước khi thêm tài nguyên CloudFront](/images/1-Worklog/1.6-Week6/cloudfront-verify-error.png)

---

### Kết quả đạt được tuần 6:

* Hiểu các khái niệm S3: bucket, object, storage class và mô hình độ bền dữ liệu.
* Tạo bucket, upload object và quản lý qua console lẫn CLI.
* Cấu hình bucket policy và chặn truy cập công khai.
* Bật versioning và hiểu cách nó bảo vệ khi xoá nhầm.
* Truy cập S3 từ EC2 instance bằng IAM role.
