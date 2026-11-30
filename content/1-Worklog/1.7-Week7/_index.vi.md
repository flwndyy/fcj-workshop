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
  + Tạo DB subnet group và RDS instance theo lab.
  + Kết nối database từ EC2 instance.
  + Chạy các truy vấn cơ bản và tạo snapshot thủ công.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

### Kết quả đạt được tuần 7:

* Hiểu cơ sở dữ liệu quan hệ trên RDS: engine, instance class, Multi-AZ và backup tự động.
* Tạo DB subnet group và RDS instance trong các private subnet.
* Giới hạn truy cập database bằng security group chỉ cho phép EC2 instance.
* Kết nối database từ EC2 và chạy các truy vấn cơ bản.
* Tìm hiểu snapshot và chi phí khi chạy database.
