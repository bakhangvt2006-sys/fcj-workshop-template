---
title: "Week 2 Worklog"
date: 2026-09-21
weight: 2
chapter: false
pre: "  <b> 1.2. </b>  "
---

### Week 2 Objectives:

* Gain a solid understanding of three foundational AWS services: IAM, S3, and EC2.
* Practice creating and managing resources for each service using the AWS Console and AWS CLI.
* Learn how to combine IAM, S3, and EC2 so that services can access each other securely.

### Tasks to be carried out this week:

|Day|Task|Start Date|Completion Date|Reference Material|
|-|-|-|-|-|
|2|- Learn about **IAM** <br>&emsp; + Users and Groups <br>&emsp; + Roles <br>&emsp; + Policies (JSON) <br>&emsp; + Principle of least privilege <br>&emsp; + Root account and MFA|21/09/2026|21/09/2026|[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|3|- Learn about **Amazon S3** <br>&emsp; + Buckets and Objects <br>&emsp; + Storage classes <br>&emsp; + Versioning <br>&emsp; + Bucket policy and access control <br>- **Hands-on:** <br>&emsp; + Create a bucket and upload files <br>&emsp; + Enable static website hosting <br>&emsp; + Access the website through the S3 endpoint|22/09/2026|22/09/2026|[Static Website Hosting with Amazon S3](https://000057.awsfcaj.com)|
|4|- Learn about **Amazon EC2** <br>&emsp; + Instance types <br>&emsp; + AMI <br>&emsp; + EBS volumes <br>&emsp; + Security Group <br>&emsp; + Elastic IP <br>- **Hands-on:** <br>&emsp; + Create an EC2 instance <br>&emsp; + Connect via SSH <br>&emsp; + Attach an EBS volume|23/09/2026|23/09/2026|[Compute Essentials with Amazon EC2](https://000004.awsfcaj.com)|
|5|- **IAM hands-on:** <br>&emsp; + Create IAM users and groups <br>&emsp; + Assign policies following the principle of least privilege <br>&emsp; + Enable MFA for the account <br>&emsp; + Create an IAM role for EC2|24/09/2026|24/09/2026|[Access Management with AWS IAM](https://000002.awsfcaj.com)|
|6|- **IAM role for EC2 hands-on:** <br>&emsp; + Attach an IAM role to an EC2 instance <br>&emsp; + Access S3 from EC2 using the AWS CLI (without access keys) <br>&emsp; + Test allowed and denied access <br>&emsp; + Clean up resources to avoid unexpected costs|25/09/2026|25/09/2026|[Instance Profiling with IAM Roles for EC2](https://000048.awsfcaj.com)|


### Week 2 Achievements:

* Understood and distinguished the components of IAM:
  * Users, Groups, and Roles
  * Policies and the principle of least privilege
  * Root account and MFA
* Gained foundational knowledge of Amazon S3:
  * Buckets, Objects, and storage classes
  * Versioning
  * Bucket policy and access control
* Gained foundational knowledge of Amazon EC2:
  * Instance types, AMI, and EBS volumes
  * Security Group and Elastic IP
* Successfully completed the following hands-on tasks:
  * Created an S3 bucket, uploaded files, and hosted a static website
  * Created an EC2 instance, connected via SSH, and attached an EBS volume
  * Created IAM users, groups, policies, and roles, and enabled MFA
* Learned how to grant an EC2 instance access to S3 through an IAM role instead of using access keys.
* Built the habit of cleaning up resources after practice to keep costs under control.
* ...
