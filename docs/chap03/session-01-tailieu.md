# Tài liệu ôn tập: Buổi 01 — NumPy & Nền tảng Đại số tuyến tính
## Chương 3: Exploratory Data Analysis (EDA)

---

### 1. Tại sao sử dụng NumPy thay thế Python List?

* **Python List:** Lưu trữ các đối tượng không liên tục trong bộ nhớ, chứa thêm nhiều thông tin metadata (kiểu dữ liệu riêng của từng phần tử), dẫn đến tốc độ truy xuất và tính toán chậm khi xử lý dữ liệu lớn.
* **NumPy Array (ndarray):**
  * Lưu trữ dữ liệu trên các khối nhớ **liên tục** (contiguous memory block).
  * Tất cả các phần tử phải có **cùng kiểu dữ liệu** (homogeneous).
  * Hỗ trợ tính toán song song dưới dạng vector hóa (vectorization) mà không cần dùng vòng lặp `for` chậm chạp của Python, tối ưu hiệu suất cực cao.

---

### 2. Các phép toán mảng cốt lõi trong NumPy

* **Tạo mảng:** `np.array()`, `np.zeros()`, `np.ones()`, `np.arange()`.
* **Tích vô hướng (Dot Product):** Dùng `np.dot(a, b)` hoặc toán tử `@` (ví dụ `a @ b`).
* **Chuyển vị ma trận (Transposition):** Dùng thuộc tính `.T` hoặc hàm `np.transpose()`.
* **Indexing & Slicing (Truy cập và cắt lát mảng 2 chiều):**
  * Cú pháp tổng quát: `array[hàng, cột]`
  * Ví dụ:
    * `arr[0, :]` -> Trích xuất toàn bộ hàng đầu tiên.
    * `arr[:, 1]` -> Trích xuất toàn bộ cột thứ hai (chỉ số 1).
    * `arr[1:3, 0:2]` -> Trích xuất hàng từ index 1 đến 2 và cột từ index 0 đến 1.

---

### 3. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Cho đoạn code sau, kết quả in ra màn hình là gì?**
   ```python
   import numpy as np
   arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
   print(arr[:, 1])
   ```
   * *Trả lời:*
     Mã lệnh `arr[:, 1]` lấy tất cả các hàng ở cột có index là 1 (cột thứ hai). Kết quả trả về là một mảng 1 chiều chứa các giá trị: `[2, 5, 8]`.
2. **Nếu ta cố gắng thực hiện `np.dot(A, B)` với ma trận $A$ kích thước $2 \times 3$ và ma trận $B$ kích thước $2 \times 3$, NumPy sẽ báo lỗi gì?**
   * *Trả lời:*
     NumPy sẽ báo lỗi: `ValueError: shapes (2,3) and (2,3) not aligned: 3 (dim 1) != 2 (dim 0)`. Lỗi này xảy ra do số cột của ma trận $A$ không khớp với số dòng của ma trận $B$.
