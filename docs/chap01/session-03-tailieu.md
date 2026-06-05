# Tài liệu ôn tập: Buổi 03 — Kỹ thuật AI nâng cao, Xu hướng & Thị trường
## Chương 1: Introduction to AI

---

### 1. Kỹ thuật AI hiện đại và nâng cao

* **Generative AI (AI tạo sinh):**
  * *Khái niệm:* Các mô hình AI có khả năng tạo ra nội dung mới (văn bản, hình ảnh, âm thanh, mã nguồn) thay vì chỉ phân tích dữ liệu cũ.
  * *Công nghệ lõi:* Dựa trên các kiến trúc như Transformer (LLMs - GPT), Diffusion Models (Midjourney, Stable Diffusion).
* **Reinforcement Learning from Human Feedback (RLHF):**
  * Sự kết hợp giữa Học tăng cường và phản hồi từ con người để căn chỉnh (align) các câu trả lời của mô hình ngôn ngữ lớn (như ChatGPT), giúp câu trả lời an toàn, trung thực và hữu ích hơn.
* **XAI (Explainable AI - AI có thể giải thích được):**
  * *Khái niệm:* Các phương pháp thiết kế mô hình AI sao cho con người có thể hiểu và giải thích được lý do tại sao AI đưa ra quyết định đó.
  * *Tại sao cần:* Rất quan trọng trong các lĩnh vực rủi ro cao như Y tế (giải thích lý do chẩn đoán bệnh) và Tài chính (giải thích lý do từ chối duyệt khoản vay cho khách hàng). Tránh tình trạng AI hoạt động như một "Black Box" (hộp đen bí ẩn).
* **Edge AI (AI biên):**
  * *Khái niệm:* Chạy mô hình AI trực tiếp trên các thiết bị phần cứng vật lý ở biên (điện thoại, camera thông minh, thiết bị IoT) thay vì gửi dữ liệu lên đám mây (Cloud AI).
  * *Ưu điểm:* Giảm độ trễ, tiết kiệm băng thông mạng, tăng độ bảo mật thông tin cá nhân.

---

### 2. Xu hướng ứng dụng AI trong các ngành công nghiệp

* **Tài chính - Ngân hàng:** Phát hiện giao dịch gian lận (Fraud Detection), chấm điểm tín dụng tự động (Credit Scoring), Chatbot hỗ trợ khách hàng 24/7.
* **Y tế:** Hỗ trợ bác sĩ phân tích hình ảnh nội soi, cộng hưởng từ (MRI) phát hiện sớm tế bào ung thư; ứng dụng Robot phẫu thuật chính xác cao.
* **Nông nghiệp:** Ứng dụng thiết bị IoT giám sát nhiệt độ đất, Drone phun thuốc bảo vệ thực vật tự động, phát hiện sâu bệnh qua ảnh chụp lá cây.
* **Chính phủ:** Cung cấp dịch vụ công trực tuyến tích hợp AI, tối ưu hóa giao thông công cộng, mô hình ra quyết định có giám sát của con người (Human-in-the-loop).

---

### 3. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Một ngân hàng muốn áp dụng AI để tự động phê duyệt hoặc từ chối các hồ sơ vay vốn tín dụng. Cơ quan quản lý yêu cầu ngân hàng phải giải trình được lý do cụ thể khi từ chối hồ sơ khách hàng. Ngân hàng nên lựa chọn giải pháp công nghệ AI nào?**
   * *Trả lời:* Ngân hàng bắt buộc phải dùng **Explainable AI (XAI)**. XAI sẽ cung cấp các chỉ số đóng góp của từng đặc trưng (ví dụ: thu nhập quá thấp, lịch sử nợ xấu) dẫn đến quyết định từ chối duyệt hồ sơ, đáp ứng yêu cầu pháp lý.
2. **Tại sao dữ liệu tổng hợp (Synthetic Data) lại là một giải pháp cứu cánh quan trọng trong huấn luyện mô hình AI Y tế?**
   * *Trả lời:* Vì dữ liệu bệnh án thật của bệnh nhân bị ràng buộc nghiêm ngặt bởi luật bảo mật thông tin cá nhân. Dữ liệu tổng hợp do AI tạo sinh sinh ra có các tính chất y khoa giống thật nhưng không thuộc về bất kỳ bệnh nhân cụ thể nào, giúp kỹ sư thoải mái huấn luyện mô hình mà không vi phạm pháp luật.
