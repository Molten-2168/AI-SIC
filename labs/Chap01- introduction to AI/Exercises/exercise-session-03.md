# BÀI TẬP BUỔI 03
## Chủ đề: Kỹ thuật nâng cao, Thị trường & Xu hướng

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Thuyết trình nhóm (Lightning talk) & Phân tích tình huống (Case study).
> Bài tập này được thiết kế để luyện tập đúng trọng tâm kiểm tra.

### Mục tiêu học thuật
- Mở rộng tầm nhìn về Edge AI, GenAI, RL, XAI.
- Ứng dụng AI trong các ngành công nghiệp.

### Dataset sử dụng trong buổi này
| Tên dataset | Cách tải | Mục đích |
|---|---|---|
| Không yêu cầu dataset cụ thể | N/A | Buổi học tập trung phân tích case study và chiến lược |

### Thiết lập môi trường
*(Phần này không yêu cầu lập trình cho buổi 3, sinh viên dùng công cụ phân tích và đọc tài liệu)*

---

#### PHẦN 1: THIẾT LẬP & KHÁI NIỆM NỀN TẢNG

1. *(R/U)* Định nghĩa ngắn gọn Edge AI. Điểm khác biệt lớn nhất của nó so với Cloud AI là gì?
2. *(R/U)* Reinforcement Learning (Học tăng cường) dựa trên nguyên lý cốt lõi nào (Gợi ý: Phần thưởng và Hình phạt)?
3. *(R/U)* Explainable AI (XAI) là gì? Giải thích bằng một thuật ngữ đơn giản dễ hiểu.
4. *(R/U)* Nêu 2 nguyên nhân tại sao Generative AI (AI tạo sinh) lại bùng nổ trong những năm gần đây.

---

#### PHẦN 2: PHÂN TÍCH CASE STUDY (ÁP DỤNG NGÀNH)

5. *(Ap)* Trong ngành Tài chính, AI được ứng dụng để phát hiện gian lận. Phương pháp Machine Learning nào (Supervised/Unsupervised/RL) phù hợp nhất với bài toán này nếu ta có dữ liệu lịch sử rất chi tiết?
6. *(Ap)* Trình bày 1 kịch bản ứng dụng Edge AI trên xe tự lái. Tại sao ở kịch bản này không thể dùng Cloud AI?
7. *(An/Ev)* Phân tích rủi ro đạo đức khi sử dụng hệ thống AI tự động duyệt hồ sơ tín dụng (vay vốn) nhưng là một "hộp đen" (Black box).
8. *(An/Ev)* Dựa vào câu 7, hãy đề xuất cách XAI có thể giải quyết bài toán đạo đức và pháp lý trong duyệt vay tín dụng.

---

#### PHẦN 3: PHÂN TÍCH, DIỄN GIẢI & PHẢN BIỆN CHUYÊN SÂU

9. *(An/Ev)* RLHF (Reinforcement Learning from Human Feedback) là một quy trình quan trọng tạo ra ChatGPT. Hãy phân tích tại sao việc chỉ dùng Dữ liệu văn bản khổng lồ (Text corpus) là chưa đủ mà phải cần đến "Human Feedback".
10. *(An/Ev)* Nếu dữ liệu y tế luôn được bảo mật nghiêm ngặt (HIPAA, GDPR), làm thế nào các công ty AI có thể đào tạo mô hình phân tích bệnh án? Giải thích khái niệm Synthetic Data.
11. *(An/Ev)* Đánh giá tính khả thi: Có thể áp dụng 100% Edge AI cho các camera giám sát giao thông tại Việt Nam không? Phân tích bài toán chi phí phần cứng vs. băng thông.
12. *(An/Ev)* Một CEO ngành Nông nghiệp muốn triển khai hệ thống IoT + AI dự đoán năng suất mùa màng. Hệ thống này cần thu thập những dữ liệu đầu vào nào?
13. *(An/Ev)* Trong ngữ cảnh Chính phủ số (E-Government), "Human-in-the-loop" có ý nghĩa gì? Tại sao không nên để AI quyết định 100% các thủ tục hành chính?
14. *(An/Ev)* GenAI (như Midjourney hoặc ChatGPT) có thể gây ra thách thức bản quyền lớn. Hãy phản biện lập luận: "AI tạo sinh chỉ đơn giản là cắt ghép từ các tác phẩm có sẵn".
15. *(An/Ev)* So sánh mức độ rủi ro (Risk Level) khi áp dụng AI trong Y tế so với áp dụng AI trong Thương mại điện tử (Gợi ý: False Positives/Negatives ảnh hưởng thế nào).
16. *(An/Ev)* Một bệnh viện lớn muốn dự đoán bệnh nhân có nguy cơ suy tim trong 30 ngày tới. Đây là bài toán Classification hay Regression?
17. *(An/Ev)* Trong trò chơi cờ vây (AlphaGo), AI có thể tự chơi hàng triệu ván với chính nó. Tại sao kỹ thuật tương tự lại khó áp dụng cho việc đào tạo Robot phẫu thuật thực tế?
18. *(An/Ev)* Phân tích tầm quan trọng của việc xây dựng "Đạo đức AI" (AI Ethics) đối với các tập đoàn công nghệ lớn.
19. *(An/Ev)* Dựa vào xu hướng thị trường, theo bạn, rào cản lớn nhất để ứng dụng AI diện rộng tại doanh nghiệp vừa và nhỏ ở Việt Nam hiện nay là gì? (Chi phí, nhân sự hay dữ liệu?)
20. *(An/Ev)* Tổng hợp: Trình bày một lộ trình 3 bước (ngắn gọn) để một ngân hàng truyền thống bắt đầu áp dụng XAI vào bộ phận chăm sóc khách hàng.

---

### Prompt 1: Khám phá XAI và Black box

```text
Trong ngành y tế và ngân hàng, khái niệm "Black box AI" là gì và tại sao nó lại nguy hiểm? Hãy đóng vai một chuyên gia tư vấn công nghệ, giải thích cách "Explainable AI (XAI)" khắc phục tình trạng này. Sau đó, đưa ra một case study ảo để tôi phân tích lợi ích của XAI.
```
> **Dùng khi:** Bạn đang làm các câu 7, 8, 20 và cần hiểu rõ động lực của các tập đoàn lớn khi chi tiền cho XAI.

### Prompt 2: Ứng dụng thực tiễn của Reinforcement Learning

```text
Giải thích Reinforcement Learning trong môi trường Xe tự lái theo cách dễ hiểu nhất (chỉ ra đâu là Agent, Environment, State, Action và Reward). Phân tích sự khó khăn khi chuyển từ thế giới mô phỏng sang thực tế. Sau đó đặt cho tôi 1 tình huống giả định để kiểm tra hiểu biết.
```
> **Dùng khi:** Bạn chuẩn bị làm câu 17 và muốn hiểu rõ bản chất của RL trong Robotics.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 3 môn Machine Learning với chủ đề Kỹ thuật nâng cao, Thị trường & Xu hướng.
Hình thức kiểm tra trên lớp sẽ là Thuyết trình nhóm (Lightning talk) & Phân tích tình huống.

[Dán câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi theo các tiêu chí sau:
- Lập luận có logic rõ ràng không?
- Dùng ví dụ cụ thể để minh họa chưa?
- Có nhận ra trade-off (sự đánh đổi) và giới hạn của công nghệ không?

Cuối cùng, đặt cho tôi 1 câu hỏi phản biện gắt gao (như một nhà đầu tư hỏi start-up) để tôi luyện tập thuyết trình trên lớp.
```
