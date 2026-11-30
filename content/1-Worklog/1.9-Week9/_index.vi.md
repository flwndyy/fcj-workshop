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
  + Tìm hiểu ElastiCache cho Redis và các chiến lược caching.
  + Cài đặt và cấu hình AWS CLI (`aws configure`) trên máy tính.
  + Tạo ElastiCache subnet group bằng console và bằng AWS CLI.
  + Tạo Redis cache cluster `my-cluster` bằng AWS CLI và kiểm tra trạng thái trên console.
  + Cấu hình security group cho Redis (cổng 6379).
  + Dùng `describe-cache-clusters` để xem thông tin node và endpoint của cluster.
  + Dùng Boto3 (Python) để tạo replication group ở chế độ cluster mode disabled và cluster mode enabled.
  + Tìm hiểu CloudFront: distribution, origin và edge location.

**Tạo ElastiCache subnet group**

![Tạo subnet group elasticache-subnet thành công trên console](/images/1-Worklog/1.9-Week9/elasticache-subnet-group-console.png)

![Lỗi khi tạo cache subnet group bằng AWS CLI](/images/1-Worklog/1.9-Week9/cli-subnet-group-errors.png)

![Tạo cache subnet group mysubnetgroup bằng AWS CLI thành công](/images/1-Worklog/1.9-Week9/cli-subnet-group-created.png)

**Tạo Redis cache cluster**

![Tạo cache cluster my-cluster bằng AWS CLI](/images/1-Worklog/1.9-Week9/cli-create-cache-cluster.png)

![Danh sách Redis OSS caches trên ElastiCache](/images/1-Worklog/1.9-Week9/redis-caches-list.png)

**Cấu hình security group cho Redis**

![Thêm inbound rule cho cổng 6379 trong security group](/images/1-Worklog/1.9-Week9/security-group-redis-6379.png)

**Xem thông tin cluster**

![Dùng describe-cache-clusters để xem thông tin node và endpoint](/images/1-Worklog/1.9-Week9/cli-describe-cache-clusters.png)

**Tạo replication group bằng Boto3**

![Tạo replication group ở chế độ cluster mode disabled bằng Python](/images/1-Worklog/1.9-Week9/python-cluster-mode-disabled.png)

![Tạo replication group ở chế độ cluster mode enabled bằng Python](/images/1-Worklog/1.9-Week9/python-cluster-mode-enabled.png)

![Chạy script UserAndUserGroups.py](/images/1-Worklog/1.9-Week9/python-user-groups.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Do thay đổi về giao diện, nên gặp khó khăn khi tạo cluster (disabled lẫn enabled), tuy nhiên với sự trợ giúp, đã có thể thực hiện được một cách đầy đủ
  + Mặc dù kết nối được vào Elasticache (disabed cluster lẫn enabled cluster), tuy nhiên lại không thể set/get string hay những phần ở sau workshop

---

### Kết quả đạt được tuần 9:

* Hiểu caching ở tầng dữ liệu và các chiến lược caching.
* Cài đặt và cấu hình AWS CLI trên máy tính.
* Tạo ElastiCache subnet group và Redis cache cluster bằng console và AWS CLI.
* Cấu hình security group cho Redis (cổng 6379) và xem endpoint của cluster.
* Dùng Boto3 để tạo replication group ở chế độ cluster mode disabled và enabled.
* Hiểu CloudFront: distribution, origin và edge location.
