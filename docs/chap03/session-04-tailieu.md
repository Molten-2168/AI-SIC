# Tài liệu ôn tập: Buổi 04 — Trực quan hóa dữ liệu
## Chương 3: Exploratory Data Analysis (EDA)

---

### 1. Phân biệt các loại dữ liệu và cách lựa chọn biểu đồ

Để trực quan hóa dữ liệu hiệu quả, trước hết cần xác định loại biến số:
* **Dữ liệu phân loại (Categorical Data):** Các nhãn, nhóm (ví dụ: giới tính, quốc gia, loại sản phẩm).
* **Dữ liệu liên tục (Continuous Data):** Các con số đo lường, tính toán được (ví dụ: chiều cao, doanh thu, nhiệt độ).

| Loại Biểu đồ | Khi nào nên dùng? | Ví dụ trong thực tế |
| :--- | :--- | :--- |
| **Bar Chart (Biểu đồ cột)** | So sánh các giá trị giữa các nhóm/danh mục khác nhau (Categorical). | So sánh doanh số bán hàng của 5 chi nhánh. |
| **Line Chart (Biểu đồ đường)** | Theo dõi xu hướng thay đổi của dữ liệu số theo thời gian liên tục. | Biểu diễn biến động giá vàng từ năm 2015 đến 2025. |
| **Histogram (Biểu đồ tần suất)** | Xem phân phối (shape, độ lệch) của một biến số liên tục đơn lẻ. | Xem phân bố độ tuổi của hành khách trên tàu Titanic. |
| **Scatter Plot (Biểu đồ phân tán)** | Khảo sát mối quan hệ hoặc sự tương quan giữa hai biến số liên tục. | Biểu diễn mối quan hệ giữa Diện tích đất và Giá nhà. |

---

### 2. Thư viện trực quan hóa trong Python: Matplotlib vs Seaborn

* **Matplotlib:**
  * Là thư viện đồ họa nền tảng, có tùy biến cực kỳ cao.
  * *Hạn chế:* Viết nhiều dòng code dài dòng để vẽ được biểu đồ đẹp mắt, giao diện mặc định trông hơi cũ kỹ.
* **Seaborn:**
  * Xây dựng dựa trên nền tảng Matplotlib, tích hợp chặt chẽ với cấu trúc Pandas DataFrame.
  * Hỗ trợ vẽ các biểu đồ phân tích thống kê phức tạp chỉ với 1-2 dòng code ngắn gọn.
  * Cung cấp sẵn các bảng màu nghệ thuật, hiện đại và giao diện biểu đồ chuyên nghiệp.

---

### 3. Hệ tọa độ Descartes và Biểu đồ Phân tán (Scatter Plot)

* Mỗi điểm dữ liệu trên biểu đồ Scatter Plot tương ứng với một điểm tọa độ $(x, y)$ trong hệ tọa độ Descartes Toán học.
* **Tương quan (Correlation):**
  * **Tương quan dương (Positive Correlation):** Các điểm tạo thành xu hướng đường chéo đi lên từ trái sang phải. (Ý nghĩa: $x$ tăng thì $y$ tăng, ví dụ: diện tích nhà càng lớn thì giá nhà càng cao).
  * **Tương quan âm (Negative Correlation):** Các điểm tạo thành xu hướng đường chéo đi xuống từ trái sang phải. (Ý nghĩa: $x$ tăng thì $y$ giảm, ví dụ: số năm sử dụng xe càng nhiều thì giá trị xe càng giảm).
  * **Không tương quan:** Các điểm phân tán lộn xộn, không tạo ra đường xu hướng nào.

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Biểu đồ Histogram khác biểu đồ Bar Chart như thế nào?**
   * *Trả lời:*
     * Bar Chart dùng để so sánh các danh mục rời rạc (ví dụ: so sánh doanh thu các nước). Các cột trên Bar Chart thường có khoảng cách đứng độc lập.
     * Histogram dùng để biểu diễn sự phân bố của 1 biến liên tục (ví dụ: chiều cao học sinh). Trục X được chia thành các khoảng liên tục (bins) và các cột được vẽ sát nhau không có khoảng trống để thể hiện tính liên tục của dữ liệu.
2. **Nếu muốn phân tích xem số giờ tự học ở nhà của sinh viên có ảnh hưởng gì đến điểm thi cuối kỳ hay không, bạn nên vẽ biểu đồ nào đầu tiên?**
   * *Trả lời:* Nên vẽ **Scatter Plot (Biểu đồ phân tán)**. Trục X đại diện cho "Số giờ tự học", trục Y đại diện cho "Điểm thi". Mỗi sinh viên là một dấu chấm tọa độ $(x, y)$. Nhìn vào xu hướng của các dấu chấm, ta sẽ lập tức thấy được có mối tương quan thuận giữa thời gian tự học và điểm thi hay không.
