# Tài liệu ôn tập: Buổi 01 — Nền tảng AI & ML
## Chương 1: Introduction to AI

---

### 1. Bản đồ kiến thức cốt lõi

* **Trí tuệ nhân tạo (AI):** Khái niệm rộng nhất, mô tả bất kỳ hệ thống máy tính nào thể hiện hành vi thông minh tương tự con người.
  * **Narrow AI (AI hẹp):** Thực hiện một tác vụ cụ thể tốt bằng hoặc hơn con người (ví dụ: cờ vua, nhận diện khuôn mặt). Hầu hết AI hiện nay là Narrow AI.
  * **General AI (AI chung - AGI):** AI có trí thông minh ngang con người ở mọi lĩnh vực, có khả năng tự học hỏi và suy luận. (Chưa đạt được).
  * **Super AI (Siêu AI):** AI vượt trội hơn con người ở mọi khía cạnh. (Lý thuyết tương lai).
* **Machine Learning (Học máy - ML):** Tập con của AI, thay vì lập trình các quy tắc logic rõ ràng (`if-else`), hệ thống tự động học tập quy luật từ dữ liệu để đưa ra dự đoán/quyết định.
  * *Quan hệ bao trùm:* **AI $\supset$ Machine Learning $\supset$ Deep Learning**.

---

### 2. Mối quan hệ giữa ML, Statistics (Thống kê) và Data Mining (Khai phá dữ liệu)

| Lĩnh vực | Trọng tâm | Khi nào dùng? |
| :--- | :--- | :--- |
| **Statistics** | Suy diễn toán học, kiểm định giả thuyết, tìm hiểu mối quan hệ nhân quả trên mẫu nhỏ. | Cần chứng minh mặt toán học, xác định độ tin cậy của một giả thuyết. |
| **Machine Learning** | Khả năng dự báo (prediction), tối ưu hóa thuật toán trên tập dữ liệu lớn. | Cần tạo hệ thống tự động dự đoán, phân loại thời gian thực (ví dụ: lọc spam). |
| **Data Mining** | Phát hiện các mẫu ẩn (hidden patterns) hoặc mối tương quan hữu ích trong cơ sở dữ liệu lớn mà chưa biết trước. | Cần tìm hiểu hành vi mua sắm, phát hiện xu hướng tiêu dùng tiềm năng. |

---

### 3. Phân loại Học máy (Machine Learning)

* **Supervised Learning (Học có giám sát):**
  * Dữ liệu huấn luyện có nhãn đầy đủ (Input $X$ và Output $Y$ có sẵn).
  * *Mục tiêu:* Học hàm ánh xạ $f(X) = Y$.
  * *Ví dụ:* Dự đoán giá nhà (Regression), Phân loại email spam/non-spam (Classification).
* **Unsupervised Learning (Học không giám sát):**
  * Dữ liệu huấn luyện **không** có nhãn nhãn (chỉ có $X$, không có $Y$).
  * *Mục tiêu:* Tìm cấu trúc ẩn hoặc phân nhóm dữ liệu tự nhiên.
  * *Ví dụ:* Phân cụm khách hàng (Clustering - K-means), Hệ thống gợi ý.
* **Reinforcement Learning (Học tăng cường):**
  * Tương tác qua lại giữa Agent (tác nhân) và Environment (môi trường).
  * *Mục tiêu:* Tối đa hóa phần thưởng (Reward) nhận được thông qua quá trình thử và sai (Trial and Error).
  * *Ví dụ:* AI chơi game (AlphaGo), Xe tự lái điều khiển hướng đi.

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Hệ thống đề xuất video của Netflix/YouTube dùng loại học máy nào?**
   * *Trả lời:* Sử dụng Học không giám sát (để phân cụm/gợi ý sở thích tương đồng) kết hợp Học có giám sát (dự đoán xác suất người dùng sẽ click dựa trên nhãn tương tác cũ).
2. **Nếu có bộ dữ liệu nhà đất chỉ gồm diện tích và số phòng ngủ, không có giá bán, ta có thể dùng Học có giám sát để dự đoán giá bán không?**
   * *Trả lời:* Không thể. Vì học có giám sát bắt buộc phải có nhãn (giá bán thực tế) để học và đối chiếu sai số. Lúc này ta chỉ có thể làm các bài toán học không giám sát như phân nhóm các căn hộ tương tự nhau.
