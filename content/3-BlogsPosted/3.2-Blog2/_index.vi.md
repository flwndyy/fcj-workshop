---
title: "Blog 2: Giới thiệu AI Exam Maker"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Giới thiệu AI Exam Maker: Sinh câu hỏi hỗ trợ bởi AI và quản lý đề thi trên AWS

## 1. Bối cảnh & Thách thức trong việc chuẩn bị đề thi

Chuẩn bị một đề thi không chỉ là viết câu hỏi. Giáo viên phải chọn chủ đề phù hợp, cân đối các mức độ nhận thức, kiểm tra đáp án và phối hợp duyệt đề trong tổ bộ môn. Khi câu hỏi và tài liệu đề thi nằm rải rác trong nhiều tệp riêng lẻ, việc tái sử dụng nội dung và xác định phiên bản đã được duyệt trở nên khó khăn.

AI tạo sinh có thể đẩy nhanh việc soạn thảo câu hỏi, nhưng kết quả của nó vẫn cần được kiểm tra cẩn thận. Một câu hỏi do AI sinh ra có thể có đáp án sai, lời giải thích không nhất quán hoặc nội dung không khớp với mục tiêu học tập đã yêu cầu.

Nhóm chúng mình đang xây dựng **AI Exam Maker** để kết nối việc soạn thảo có AI hỗ trợ với một quy trình chuẩn bị đề thi được kiểm soát. Ứng dụng cung cấp chức năng sinh câu hỏi, ngân hàng câu hỏi tái sử dụng, duyệt câu hỏi, quản lý phiên bản đề thi, xuất bản và xuất tệp dành cho giáo viên THPT Việt Nam.

Dự án được phát triển trong chương trình FCJ/FCAJ, với **ngân sách credit AWS 200 USD cho phát triển và demo**. Ràng buộc này ảnh hưởng đến cả kiến trúc triển khai lẫn các biện pháp kiểm soát việc sử dụng AI.

## 2. Thiết kế kiến trúc: AI Exam Maker vận hành như thế nào

AI Exam Maker kết hợp frontend tĩnh, một API .NET, một worker bất đồng bộ và PostgreSQL. Các màn hình frontend và dịch vụ backend bao phủ quy trình từ sinh câu hỏi đến xuất bản và xuất đề thi.

![AI Exam Maker AWS architecture: Nginx, API, worker, PostgreSQL, SQS, Bedrock, Cognito, and deployment services](/images/3-BlogsPosted/ai-exam-maker/architecture.jpg)

*Hình 1. Kiến trúc AI Exam Maker đề xuất trên AWS Asia Pacific (Singapore).*

Kiến trúc gồm năm thành phần cốt lõi:

- **Phân phối frontend tĩnh:** Frontend dùng Next.js App Router, TypeScript và Tailwind CSS, được build ở dạng static export. Nginx trên instance EC2 phục vụ trực tiếp các tệp này và chuyển tiếp các request `/api/*` đến API .NET, nhờ đó ứng dụng web và API dùng chung một domain. Amazon S3 lưu các gói phát hành dùng trong quá trình triển khai.
- **Xác thực và phân quyền:** Amazon Cognito xử lý đăng nhập. API xác thực access token và kiểm tra vai trò, tổ bộ môn và trạng thái hoạt động của người dùng trong PostgreSQL. Việc phân quyền còn xét đến quyền sở hữu tài nguyên và trạng thái quy trình.
- **Backend và lưu trữ bền vững:** ASP.NET Core Web API trên .NET 10 hiện thực các nghiệp vụ, với Entity Framework Core đảm nhiệm việc lưu trữ. API và một .NET Worker riêng dùng chung một instance EC2. Amazon RDS for PostgreSQL chạy Single-AZ trong private subnet.
- **Sinh câu hỏi AI bất đồng bộ:** API tạo một job sinh câu hỏi và gửi định danh của nó vào Amazon SQS. Worker gọi Amazon Bedrock, xác thực phản hồi và lưu các câu hỏi được sinh ra ở dạng bản nháp. Frontend polling API để hiển thị trạng thái job. Cơ chế retry có kiểm soát và dead-letter queue hỗ trợ khôi phục khi lỗi.
- **Triển khai và kiểm soát vận hành:** Quy trình triển khai dùng GitHub Actions với OIDC và SSM Run Command, tránh dùng access key AWS dài hạn và truy cập SSH từ bên ngoài. Parameter Store cung cấp cấu hình nhạy cảm, IAM giới hạn quyền và CloudWatch hỗ trợ giám sát. Các alarm CloudWatch kết nối với Amazon SNS để gửi thông báo qua email.

