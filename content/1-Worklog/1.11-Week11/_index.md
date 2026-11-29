---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: "  <b> 1.11. </b>  "
---

### Week 11 Objectives:

* Review and consolidate the knowledge of the services learned in weeks 9 and 10: ELB, Auto Scaling, KMS, Secrets Manager, Bedrock, SES, and WAF.
* Strengthen weaker areas by redoing the simple hands-on labs.
* Combine some of the services learned and draw the corresponding architecture diagram.

### Tasks to be carried out this week:

|Day|Task|Start Date|Completion Date|Reference Material|
|-|-|-|-|-|
|2|- Review **ELB** and **Auto Scaling** <br>&emsp; + Load balancer types, Listeners, Target groups, Health checks <br>&emsp; + Launch template, Auto Scaling group, Scaling policies <br>- Redo the lab on creating an ALB and an Auto Scaling group|23/11/2026|23/11/2026|[Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com)|
|3|- Review **KMS** and **Secrets Manager** <br>&emsp; + KMS keys and data encryption <br>&emsp; + Storing and retrieving secrets <br>- Redo the lab on encrypting an S3 bucket and creating a secret|24/11/2026|24/11/2026|[Encryption with AWS KMS](https://000033.awsfcaj.com)<br>[Credentials Management with AWS Secrets Manager](https://000096.awsfcaj.com)|
|4|- Review **Amazon Bedrock** and **Amazon SES** <br>&emsp; + Bedrock: foundation models, IAM permissions, pricing <br>&emsp; + SES: identity verification, sandbox, bounces and complaints <br>- Reread the theory notes compiled in week 10|25/11/2026|25/11/2026|-|
|5|- Review **AWS WAF** <br>&emsp; + Web ACL, Rules, Managed rule groups, Rate-based rules <br>- Redo the lab on creating a Web ACL <br>- Compare the roles of the security services (IAM, KMS, Secrets Manager, WAF) <br>- Compile summary notes for weeks 9 and 10|26/11/2026|26/11/2026|[Application Protection with AWS WAF](https://000026.awsfcaj.com)|
|6|- **Comprehensive hands-on (simple):** <br>&emsp; + Create an ALB in front of the EC2 instances of an Auto Scaling group <br>&emsp; + Associate a WAF Web ACL with the ALB <br>&emsp; + Draw the architecture diagram <br>&emsp; + Clean up resources to avoid unexpected costs|27/11/2026|27/11/2026|[Scaling Applications with EC2 Auto Scaling](https://000006.awsfcaj.com)<br>[Application Protection with AWS WAF](https://000026.awsfcaj.com)|


### Week 11 Achievements:

* Consolidated the knowledge of the services learned in weeks 9 and 10:
  * ELB and Auto Scaling
  * KMS and Secrets Manager
  * Bedrock and SES
  * WAF
* Strengthened weaker areas and redid the important labs.
* Clearly distinguished the role of each service:
  * ELB and Auto Scaling: distribute requests and automatically adjust the number of EC2 instances
  * KMS: encrypts data
  * Secrets Manager: stores passwords and API keys securely
  * Bedrock: uses foundation models through an API
  * SES: sends email
  * WAF: filters malicious requests before they reach the application
* Built a small architecture with an ALB, an Auto Scaling group, and WAF, and drew the corresponding architecture diagram.
* Built the habit of cleaning up resources after practice to keep costs under control.
* ...
