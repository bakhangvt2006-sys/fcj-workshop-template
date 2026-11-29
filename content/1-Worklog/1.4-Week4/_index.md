---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: "  <b> 1.4. </b>  "
---

### Week 4 Objectives:

* Gain a solid understanding of three services: Amazon CloudFront, Amazon CloudWatch, and AWS CloudTrail.
* Learn how to deliver content quickly and securely through a network of edge locations.
* Learn how to monitor resources, set up alarms, and track the history of actions in an AWS account.

### Tasks to be carried out this week:

|Day|Task|Start Date|Completion Date|Reference Material|
|-|-|-|-|-|
|2|- Learn about **Amazon CloudFront** <br>&emsp; + Distribution and Edge locations <br>&emsp; + Origins (S3, Load Balancer, ...) <br>&emsp; + Cache behavior and TTL <br>&emsp; + Invalidation <br>&emsp; + Origin Access Control (OAC) and HTTPS|05/10/2026|05/10/2026|[Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com)|
|3|- Learn about **Amazon CloudWatch** <br>&emsp; + Metrics <br>&emsp; + Logs (Log group, Log stream) <br>&emsp; + Alarms <br>&emsp; + Dashboards <br>&emsp; + CloudWatch Agent|06/10/2026|06/10/2026|[Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com)|
|4|- Learn about **AWS CloudTrail** <br>&emsp; + Event history <br>&emsp; + Management events and Data events <br>&emsp; + Trails and storing logs in S3 <br>&emsp; + Differences between CloudTrail and CloudWatch <br>- View Event history in the Console to see who did what|07/10/2026|07/10/2026|-|
|5|- **CloudFront hands-on:** <br>&emsp; + Prepare an S3 bucket hosting a static website <br>&emsp; + Create a CloudFront distribution with S3 as the origin <br>&emsp; + Configure OAC to block direct access to the bucket <br>&emsp; + Check cache hits / misses and perform an invalidation|08/10/2026|08/10/2026|[Content Delivery with Amazon CloudFront](https://000094.awsfcaj.com)|
|6|- **CloudWatch hands-on:** <br>&emsp; + View EC2 metrics <br>&emsp; + Create a CloudWatch alarm monitoring CPU and send an email via SNS <br>&emsp; + Create a dashboard showing key metrics <br>&emsp; + View logs in CloudWatch Logs <br>&emsp; + Clean up resources to avoid unexpected costs|09/10/2026|09/10/2026|[Monitoring with Amazon CloudWatch](https://000008.awsfcaj.com)|


### Week 4 Achievements:

* Understood the basic concepts of Amazon CloudFront:
  * Distribution, Edge locations, and Origins
  * Cache behavior, TTL, and Invalidation
  * Origin Access Control (OAC) and HTTPS
* Understood the basic concepts of Amazon CloudWatch:
  * Metrics, Logs, Alarms, and Dashboards
  * CloudWatch Agent
* Understood the basic concepts of AWS CloudTrail:
  * Event history, Management events, and Data events
  * Trails and storing logs in S3
* Learned to distinguish CloudWatch (monitoring performance, logs, and alerts) from CloudTrail (recording who did what in the account).
* Successfully completed the following hands-on tasks:
  * Delivered a static website from S3 through CloudFront, blocking direct bucket access with OAC
  * Created an EC2 CPU alarm, received alerts by email, and created a dashboard
  * Viewed CloudTrail Event history in the Console
* Built the habit of cleaning up resources after practice to keep costs under control.
* ...
