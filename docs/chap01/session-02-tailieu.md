# Tài liệu ôn tập: Buổi 02 — Quy trình ML & Ứng dụng thực tế
## Chương 1: Introduction to AI

---

### 1. Quy trình Machine Learning 6 bước (ML Pipeline)

1. **Định nghĩa bài toán (Define Problem):** Xác định mục tiêu kinh doanh, chuyển đổi thành bài toán ML cụ thể (ví dụ: dự đoán khách hàng rời bỏ dịch vụ).
2. **Thu thập dữ liệu (Data Collection):** Thu thập dữ liệu từ các nguồn (SQL database, file CSV, web scraping, cảm biến...).
3. **Tiền xử lý dữ liệu (Data Preprocessing):**
   * Làm sạch dữ liệu bẩn, xử lý giá trị khuyết (NaN), loại bỏ dữ liệu trùng lặp (duplicates).
   * Chuẩn hóa đặc trưng (Scaling), xử lý dữ liệu ngoại lai (Outliers).
   * *Đặc điểm:* Đây là bước mất nhiều thời gian nhất của kỹ sư dữ liệu (thường chiếm tới 70-80% toàn dự án).
4. **Huấn luyện mô hình (Model Training):** Lựa chọn thuật toán thích hợp (Linear Regression, Decision Tree, Random Forest...) và cho học trên tập dữ liệu huấn luyện (Training Set).
5. **Đánh giá mô hình (Model Evaluation):** Đánh giá hiệu suất mô hình trên dữ liệu kiểm tra (Test Set) chưa từng xuất hiện trong quá trình học để đảm bảo tính khách quan.
6. **Cải thiện mô hình (Model Improvement):** Tinh chỉnh các tham số (Hyperparameters), thử nghiệm mô hình phức tạp hơn hoặc thu thập thêm dữ liệu chất lượng cao.

---

### 2. Các hạn chế lớn trong Machine Learning

* **Overfitting (Quá khớp / Học vẹt):**
  * *Biểu hiện:* Độ chính xác cực kỳ cao trên tập huấn luyện (Train set) nhưng rất kém trên tập kiểm tra (Test set).
  * *Nguyên nhân:* Mô hình quá phức tạp, học cả những chi tiết nhiễu (noise) của tập huấn luyện; hoặc dữ liệu huấn luyện quá ít và không mang tính đại diện.
* **Underfitting (Chưa khớp):**
  * *Biểu hiện:* Hoạt động kém trên cả tập huấn luyện lẫn tập kiểm tra.
  * *Nguyên nhân:* Mô hình quá đơn giản (ví dụ dùng đường thẳng tuyến tính để khớp dữ liệu đường cong phi tuyến) hoặc dữ liệu thiếu các biến số quan trọng.
* **Dữ liệu chất lượng kém (Poor Quality Data):**
  * Dữ liệu thiếu hụt hoặc chứa nhiều nhiễu làm sai lệch xu hướng thực tế của thuật toán.

---

### 3. Tại sao chọn Machine Learning thay vì Lập trình truyền thống?

* **Lập trình truyền thống (Rule-based):** Người lập trình tự nghĩ ra các quy tắc logic (`if-else`) và truyền cho máy tính để xử lý dữ liệu đầu vào.
  * *Hạn chế:* Không thể giải quyết các bài toán có hàng nghìn biến số hoặc quy tắc biến thiên liên tục (ví dụ: nhận diện nét chữ, phát hiện giao dịch gian lận).
* **Machine Learning:** Đưa dữ liệu đầu vào (Input) cùng kết quả thực tế (Output) vào máy tính, máy tính sẽ tự động tìm kiếm quy luật và sinh ra chương trình (Model).

---

### 4. Ứng dụng thực tế của AI

* **Computer Vision (Thị giác máy tính):** Giúp máy tính có khả năng nhìn và hiểu hình ảnh/video tương tự con người (Y tế chẩn đoán hình ảnh X-quang, nhận diện khuôn mặt bảo mật ngân hàng). Đòi hỏi tài nguyên tính toán lớn và lượng dữ liệu khổng lồ do cấu trúc điểm ảnh (pixel) cực kỳ phức tạp.
* **NLP (Xử lý ngôn ngữ tự nhiên) & Speech Intelligence:** Trợ lý ảo (Siri, Google Assistant) sử dụng nhận diện giọng nói và NLP để hiểu ngữ cảnh của câu lệnh, đây là thách thức lớn hơn nhiều so với việc chỉ nhận diện âm thanh thô.

---

### 5. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Một mô hình dự đoán giá chứng khoán đạt độ chính xác 99% khi chạy thử nghiệm trên tập dữ liệu quá khứ (Train Set) nhưng khi chạy thực tế trên thị trường thì liên tục dự báo sai lệch lớn. Mô hình đang mắc phải hiện tượng gì?**
   * *Trả lời:* Hiện tượng Overfitting (quá khớp). Mô hình đã ghi nhớ quá chi tiết các biến động nhiễu của quá khứ mà không học được quy luật chung để tổng quát hóa cho dữ liệu mới.
2. **Trong ứng dụng Y tế chẩn đoán ung thư qua hình ảnh, giữa Underfitting và Overfitting, lỗi nào nguy hiểm hơn dưới góc độ y khoa?**
   * *Trả lời:* Underfitting nguy hiểm hơn nhiều. Vì một mô hình Underfitting học quá kém sẽ bỏ sót các khối u (âm tính giả cực cao), dẫn đến việc bệnh nhân không được điều trị kịp thời.
