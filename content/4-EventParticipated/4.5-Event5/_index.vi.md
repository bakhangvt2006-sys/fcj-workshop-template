---
title: "First Cloud AI Journey: Weekly Meet Up 14/11"
date: 2026-11-14
weight: 5
chapter: false
pre: "  <b>4.5.</b>  "
---

### Thông tin sự kiện

* **Tên sự kiện:** First Cloud AI Journey: Weekly Meet Up 14/11
* **Ngày diễn ra:** 14/11/2026
* **Diễn giả:** Nguyễn Lâm Anh, Trần Phương Huyền, Phúc Khang, Huỳnh An Khương, Nguyễn Quốc Bảo (thành viên AWS First Cloud Journey – FCJ)
* **Đơn vị tổ chức:** AWS First Cloud Journey (FCJ) và AWS Study Group

---

### Tóm tắt buổi chia sẻ

Ngày 14/11/2026, cộng đồng AWS First Cloud Journey (FCJ) tiếp tục chuỗi sinh hoạt chuyên môn với buổi **AWS Cloud Mastery** về cách xây dựng Agent trên Amazon Bedrock. Câu hỏi xuyên suốt là làm thế nào để một ý tưởng AI đi từ bản demo ban đầu đến một ứng dụng an toàn, ổn định và sẵn sàng phục vụ người dùng thật.

Buổi gặp mặt diễn ra tại văn phòng AWS Việt Nam ở TP. Hồ Chí Minh, quy tụ sinh viên và những bạn mới bước vào ngành công nghệ. Các bạn cùng tìm hiểu kiến trúc của **Amazon Bedrock AgentCore**. Thay vì chỉ dừng ở những demo chatbot đơn giản, các diễn giả trình bày những việc đội ngũ kỹ thuật phải xử lý khi đưa AI Agent vào hoạt động trong doanh nghiệp thực tế, với trọng tâm là **bảo mật, độ tin cậy và khả năng mở rộng**.

---

### Nội dung kỹ thuật chính

#### 1\. Từ bản demo AI đến hệ thống vận hành thực tế

Phần mở đầu mang tên **"From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud."** Thông điệp chính là một chatbot chạy được mới chỉ là điểm khởi đầu, vì vận hành một AI Agent cho doanh nghiệp đòi hỏi nỗ lực kỹ thuật rộng hơn nhiều.

Các diễn giả đề cập ba thách thức chính:

* **Cân bằng hiệu năng và chi phí:** Giữ cho Agent phản hồi nhanh, đồng thời kiểm soát chi phí suy luận của mô hình và hạ tầng khi lượng yêu cầu tăng dần.
* **Tích hợp và kiểm soát quyền truy cập:** Cho phép Agent kết nối với hệ thống nghiệp vụ và dịch vụ bên ngoài, nhưng đặt ra giới hạn rõ ràng về những gì mỗi Agent được làm và chặn mọi thao tác trái phép.
* **Giám sát và đánh giá chất lượng:** Theo dõi cách Agent suy luận và gọi công cụ, đồng thời xem câu trả lời và hành động của nó có đáp ứng yêu cầu hay không.

#### 2\. Xây dựng giải pháp quy mô lớn với Amazon Bedrock AgentCore

Các diễn giả cho thấy **Amazon Bedrock AgentCore** có thể phục vụ môi trường doanh nghiệp lớn với hàng trăm Agent, hàng nghìn công cụ, hàng trăm MCP server và hơn 100.000 tenant.

Một số thành phần và ý tưởng thiết kế quan trọng được giới thiệu:

* **Xác thực và phân quyền cho yêu cầu đến và đi:**

  * Buổi chia sẻ giới thiệu bộ khung **Universal 5-Step Skeleton** có thể tái sử dụng để xử lý các tương tác an toàn thông qua **Bedrock AgentCore Gateway** và **AgentCore Identity**.
  * Mọi yêu cầu đi vào đều phải được xác minh, chẳng hạn bằng JWT hoặc thông tin xác thực IAM, trước khi Agent được phép dùng công cụ bên ngoài hay MCP server.
  * Cách làm này tạo ra kênh giao tiếp có kiểm soát giữa người dùng, Agent và các dịch vụ được kết nối.
