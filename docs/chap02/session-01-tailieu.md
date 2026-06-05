# Tài liệu ôn tập: Buổi 01 — Cơ bản về Toán & Môi trường
## Chương 2: Math for Data Science

---

### 1. Hàm số và Ký hiệu Toán học phổ biến

* **Hàm Sigmoid:**
  * *Công thức:* $$S(x) = \frac{1}{1 + e^{-x}}$$
  * *Đồ thị:* Có dạng hình chữ S, tiệm cận ngang tại $y=0$ và $y=1$.
  * *Vai trò:* Chuyển đổi một số thực bất kỳ từ khoảng $(-\infty, +\infty)$ thành một giá trị xác suất nằm trong khoảng $(0, 1)$. Đây là hàm kích hoạt (activation function) cốt lõi trong hồi quy Logistic và mạng nơ-ron.
* **Hàm Mũ ($e^x$) và Logarit tự nhiên ($\ln(x)$):**
  * Hằng số Euler $e \approx 2.718$ xuất hiện tự nhiên trong các bài toán tăng trưởng liên tục.
  * Phép toán logarit tự nhiên ($\ln$) giúp nghịch đảo hàm mũ và cực kỳ hữu ích trong việc thu hẹp khoảng cách của các dữ liệu bị lệch (skewed data).

---

### 2. Đại số và Khoảng cách hình học

* **Khoảng cách Euclidean (Euclidean Distance):**
  * *Công thức (trong không gian 2 chiều):* $$d(A, B) = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$
  * *Khái niệm:* Khoảng cách đường thẳng trực tiếp giữa hai điểm trong không gian.
* **Khoảng cách Manhattan:**
  * *Công thức:* $$d_{Manhattan}(A, B) = |x_2 - x_1| + |y_2 - y_1|$$
  * *So sánh:* Thường được ví như khoảng cách di chuyển dọc theo các khối nhà trong thành phố (chỉ đi ngang và đi dọc, không đi chéo).
* **Ứng dụng:** Được dùng làm độ đo độ tương đồng trong thuật toán KNN (K-Nearest Neighbors), phân cụm K-Means nhằm đo khoảng cách giữa các điểm dữ liệu.

---

### 3. Câu hỏi thảo luận & Tự kiểm tra

1. **Giả sử đầu ra của mô hình toán học dự báo mua hàng là $y = 0$. Hỏi xác suất mua hàng sau khi đi qua hàm Sigmoid là bao nhiêu?**
   * *Trả lời:*
     $$S(0) = \frac{1}{1 + e^{0}} = \frac{1}{1 + 1} = 0.5$$
     Xác suất mua hàng là $50\%$.
2. **Tại sao hàm Sigmoid có các tiệm cận ngang tại 0 và 1?**
   * *Trả lời:*
     * Khi $x \to +\infty$, $e^{-x} \to 0 \implies S(x) \to 1$.
     * Khi $x \to -\infty$, $e^{-x} \to +\infty \implies S(x) \to 0$.
     Điều này giúp khống chế đầu ra luôn là một xác suất hợp lệ (từ $0$ đến $1$).
