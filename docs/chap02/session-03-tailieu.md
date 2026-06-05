# Tài liệu ôn tập: Buổi 03 — Giải tích cho Deep Learning
## Chương 2: Math for Data Science

---

### 1. Đạo hàm và Gradient Descent

* **Đạo hàm (Derivative):**
  * Đại diện cho tốc độ thay đổi tức thời của hàm số tại một điểm, hay chính là độ dốc (slope) của tiếp tuyến đồ thị hàm số tại điểm đó.
* **Đạo hàm riêng (Partial Derivative):**
  * Khi hàm số có nhiều biến đầu vào (ví dụ hàm lỗi $L(w_1, w_2)$), đạo hàm riêng theo biến $w_1$ (ký hiệu $\frac{\partial L}{\partial w_1}$) tính tốc độ thay đổi của hàm số khi chỉ thay đổi $w_1$ và giữ nguyên các biến còn lại.
* **Thuật toán Gradient Descent (Cực tiểu hóa hàm lỗi):**
  * Để tìm điểm cực tiểu của hàm lỗi (Loss function), ta di chuyển ngược chiều với vector đạo hàm (Gradient).
  * Công thức cập nhật trọng số: $$w \leftarrow w - \eta \frac{\partial L}{\partial w}$$ ($\eta$ là tốc độ học - learning rate).

---

### 2. Quy tắc chuỗi (Chain Rule) & Lan truyền ngược (Backpropagation)

* **Quy tắc chuỗi (Chain Rule):**
  * Dùng để tính đạo hàm của hàm hợp. Nếu $y = f(u)$ và $u = g(x)$, thì đạo hàm của $y$ theo $x$ là:
    $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$$
* **Lan truyền ngược (Backpropagation):**
  * Trong mạng nơ-ron sâu, hàm lỗi ở đầu ra phụ thuộc vào các trọng số ở các tầng ẩn thông qua chuỗi các hàm hợp liên tiếp.
  * Backpropagation sử dụng Chain Rule để tính toán đạo hàm riêng của Loss function đối với từng trọng số ở mọi tầng, từ đó cập nhật trọng số để mô hình học tập tốt hơn.

---

### 3. Đạo hàm của hàm Sigmoid và Hiện tượng Tiêu biến Gradient

* **Đạo hàm của hàm Sigmoid $S(x)$:**
  $$S'(x) = S(x) \cdot (1 - S(x))$$
* **Đặc điểm đạo hàm Sigmoid:**
  * Giá trị cực đại của $S'(x)$ đạt được tại $x = 0$, khi đó $S(0) = 0.5 \implies S'(0) = 0.5 \times (1 - 0.5) = 0.25$.
  * Với mọi $x$ khác, $S'(x) < 0.25$.
* **Hiện tượng Tiêu biến Gradient (Vanishing Gradient):**
  * Trong mạng nơ-ron có nhiều lớp ẩn sử dụng hàm kích hoạt Sigmoid, khi tính đạo hàm của các lớp đầu tiên bằng quy tắc chuỗi, ta phải nhân liên tiếp đạo hàm của các hàm Sigmoid ở các lớp phía sau:
    $$\text{Gradient} \propto S'(x_1) \cdot S'(x_2) \cdots S'(x_{10})$$
  * Vì mỗi số hạng $S'(x_i) \le 0.25$, việc nhân liên tiếp nhiều số nhỏ hơn 1 (ví dụ $0.25^{10} \approx 0.00000095$) sẽ làm cho gradient ở các lớp đầu tiên tiến gần về $0$. Trọng số ở các lớp này gần như không được cập nhật, khiến mô hình không thể học được các đặc trưng cơ bản.

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Đạo hàm riêng $\frac{\partial f}{\partial x}$ của hàm số $f(x, y) = x^2 y + y^3$ tại điểm $(1, 2)$ bằng bao nhiêu?**
   * *Trả lời:*
     * Đạo hàm riêng theo $x$ (coi $y$ là hằng số):
       $$\frac{\partial f}{\partial x} = 2xy$$
     * Thay $x=1, y=2$ vào:
       $$\frac{\partial f}{\partial x}(1, 2) = 2 \cdot 1 \cdot 2 = 4$$
2. **Tại sao việc đạo hàm của hàm Sigmoid có giá trị cực đại bằng 0.25 lại gây ra hiện tượng Vanishing Gradient?**
   * *Trả lời:* Vì trong quá trình lan truyền ngược qua nhiều tầng ẩn, các đạo hàm riêng được nhân xích lại với nhau bằng Chain Rule. Việc nhân liên tiếp các con số tối đa chỉ là 0.25 sẽ khiến tích số co lại cực kỳ nhanh về 0, làm mất tín hiệu cập nhật trọng số ở các tầng đầu tiên của mạng.
