# Tài liệu ôn tập: Buổi 02 — Khám phá dữ liệu với Pandas
## Chương 3: Exploratory Data Analysis (EDA)

---

### 1. Cấu trúc dữ liệu Series và DataFrame trong Pandas

* **Pandas Series:** Cấu trúc dữ liệu 1 chiều giống như một mảng NumPy gắn nhãn (index). Tất cả phần tử có cùng kiểu dữ liệu.
* **Pandas DataFrame:** Cấu trúc dữ liệu 2 chiều dạng bảng (gồm hàng và cột). Mỗi cột trong DataFrame là một Series.

---

### 2. Thống kê mô tả (Descriptive Statistics)

* Lệnh `df.describe()` tự động tính toán các giá trị thống kê mô tả cho toàn bộ các cột số trong bảng dữ liệu:
  * `mean`: Giá trị trung bình.
  * `std` (Standard Deviation): Độ lệch chuẩn, đo lường mức độ phân tán của dữ liệu xung quanh giá trị trung bình.
  * `min`, `max`: Giá trị nhỏ nhất và lớn nhất.
  * `25%`, `50%`, `75%` (Các tứ phân vị):
    * `50%` chính là **Median (Trung vị)** - giá trị nằm chính giữa tập dữ liệu khi đã sắp xếp.
* **So sánh Mean và Median:**
  * Giá trị trung bình (`mean`) rất dễ bị ảnh hưởng/bóp méo bởi các giá trị ngoại lai (outliers) cực lớn hoặc cực nhỏ.
  * Trung vị (`median`) ổn định hơn và phản ánh chính xác hơn xu hướng tập trung của dữ liệu khi tập dữ liệu bị lệch (như dữ liệu thu nhập, giá nhà đất).

---

### 3. Gộp bảng dữ liệu (Merging & Concatenating)

* **`pd.concat()`**: Ghép nối các bảng dữ liệu theo chiều dọc (thêm hàng mới, `axis=0`) hoặc chiều ngang (thêm cột mới, `axis=1`) dựa trên các trục chỉ mục đơn thuần.
* **`pd.merge()`**: Gộp các bảng dữ liệu dựa trên giá trị của các cột chung (tương tự như phép `JOIN` trong cơ sở dữ liệu SQL). Các kiểu gộp chính (`how`):
  * `inner` (mặc định): Chỉ giữ lại các hàng có giá trị cột chung xuất hiện ở cả hai bảng.
  * `outer`: Giữ lại toàn bộ hàng của cả hai bảng, điền giá trị thiếu (NaN) vào các cột không khớp.
  * `left`: Giữ lại tất cả các hàng từ bảng bên trái, chỉ ghép các hàng khớp từ bảng bên phải.

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Lệnh `pd.merge(df1, df2, how='left', on='ID')` hoạt động như thế nào?**
   * *Trả lời:* Kết quả trả về sẽ giữ lại toàn bộ các hàng của bảng `df1` (bên trái). Với mỗi hàng trong `df1`, Pandas tìm hàng tương ứng có cùng `ID` trong `df2` để ghép cột vào. Nếu `ID` đó không tồn tại ở `df2`, các cột tương ứng của `df2` trong kết quả sẽ mang giá trị khuyết (`NaN`).
2. **Nếu dữ liệu thu nhập của một công ty gồm 9 nhân viên lương 10 triệu và 1 giám đốc lương 500 triệu. Hãy so sánh Mean và Median của thu nhập này? Nên dùng chỉ số nào để mô tả mức lương phổ biến của công ty?**
   * *Trả lời:*
     * `Mean` = $(9 \times 10 + 500) / 10 = 59$ triệu đồng.
     * `Median` = $10$ triệu đồng (lương của người ở giữa sau khi sắp xếp).
     * `Mean` bị bóp méo quá cao do lương của giám đốc (Outlier). Nên dùng `Median` (10 triệu) để mô tả trung thực mức thu nhập phổ biến của nhân viên.
