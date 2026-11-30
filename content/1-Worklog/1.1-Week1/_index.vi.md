---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Kết nối, làm quen với các thành viên trong First Cloud AI Journey.
* Hiểu các dịch vụ cơ bản của AWS, cách dùng Console, quản lý chi phí và tạo yêu cầu hỗ trợ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Làm quen với các thành viên FCAJ <br> - Đọc và lưu ý các nội quy, quy định tại đơn vị thực tập | 14/09/2026 | 14/09/2026 | |
| 3 | - Tìm hiểu AWS và các loại dịch vụ <br>&emsp; + Compute <br>&emsp; + Storage <br>&emsp; + Networking <br>&emsp; + Database | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tạo AWS account và nhận credits từ các hoạt động Explore AWS | 16/09/2026 | 16/09/2026 | <https://aws.amazon.com/free/> |
| 5 | - Tìm hiểu AWS Management Console <br> - Học cách quản lý chi phí bằng AWS Budgets | 17/09/2026 | 17/09/2026 | <https://aws.amazon.com/console/> <br> <https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html> |
| 6 | - Học cách tạo ticket/case hỗ trợ với AWS Support | 18/09/2026 | 18/09/2026 | <https://docs.aws.amazon.com/awssupport/latest/user/case-management.html> |

### Nội dung chi tiết:

#### Làm quen và nội quy thực tập

* **Những việc đã làm?**
  + Gặp gỡ các thành viên, mentor FCAJ và tìm hiểu cách chương trình vận hành.
  + Đọc và ghi chú nội quy, quy định tại đơn vị thực tập.
  + Tạo account AWS, Nhận 100$ credits
  + Học cách quản lí chi phí thông qua AWS Budgets
  + Biết được cách tạo ticket/case hỗ trợ với AWS Support

![Danh sách AWS credits đang hoạt động](/images/1-Worklog/1.1-Week1/aws-credits.png)

![Lịch sử case trong AWS Support Center](/images/1-Worklog/1.1-Week1/aws-support-cases.png)

* **Khó khăn gặp phải & cách giải quyết:**
  + Không thể nhận được credit của AWS Bedrock do không được duyệt use-case khi xài model của Claude (Haiku)

    ![Lỗi khi gửi use case details cho Anthropic trên Amazon Bedrock](/images/1-Worklog/1.1-Week1/bedrock-anthropic-error.png)

  + Cách giải quyết: Sử dụng các model khác, mặc dù không thể test playground, tuy nhiên vẫn nhận được credit

---

### Kết quả đạt được tuần 1:

* Làm quen với các thành viên, mentor FCAJ và nắm được nội quy, quy định tại đơn vị thực tập.
* Hiểu AWS là gì và nắm được các nhóm dịch vụ cơ bản: Compute, Storage, Networking, Database.
* Đã tạo AWS account và nhận 100$ credits từ các hoạt động Explore AWS.
* Biết cách quản lý chi phí bằng AWS Budgets để tránh phát sinh chi phí ngoài ý muốn.
* Biết cách tạo ticket/case hỗ trợ với AWS Support Center.
* Làm quen với AWS Management Console.
* Hiểu rằng một số model trên Amazon Bedrock (như Claude của Anthropic) yêu cầu duyệt use-case trước khi dùng; khi chưa được duyệt, có thể dùng model khác để vẫn nhận được credit.
