---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# AI EXAM MAKER – Nền tảng sinh câu hỏi hỗ trợ bởi AI và quản lý đề thi

## Kiến trúc AWS tối ưu chi phí cho việc sinh câu hỏi AI bất đồng bộ và duyệt đề thi cấp tổ bộ môn

---

### 1. Tóm tắt điều hành

#### 1.1. Giới thiệu

AI Exam Maker là một ứng dụng web giúp giáo viên THPT Việt Nam chuẩn bị đề thi với sự hỗ trợ của AI tạo sinh. Giáo viên chọn môn học, khối lớp, chương, loại câu hỏi và mức độ nhận thức, có thể thêm một ghi chú ngắn, và hệ thống sinh các câu hỏi nháp ở chế độ nền thông qua Amazon Bedrock. Các câu hỏi được sinh ra sẽ được xác thực, lọc trùng, có thể được xác minh bằng một lần gọi model thứ hai, và lưu ở dạng bản nháp để giáo viên phải rà soát trước khi gửi duyệt.

Các câu hỏi đã duyệt tạo thành một ngân hàng câu hỏi tái sử dụng cho từng tổ bộ môn. Giáo viên ghép đề thi từ ngân hàng này, và mỗi đề thi được quản lý theo phiên bản: khi gửi một phiên bản, nội dung của nó được đóng băng thành snapshot, trưởng tổ bộ môn duyệt, và quản trị viên xuất bản phiên bản chính thức. Các phiên bản đã duyệt có thể được xuất thành đề cho học sinh và một tài liệu đáp án riêng. Toàn bộ quy trình chạy trên AWS trong ngân sách credit 200 USD cho phát triển và demo.

#### 1.2. Vai trò người dùng

- **Giáo viên:** Sinh câu hỏi bằng AI trong hạn mức hằng ngày, quản lý câu hỏi và đề thi của mình, và gửi chúng để duyệt.
- **Trưởng tổ bộ môn:** Có mọi quyền của giáo viên và duyệt các câu hỏi và phiên bản đề thi do các thành viên khác trong cùng tổ bộ môn tạo ra.
- **Quản trị viên:** Quản lý người dùng, tổ bộ môn, môn học và chương; xuất bản và hủy xuất bản các phiên bản đề thi; xem nhật ký kiểm toán và mức sử dụng AI; duyệt nội dung khi không còn trưởng tổ nào khác. Quản trị viên không tạo câu hỏi hay đề thi.

#### 1.3. Phạm vi chức năng

- Đăng nhập bằng Amazon Cognito (Authorization Code + PKCE), ba vai trò, phân quyền theo tổ bộ môn
- Tài khoản người dùng do quản trị viên quản lý, tắt tự đăng ký
- Sinh câu hỏi bằng AI theo môn học, khối lớp, chương, loại câu hỏi, mức độ nhận thức và ghi chú của giáo viên
- Job sinh câu hỏi bất đồng bộ qua Amazon SQS và một worker riêng, với polling trạng thái job
- Xác thực cấu trúc, lọc trùng lặp và xác minh đáp án độc lập (tùy chọn) đối với đầu ra của AI
- Ngân hàng câu hỏi với quy trình duyệt (nháp, đã gửi, đã duyệt, bị từ chối, lưu trữ) và theo dõi các lần chỉnh sửa
- Ghép đề thi, phiên bản đề thi với snapshot nội dung, duyệt phiên bản và xuất bản
- Xuất đề học sinh và tài liệu đáp án (PDF qua trình duyệt, KaTeX cho công thức)
- Nhật ký kiểm toán cho mọi thay đổi trạng thái, theo dõi hạn mức AI và token, báo cáo mức sử dụng AI và chi phí ước tính
- Triển khai trên AWS với CI/CD, giám sát, alarm và cảnh báo ngân sách

#### 1.4. Giới hạn phạm vi đề xuất

