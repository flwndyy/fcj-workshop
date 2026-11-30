---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner Vogels: The Renaissance Developer & Building at Scale”

### Mục Đích Của Sự Kiện

- Nghe trực tiếp Dr. Werner Vogels, CTO của Amazon, chia sẻ về cách xây dựng hệ thống ở quy mô lớn
- Hiểu vai trò của kỹ sư phần mềm đang thay đổi như thế nào khi AI ngày càng tự động hóa việc viết code
- Tìm hiểu những phẩm chất giúp lập trình viên không bị tụt lại trong thời đại AI

### Diễn Giả

- **Dr. Werner Vogels** - Chief Technology Officer và Vice President, Amazon

### Nội Dung Nổi Bật

#### Tự xây công nghệ lõi khi phần mềm có sẵn không đáp ứng được

- Ở những năm đầu của Vogels tại Amazon, cụm cơ sở dữ liệu quan hệ bị quá tải đúng ngày mua sắm cao điểm của mùa lễ. Một lỗi tiềm ẩn khiến việc lưu trữ dữ liệu khách hàng ngừng hoạt động cả ngày và gây thiệt hại hàng triệu đô la.
- Phân tích tải cho thấy khoảng 70% truy vấn chỉ là tra cứu key-value đơn giản (như lấy giỏ hàng theo ID), khoảng 20% chỉ dùng một bảng, và chỉ khoảng 10% thật sự cần tính năng quan hệ.
- Vì vậy Amazon tự thiết kế một key-value store phân tán, trở thành nền tảng của Dynamo và DynamoDB.
- Bài học: ở quy mô cực lớn, phụ thuộc vào phần mềm có sẵn có thể là rủi ro vận hành, nên với các bài toán lõi đôi khi cần công nghệ xây riêng.

#### 4 trụ cột của vận hành xuất sắc

- **Đo ở phân vị 99.9 (P99.9):** median che đi những trải nghiệm tệ nhất, nên tối ưu phần đuôi sẽ nâng cả đường cong hiệu năng.
- **Everything fails all the time:** thiết kế để mất một hoặc hai data center vẫn không làm gián đoạn dịch vụ.
- **GameDays:** chủ động ngắt data center production để kiểm tra failover tự động và đồng bộ lại dữ liệu tự động, không có thao tác thủ công.
- **Pay-as-you-go:** AWS bỏ các hợp đồng dài hạn trả trước, nên nhà cung cấp phải giữ chân khách hàng bằng chất lượng dịch vụ mỗi ngày.

#### “Renaissance Developer”

Vogels cho rằng lập trình viên vẫn còn giá trị nếu liên tục tiến hóa. Ông nêu 5 phẩm chất:

- **Tò mò và học liên tục:** ngôn ngữ và framework luôn thay đổi, nên việc học không có điểm dừng.
- **Tư duy hệ thống:** nhìn được bức tranh tổng thể và cách các service tương tác ở quy mô lớn, không chỉ một module riêng lẻ.
- **Ownership:** AI có thể sinh code, nhưng kỹ sư vẫn chịu trách nhiệm về lỗi, bảo mật và tính toàn vẹn kiến trúc trên production.
- **Chuyên môn hình chữ T:** hiểu sâu một mảng cốt lõi và hiểu rộng các mảng liền kề như UI, business logic, cơ sở dữ liệu.
- **Giao tiếp:** tìm ra vấn đề kinh doanh thật phía sau một yêu cầu và giải thích sự đánh đổi, ví dụ chênh lệch chi phí giữa uptime 99,99% và 99%.

#### AI là chất xúc tác, con người là cốt lõi

- AI đã rút ngắn thời gian làm prototype từ vài tuần xuống vài giờ.
- Vogels ví AI như một trình biên dịch ngôn ngữ tự nhiên không chính xác: kết quả vẫn cần con người review về rủi ro bảo mật, edge case và hiệu quả.
- AI làm tốt các việc lặp lại; phán đoán, sáng tạo, sự đồng cảm và niềm tự hào nghề nghiệp vẫn là của con người.
- Ông kết bằng lời cảnh báo về sự tự mãn, trích lời Grace Hopper: “Câu nguy hiểm nhất trong ngôn ngữ là ‘Chúng ta vẫn luôn làm như vậy’.”

### Những Gì Học Được

- AI không thay thế kỹ sư mà nâng yêu cầu về tư duy hệ thống và ownership.
- Thiết kế để chịu lỗi ngay từ đầu, thay vì giả định hệ thống sẽ không hỏng.
- Đo hiệu năng ở phần đuôi của phân phối, không chỉ ở giá trị trung bình.
- Người làm kỹ thuật phải biết giải thích sự đánh đổi và chi phí cho phía business.
- Sự phát triển nghề nghiệp bền vững đến từ việc học liên tục, không phải từ nỗi sợ bị tự động hóa.

### Ứng Dụng Vào Công Việc

- Giúp cho bản thân kĩ càng hơn trong việc review code do AI viết, cũng như mở ra được một góc nhìn khác về ngành này

#### Một số hình ảnh khi tham gia sự kiện

![Chụp ảnh cùng các bạn thực tập sinh FCAJ tại sự kiện](/images/4-EventParticipated/4.1-Event1/event1-group-photo.jpg)

![Dr. Werner Vogels chia sẻ trong buổi Fireside Chat](/images/4-EventParticipated/4.1-Event1/event1-fireside-chat.webp)

> Tổng thể, sự kiện giúp em hình dung rõ hơn việc cần làm để vẫn là một kỹ sư có giá trị trong thời đại AI: học liên tục, tư duy theo hệ thống và chịu trách nhiệm với đoạn code mình đưa vào sản phẩm.
