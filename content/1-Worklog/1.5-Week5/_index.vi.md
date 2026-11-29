---

title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: "  <b> 1.5. </b>  "
---

### Mục tiêu tuần 5:

* Ôn tập và hệ thống lại kiến thức các dịch vụ AWS đã học trong 4 tuần đầu.
* Củng cố những phần còn chưa chắc bằng cách thực hành lại và tự giải thích bằng lời của mình.
* Kết hợp nhiều dịch vụ để dựng một ứng dụng web có tính sẵn sàng cao trên AWS.

### Các công việc cần triển khai trong tuần này:

|Thứ|Công việc|Ngày bắt đầu|Ngày hoàn thành|Nguồn tài liệu|
|-|-|-|-|-|
|2|- Ôn tập nhóm **Networking \& Security** <br>  + VPC, CIDR block, Subnet (public / private) <br>  + Route table, Internet Gateway, NAT Gateway <br>  + Security Group và Network ACL <br>  + IAM: User, Group, Role, Policy, MFA|12/10/2026|12/10/2026|[Networking Essentials with Amazon VPC](https://000003.awsfcaj.com)<br>[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|3|- Ôn tập nhóm **Compute \& Storage** <br>  + Amazon EC2: Instance types, AMI, EBS, Elastic IP, kết nối SSH <br>  + Amazon S3: Bucket, Storage classes, Versioning, Bucket policy, static website hosting|13/10/2026|13/10/2026|[Compute Essentials with Amazon EC2](https://000004.awsfcaj.com)<br>[Static Website Hosting with Amazon S3](https://000057.awsfcaj.com)|
|4|- Ôn tập nhóm **Database \& DNS** <br>  + Amazon RDS: Multi-AZ, Read Replica, Snapshot <br>  + Amazon DynamoDB: Partition key, Sort key, GSI, Capacity mode <br>  + Amazon Route 53: Hosted zone, Record, Routing policy, Resolver|14/10/2026|14/10/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)<br>[NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com)<br>[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|
|5|- Ôn tập nhóm **Content Delivery \& Monitoring** <br>  + Amazon CloudFront: Distribution, Cache, OAC <br>  + Amazon CloudWatch: Metrics, Logs, Alarms <br>  + AWS CloudTrail: Event history, Trail <br>- Làm lại các bài thực hành chưa chắc ở những tuần trước|15/10/2026|15/10/2026|[Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com)<br>[Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com)|
|6|- **Thực hành tổng hợp:** <br>  + Làm theo workshop Building Highly Available Web Applications <br>  + Dựng ứng dụng web có tính sẵn sàng cao, kết hợp các dịch vụ đã học <br>  + Vẽ sơ đồ kiến trúc <br>  + Dọn dẹp tài nguyên để tránh phát sinh chi phí|16/10/2026|16/10/2026|[Building Highly Available Web Applications](https://000101.awsfcaj.com)|



### Kết quả đạt được tuần 5:

* Hệ thống hóa được kiến thức các dịch vụ đã học theo từng nhóm:

  * Networking \& Security: VPC, IAM
  * Compute \& Storage: EC2, S3
  * Database \& DNS: RDS, DynamoDB, Route 53
  * Content Delivery \& Monitoring: CloudFront, CloudWatch, CloudTrail
* Củng cố được những phần còn chưa chắc và thực hành lại các bài lab quan trọng.
* Hiểu được vai trò của từng dịch vụ và cách chúng kết nối với nhau trong một hệ thống web:

  * Người dùng truy cập qua DNS và CloudFront
  * Load balancer và EC2 xử lý ứng dụng, lấy dữ liệu từ cơ sở dữ liệu và S3
  * IAM kiểm soát quyền truy cập, CloudWatch giám sát hệ thống
* Đã dựng thành công một ứng dụng web có tính sẵn sàng cao và vẽ được sơ đồ kiến trúc tương ứng.
* Có thói quen dọn dẹp tài nguyên sau khi thực hành để kiểm soát chi phí.
* ...