Giai đoạn này cung cấp một môi trường demo tối ưu chi phí trong một AWS Region duy nhất. Việc tải tài liệu lên làm ngữ cảnh cho AI, tự động ghép đề từ blueprint, nhiều biến thể đề thi, xuất DOCX, tổ chức thi trực tuyến, học sinh nộp bài và chấm điểm tự động nằm ngoài phạm vi. Hệ thống triển khai dùng một instance EC2 và cơ sở dữ liệu Single-AZ, không có load balancer, NAT Gateway hay CDN, nên không được thiết kế cho mức sẵn sàng cấp production.

---

### 2. Mục tiêu dự án

#### 2.1. Mục tiêu chung

Xây dựng một ứng dụng web hoạt động được trên AWS, cho phép giáo viên soạn câu hỏi thi nháp bằng AI, rà soát và duyệt chúng trong tổ bộ môn, ghép các đề thi có phiên bản và xuất đề thi chính thức, đồng thời kiểm soát chi phí AI và việc xử lý dữ liệu trong ngân sách 200 USD.

#### 2.2. Mục tiêu cụ thể

- Sinh câu hỏi nháp bằng Amazon Bedrock thông qua một job bất đồng bộ không làm nghẽn giao diện người dùng.
- Xác thực mọi phản hồi của AI theo schema của từng loại câu hỏi trước khi lưu.
- Loại bỏ các câu hỏi được sinh ra trùng với câu hỏi hiện có trong cùng môn học và chương.
- Yêu cầu giáo viên đánh dấu các câu hỏi do AI sinh ra là đã rà soát trước khi gửi chúng.
- Thực thi việc duyệt cấp tổ bộ môn, trong đó không người dùng nào được duyệt nội dung của chính mình.
- Đóng băng nội dung đề thi khi gửi bằng snapshot và content hash, để các chỉnh sửa câu hỏi sau đó không làm thay đổi các phiên bản đã gửi.
- Cho phép tối đa một phiên bản được xuất bản cho mỗi đề thi tại mọi thời điểm.
- Xuất đề học sinh từ một whitelist các trường được phép để đáp án không bao giờ xuất hiện trong đó.
- Thực thi hạn mức AI và giới hạn token cho từng người dùng và toàn hệ thống trước mỗi lần gọi model.
- Triển khai bằng GitHub Actions dùng OIDC và SSM Run Command, không dùng access key dài hạn hay SSH.
- Giám sát hệ thống bằng alarm CloudWatch, thông báo email qua SNS và cảnh báo AWS Budgets.

#### 2.3. Tiêu chí hoàn thành

| Nhóm tiêu chí | Kết quả cần đạt |
| --- | --- |
| **Quy trình nghiệp vụ** | Luồng demo chính chạy trọn vẹn: giáo viên sinh câu hỏi, rà soát và gửi; trưởng tổ duyệt; giáo viên ghép và gửi đề thi; trưởng tổ duyệt đề; quản trị viên xuất bản; đề học sinh và tài liệu đáp án được xuất. |
| **Xử lý AI** | Job chuyển qua các trạng thái Queued, Running, Succeeded hoặc Failed; message SQS lặp lại không tạo câu hỏi trùng; hạn mức và giới hạn token được thực thi. |
| **Phân quyền** | Ba vai trò và phạm vi tổ bộ môn tuân theo ma trận phân quyền; việc tự duyệt bị từ chối; tài liệu đáp án chỉ hiển thị với người dùng được phép. |
| **Toàn vẹn đề thi** | Các phiên bản đã gửi là bất biến; mọi câu hỏi phải được duyệt trước khi gửi phiên bản đề thi; mỗi đề thi chỉ có một phiên bản được xuất bản. |
| **Triển khai Cloud** | Cognito, EC2, RDS, SQS, Bedrock và Parameter Store chạy ở ap-southeast-1; frontend và backend được triển khai qua CI/CD; việc khôi phục cơ sở dữ liệu đã được kiểm thử một lần. |
| **Vận hành & chi phí** | 10 alarm CloudWatch và cảnh báo ngân sách ở mức 50%, 80% và 100% đang hoạt động; tổng chi tiêu nằm trong 200 USD. |

---

### 3. Phát biểu vấn đề

#### 3.1. Viết câu hỏi thủ công chậm

