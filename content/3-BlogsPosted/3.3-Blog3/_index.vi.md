---
title: "Blog 3: Khi CloudFront chưa thể sử dụng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Khi CloudFront chưa thể sử dụng: Phương án thay thế bằng S3, SSM và EC2

CloudFront thường được dùng để phân phối frontend tĩnh nhanh và ổn định đến người dùng. Tuy nhiên, trong thực tế có thể xảy ra trường hợp CloudFront chưa được cấp quyền, gặp giới hạn tài khoản, chưa sẵn sàng về DNS hoặc chưa phù hợp với ngân sách.

Trong tình huống đó, chúng ta vẫn có thể triển khai frontend bằng một kiến trúc đơn giản hơn:

**GitHub Actions → Amazon S3 → AWS Systems Manager → EC2 → Nginx → Người dùng**

Điểm quan trọng là phương án này không xem EC2 là nơi lưu trữ duy nhất. S3 vẫn được dùng làm kho lưu trữ artifact, còn EC2 chỉ tải phiên bản cần triển khai và phục vụ website.

## 1. Vì sao cần phương án thay thế?

CloudFront mang lại nhiều lợi ích như cache ở edge location, giảm độ trễ và giảm tải cho origin. Tuy nhiên, việc triển khai CloudFront có thể bị ảnh hưởng bởi:

- Chưa có quyền tạo hoặc cập nhật CloudFront Distribution.
- Chưa hoàn tất cấu hình DNS hoặc chứng chỉ HTTPS.
- Chưa thống nhất được Origin Access Control với S3.
- Chi phí hoặc giới hạn tài khoản chưa phù hợp.
- Cần một phương án triển khai nhanh để kiểm thử.

Trong những trường hợp này, sử dụng EC2 và Nginx là một phương án trung gian hợp lý. Website vẫn có thể chạy bằng HTTPS, frontend vẫn được triển khai tự động và có thể rollback khi cần.

## 2. Kiến trúc thay thế hoạt động như thế nào?

![CloudFront Fallback: GitHub Actions, Amazon S3, AWS Systems Manager, EC2 với Nginx và HTTPS, cùng IAM role + OIDC](/images/3-BlogsPosted/cloudfront-fallback/architecture.png)

*Hình 1. Kiến trúc triển khai frontend thay thế khi chưa thể dùng CloudFront.*

Mỗi thành phần đảm nhận một vai trò riêng:

- **GitHub Actions:** build frontend và tạo gói phát hành.
- **Amazon S3:** lưu trữ các artifact theo từng phiên bản.
- **IAM OIDC:** cho phép GitHub Actions nhận quyền tạm thời mà không cần lưu access key.
- **AWS Systems Manager:** gửi lệnh triển khai đến EC2 mà không cần mở SSH.
- **EC2:** tải artifact, kiểm tra checksum và giải nén phiên bản mới.
- **Nginx:** phục vụ các file HTML, CSS, JavaScript.
- **Symlink `current`:** trỏ đến phiên bản frontend đang được phục vụ.

Bucket S3 nên để riêng tư. Người dùng cuối không cần truy cập trực tiếp vào bucket. EC2 sẽ dùng IAM Instance Profile để tải artifact từ S3.

## 3. Quy trình deploy frontend

**Bước 1: GitHub Actions build frontend**

Workflow cài đặt dependency và chạy build để tạo thư mục output tĩnh, ví dụ thư mục `out`.

**Bước 2: Đóng gói artifact**

Thư mục `out` được đóng gói thành file `frontend.tar.gz`. Sau đó tạo checksum `frontend.tar.gz.sha256`. Checksum giúp xác nhận file tải xuống trên EC2 không bị thiếu hoặc thay đổi.

**Bước 3: Upload lên S3**

Artifact được lưu theo release ID riêng:

```text
frontend/releases/<release-id>/frontend.tar.gz
frontend/releases/<release-id>/frontend.tar.gz.sha256
```

Release ID nên bao gồm commit SHA, GitHub Run ID và Run Attempt để tránh hai lần deploy cùng một commit ghi đè lên nhau.

**Bước 4: Gọi AWS Systems Manager**

GitHub Actions dùng IAM Role thông qua GitHub OIDC để gọi SSM Run Command đến đúng EC2. Không cần lưu access key dài hạn trong GitHub và cũng không cần mở port SSH từ Internet.

**Bước 5: EC2 kiểm tra và triển khai**

EC2 sẽ:

- Tải artifact từ S3.
- Tải file checksum.
- Chạy `sha256sum -c`.
- Giải nén vào thư mục release mới.
- Cấp quyền đọc cho Nginx.
- Tạo symlink `current.next`.
- Đổi symlink thành `current`.
- Kiểm tra cấu hình Nginx.
- Reload Nginx.
- Kiểm tra trang chủ và một file JavaScript trong thư mục `_next`.

## 4. Vì sao nên dùng symlink `current`?

Không nên giải nén trực tiếp đè lên thư mục đang phục vụ website. Cách đó có thể khiến người dùng nhận được trạng thái frontend không hoàn chỉnh trong lúc deploy.

Thay vào đó, mỗi phiên bản được đặt trong một thư mục riêng:

```text
releases/release-1
releases/release-2
releases/release-3
```

Nginx luôn phục vụ thông qua `current`. Khi phiên bản mới đã được chuẩn bị xong, chỉ cần đổi symlink `current` sang thư mục mới. Nếu phiên bản mới bị lỗi, có thể đổi symlink về phiên bản trước.

