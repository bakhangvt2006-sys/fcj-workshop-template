---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: "  <b> 1.7. </b>  "
---

### Mục tiêu tuần 7:

* Nắm vững kiến thức cơ bản về 3 dịch vụ: Amazon SNS, Amazon SQS và Amazon EventBridge.
* Hiểu mô hình giao tiếp bất đồng bộ và cách tách rời (decouple) các thành phần trong hệ thống.
* Phân biệt được vai trò của SNS, SQS và EventBridge, biết khi nào nên dùng dịch vụ nào.

### Các công việc cần triển khai trong tuần này:

|Thứ|Công việc|Ngày bắt đầu|Ngày hoàn thành|Nguồn tài liệu|
|-|-|-|-|-|
|2|- Tìm hiểu **Amazon SNS** <br>&emsp; + Mô hình publish / subscribe <br>&emsp; + Topic, Publisher và Subscriber <br>&emsp; + Các loại subscription (Email, SMS, HTTP, Lambda, SQS) <br>&emsp; + Fan-out và Message filtering <br>&emsp; + Standard và FIFO topic|26/10/2026|26/10/2026|[Messaging Systems with SQS and SNS](https://000077.awsfcaj.com)|
|3|- Tìm hiểu **Amazon SQS** <br>&emsp; + Queue, Producer và Consumer <br>&emsp; + Standard và FIFO queue <br>&emsp; + Visibility timeout và Message retention <br>&emsp; + Long polling và Delay queue <br>&emsp; + Dead-letter queue (DLQ)|27/10/2026|27/10/2026|[Messaging Systems with SQS and SNS](https://000077.awsfcaj.com)|
|4|- Tìm hiểu **Amazon EventBridge** <br>&emsp; + Event bus (default và custom) <br>&emsp; + Rule và Event pattern <br>&emsp; + Target <br>&emsp; + Lịch chạy theo cron / rate <br>- So sánh SNS, SQS và EventBridge|28/10/2026|28/10/2026|-|
|5|- **Thực hành SNS và SQS:** <br>&emsp; + Làm theo workshop Messaging Systems with SQS and SNS <br>&emsp; + Tạo SNS topic và đăng ký nhận email <br>&emsp; + Tạo SQS queue và đăng ký vào SNS topic (fan-out) <br>&emsp; + Publish message, nhận và xóa message trong queue <br>&emsp; + Cấu hình dead-letter queue và thử xử lý message lỗi|29/10/2026|29/10/2026|[Messaging Systems with SQS and SNS](https://000077.awsfcaj.com)|
|6|- **Thực hành Event-Driven Architecture:** <br>&emsp; + Làm theo workshop Event-Driven Architecture <br>&emsp; + Kết hợp SNS, SQS và các dịch vụ đã học để xử lý sự kiện <br>&emsp; + Theo dõi log trên CloudWatch <br>&emsp; + Dọn dẹp tài nguyên để tránh phát sinh chi phí|30/10/2026|30/10/2026|[Event-Driven Architecture](https://000054.awsfcaj.com)|


### Kết quả đạt được tuần 7:

* Hiểu được các khái niệm cơ bản của Amazon SNS:
  * Mô hình publish / subscribe, Topic và Subscription
  * Fan-out và Message filtering
  * Standard và FIFO topic
* Hiểu được các khái niệm cơ bản của Amazon SQS:
  * Queue, Producer và Consumer
  * Standard và FIFO queue
  * Visibility timeout, Long polling
  * Dead-letter queue (DLQ)
* Hiểu được các khái niệm cơ bản của Amazon EventBridge:
  * Event bus, Rule, Event pattern và Target
  * Lịch chạy theo cron / rate
* Phân biệt được vai trò của từng dịch vụ:
  * SNS: gửi một thông báo đến nhiều nơi nhận cùng lúc
  * SQS: hàng đợi lưu message để xử lý bất đồng bộ, tránh mất dữ liệu
  * EventBridge: định tuyến sự kiện theo quy tắc và chạy theo lịch
* Đã thực hành thành công:
  * Tạo SNS topic, nhận thông báo qua email và đăng ký SQS vào topic
  * Gửi, nhận, xóa message trong SQS và cấu hình dead-letter queue
  * Dựng kiến trúc hướng sự kiện theo workshop Event-Driven Architecture
* Có thói quen dọn dẹp tài nguyên sau khi thực hành để kiểm soát chi phí.
* ...
