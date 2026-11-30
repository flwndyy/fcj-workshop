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

### Nội dung chi tiết:

#### Caching với Amazon ElastiCache và CloudFront

* **Những việc đã làm?**
  + Tìm hiểu ElastiCache cho Redis và Memcached.
  + Tạo ElastiCache cluster theo lab.
  + Tìm hiểu CloudFront: distribution, origin và edge location.
  + Tạo CloudFront distribution với S3 origin.
  + Kiểm tra nội dung được phân phối từ edge và được cache.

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
