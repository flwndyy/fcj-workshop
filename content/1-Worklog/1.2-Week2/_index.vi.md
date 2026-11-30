---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Hiểu các khái niệm IAM và nguyên tắc least privilege.
* Thực hành IAM: user, group, role và policy.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Ôn lại tuần 1; tìm hiểu khái niệm IAM: user, group, role, policy | 21/09/2026 | 21/09/2026 |  |
| 3 | - Tìm hiểu cấu trúc policy (JSON) và nguyên tắc least privilege | 22/09/2026 | 22/09/2026 | <https://000002.awsfcaj.com/> |
| 4 | - **Thực hành:** lab IAM - tạo user, group và gắn policy | 23/09/2026 | 23/09/2026 | <https://000002.awsfcaj.com/> |
| 5 | - **Thực hành:** bật MFA, kiểm tra quyền với các user khác nhau | 24/09/2026 | 24/09/2026 | <https://000002.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 25/09/2026 | 25/09/2026 |  |

### Nội dung chi tiết:

#### Quản lý danh tính và quyền truy cập (IAM)

* **Những việc đã làm?**
  + Ôn lại tuần 1 và tìm hiểu các khái niệm cốt lõi của IAM: user, group, role, policy.
  + Đọc cấu trúc JSON của policy: Effect, Action, Resource và Condition.
  + Tạo IAM user và group theo lab.
  + Bật MFA cho các user.
  + Đăng nhập bằng các user khác nhau để kiểm tra mỗi user chỉ có đúng quyền được cấp.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

### Kết quả đạt được tuần 2:

* Hiểu các khái niệm IAM: user, group, role, policy và cách quyền được đánh giá.
* Nắm cấu trúc của một IAM policy (JSON) và áp dụng nguyên tắc least privilege.
* Tạo IAM user, group và gắn các policy có sẵn cũng như policy tự viết.
* Bật MFA và kiểm tra mỗi user chỉ có đúng quyền được cấp.
* Hiểu vì sao không nên dùng tài khoản root cho công việc hằng ngày.