Viết các câu hỏi khớp với một chương và mức độ nhận thức tốn rất nhiều thời gian cho mỗi đề thi. AI Exam Maker sinh các câu hỏi nháp từ các tham số có cấu trúc để giáo viên bắt đầu từ một bản nháp thay vì một trang trống.

#### 3.2. Câu hỏi và tệp đề thi nằm rải rác

Câu hỏi và đề thi thường được lưu trong các tài liệu riêng lẻ, gây khó khăn cho việc tái sử dụng và theo dõi phiên bản. AI Exam Maker giữ các câu hỏi trong một ngân hàng dùng chung, có thể tìm kiếm, và quản lý mỗi đề thi qua các phiên bản được đánh số.

#### 3.3. Đầu ra của AI chưa được kiểm chứng

Các câu hỏi được sinh ra có thể chứa đáp án sai hoặc lời giải thích không khớp với câu hỏi. AI Exam Maker xác thực cấu trúc, có thể xác minh đáp án bằng một lần gọi model độc lập, và luôn yêu cầu giáo viên rà soát và tổ bộ môn duyệt.

#### 3.4. Trạng thái duyệt không rõ ràng

Khi không có quy trình được định nghĩa, rất khó biết câu hỏi và đề thi nào đã được duyệt và bởi ai. AI Exam Maker dùng các state machine tường minh và ghi lại mọi chuyển trạng thái trong nhật ký kiểm toán.

#### 3.5. Nguy cơ lộ đáp án

Một tệp đề thi chuẩn bị cho học sinh có thể vô tình chứa đáp án. AI Exam Maker chỉ dựng đề học sinh từ các trường được phép và phục vụ tài liệu đáp án thông qua một endpoint riêng có kiểm tra quyền.

#### 3.6. Các yêu cầu AI chạy lâu

Việc gọi một mô hình ngôn ngữ có thể mất hàng chục giây và có thể lỗi tạm thời. AI Exam Maker gửi các yêu cầu sinh câu hỏi vào Amazon SQS và xử lý chúng trong một worker với retry, dead-letter queue và cơ chế khôi phục các job bị treo.

#### 3.7. Chi phí AI biến động trong một ngân sách cố định

Mức sử dụng AI tăng theo số lượng yêu cầu và được tính phí theo token, trong khi dự án có một khoản credit cố định. AWS Budgets chỉ gửi cảnh báo, nên AI Exam Maker thực thi hạn mức yêu cầu và giới hạn token ngay trong ứng dụng.

---

### 4. Kiến trúc giải pháp

AI Exam Maker dùng một kiến trúc AWS gọn nhẹ ở Region ap-southeast-1 (Singapore). Một instance EC2 duy nhất chạy Nginx, API .NET và worker AI. Nginx phục vụ frontend tĩnh và chuyển tiếp các request API, Amazon RDS for PostgreSQL lưu dữ liệu trong private subnet, Amazon SQS tách rời các job AI, và Amazon Bedrock sinh câu hỏi. Load balancer, NAT Gateway, CDN và triển khai Multi-AZ được chủ động loại bỏ để phù hợp ngân sách.

#### 4.1. Nguyên tắc thiết kế

- Frontend là static export, không có server Node.js; mọi dữ liệu đi qua REST API.
- Việc phân quyền do backend quyết định dựa trên bản ghi người dùng trong PostgreSQL (vai trò, tổ bộ môn, trạng thái hoạt động), không chỉ dựa vào các claim trong token.
- Mọi lệnh gọi AI đều đi qua SQS và một worker idempotent; đầu ra của AI không được tin cậy và luôn được lưu ở dạng bản nháp.
- Các phiên bản đề thi đã gửi không bao giờ bị sửa tại chỗ, và việc xuất tệp chỉ đọc từ snapshot.
- Không có access key dài hạn và không có SSH từ bên ngoài; các dịch vụ dùng IAM role theo nguyên tắc quyền tối thiểu.
- Chi phí đặt lên hàng đầu: ưu tiên các dịch vụ managed có free tier, và các đánh đổi về tính sẵn sàng được chấp nhận và ghi lại.

#### 4.2. Các thành phần giải pháp