Cách làm này giúp quá trình chuyển phiên bản nhanh, rõ ràng và dễ rollback.

## 5. Quản trị EC2 bằng Systems Manager

AWS Systems Manager giúp quản trị EC2 mà không cần public IP hoặc SSH key. Để hoạt động ổn định, EC2 cần:

- Được cài và chạy SSM Agent.
- Có IAM Instance Profile phù hợp.
- Hiển thị **Online** trong Systems Manager Fleet Manager.
- Có kết nối HTTPS outbound đến Systems Manager.
- Có quyền đọc artifact từ S3.

Nếu EC2 nằm trong private subnet, kết nối đến Systems Manager có thể đi qua NAT Gateway hoặc VPC Interface Endpoints tùy kiến trúc mạng.

Điều này giúp giảm nhu cầu mở inbound port 22 và hạn chế việc chia sẻ file `.pem` giữa các thành viên.

## 6. Bảo mật với GitHub OIDC

GitHub Actions không nên sử dụng access key dài hạn. Thay vào đó, có thể cấu hình:

- GitHub OIDC Provider.
- IAM Role dành riêng cho frontend deploy.
- Trust policy giới hạn repository.
- Trust policy giới hạn branch `main`.
- Trust policy giới hạn tên workflow.
- Quyền S3 chỉ trong prefix release.
- Quyền SSM chỉ đến EC2 cần triển khai.

Mô hình này giúp credential chỉ tồn tại trong thời gian workflow chạy và giảm rủi ro lộ access key.

## 7. Các lỗi thường gặp

**Lỗi 404 đối với file CSS hoặc JavaScript:**

- Thư mục `_next` chưa được upload.
- Nginx đang trỏ sai thư mục.
- Quyền đọc của user `nginx` chưa đúng.
- Release mới chưa được giải nén đầy đủ.

**Lỗi checksum:**

- Tên file trong checksum không khớp với tên file thực tế.
- Archive bị thay đổi trong quá trình tải.
- Upload nhầm checksum của release khác.

**Lỗi SSM:**

- EC2 không Online.
- SSM Agent bị dừng.
- IAM Instance Profile thiếu quyền.
- EC2 không kết nối được đến endpoint Systems Manager.

**Lỗi `AssumeRoleWithWebIdentity`:**

- `aud` không đúng.
- Repository hoặc branch không khớp.
- Tên workflow không khớp.
- IAM trust policy chưa được cập nhật.

## 8. Rollback khi deploy thất bại

Nếu deploy lỗi **trước** khi đổi symlink, website đang chạy phải được giữ nguyên.

Nếu deploy lỗi **sau** khi đổi symlink, script cần:

- Xác định release trước đó.
- Đổi symlink `current` về release trước.
- Reload Nginx.
- Kiểm tra lại trang chủ.
- Kiểm tra lại một asset JavaScript hoặc CSS.

Không nên xóa release đang được symlink `current` trỏ tới. Ngoài ra, release ID cần duy nhất để hai lần deploy cùng một commit không ghi đè lên nhau.

## 9. Đánh đổi so với CloudFront

Phương án S3, SSM, EC2 và Nginx có một số ưu điểm:

- Dễ triển khai trong giai đoạn đầu.
- Không cần CloudFront Distribution.
- Dễ kiểm tra trực tiếp trên EC2.
- Rollback bằng symlink khá rõ ràng.
- Không cần mở SSH cho GitHub Actions.

Tuy nhiên, phương án này cũng có giới hạn:

- EC2 phải luôn hoạt động.
- Người vận hành phải tự quản lý Nginx và HTTPS.
- Khả năng chịu tải phụ thuộc vào EC2.
- Không có edge caching toàn cầu như CloudFront.
- Cần tự theo dõi log, tài nguyên và hiệu năng.

Vì vậy, đây nên được xem là phương án fallback hoặc phương án trung gian. Khi CloudFront sẵn sàng, có thể bổ sung CloudFront mà không cần thay đổi toàn bộ quy trình build và release.

## 10. Checklist trước khi triển khai

- [ ] Bucket S3 đã được tạo và để riêng tư.
- [ ] IAM OIDC Role đã giới hạn đúng repository và branch.
- [ ] EC2 hiển thị Online trong Systems Manager.
- [ ] EC2 có quyền đọc artifact từ S3.
- [ ] Nginx đọc được thư mục `current`.
- [ ] Archive và checksum sử dụng cùng tên file.
- [ ] Release ID không bị trùng.
- [ ] Workflow kiểm tra được trang chủ.
- [ ] Workflow kiểm tra được asset trong `_next`.
- [ ] Đã thử rollback trong môi trường an toàn.

## Kết luận

Khi CloudFront chưa thể sử dụng, chúng ta vẫn có thể duy trì một quy trình triển khai frontend an toàn bằng cách kết hợp S3, GitHub OIDC, Systems Manager, EC2 và Nginx. Điểm quan trọng nhất là phải tách rõ từng trách nhiệm:

- S3 lưu artifact.
- GitHub Actions build và phát hành.
- OIDC cấp quyền tạm thời.
- SSM điều khiển EC2.
- EC2 triển khai release.
- Nginx phục vụ website.
- Symlink và checksum bảo vệ quá trình chuyển phiên bản.

## Tài liệu tham khảo

- [Amazon CloudFront – Use various origins with CloudFront distributions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Amazon S3 – Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- [AWS Systems Manager – Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [IAM – AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html)
