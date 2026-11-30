---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “FCAJ Meetup”

### Mục Đích Của Sự Kiện

- Nghe các kỹ sư và tech lead từ doanh nghiệp chia sẻ kinh nghiệm thực tế về Cloud và AI Agent
- Tìm hiểu cách xây dựng và vận hành AI Agent trên production với AWS, từ voice AI đến bảo mật và kiểm soát chi phí
- Kết nối với các diễn giả, cộng đồng và các bạn sinh viên

### Danh Sách Diễn Giả

- **Kiệt Trần** - Revve AI
- **Long Huỳnh** - Styl Solution
- **Thịnh Nguyễn** - Styl Solution
- **Xuân An** - Leader, AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead, ACB
- **Nghi Danh** - AWS Community Builder

### Nội Dung Nổi Bật

Buổi meetup diễn ra từ 09:00 đến 12:00 ngày 24/10/2026 tại lầu 26, Bitexco Financial Tower, với 5 session.

#### Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS

- Kiến trúc Voice AI, với bài toán chính là giảm độ trễ xuống khoảng 1,8 giây để cuộc trò chuyện diễn ra mượt mà.
- Live demo: AI gọi điện trực tiếp để phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt, rất tự nhiên.

#### Session 2: AWS Resource Access Manager

- Cách chia sẻ tài nguyên an toàn giữa các tài khoản trong AWS Organization.
- Lợi ích: tiết kiệm chi phí và gom cụm quản trị mạng.
- Kết hợp IAM policy với SCP để không ai vượt quá trần quyền hạn.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent

- Bộ giải pháp đánh giá an toàn hạ tầng từ sớm: review code Terraform và gắn trực tiếp vào pull request của GitLab/GitHub để bắt lỗi.
- Security Agent đóng vai người dùng thực để pentest tự động trên môi trường SIT/UAT trước khi deploy thật.

#### Session 4: Amazon Bedrock AgentCore

- Hai nền tảng đưa Agent lên production.
- **Agent Runtime:** chạy MicroVM trên EC2 Spot để tiết kiệm chi phí.
- **Memory:** phân tầng thành short-term đồng bộ và long-term bất đồng bộ để Agent hiểu sâu ngữ cảnh người dùng.

#### Session 5: Kiro Crew

- Cách cho AI Agent chạy 24/7 để hỗ trợ review code và kiểm tra hệ thống, kèm phần hỏi đáp kỹ thuật cuối giờ rất cuốn hút:
  - **Artifacts:** Kiro Crew có thể tự động thu thập dữ liệu việc làm thực tế và dựng biểu đồ thống kê ngay trong khung chat.
  - **Quản trị context window:** cơ chế Auto Compact khi ngữ cảnh chạm ngưỡng 70-90%, và tính năng Break down context để xem lượng token tiêu thụ của từng thành phần.
  - **Quản lý memory và guardrails:** dọn memory cũ để tránh chi phí phình to, và thiết lập lớp chặn bảo mật để AI không tự ý xóa hạ tầng hay làm lộ secret/credential của máy chủ.

### Những Gì Học Được

- Giảm độ trễ là chìa khóa để voice AI nghe tự nhiên.
- Quyền hạn cần có trần: kết hợp IAM policy với SCP để truy cập không vượt quá mức cho phép.
- Nên kiểm tra bảo mật từ sớm, từ review code đến pentest tự động trước khi deploy.
- Đưa Agent lên production là quản lý cả chi phí runtime, memory và kích thước context, không chỉ riêng model.
- AI Agent cần có guardrails để không thể xóa hạ tầng hay làm lộ credential.

### Trải nghiệm trong event

Được ngồi nghe các tech lead và kỹ sư từ doanh nghiệp chia sẻ, em thấy kiến thức ngoài thực tế rộng lớn và rất thú vị. Mỗi lần tham gia sự kiện như vậy, em lại thấy mình cần tự tin hơn trong giao lưu, chủ động kết nối và nỗ lực học hỏi nhiều hơn nữa, nhờ vậy "hành trình lên mây" của em sẽ hấp dẫn và có động lực hơn. Em xin chân thành cảm ơn các diễn giả và ban tổ chức đã tạo ra một sân chơi công nghệ tuyệt vời, cũng là nơi chia sẻ cho cộng đồng và các bạn sinh viên.

#### Một số hình ảnh khi tham gia sự kiện

![Ảnh chụp chung của các bạn tham dự FCAJ Meetup](/images/4-EventParticipated/4.3-Event3/event3-group-photo.jpg)

![Chụp ảnh cùng các bạn tại FCAJ Meetup](/images/4-EventParticipated/4.3-Event3/event3-selfie.jpg)