| Thành phần | Vai trò trong hệ thống |
| --- | --- |
| **Frontend** | **Next.js** App Router với TypeScript, Tailwind CSS, TanStack Query và **KaTeX**, được build dạng static export và phục vụ bởi Nginx. |
| **DNS & Domain** | Một bản ghi A tại nhà cung cấp domain trỏ `app.<domain>` đến **Elastic IP** của instance EC2; không dùng Route 53. |
| **Mạng (VPC)** | Một **VPC** với public subnet cho EC2 và các private subnet cho RDS, một **Internet Gateway** và các **Security Group**; không có NAT Gateway. |
| **Compute (EC2)** | **EC2 t4g.small** (ARM64) chạy **Nginx** với chứng chỉ **Let’s Encrypt**, **API .NET 10** và **.NET Worker** dưới systemd. |
| **Xác thực** | User Pool **Amazon Cognito** với ba nhóm, Managed Login và tắt tự đăng ký. |
| **Cơ sở dữ liệu** | **Amazon RDS for PostgreSQL 16** (db.t4g.micro, Single-AZ, mã hóa, bắt buộc TLS, sao lưu tự động). |
| **Hàng đợi bất đồng bộ** | Standard queue **Amazon SQS** cho các job AI với **dead-letter queue** sau 3 lần nhận. |
| **Mô hình AI** | **Amazon Bedrock** Converse API với Claude Haiku 4.5 cho phát triển và Claude Sonnet 4.6 cho demo, thông qua các inference profile `global.*`. |
| **Cấu hình & bí mật** | **SSM Parameter Store** với khóa **KMS** do AWS quản lý cho chuỗi kết nối, model ID, hạn mức và các ID của Cognito. |
| **Giám sát & chi phí** | Log **Amazon CloudWatch** (lưu 7 ngày) và 10 alarm, thông báo email qua **Amazon SNS**, và cảnh báo **AWS Budgets**. |
| **CI/CD & quản trị** | **GitHub Actions** với OIDC role, **Amazon S3** cho các gói phát hành, **SSM Run Command** để triển khai, và **Session Manager** thay cho SSH. |

#### 4.3. Các bước trong quy trình chính

1. Một **người dùng** mở `https://app.<domain>`; domain phân giải đến Elastic IP, và request đi vào VPC qua **Internet Gateway**.
2. **Nginx** trên instance EC2 kết thúc HTTPS và trả về frontend tĩnh.
3. Người dùng đăng nhập qua **Amazon Cognito** và nhận một access token.
4. Trình duyệt gọi `/api/*`; Nginx chuyển tiếp request đến **API .NET**, API xác thực token và tải vai trò, tổ bộ môn của người dùng từ **RDS PostgreSQL**.
5. Khi giáo viên yêu cầu sinh câu hỏi, API kiểm tra quyền và hạn mức, tạo một job trong cơ sở dữ liệu và gửi ID của job vào **Amazon SQS**.
6. **.NET Worker** nhận message, claim job và gọi **Amazon Bedrock**; nó kiểm tra giới hạn token trước mỗi lần gọi model.
7. Worker xác thực phản hồi, loại bỏ trùng lặp, xác minh đáp án (tùy chọn) và lưu các câu hỏi nháp cùng kết quả job trong một transaction cơ sở dữ liệu. Frontend polling trạng thái job.
8. Việc duyệt, ghép đề, xuất bản và xuất tệp chạy thông qua API và cơ sở dữ liệu.
9. API và worker đọc cấu hình và bí mật từ **Parameter Store** được mã hóa bằng **AWS KMS**, và gửi log đến **Amazon CloudWatch**, nơi các alarm thông báo cho nhóm qua **Amazon SNS**.
10. Để triển khai, **GitHub Actions** assume một **IAM** role thông qua OIDC, tải bản build lên **Amazon S3** và kích hoạt **SSM Run Command**; instance EC2 tải bản phát hành về, chạy migration cơ sở dữ liệu, chuyển sang bản phát hành đang hoạt động và khởi động lại các dịch vụ. Quản trị viên truy cập instance qua **Session Manager**.

#### 4.4. Sơ đồ kiến trúc tổng thể

![AI Exam Maker AWS architecture showing EC2, RDS, SQS, Bedrock, Cognito, and deployment services](/images/2-Proposal/ai-exam-maker-architecture.jpg)

