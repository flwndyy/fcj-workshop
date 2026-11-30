---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu việc giám sát bằng metric, log và alarm.
* Thiết lập alarm cho các tài nguyên AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu CloudWatch: metric, log, dashboard và alarm | 02/11/2026 | 02/11/2026 | <https://000008.awsfcaj.com/> |
| 3 | - Tìm hiểu cách gửi log và custom metric | 03/11/2026 | 03/11/2026 | <https://000008.awsfcaj.com/> |
| 4 | - **Thực hành:** lab CloudWatch - tạo dashboard | 04/11/2026 | 04/11/2026 | <https://000008.awsfcaj.com/> |
| 5 | - **Thực hành:** tạo alarm và thông báo cho EC2 và RDS | 05/11/2026 | 05/11/2026 | <https://000008.awsfcaj.com/> |
| 6 | - Tổng kết và ghi chú | 06/11/2026 | 06/11/2026 |  |

### Nội dung chi tiết:

#### Amazon CloudWatch

* **Những việc đã làm?**
  + Tìm hiểu CloudWatch: metric, log và alarm.
  + Triển khai môi trường lab bằng CloudFormation stack `FCJ-CloudWatch-Workshop` (5 EC2 instance).
  + Xem các metric mặc định của EC2 như CPUUtilization và EBSWriteBytes.
  + Dùng metric math (`SEARCH`, `SORT`) để truy vấn và so sánh metric của nhiều instance.
  + Xem các metric do CloudWatch Agent gửi lên như `mem_used_percent`, `disk_used_percent` và `procstat_memory_rss`.
  + Đặt thời gian lưu (retention) là 1 tuần cho log group `/ec2/linux/var/log/messages`.
  + Tạo alarm `PythonApplicationErrorAlarm` và nhận thông báo qua Amazon SNS (xác nhận subscription qua email).

**Triển khai môi trường lab bằng CloudFormation**

![CloudFormation stack FCJ-CloudWatch-Workshop ở trạng thái CREATE_COMPLETE](/images/1-Worklog/1.8-Week8/cloudformation-stack.png)

**Xem metric EC2 trên CloudWatch**

![Metric EBSWriteBytes của các EC2 instance](/images/1-Worklog/1.8-Week8/ec2-metric-ebswritebytes.png)

![Đồ thị metric CPUUtilization và EBSWriteBytes](/images/1-Worklog/1.8-Week8/ec2-metrics-cpu-ebs.png)

**Truy vấn metric bằng Search và metric math**

![Dùng SEARCH để xem các metric disk_used_percent và mem_used_percent](/images/1-Worklog/1.8-Week8/search-disk-mem-used.png)

![Dùng SEARCH kết hợp SORT để lấy top 3 instance](/images/1-Worklog/1.8-Week8/math-search-sort-top3.png)

**Metric từ CloudWatch Agent**

![Metric procstat_memory_rss do CloudWatch Agent gửi lên](/images/1-Worklog/1.8-Week8/cwagent-procstat-memory.png)

**Cấu hình retention cho log group**

![Cập nhật retention của log group /ec2/linux/var/log/messages](/images/1-Worklog/1.8-Week8/log-group-retention.png)

**Tạo alarm và thông báo SNS**

![Tạo alarm PythonApplicationErrorAlarm thành công](/images/1-Worklog/1.8-Week8/python-error-alarm.png)

![Xác nhận subscription SNS thành công](/images/1-Worklog/1.8-Week8/sns-subscription-confirmed.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Không gặp quá nhiều khó khăn trong quá trình thực hiện

---

### Kết quả đạt được tuần 8:

* Hiểu metric, log và alarm của CloudWatch.
* Triển khai môi trường lab bằng CloudFormation và xem các metric mặc định của EC2.
* Dùng Search và metric math để truy vấn, so sánh metric của nhiều instance.
* Xem các metric từ CloudWatch Agent (bộ nhớ, ổ đĩa, tiến trình).
* Cấu hình retention cho log group để kiểm soát chi phí lưu log.
* Tạo alarm dựa trên log và nhận thông báo qua Amazon SNS.
