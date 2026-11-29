---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: "  <b> 1.11. </b>  "
---

### Mục tiêu tuần 11:

* Ôn tập và hệ thống lại kiến thức các dịch vụ đã học ở tuần 9 và tuần 10: ELB, Auto Scaling, KMS, Secrets Manager, Bedrock, SES và WAF.
* Củng cố những phần còn chưa chắc bằng cách làm lại các bài thực hành đơn giản.
* Kết hợp một số dịch vụ đã học và vẽ sơ đồ kiến trúc tương ứng.

### Các công việc cần triển khai trong tuần này:

|Thứ|Công việc|Ngày bắt đầu|Ngày hoàn thành|Nguồn tài liệu|
|-|-|-|-|-|
|2|- Ôn tập **ELB** và **Auto Scaling** <br>&emsp; + Các loại load balancer, Listener, Target group, Health check <br>&emsp; + Launch template, Auto Scaling group, Scaling policy <br>- Làm lại bài thực hành tạo ALB và Auto Scaling group|23/11/2026|23/11/2026|[Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com)|
|3|- Ôn tập **KMS** và **Secrets Manager** <br>&emsp; + KMS key và việc mã hóa dữ liệu <br>&emsp; + Lưu và lấy secret <br>- Làm lại bài thực hành mã hóa S3 bucket và tạo secret|24/11/2026|24/11/2026|[Encryption with AWS KMS](https://000033.awsfcaj.com)<br>[Credentials Management with AWS Secrets Manager](https://000096.awsfcaj.com)|
|4|- Ôn tập **Amazon Bedrock** và **Amazon SES** <br>&emsp; + Bedrock: foundation model, quyền IAM, cách tính phí <br>&emsp; + SES: xác minh danh tính, sandbox, bounce và complaint <br>- Đọc lại ghi chú lý thuyết đã tổng hợp ở tuần 10|25/11/2026|25/11/2026|-|
|5|- Ôn tập **AWS WAF** <br>&emsp; + Web ACL, Rule, Managed rule group, Rate-based rule <br>- Làm lại bài thực hành tạo Web ACL <br>- So sánh vai trò của các dịch vụ bảo mật (IAM, KMS, Secrets Manager, WAF) <br>- Tổng hợp ghi chú tóm tắt kiến thức tuần 9 và tuần 10|26/11/2026|26/11/2026|[Application Protection with AWS WAF](https://000026.awsfcaj.com)|
|6|- **Thực hành tổng hợp (đơn giản):** <br>&emsp; + Tạo ALB phía trước các EC2 của Auto Scaling group <br>&emsp; + Gắn Web ACL của WAF vào ALB <br>&emsp; + Vẽ sơ đồ kiến trúc <br>&emsp; + Dọn dẹp tài nguyên để tránh phát sinh chi phí|27/11/2026|27/11/2026|[Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com)<br>[Application Protection with AWS WAF](https://000026.awsfcaj.com)|


### Kết quả đạt được tuần 11:

* Hệ thống hóa được kiến thức các dịch vụ đã học ở tuần 9 và tuần 10:
  * ELB và Auto Scaling
  * KMS và Secrets Manager
  * Bedrock và SES
  * WAF
* Củng cố được những phần còn chưa chắc và làm lại các bài thực hành quan trọng.
* Phân biệt rõ vai trò của từng dịch vụ:
  * ELB và Auto Scaling: phân phối request và tự động điều chỉnh số lượng EC2
  * KMS: mã hóa dữ liệu
  * Secrets Manager: lưu trữ mật khẩu, khóa API an toàn
  * Bedrock: dùng foundation model qua API
  * SES: gửi email
  * WAF: lọc request độc hại trước khi vào ứng dụng
* Đã dựng được một kiến trúc nhỏ gồm ALB, Auto Scaling group và WAF, và vẽ được sơ đồ kiến trúc tương ứng.
* Có thói quen dọn dẹp tài nguyên sau khi thực hành để kiểm soát chi phí.
* ...