*Hình 1. Kiến trúc AWS của AI Exam Maker (MVP)*

#### 4.5. Bảo mật, khả năng quan sát & kiểm soát chi phí

- HTTPS cho toàn bộ lưu lượng người dùng, với TLS được kết thúc bởi Nginx dùng chứng chỉ Let’s Encrypt tự động gia hạn.
- Security group của EC2 chỉ mở cổng 443 và 80 (80 để xác thực chứng chỉ); SSH đóng và việc quản trị dùng Session Manager.
- RDS nằm trong private subnet và chỉ chấp nhận kết nối trên cổng 5432 từ security group của EC2, với mã hóa và TLS bắt buộc.
- Quyền được kiểm tra ở backend cho mọi request dựa trên vai trò, tổ bộ môn, quyền sở hữu và trạng thái nội dung.
- Đầu ra của AI và ghi chú của giáo viên được coi là dữ liệu không đáng tin: ghi chú được cô lập trong prompt, đầu ra được xác thực theo schema và nội dung được làm sạch (sanitize) trước khi hiển thị.
- Các inference profile `global.*` của Bedrock có thể xử lý prompt ngoài Singapore; giao diện cảnh báo giáo viên không nhập dữ liệu cá nhân hoặc tài liệu có bản quyền.
- Các alarm CloudWatch bao gồm độ sâu DLQ, lỗi 5xx của API, heartbeat của worker, job bị treo, EC2, EBS và RDS, trong giới hạn 10 alarm miễn phí.
- Hạn mức yêu cầu, giới hạn token và cảnh báo AWS Budgets kiểm soát chi tiêu; EC2 và RDS được dừng ngoài giờ làm việc.

---

### 5. Tiến độ dự án

Việc triển khai diễn ra trong hai tuần, từ 17/11/2026 đến 01/12/2026, với hai lập trình viên và hai thành viên vận hành làm việc song song. Nếu tiến độ bị chậm, các hạng mục tùy chọn sẽ được cắt giảm theo một thứ tự định trước trong khi vẫn giữ luồng demo chính.

| Thời gian | Trọng tâm | Công việc chính | Kết quả bàn giao |
| --- | --- | --- | --- |
| **Giai đoạn 0 (17–19/11)** | Nền tảng | Thống nhất ERD và hợp đồng OpenAPI; thiết lập quy tắc repository và CI; ước tính ngân sách; chốt các quyết định về AWS | ERD và hợp đồng API được duyệt; các nhánh được bảo vệ; bảng ngân sách; nhật ký quyết định |
| **Giai đoạn 1 (20–24/11)** | Nền tảng hệ thống | Solution .NET, migration EF Core và dữ liệu seed, xác thực và quản lý người dùng, API danh mục; frontend tĩnh Next.js và đăng nhập; lõi sinh câu hỏi AI; VPC, EC2, Cognito, RDS, SQS, Parameter Store | Backend và frontend chạy với đăng nhập thật; cơ sở dữ liệu đã migrate và seed; các tài nguyên AWS cốt lõi sẵn sàng |
| **Giai đoạn 2 (25–29/11)** | Tính năng | State machine cho câu hỏi và đề thi, nhật ký kiểm toán, màn hình duyệt; API job AI, worker và màn hình job; trình ghép đề và xuất tệp; alarm CloudWatch, Budgets, CI/CD cho frontend và backend | Luồng demo chính hoạt động trọn vẹn trên AWS; triển khai tự động |
| **Giai đoạn 3 (30/11–01/12)** | Hoàn thiện & Demo | Kiểm thử end-to-end luồng demo, sửa lỗi, kiểm thử khôi phục cơ sở dữ liệu, kiểm tra ngân sách, chuẩn bị demo; không thêm tính năng mới | Môi trường sẵn sàng demo và bài thuyết trình |

---

### 6. Ước tính ngân sách

Bản ước tính bao gồm hai tháng phát triển và demo ở ap-southeast-1, dùng giá On-Demand từ AWS Pricing Calculator. Chỉ tính các mức miễn phí Always Free; không giả định Free Tier 12 tháng. Chi phí thực tế phụ thuộc vào mức sử dụng và giá AWS hiện hành.