Người dùng truy cập ứng dụng qua một domain trỏ đến Elastic IP của instance EC2. Nginx kết thúc HTTPS bằng chứng chỉ Let’s Encrypt.

Để phù hợp ngân sách demo, hệ thống không dùng CDN, Application Load Balancer, NAT Gateway hay Multi-AZ. Những lựa chọn này giới hạn tính sẵn sàng và cần được đánh giá lại nếu triển khai production ở quy mô lớn hơn.

## 3. Tham quan quy trình: Từ câu hỏi do AI sinh ra đến đề thi được xuất bản

Ứng dụng kết nối các khâu sinh câu hỏi, duyệt, phê duyệt, ghép đề và xuất bản thông qua các trạng thái quy trình rõ ràng.

**Bước 1 — Cấu hình yêu cầu sinh câu hỏi**

Giáo viên chọn môn học, khối lớp, chương, loại câu hỏi và mức độ nhận thức. Một ô ghi chú tự do cho phép bổ sung hướng dẫn thêm.

Trước khi chấp nhận yêu cầu, API kiểm tra quyền và hạn mức yêu cầu hằng ngày: **10 yêu cầu mỗi người dùng, mỗi yêu cầu tối đa 10 câu hỏi**. Worker cũng áp dụng giới hạn token cho từng người dùng và toàn hệ thống **trước mỗi lần gọi model**.

Giao diện cảnh báo người dùng không nhập dữ liệu cá nhân hoặc tài liệu có bản quyền. Điều này quan trọng vì inference profile `global.*` của Bedrock được cấu hình có thể định tuyến việc xử lý ra ngoài Singapore.

*[Chèn ảnh chụp màn hình form sinh câu hỏi và cảnh báo dữ liệu tại đây.]*

**Bước 2 — Xử lý yêu cầu ở chế độ nền**

API ghi nhận job và gửi một message vào SQS. Worker nhận job, gọi Bedrock, xác thực đầu ra và lưu kết quả.

Giao diện hiển thị các trạng thái chờ trong hàng đợi, đang chạy, thành công hoặc thất bại. Vì SQS có thể giao một message nhiều hơn một lần, worker dùng các cơ chế bảo vệ ở cấp job và các ràng buộc cơ sở dữ liệu để tránh xử lý trùng và ghi trùng.

*[Chèn ảnh chụp màn hình trạng thái job sinh câu hỏi tại đây.]*

**Bước 3 — Rà soát các câu hỏi được sinh ra**

Các câu hỏi do AI sinh ra vẫn ở dạng bản nháp. Giáo viên kiểm tra nội dung câu hỏi, các phương án trả lời, đáp án đúng, phần giải thích và ký hiệu toán học.

Bộ lọc trùng lặp tự động loại bỏ các câu lặp lại trong cùng lô được sinh ra và các câu trùng với ngân hàng câu hỏi hiện có của cùng môn học và chương. Trang job báo cáo số lượng đã bị loại bỏ, thay vì hiển thị cảnh báo trên từng câu hỏi.

Giáo viên phải chọn rõ ràng **“Đã rà soát” — “Reviewed”** trước khi gửi một câu hỏi do AI sinh ra để duyệt.

Một bước xác minh đáp án tùy chọn gọi lại model để giải câu hỏi một cách độc lập, không cho nó xem đáp án gốc. Hệ thống ghi nhận các đáp án khớp hay không khớp. Bước này áp dụng cho câu hỏi **trắc nghiệm, đúng/sai và trả lời ngắn**, không áp dụng cho tự luận. Nó cung cấp thêm một tín hiệu để rà soát chứ không phải bằng chứng về tính đúng đắn.

*[Chèn ảnh chụp màn hình thao tác rà soát, số lượng câu trùng và kết quả xác minh tại đây.]*

**Bước 4 — Duyệt câu hỏi trong tổ bộ môn**

Trưởng tổ bộ môn duyệt hoặc từ chối các câu hỏi được gửi lên. Câu hỏi bị từ chối sẽ được trả lại kèm phản hồi để chỉnh sửa.

