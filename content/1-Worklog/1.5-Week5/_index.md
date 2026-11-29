---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: "  <b> 1.5. </b>  "
---

### Week 5 Objectives:

* Review and consolidate the knowledge of the AWS services learned during the first 4 weeks.
* Strengthen weaker areas by practicing again and explaining concepts in my own words.
* Combine multiple services to build a highly available web application on AWS.

### Tasks to be carried out this week:

|Day|Task|Start Date|Completion Date|Reference Material|
|-|-|-|-|-|
|2|- Review the **Networking & Security** group <br>&emsp; + VPC, CIDR block, Subnets (public / private) <br>&emsp; + Route table, Internet Gateway, NAT Gateway <br>&emsp; + Security Group and Network ACL <br>&emsp; + IAM: Users, Groups, Roles, Policies, MFA|12/10/2026|12/10/2026|[Networking Essentials with Amazon VPC](https://000003.awsfcaj.com)<br>[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|3|- Review the **Compute & Storage** group <br>&emsp; + Amazon EC2: Instance types, AMI, EBS, Elastic IP, SSH connection <br>&emsp; + Amazon S3: Buckets, Storage classes, Versioning, Bucket policy, static website hosting|13/10/2026|13/10/2026|[Compute Essentials with Amazon EC2](https://000004.awsfcaj.com)<br>[Static Website Hosting with Amazon S3](https://000057.awsfcaj.com)|
|4|- Review the **Database & DNS** group <br>&emsp; + Amazon RDS: Multi-AZ, Read Replica, Snapshot <br>&emsp; + Amazon DynamoDB: Partition key, Sort key, GSI, Capacity mode <br>&emsp; + Amazon Route 53: Hosted zone, Records, Routing policies, Resolver|14/10/2026|14/10/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)<br>[NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com)<br>[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|
|5|- Review the **Content Delivery & Monitoring** group <br>&emsp; + Amazon CloudFront: Distribution, Cache, OAC <br>&emsp; + Amazon CloudWatch: Metrics, Logs, Alarms <br>&emsp; + AWS CloudTrail: Event history, Trail <br>- Redo the labs from previous weeks that I was less confident about|15/10/2026|15/10/2026|[Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com)<br>[Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com)|
|6|- **Comprehensive hands-on:** <br>&emsp; + Follow the Building Highly Available Web Applications workshop <br>&emsp; + Build a highly available web application combining the services learned <br>&emsp; + Draw the architecture diagram <br>&emsp; + Clean up resources to avoid unexpected costs|16/10/2026|16/10/2026|[Building Highly Available Web Applications](https://000101.awsfcaj.com)|


### Week 5 Achievements:

* Consolidated the knowledge of all learned services into groups:
  * Networking & Security: VPC, IAM
  * Compute & Storage: EC2, S3
  * Database & DNS: RDS, DynamoDB, Route 53
  * Content Delivery & Monitoring: CloudFront, CloudWatch, CloudTrail
* Strengthened weaker areas and redid the important labs.
* Understood the role of each service and how they connect within a web system:
  * Users reach the application through DNS and CloudFront
  * The load balancer and EC2 run the application and retrieve data from the database and S3
  * IAM controls access, while CloudWatch monitors the system
* Successfully built a highly available web application and drew the corresponding architecture diagram.
* Built the habit of cleaning up resources after practice to keep costs under control.
* ...