* **Quản lý ngữ cảnh và hội thoại bằng AgentCore Memory:**

  * **Bộ nhớ ngắn hạn:** Lưu các tin nhắn và dữ liệu phiên của cuộc trò chuyện hiện tại theo luồng đồng bộ, giúp Agent nhớ diễn biến đang diễn ra.
  * **Bộ nhớ dài hạn:** Có bước trích xuất tự động, phân tích các lần tương tác trước theo cách bất đồng bộ rồi sắp xếp thông tin hữu ích vào các nhóm:

    * **Semantic (ngữ nghĩa):** Tri thức và thông tin có ý nghĩa rút ra từ các tương tác.
    * **User Preferences (sở thích người dùng):** Thói quen và sở thích riêng của từng người dùng.
    * **Summarization (tóm tắt):** Bản tóm lược cô đọng của các cuộc hội thoại trước.
    * **Episodic (tình huống):** Ghi chép về các tác vụ và trải nghiệm đã qua, có thể định hướng cho hành động sau này.
* **Hạ tầng AWS cấp độ production:**

  * Ứng dụng có thể được triển khai trên nhiều Availability Zone (**Multi-AZ**) để tăng tính sẵn sàng và khả năng chịu lỗi.
  * Các thành phần then chốt gồm tách subnet công khai và riêng tư, bổ sung cân bằng tải, xây dựng lớp điều phối Agent và tích hợp khả năng quan sát xuyên suốt hệ thống.
  * Những thực hành này tạo nền tảng vững chắc hơn cho ứng dụng AI hoạt động ở quy mô lớn.

---

### Tương tác và kết nối cộng đồng

* **Thảo luận kỹ thuật và hỏi đáp:** Sinh viên và những người yêu công nghệ tại TP. Hồ Chí Minh tham gia sôi nổi. Các câu hỏi xoay quanh những vấn đề thực tế như giới hạn quyền của AI Agent khi kết nối với backend production, kiểm soát chi phí vận hành và định hướng nghề nghiệp trong lĩnh vực Cloud và AI.
* **Quiz ôn tập kiến thức:** Gần cuối buổi, phần quiz tương tác giúp củng cố những nội dung đã trình bày. Người tham gia ôn lại về phân quyền ở Gateway, bộ nhớ ngắn hạn và dài hạn của AgentCore, cùng việc triển khai Multi-AZ.
* **Hoạt động cộng đồng sắp tới:** Trước khi kết thúc, ban tổ chức thông báo về **AWS Student Community Day Vietnam 2026**, sự kiện lớn sắp diễn ra nhằm tạo thêm cơ hội để sinh viên học hỏi, trao đổi ý tưởng và kết nối với cộng đồng AWS.

---
### Hình ảnh từ sự kiện
![First Cloud AI Journey: Weekly Meet Up](/images/4-EventParticipated/4.5-Event5/event5.jpg)

### Điều tôi rút ra

1. **Đi xa hơn một bản prototype chạy được:** Để một AI Agent đủ sức dùng trong doanh nghiệp, cần nhiều hơn là thêm tính năng trò chuyện. Bảo mật qua Gateway và Identity, bộ nhớ dài hạn có cấu trúc và việc giám sát hành vi liên tục nên được tính đến ngay từ đầu.
2. **Nhìn kiến trúc như một tổng thể:** Buổi chia sẻ mở rộng góc nhìn của tôi về cách **Amazon Bedrock AgentCore** kết hợp với hạ tầng VPC Multi-AZ. Sự kết hợp này đặt nền móng cho các hệ thống AI có tính sẵn sàng cao, mở rộng được và đủ sức xử lý nhiều Agent, công cụ cùng tác vụ.
3. **Học hỏi liên tục cùng cộng đồng AWS:** Tham gia các buổi chuyên đề ngay tại văn phòng AWS giúp tôi khám phá dịch vụ mới, hiểu cách áp dụng vào thực tế và học hỏi kiến thức kiến trúc từ các diễn giả giàu kinh nghiệm cùng thành viên cộng đồng.