#### 6.1. Giả định ước tính ngân sách

| Tham số | Giả định |
| --- | --- |
| **Region & Thời gian** | ap-southeast-1 (Singapore), 2 tháng |
| **Lịch vận hành** | EC2 và RDS chạy từ 07:00 đến 23:00 hằng ngày (khoảng 480 giờ mỗi tháng) và được dừng ban đêm |
| **Người dùng** | Tối đa 20 người dùng đồng thời, khoảng 30 tài khoản giáo viên demo |
| **Hạn mức AI** | 10 yêu cầu sinh câu hỏi mỗi người dùng mỗi ngày, tối đa 10 câu hỏi mỗi yêu cầu, 100.000 token mỗi người dùng mỗi ngày, 500.000 token mỗi ngày cho toàn hệ thống |
| **Khối lượng AI** | Khoảng 4.000 token đầu vào và 4.000 token đầu ra mỗi job; 500 job phát triển mỗi tháng trên Claude Haiku 4.5 và 100 job demo mỗi tháng trên Claude Sonnet 4.6 |
| **Lưu trữ** | RDS gp3 20 GB cộng một snapshot thủ công 5 GB; S3 tối đa 5 GB gói phát hành |
| **Truy cập Internet đi ra** | Qua Internet Gateway với địa chỉ IPv4 công khai; không có NAT Gateway |
| **Không bao gồm** | Đăng ký domain (khoảng 10 USD mỗi năm, trả cho nhà cung cấp domain), thuế |

#### 6.2. Ngân sách ước tính (2 tháng)

| # | Thành phần dịch vụ | Cơ sở ước tính | Chi phí (USD) |
| --- | --- | --- | --- |
| **1** | Amazon EC2 (t4g.small) | $0,0212/giờ × 480 giờ × 2 tháng | 20,36 |
| **2** | Amazon EBS (gp3 30 GB) | 30 GB × $0,096/GB-tháng × 2 tháng | 5,76 |
| **3** | Địa chỉ IPv4 công khai (Elastic IP) | $0,005/giờ × 730 giờ × 2 tháng (vẫn tính phí khi EC2 đã dừng) | 7,30 |
| **4** | Amazon RDS for PostgreSQL (db.t4g.micro) | $0,020/giờ × 480 giờ × 2 tháng | 19,20 |
| **5** | Lưu trữ RDS và snapshot | 20 GB × $0,138 + 5 GB × $0,095 mỗi tháng × 2 tháng | 6,48 |
| **6** | Amazon S3 | Tối đa 5 GB và khoảng 50.000 request mỗi tháng | 0,80 |
| **7** | Amazon CloudWatch | Log lưu 7 ngày, 10 alarm; dự phòng một khoản vượt nhỏ | 3,00 |
| **8** | Amazon Bedrock | Haiku 4.5: 500 job × $0,024; Sonnet 4.6: 100 job × $0,072; mỗi tháng × 2 tháng | 38,40 |
| **9** | Cognito, SQS, SNS, Parameter Store, KMS | Trong giới hạn Always Free; Parameter Store tầng standard; khóa KMS do AWS quản lý | 0,00 |
|  | **Tổng phụ** |  | **101,30** |
|  | **Dự phòng (22,5% credit)** | Bao gồm thời gian chạy dài hơn hoặc nhiều lệnh gọi AI hơn | **45,00** |
|  | **Tổng cộng** |  | **146,30 ≤ 200,00** |

Nếu EC2 và RDS chạy 24/7 trong suốt hai tháng, chi phí tăng thêm khoảng 20,60 USD, đưa tổng lên khoảng 166,90 USD, vẫn nằm trong credit 200 USD.

#### 6.3. Biện pháp kiểm soát chi phí