Người dùng không thể duyệt nội dung của chính mình. Nếu tác giả là trưởng tổ, một trưởng tổ khác trong cùng tổ bộ môn sẽ thực hiện việc duyệt. Khi không có trưởng tổ nào khác, quản trị viên sẽ duyệt thay.

Các câu hỏi đã duyệt có thể được tái sử dụng trong tổ bộ môn.

*[Chèn ảnh chụp màn hình giao diện duyệt câu hỏi tại đây.]*

**Bước 5 — Ghép và gửi một phiên bản đề thi**

Giáo viên chọn câu hỏi từ ngân hàng câu hỏi và ghép thành đề thi. Trước khi một phiên bản đề thi có thể được gửi, **mọi câu hỏi trong đề phải được duyệt từ trước**. Vì vậy, việc duyệt đề thi không thay thế việc duyệt câu hỏi.

Việc gửi đề sẽ đóng băng nội dung của phiên bản thông qua các snapshot. Các chỉnh sửa sau đó trên câu hỏi gốc sẽ không âm thầm làm thay đổi đề thi đang được duyệt.

Sau đó, một trưởng tổ trong cùng tổ bộ môn hoặc một quản trị viên sẽ duyệt phiên bản hoặc trả lại kèm phản hồi. Tác giả không thể duyệt đề thi của chính mình.

*[Chèn ảnh chụp màn hình ghép đề, các kiểm tra duyệt và lịch sử phiên bản tại đây.]*

**Bước 6 — Xuất bản và xuất tệp**

Quản trị viên xuất bản một phiên bản đã duyệt. **Việc xuất bản đánh dấu một phiên bản đã duyệt là phiên bản chính thức; mỗi đề thi có tối đa một phiên bản được xuất bản tại một thời điểm.**

Chỉ các phiên bản **đã gửi, đã duyệt hoặc đã xuất bản** mới có thể được xuất tệp, tùy theo quyền truy cập. Bản MVP xuất PDF thông qua chức năng in của trình duyệt, với KaTeX hiển thị các công thức toán học.

Đề dành cho học sinh được dựng từ một danh sách trắng (whitelist) tường minh các trường được phép. Các trường đáp án và lời giải bị loại khỏi bản đó. Một tài liệu đáp án riêng có thể truy cập tùy theo quyền.

Ứng dụng hỗ trợ việc chuẩn bị và xuất tài liệu đề thi. Việc tổ chức thi trực tuyến, học sinh nộp bài và chấm điểm tự động nằm ngoài phạm vi.

*[Chèn ảnh chụp màn hình đề dành cho học sinh và tài liệu đáp án được ủy quyền tại đây.]*

## 4. Thách thức kỹ thuật & Đánh đổi trong thiết kế

**Giữ đầu ra của AI trong tầm kiểm soát của con người**

Việc kiểm tra đầu ra xác thực cấu trúc, bộ lọc trùng lặp tự động loại bỏ các câu hỏi lặp lại, và bước xác minh đáp án độc lập (tùy chọn) cung cấp thêm một tín hiệu rà soát cho các loại câu hỏi được hỗ trợ.

Giáo viên phải đánh dấu các câu hỏi do AI sinh ra là đã rà soát, và một người duyệt độc lập phê duyệt chúng trước khi dùng trong các đề thi đã gửi. Các lớp bảo vệ này giảm việc dùng nội dung được sinh ra mà không qua kiểm tra, nhưng không đảm bảo tính đúng đắn về mặt học thuật.

**Bảo toàn tính toàn vẹn của đề thi**

Duyệt câu hỏi, duyệt đề thi và xuất bản là các thao tác riêng biệt. Việc yêu cầu câu hỏi phải được duyệt trước khi gửi đề giúp một quyết định ở cấp đề thi không thể bỏ qua khâu duyệt câu hỏi.

Snapshot lưu lại chính xác nội dung đang được duyệt, trong khi quy tắc xuất bản xác định một phiên bản chính thức cho mỗi đề thi.

**Bảo vệ nội dung riêng tư và đáp án**

Quyền truy cập phụ thuộc vào vai trò, tổ bộ môn, quyền sở hữu và trạng thái nội dung. API thực thi các điều kiện này cho từng thao tác.

