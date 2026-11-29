---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần này liệt kê ba bài blog được viết trong quá trình thực tập, gồm một dịch vụ bảo mật mới của AWS, dự án AI Exam Maker xây dựng trên AWS, và một phương án triển khai frontend khi chưa thể dùng CloudFront.

### [Blog 1 - AWS Continuum cho lỗ hổng mã nguồn](3.1-Blog1/)

Blog này giới thiệu **AWS Continuum for code vulnerabilities**, dịch vụ chính thức ra mắt (general availability) ngày 22/10/2026. Thay vì chỉ xếp hạng các phát hiện theo nhãn mức độ nghiêm trọng, dịch vụ kết hợp mã nguồn với ngữ cảnh môi trường AWS để đánh giá lỗ hổng có thật sự bị khai thác được hay không, đưa ra bằng chứng và đề xuất bản vá dưới dạng pull request để kỹ sư xem xét. Bài viết đi qua quy trình bốn bước cùng các màn hình Overview, Issues, Risk assessment, Remediation, và nhìn lại vai trò của con người trong quyết định cuối cùng.

### [Blog 2 - Giới thiệu AI Exam Maker](3.2-Blog2/)

Blog này trình bày **AI Exam Maker**, ứng dụng web giúp giáo viên THPT Việt Nam soạn câu hỏi thi bằng AI tạo sinh trên AWS, trong ngân sách credit 200 USD. Bài giải thích kiến trúc (frontend tĩnh Next.js do Nginx phục vụ trên EC2, API và worker .NET, RDS PostgreSQL, SQS, Bedrock và Cognito) cùng quy trình sáu bước từ sinh câu hỏi bằng AI, giáo viên rà soát, tổ bộ môn duyệt, đến quản lý phiên bản đề thi, xuất bản và xuất tệp. Bài cũng bàn về các đánh đổi thiết kế như giữ đầu ra AI dưới sự kiểm soát của con người, toàn vẹn đề thi, an toàn khi retry và kiểm soát chi phí.

### [Blog 3 - Khi CloudFront chưa thể sử dụng](3.3-Blog3/)

Blog này mô tả phương án thay thế để triển khai frontend tĩnh khi chưa thể dùng CloudFront: **GitHub Actions → Amazon S3 → AWS Systems Manager → EC2 → Nginx**. Nội dung gồm artifact phát hành theo phiên bản kèm checksum, chuyển phiên bản bằng symlink `current` để rollback nhanh, xác thực không cần access key bằng GitHub OIDC, quản trị EC2 không cần SSH qua Systems Manager, các lỗi thường gặp và những đánh đổi so với CloudFront.
