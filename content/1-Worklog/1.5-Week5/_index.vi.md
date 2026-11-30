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

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

### Kết quả đạt được tuần 5:

* Hiểu IAM role, instance profile và temporary credential.
* Gắn IAM role vào EC2 instance để gọi dịch vụ AWS mà không cần access key.
* Cấu hình AWS CLI và dùng các named profile.
* Dùng AWS CLI trên EC2 với role đã gắn để quản lý tài nguyên.
* Hiểu vì sao không nên lưu access key trên instance hoặc trong mã nguồn.