- AWS Budgets gửi cảnh báo email ở mức 50%, 80% và 100% của 200 USD, cộng thêm một cảnh báo dự báo ở mức 80%.
- Ứng dụng giới hạn số yêu cầu sinh câu hỏi mỗi người dùng mỗi ngày và số câu hỏi mỗi yêu cầu, và từ chối các yêu cầu vượt hạn mức trước khi đưa vào hàng đợi.
- Worker kiểm tra giới hạn token cho từng người dùng và toàn hệ thống trước mỗi lần gọi model, kể cả các lần gọi sửa lỗi và xác minh.
- Claude Haiku 4.5 được dùng trong giai đoạn phát triển; Claude Sonnet 4.6 và bước xác minh đáp án chỉ được bật cho demo.
- EC2 và RDS được dừng ngoài khung 07:00–23:00; RDS tự khởi động lại sau 7 ngày dừng, nên lịch được kiểm tra hằng tuần.
- Thời gian lưu log CloudWatch là 7 ngày và số alarm nằm trong free tier; các artifact S3 hết hạn sau 30 ngày.
- Sau buổi demo, các snapshot, volume EBS không gắn và địa chỉ Elastic IP không dùng sẽ được xóa.

#### 6.4. Tài liệu tham khảo về giá

Các con số trên là ước tính phục vụ lập kế hoạch. Giá chính xác cần được xác nhận bằng AWS Pricing Calculator trước khi triển khai.

- Giá Amazon EC2 On-Demand: <https://aws.amazon.com/ec2/pricing/on-demand/>
- Giá Amazon EBS: <https://aws.amazon.com/ebs/pricing/>
- Giá Amazon VPC (địa chỉ IPv4 công khai): <https://aws.amazon.com/vpc/pricing/>
- Giá Amazon RDS for PostgreSQL: <https://aws.amazon.com/rds/postgresql/pricing/>
- Giá Amazon Bedrock: <https://aws.amazon.com/bedrock/pricing/>
- Giá Amazon S3: <https://aws.amazon.com/s3/pricing/>
- Giá Amazon SQS: <https://aws.amazon.com/sqs/pricing/>
- Giá Amazon Cognito: <https://aws.amazon.com/cognito/pricing/>
- Giá Amazon CloudWatch: <https://aws.amazon.com/cloudwatch/pricing/>
- Giá AWS Systems Manager: <https://aws.amazon.com/systems-manager/pricing/>

---

### 7. Đánh giá rủi ro & Giảm thiểu

