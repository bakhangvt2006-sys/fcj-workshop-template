---
title: "Worklog Tuần 3"
date: 2026-09-28
weight: 3
chapter: false
pre: "  <b> 1.3. </b>  "
---

### Mục tiêu tuần 3:

* Nắm vững kiến thức cơ bản về 3 dịch vụ: Amazon RDS, Amazon DynamoDB và Amazon Route 53.
* Phân biệt được cơ sở dữ liệu quan hệ (RDS) và cơ sở dữ liệu NoSQL (DynamoDB), biết khi nào nên dùng loại nào.
* Thực hành tạo và quản lý cơ sở dữ liệu, cấu hình DNS và kết nối các dịch vụ với nhau.

### Các công việc cần triển khai trong tuần này:

|Thứ|Công việc|Ngày bắt đầu|Ngày hoàn thành|Nguồn tài liệu|
|-|-|-|-|-|
|2|- Tìm hiểu **Amazon RDS** <br>&emsp; + Các database engine (MySQL, PostgreSQL, ...) <br>&emsp; + Instance class và storage <br>&emsp; + DB subnet group và Security Group <br>&emsp; + Multi-AZ và Read Replica <br>&emsp; + Backup và Snapshot|28/09/2026|28/09/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)|
|3|- Tìm hiểu **Amazon DynamoDB** <br>&emsp; + Table, Item, Attribute <br>&emsp; + Partition key và Sort key <br>&emsp; + Capacity mode (On-demand / Provisioned) <br>&emsp; + Secondary Index (GSI, LSI) và TTL <br>- **Thực hành:** <br>&emsp; + Tạo table <br>&emsp; + Thêm, sửa, xóa và truy vấn item <br>&emsp; + Tạo Global Secondary Index và so sánh Query với Scan|29/09/2026|29/09/2026|[NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com)|
|4|- Tìm hiểu **Amazon Route 53** <br>&emsp; + Hosted zone (public / private) <br>&emsp; + Các loại record (A, AAAA, CNAME, MX, Alias) <br>&emsp; + Routing policy và Health check <br>&emsp; + Route 53 Resolver và hybrid DNS (Inbound / Outbound endpoint, Forwarding rule)|30/09/2026|30/09/2026|[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|
|5|- **Thực hành RDS:** <br>&emsp; + Tạo RDS instance trong private subnet <br>&emsp; + Kết nối từ EC2 vào database <br>&emsp; + Tạo snapshot và khôi phục <br>&emsp; + Tìm hiểu Multi-AZ và Read Replica trên Console|01/10/2026|01/10/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)|
|6|- **Thực hành Route 53 (Hybrid DNS):** <br>&emsp; + Tạo private hosted zone <br>&emsp; + Tạo Route 53 Resolver endpoint và forwarding rule <br>&emsp; + Kiểm tra phân giải DNS bằng `nslookup` từ EC2 <br>&emsp; + Dọn dẹp tài nguyên để tránh phát sinh chi phí|02/10/2026|02/10/2026|[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|


### Kết quả đạt được tuần 3:

* Hiểu được các khái niệm cơ bản của Amazon RDS:
  * Database engine, instance class và storage
  * DB subnet group và Security Group
  * Multi-AZ, Read Replica
  * Backup và Snapshot
* Hiểu được các khái niệm cơ bản của Amazon DynamoDB:
  * Table, Item, Attribute
  * Partition key, Sort key
  * Capacity mode (On-demand / Provisioned)
  * Secondary Index và TTL
* Hiểu được các khái niệm cơ bản của Amazon Route 53:
  * Hosted zone và các loại record
  * Routing policy và Health check
  * Route 53 Resolver và hybrid DNS
* Phân biệt được khi nào dùng RDS (dữ liệu quan hệ, truy vấn phức tạp) và khi nào dùng DynamoDB (truy cập nhanh theo key, dễ mở rộng).
* Đã thực hành thành công:
  * Tạo RDS instance, kết nối từ EC2, tạo snapshot và khôi phục
  * Tạo DynamoDB table, thao tác với item và tạo Global Secondary Index
  * Cấu hình hybrid DNS với Route 53 và kiểm tra phân giải
* Có thói quen dọn dẹp tài nguyên sau khi thực hành để kiểm soát chi phí.
* ...
