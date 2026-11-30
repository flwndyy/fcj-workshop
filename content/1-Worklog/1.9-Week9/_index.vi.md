---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hiểu caching ở tầng dữ liệu (ElastiCache) và tại edge (CloudFront).
* Thực hành cả hai dịch vụ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu ElastiCache: Redis/Memcached và các chiến lược caching | 09/11/2026 | 09/11/2026 | <https://000061.awsfcaj.com/> |
| 3 | - **Thực hành:** lab ElastiCache - tạo cache cluster và kết nối từ EC2 | 10/11/2026 | 10/11/2026 | <https://000061.awsfcaj.com/> |
| 4 | - Tìm hiểu CloudFront: distribution, origin và cache behavior | 11/11/2026 | 11/11/2026 | <https://000094.awsfcaj.com/> |
| 5 | - **Thực hành:** lab CloudFront - phân phối nội dung từ S3 | 12/11/2026 | 12/11/2026 | <https://000094.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 13/11/2026 | 13/11/2026 |  |

### Nội dung chi tiết theo từng ngày:

#### 📌 Thứ 2 (09/11/2026) - Kiến thức nền tảng về ElastiCache

* **Hôm nay đã làm gì?**
  + Tìm hiểu ElastiCache cho Redis và Memcached.
  + Hiểu các chiến lược caching phổ biến và khi nào nên dùng cache.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 3 (10/11/2026) - Thực hành: ElastiCache

* **Hôm nay đã làm gì?**
  + Tạo ElastiCache cluster theo lab.
  + Kết nối cluster từ EC2 và thử đọc, ghi dữ liệu cache.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 4 (11/11/2026) - Kiến thức nền tảng về CloudFront

* **Hôm nay đã làm gì?**
  + Tìm hiểu CloudFront: distribution, origin và edge location.
  + Tìm hiểu cache behavior và invalidation.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 5 (12/11/2026) - Thực hành: CloudFront với S3

* **Hôm nay đã làm gì?**
  + Tạo CloudFront distribution với S3 origin.
  + Kiểm tra nội dung được phân phối từ edge và được cache.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

#### 📌 Thứ 6 (13/11/2026) - Tổng kết và ghi chú

* **Hôm nay đã làm gì?**
  + Tổng hợp kiến thức đã học trong tuần và sắp xếp ghi chú.
  + Viết worklog và dọn dẹp tài nguyên thử nghiệm để tránh phát sinh chi phí.

*[Chèn hình ảnh tại đây.]*

* **Khó khăn gặp phải & cách giải quyết:**
  + *(Ghi các khó khăn và cách xử lý tại đây.)*

---

### Kết quả đạt được tuần 9:

* Hiểu các chiến lược caching và khi nào nên dùng cache.
* Tạo ElastiCache cluster và kết nối từ EC2.
* Hiểu CloudFront: distribution, origin, edge location và cache behavior.
* Phân phối nội dung tĩnh từ S3 qua CloudFront.
* So sánh caching ở tầng dữ liệu (ElastiCache) với caching tại edge (CloudFront).