| # | Mô tả rủi ro | Tác động | Xác suất | Mức độ nghiêm trọng | Chiến lược giảm thiểu & phương án dự phòng |
| --- | --- | --- | --- | --- | --- |
| **1** | AI sinh ra đáp án hoặc lời giải thích sai | Nội dung sai có thể lọt vào đề thi | Trung bình | **Cao** | Chỉ lưu đầu ra AI ở dạng bản nháp; xác thực schema; xác minh đáp án độc lập (tùy chọn); yêu cầu giáo viên đánh dấu “đã rà soát”; tổ bộ môn duyệt với checklist cho người duyệt |
| **2** | Mức sử dụng AI vượt ngân sách | Hết credit trước buổi demo | Trung bình | **Cao** | Hạn mức yêu cầu và giới hạn token được kiểm tra trước mỗi lần gọi model; dùng model rẻ hơn trong giai đoạn phát triển; tắt xác minh trong giai đoạn phát triển; cảnh báo ngân sách |
| **3** | SQS giao trùng hoặc worker crash trong lúc xử lý job | Câu hỏi trùng hoặc job bị treo | Trung bình | **Trung bình** | Claim job idempotent; khóa duy nhất cho mỗi job và thứ tự câu hỏi; kết quả được lưu trong một transaction; lease và heartbeat; khôi phục định kỳ; DLQ kèm alarm |
| **4** | Truy cập trái phép vào bản nháp riêng tư hoặc tài liệu đáp án | Lộ nội dung đề thi hoặc đáp án | Thấp | **Nghiêm trọng** | Phân quyền ở backend dựa trên cơ sở dữ liệu cho mọi request; kiểm tra ở cấp tài nguyên; xuất đề học sinh theo whitelist; kiểm thử tự động cho ma trận phân quyền |
| **5** | Giáo viên nhập dữ liệu cá nhân hoặc văn bản có bản quyền vào ghi chú AI | Dữ liệu bị xử lý ngoài Singapore bởi profile `global.*` | Trung bình | **Trung bình** | Cảnh báo cố định dưới ô ghi chú; prompt không chứa dữ liệu tài khoản; tắt model invocation logging; truyền đạt quy định sử dụng cho giáo viên |
| **6** | Prompt injection qua ghi chú của giáo viên | Model bỏ qua hướng dẫn hoặc trả về nội dung không an toàn | Trung bình | **Trung bình** | Ghi chú được mã hóa như dữ liệu trong một khối prompt cô lập; schema đầu ra nghiêm ngặt; đầu ra chỉ lưu dạng bản nháp và được sanitize trước khi hiển thị |
| **7** | Instance EC2 đơn lẻ hoặc RDS Single-AZ gặp sự cố | Dịch vụ không khả dụng trong buổi demo | Thấp | **Cao** | Đánh đổi được chấp nhận cho demo; systemd khởi động lại dịch vụ; sao lưu RDS tự động và đã kiểm thử khôi phục; giữ 5 bản phát hành để rollback |
| **8** | EC2 lộ trực tiếp ra Internet không có CDN hay WAF | Rủi ro cao hơn về bị quét và lưu lượng lạm dụng | Trung bình | **Trung bình** | Chỉ mở cổng 443 và 80; đóng SSH; chỉ dùng HTTPS; rate limiting và hạn mức trên các endpoint AI; alarm 5xx của CloudWatch |
| **9** | Tiến độ hai tuần eo hẹp | Tính năng chưa sẵn sàng cho buổi demo | Cao | **Cao** | Bốn thành viên làm việc song song; thứ tự cắt giảm hạng mục tùy chọn định trước; luồng demo chính được ưu tiên; không thêm tính năng mới ở giai đoạn cuối |
| **10** | Model Bedrock không còn khả dụng hoặc hết vòng đời | Việc sinh câu hỏi AI ngừng hoạt động | Thấp | **Trung bình** | Model ID lưu trong Parameter Store; script kiểm tra xác nhận inference profile đang hoạt động; đổi model bằng cách thay đổi cấu hình, không cần sửa code |

---

### 8. Kết luận & Kết quả kỳ vọng

AI Exam Maker kết hợp việc soạn câu hỏi có AI hỗ trợ với một quy trình duyệt có trách nhiệm giải trình. Các câu hỏi do Amazon Bedrock sinh ra được xác thực và kiểm tra trước khi giáo viên rà soát, trưởng tổ duyệt, và các đề thi được đóng băng thành snapshot có phiên bản trước khi xuất bản. Kiến trúc giữ cho việc xử lý AI bất đồng bộ và có thể khôi phục, thực thi phân quyền ở backend, và kiểm soát chi phí thông qua hạn mức, giới hạn token và một triển khai gọn nhẹ.

Khi kết thúc giai đoạn triển khai, nhóm kỳ vọng bàn giao một bản demo hoạt động được trên AWS, bao gồm toàn bộ luồng từ sinh câu hỏi bằng AI đến xuất bản và xuất đề thi, cùng với các script triển khai, runbook, giám sát và một ngân sách nằm trong credit 200 USD.

| Nhóm kết quả bàn giao | Kết quả mục tiêu |
| --- | --- |
| **Sản phẩm** | Ứng dụng web bằng tiếng Việt bao gồm sinh câu hỏi, ngân hàng câu hỏi, duyệt, phiên bản đề thi, xuất bản và xuất tệp cho ba vai trò |
| **Kỹ thuật** | API và worker .NET 10, frontend tĩnh Next.js, schema PostgreSQL kèm migration, kiểm thử tự động cho quy trình và phân quyền |
| **Vận hành** | CI/CD qua GitHub Actions, OIDC và SSM; alarm CloudWatch kèm email SNS; cảnh báo ngân sách; runbook và việc khôi phục cơ sở dữ liệu đã được kiểm thử |
| **Phát triển tương lai** | Sinh câu hỏi dựa trên tài liệu, blueprint đề thi và nhiều biến thể, xuất DOCX; tính sẵn sàng cao hơn (load balancer, Multi-AZ) nếu hệ thống tiến tới production |
