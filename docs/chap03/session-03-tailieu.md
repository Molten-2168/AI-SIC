# Tài liệu ôn tập: Buổi 03 — Tiền xử lý dữ liệu & Feature Engineering
## Chương 3: Exploratory Data Analysis (EDA)

---

### 1. Xử lý dữ liệu thiếu (Missing Data) và trùng lặp (Duplicate Data)

* **Xử lý dữ liệu trùng lặp:** Dùng `df.duplicated()` để kiểm tra và `df.drop_duplicates()` để loại bỏ.
* **Xử lý dữ liệu khuyết thiếu (NaN):**
  * **Xóa bỏ (`dropna()`):** Chỉ nên thực hiện khi số lượng hàng bị thiếu ít, hoặc một cột quan trọng bị khuyết mất quá nhiều dữ liệu (ví dụ thiếu > 80% số dòng thì nên xóa cả cột).
  * **Thay thế (`fillna()`):**
    * Điền giá trị cố định (ví dụ: `0`, `"Unknown"`).
    * Điền giá trị thống kê như **Mean** (nếu dữ liệu phân phối chuẩn, không có ngoại lai) hoặc **Median** (nếu dữ liệu bị lệch hoặc có ngoại lai).
    * Điền bằng các phương pháp dự báo hoặc nội suy (interpolation).
  * *Rủi ro điền bừa bãi:* Việc điền giá trị thiếu bằng một con số cố định không phù hợp (ví dụ điền số 0 vào cột Tuổi hoặc Huyết áp) sẽ làm lệch phân phối thực tế của dữ liệu, làm giảm độ chính xác của các mô hình học máy sau đó.

---

### 2. Feature Engineering (Kỹ nghệ đặc trưng)

* **Khái niệm:** Là quá trình biến đổi dữ liệu thô thành các đặc trưng mới phù hợp hơn, giúp thuật toán học máy dễ dàng nhận diện quy luật và đạt hiệu suất cao hơn.
* **Toán Logarit chống lệch dữ liệu (Log Transformation):**
  * *Vấn đề:* Các đặc trưng như Thu nhập (Income), Giá nhà thường có phân phối lệch phải rất mạnh (một vài người có thu nhập cực cao, phần lớn ở mức trung bình).
  * *Giải pháp:* Dùng hàm Logarit (ví dụ `np.log(df['Income'] + 1)`) để biến đổi cột dữ liệu.
  * *Tác dụng:* Hàm logarit "nén" các giá trị cực lớn lại và "kéo giãn" các giá trị nhỏ, giúp phân phối của dữ liệu trở nên cân đối hơn (gần với phân phối chuẩn), làm tăng độ ổn định cho các thuật toán ML nhạy cảm với tỷ lệ dữ liệu (như hồi quy tuyến tính).

---

### 3. Phát hiện dữ liệu ngoại lai (Outliers) bằng Khoảng cách Euclidean

* Coi mỗi hàng dữ liệu của một đối tượng (ví dụ khách hàng gồm các chỉ số tuổi, số tiền tiêu dùng, số lần click) là một tọa độ điểm trong không gian đa chiều.
* Khoảng cách Euclidean giữa khách hàng $A$ và $B$ đo độ xa cách hành vi của họ.
* Ta có thể tính khoảng cách từ mỗi khách hàng tới tâm dữ liệu (Centroid - điểm đại diện cho hành vi trung bình của số đông). Những khách hàng có khoảng cách Euclidean tới tâm vượt quá một ngưỡng nhất định (ví dụ lớn hơn 3 lần độ lệch chuẩn) sẽ bị coi là các điểm bất thường (Outliers).

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Tại sao ta thường dùng `np.log1p(x)` (tương đương $\ln(x+1)$) thay vì `np.log(x)` khi biến đổi logarit cho các cột dữ liệu số trong thực tế?**
   * *Trả lời:* Vì dữ liệu thực tế có thể chứa giá trị bằng $0$ (ví dụ: số dư tài khoản bằng 0, số lần mua hàng bằng 0). Hàm $\ln(0)$ tiến tới $-\infty$ và gây lỗi tính toán. Sử dụng $\ln(x+1)$ giúp giá trị $0$ được ánh xạ an toàn về $\ln(1) = 0$.
2. **Nếu một cột dữ liệu bị thiếu 30% giá trị, và cột đó chứa nhiều giá trị ngoại lai cực lớn, bạn nên điền giá trị thiếu bằng Mean hay Median của cột đó? Tại sao?**
   * *Trả lời:* Nên điền bằng Median (trung vị). Vì Mean (trung bình) bị ảnh hưởng rất mạnh bởi các giá trị ngoại lai, làm cho giá trị điền vào bị lệch cao hơn nhiều so với thực tế của đa số khách hàng. Median sẽ phản ánh chính xác giá trị ở vùng tập trung đông đảo dữ liệu hơn.
