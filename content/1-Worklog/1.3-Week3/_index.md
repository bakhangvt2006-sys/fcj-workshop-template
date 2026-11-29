---
title: "Week 3 Worklog"
date: 2026-09-28
weight: 3
chapter: false
pre: "  <b> 1.3. </b>  "
---

### Week 3 Objectives:

* Gain a solid understanding of three services: Amazon RDS, Amazon DynamoDB, and Amazon Route 53.
* Distinguish between relational databases (RDS) and NoSQL databases (DynamoDB), and know when to use each.
* Practice creating and managing databases, configuring DNS, and connecting services together.

### Tasks to be carried out this week:

|Day|Task|Start Date|Completion Date|Reference Material|
|-|-|-|-|-|
|2|- Learn about **Amazon RDS** <br>&emsp; + Database engines (MySQL, PostgreSQL, ...) <br>&emsp; + Instance class and storage <br>&emsp; + DB subnet group and Security Group <br>&emsp; + Multi-AZ and Read Replica <br>&emsp; + Backup and Snapshot|28/09/2026|28/09/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)|
|3|- Learn about **Amazon DynamoDB** <br>&emsp; + Table, Item, Attribute <br>&emsp; + Partition key and Sort key <br>&emsp; + Capacity mode (On-demand / Provisioned) <br>&emsp; + Secondary Index (GSI, LSI) and TTL <br>- **Hands-on:** <br>&emsp; + Create a table <br>&emsp; + Add, update, delete, and query items <br>&emsp; + Create a Global Secondary Index and compare Query with Scan|29/09/2026|29/09/2026|[NoSQL Database Essentials with Amazon DynamoDB](https://000060.awsfcaj.com)|
|4|- Learn about **Amazon Route 53** <br>&emsp; + Hosted zones (public / private) <br>&emsp; + Record types (A, AAAA, CNAME, MX, Alias) <br>&emsp; + Routing policies and Health checks <br>&emsp; + Route 53 Resolver and hybrid DNS (Inbound / Outbound endpoints, Forwarding rules)|30/09/2026|30/09/2026|[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|
|5|- **RDS hands-on:** <br>&emsp; + Create an RDS instance in a private subnet <br>&emsp; + Connect to the database from EC2 <br>&emsp; + Create a snapshot and restore it <br>&emsp; + Explore Multi-AZ and Read Replica in the Console|01/10/2026|01/10/2026|[Database Essentials with Amazon RDS](https://000005.awsfcaj.com)|
|6|- **Route 53 hands-on (Hybrid DNS):** <br>&emsp; + Create a private hosted zone <br>&emsp; + Create a Route 53 Resolver endpoint and a forwarding rule <br>&emsp; + Verify DNS resolution with `nslookup` from EC2 <br>&emsp; + Clean up resources to avoid unexpected costs|02/10/2026|02/10/2026|[Hybrid DNS Management with Amazon Route 53](https://000010.awsfcaj.com)|


### Week 3 Achievements:

* Understood the basic concepts of Amazon RDS:
  * Database engines, instance class, and storage
  * DB subnet group and Security Group
  * Multi-AZ and Read Replica
  * Backup and Snapshot
* Understood the basic concepts of Amazon DynamoDB:
  * Table, Item, Attribute
  * Partition key and Sort key
  * Capacity mode (On-demand / Provisioned)
  * Secondary Index and TTL
* Understood the basic concepts of Amazon Route 53:
  * Hosted zones and record types
  * Routing policies and Health checks
  * Route 53 Resolver and hybrid DNS
* Learned when to use RDS (relational data, complex queries) and when to use DynamoDB (fast key-based access, easy scaling).
* Successfully completed the following hands-on tasks:
  * Created an RDS instance, connected from EC2, and created and restored a snapshot
  * Created a DynamoDB table, worked with items, and created a Global Secondary Index
  * Configured hybrid DNS with Route 53 and verified resolution
* Built the habit of cleaning up resources after practice to keep costs under control.
* ...
