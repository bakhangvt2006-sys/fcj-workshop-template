---
title: "Worklog Tuần 2"
date: 2026-09-21
weight: 2
chapter: false
pre: "  <b> 1.2. </b>  "
---

### Mục tiêu tuần 2:

* Nắm vững kiến thức cơ bản về 3 dịch vụ nền tảng của AWS: IAM, S3 và EC2.
* Thực hành tạo và quản lý tài nguyên từng dịch vụ trên AWS Console và AWS CLI.
* Biết cách kết hợp IAM, S3 và EC2 để các dịch vụ truy cập nhau một cách an toàn.

### Các công việc cần triển khai trong tuần này:

|Thứ|Công việc|Ngày bắt đầu|Ngày hoàn thành|Nguồn tài liệu|
|-|-|-|-|-|
|2|- Tìm hiểu **IAM** <br>&emsp; + User, Group <br>&emsp; + Role <br>&emsp; + Policy (JSON) <br>&emsp; + Nguyên tắc least privilege <br>&emsp; + Root account và MFA|21/09/2026|21/09/2026|[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|3|- Tìm hiểu **Amazon S3** <br>&emsp; + Bucket và Object <br>&emsp; + Các lớp lưu trữ (Storage classes) <br>&emsp; + Versioning <br>&emsp; + Bucket policy và quyền truy cập <br>- **Thực hành:** <br>&emsp; + Tạo bucket và upload file <br>&emsp; + Bật static website hosting <br>&emsp; + Truy cập website qua endpoint của S3|22/09/2026|22/09/2026|[Static Website Hosting with Amazon S3](https://000057.awsfcaj.com)|
|4|- Tìm hiểu **Amazon EC2** <br>&emsp; + Instance types <br>&emsp; + AMI <br>&emsp; + EBS volume <br>&emsp; + Security Group <br>&emsp; + Elastic IP <br>- **Thực hành:** <br>&emsp; + Tạo EC2 instance <br>&emsp; + Kết nối SSH <br>&emsp; + Gắn EBS volume|23/09/2026|23/09/2026|[Compute Essentials with Amazon EC2](https://000004.awsfcaj.com)|
|5|- **Thực hành IAM:** <br>&emsp; + Tạo IAM user và group <br>&emsp; + Gán policy theo nguyên tắc least privilege <br>&emsp; + Bật MFA cho tài khoản <br>&emsp; + Tạo IAM role cho EC2|24/09/2026|24/09/2026|[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|6|- **Thực hành IAM role cho EC2:** <br>&emsp; + Gắn IAM role vào EC2 instance <br>&emsp; + Từ EC2 truy cập S3 bằng AWS CLI (không dùng access key) <br>&emsp; + Kiểm tra quyền truy cập đúng và sai <br>&emsp; + Dọn dẹp tài nguyên để tránh phát sinh chi phí|25/09/2026|25/09/2026|[Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com)|


### Kết quả đạt được tuần 2:

* Hiểu và phân biệt được các thành phần của IAM:
  * User, Group, Role
  * Policy và nguyên tắc least privilege
  * Root account và MFA
* Nắm được kiến thức cơ bản về Amazon S3:
  * Bucket, Object và các lớp lưu trữ
  * Versioning
  * Bucket policy và quyền truy cập
* Nắm được kiến thức cơ bản về Amazon EC2:
  * Instance types, AMI, EBS volume
  * Security Group và Elastic IP
* Đã thực hành thành công:
  * Tạo bucket S3, upload file và host website tĩnh
  * Tạo EC2 instance, kết nối SSH và gắn EBS volume
  * Tạo IAM user, group, policy, role và bật MFA
* Biết cách cấp quyền cho EC2 truy cập S3 thông qua IAM role thay vì dùng access key.
* Có thói quen dọn dẹp tài nguyên sau khi thực hành để kiểm soát chi phí.
* ...
