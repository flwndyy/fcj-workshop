---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Xây dựng các tính năng chính của quy trình: duyệt, phê duyệt, ghép đề và xuất đề.
* Kiểm thử ứng dụng và sửa lỗi.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xây dựng state machine cho câu hỏi và đề thi, và nhật ký kiểm toán | 23/11/2026 | 23/11/2026 |  |
| 3 | - Xây dựng màn hình duyệt câu hỏi và duyệt đề thi | 24/11/2026 | 24/11/2026 |  |
| 4 | - Xây dựng worker xử lý job AI và màn hình theo dõi trạng thái job | 25/11/2026 | 25/11/2026 |  |
| 5 | - Xây dựng trình ghép đề và chức năng xuất đề thi | 26/11/2026 | 26/11/2026 |  |
| 6 | - Kiểm thử luồng chính, sửa lỗi và tổng kết tuần | 27/11/2026 | 27/11/2026 |  |

### Nội dung chi tiết:

#### AI Exam Maker: Lập trình tính năng và kiểm thử

* **Những việc đã làm?**
  + Xây dựng state machine cho câu hỏi và đề thi, và nhật ký kiểm toán.
  + Xây dựng các màn hình duyệt và phê duyệt câu hỏi, phiên bản đề thi.
  + Xây dựng worker xử lý job sinh câu hỏi AI và màn hình theo dõi trạng thái job.
  + Xây dựng trình ghép đề và chức năng xuất đề cho học sinh cùng tài liệu đáp án.
  + Kiểm thử luồng chính và sửa các lỗi phát hiện được.

* **Khó khăn gặp phải & cách giải quyết:**
  + Mặc dù các chức năng đã hoạt động bình thường, tuy nhiên chức năng sinh câu hỏi sử dụng AI lại gặp trục trặc ở AWS Bedrock, khiến cho chức năng k thể hoạt động được
  + Cách giải quyết: Đã thử tạo case xin được sử dụng các model của AWS Bedrock: Claude Haiku, Amazon Nova, mặc dù kết quả không quá khả quan

---

### Kết quả đạt được tuần 11:

* Xây dựng quy trình cho câu hỏi và đề thi với các trạng thái rõ ràng và nhật ký kiểm toán.
* Xây dựng các tính năng duyệt, phê duyệt, ghép đề và xuất đề.
* Xây dựng worker xử lý job AI bất đồng bộ và màn hình theo dõi job.
* Kiểm thử luồng chính end-to-end và sửa lỗi.
* Hiểu cách ứng dụng kết hợp với hạ tầng AWS do các thành viên khác dựng.
