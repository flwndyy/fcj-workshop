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

### Nội dung chi tiết theo từng ngày:

#### 📌 Thứ 2 (12/10/2026) - IAM role và instance profile

* **Hôm nay đã làm gì?**
  + Tìm hiểu IAM role, instance profile và temporary credential.
  + Hiểu vì sao role an toàn hơn access key dài hạn.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 3 (13/10/2026) - Thực hành: gắn role vào EC2

* **Hôm nay đã làm gì?**
  + Tạo IAM role với các quyền cần thiết.
  + Gắn role vào EC2 instance thông qua instance profile.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 4 (14/10/2026) - Lệnh AWS CLI và profile

* **Hôm nay đã làm gì?**
  + Tìm hiểu các lệnh AWS CLI thường dùng và cấu trúc lệnh.
  + Cấu hình named profile và Region mặc định.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 5 (15/10/2026) - Thực hành: dùng CLI với role

* **Hôm nay đã làm gì?**
  + Chạy lệnh AWS CLI trên EC2 bằng role đã gắn, không cần access key.
  + Kiểm tra role chỉ cho phép các hành động được cấp quyền.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 6 (16/10/2026) - Tổng kết và ghi chú

* **Hôm nay đã làm gì?**
  + Tổng hợp kiến thức đã học trong tuần và sắp xếp ghi chú.
  + Viết worklog và dọn dẹp tài nguyên thử nghiệm để tránh phát sinh chi phí.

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
