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

### Nội dung chi tiết theo từng ngày:

#### 📌 Thứ 2 (26/10/2026) - Kiến thức nền tảng về RDS

* **Hôm nay đã làm gì?**
  + Tìm hiểu RDS: database engine, instance class và loại storage.
  + Hiểu triển khai Multi-AZ và backup tự động.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 3 (27/10/2026) - DB subnet group và bảo mật

* **Hôm nay đã làm gì?**
  + Tìm hiểu DB subnet group và vì sao database nên nằm trong private subnet.
  + Lên kế hoạch security group chỉ cho phép EC2 instance kết nối.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 4 (28/10/2026) - Thực hành: tạo RDS instance

* **Hôm nay đã làm gì?**
  + Tạo DB subnet group và RDS instance theo lab.
  + Cấu hình kích thước instance, storage và thời gian lưu backup.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 5 (29/10/2026) - Thực hành: kết nối từ EC2

* **Hôm nay đã làm gì?**
  + Kết nối database từ EC2 instance.
  + Chạy các truy vấn cơ bản và tạo snapshot thủ công.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 6 (30/10/2026) - Tổng kết và ghi chú

* **Hôm nay đã làm gì?**
  + Tổng hợp kiến thức đã học trong tuần và sắp xếp ghi chú.
  + Viết worklog và dọn dẹp tài nguyên thử nghiệm để tránh phát sinh chi phí.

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