Việc xuất đề cho học sinh cũng áp dụng nguyên tắc tối thiểu hóa dữ liệu: chỉ sao chép các trường được phép vào bản có thể in, giữ đáp án ra ngoài tài liệu của học sinh.

**Xử lý retry mà không tạo nội dung trùng**

Các job nền phải chịu được việc message bị lặp, dịch vụ lỗi tạm thời và quá trình thực thi bị gián đoạn. Việc nhận job (claim), ràng buộc cơ sở dữ liệu, retry có giới hạn và theo dõi lỗi phối hợp với nhau để giữ cho việc xử lý có thể khôi phục.

Các cơ chế này ngăn việc thực thi lặp lại ghi cùng một kết quả hai lần. Việc lọc trùng ở cấp nội dung là một cơ chế riêng, loại bỏ các câu hỏi lặp lại câu khác trong lô được sinh ra hoặc trong ngân hàng câu hỏi hiện có.

**Cân bằng giữa khả năng truy cập inference và vị trí dữ liệu**

Global inference profile của Bedrock mang lại sự linh hoạt trong định tuyến, nên việc xử lý AI không bị giới hạn ở Singapore.

Giao diện làm lộ rõ sự đánh đổi này và cảnh báo giáo viên không nhập dữ liệu cá nhân hoặc tài liệu có bản quyền.

**Kiểm soát chi phí trong một triển khai nhỏ**

Việc dùng chung EC2 cho API và worker giảm chi phí hạ tầng nhưng tạo ra tài nguyên dùng chung và ranh giới lỗi chung. RDS Single-AZ cũng giới hạn tính sẵn sàng.

API giới hạn số yêu cầu sinh câu hỏi mỗi ngày và số câu hỏi mỗi yêu cầu. Worker kiểm tra giới hạn token trước mỗi lần gọi model, kể cả các lần gọi bổ sung để sửa lỗi hoặc xác minh đáp án. AWS Budgets cung cấp cảnh báo chi tiêu; nó không tự động dừng các dịch vụ.

## 5. Những điểm rút ra cho lập trình viên cloud và ứng dụng

AI Exam Maker minh họa một số bài học thực tế:

1. **Sinh nội dung bằng AI cần một quy trình có trách nhiệm giải trình.** Soạn thảo, giáo viên rà soát, duyệt độc lập, quản lý phiên bản và xuất bản, mỗi khâu đều có một mục đích riêng.
2. **Xử lý bất đồng bộ đòi hỏi quy tắc khôi phục rõ ràng.** Hàng đợi tách việc sinh câu hỏi khỏi các request tương tác, trong khi việc giao trùng message và retry cần được xử lý cẩn thận.
3. **Bảo mật bao gồm cả kiểm soát truy cập lẫn cách dựng đầu ra.** Quyền ở cấp tài nguyên bảo vệ nội dung, và việc xuất đề học sinh theo whitelist ngăn các trường đáp án lọt vào đề của học sinh.
4. **Các lựa chọn hạ tầng nên phơi bày rõ sự đánh đổi của chúng.** Một triển khai demo nhỏ có thể đơn giản hóa vận hành và giảm chi phí, đổi lại là những giới hạn về tính sẵn sàng và vị trí xử lý.

Dự án theo hướng ưu tiên câu hỏi trắc nghiệm trước. Mô hình dữ liệu, cơ chế xác thực và logic xuất tệp cũng hỗ trợ câu hỏi đúng/sai, trả lời ngắn và tự luận. Việc xác minh đáp án độc lập bằng AI có sẵn cho câu hỏi trắc nghiệm, đúng/sai và trả lời ngắn; tự luận cần con người đánh giá.

Các hướng mở rộng trong tương lai gồm sinh câu hỏi dựa trên tài liệu, tự động ghép đề từ blueprint, nhiều biến thể đề thi và xuất DOCX. Qua dự án này, nhóm chúng mình đang khám phá cách AWS và AI tạo sinh có thể hỗ trợ việc chuẩn bị đề thi trong khi giáo viên vẫn chịu trách nhiệm về chất lượng học thuật và các quyết định cuối cùng.

## Tài liệu tham khảo

- [Repository dự án AI Exam Bank](https://github.com/flwndyy/new-ai-exam-maker.git)
- [Amazon SQS standard queue delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- [AWS Budgets alerts and actions](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html)
