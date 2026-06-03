# BÀI TẬP BUỔI 03
## Chủ đề: Giải tích cho Deep Learning (Đạo hàm)

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Quiz trắc nghiệm & Vấn đáp.
> Bài tập này được thiết kế để luyện tập tính đạo hàm tay và dùng Python (SymPy/Numpy) kiểm chứng (Math-intuition).

### Mục tiêu học thuật
- CLO3: Tính đạo hàm của hàm số hợp, mũ, log, sigmoid và đạo hàm riêng.

### Thiết lập môi trường
```python
# Cài đặt nếu chưa có
# pip install numpy matplotlib sympy

import numpy as np
import matplotlib.pyplot as plt
import sympy as sp
```

---

#### PHẦN 1: TÍNH TÓAN TAY (ĐẠO HÀM CƠ BẢN)

1. *(R/U)* Bản chất của Đạo hàm (Derivative) tại một điểm là gì? Tại sao người ta gọi đạo hàm là "Tốc độ thay đổi tức thời" (Rate of Change)?
2. *(R/U)* Tính bằng tay đạo hàm của các hàm số sau theo $x$:
   a) $f(x) = 3x^2 + 5x$
   b) $f(x) = e^x$
   c) $f(x) = \ln(x)$
3. *(R/U)* Quy tắc chuỗi (Chain Rule) dùng để làm gì? Viết công thức Chain Rule cho hàm $y = f(g(x))$.
4. *(R/U)* Khái niệm Đạo hàm riêng (Partial Derivative) được áp dụng cho loại hàm số nào? Khi lấy đạo hàm riêng theo $x$ đối với hàm $f(x, y)$, ta phải coi biến $y$ là gì?

---

#### PHẦN 2: THỰC HÀNH CÔNG CỤ (SYMPY) VÀ TÍNH TÁN HÀM HỢP

5. *(Ap)* Tính bằng tay đạo hàm của hàm hợp: $f(x) = e^{2x}$. (Chú ý: phải áp dụng Chain Rule vì đây là $e^{u(x)}$).
6. *(Ap)* Dùng thư viện `sympy` của Python để tính đạo hàm câu 5 bằng code và so sánh kết quả:
```python
x = sp.Symbol('x')
f = sp.exp(2*x)
df = sp.diff(f, x)
print(df)
```
7. *(Ap)* Tính bằng tay đạo hàm của hàm $f(x) = \ln(x^2 + 1)$.
8. *(Ap)* Tương tự, dùng `sympy` để tự động tính đạo hàm hàm trên và in ra kết quả.
9. *(Ap)* Tính tay đạo hàm riêng: Cho $f(x, y) = x^2 y + 3y^2$. Tính $\frac{\partial f}{\partial x}$ và $\frac{\partial f}{\partial y}$.
10. *(Ap)* Áp dụng lại `sympy` cho hàm 2 biến, dùng `x, y = sp.symbols('x y')` để tính 2 đạo hàm riêng ở câu 9 bằng code. Code của bạn đúng với tính tay chứ?

---

#### PHẦN 3: PHÂN TÍCH CHUYÊN SÂU & HỌC SÂU (DEEP LEARNING)

11. *(An/Ev)* Cho hàm số Sigmoid $S(x) = \frac{1}{1 + e^{-x}}$. Hãy tính bằng tay đạo hàm $S'(x)$ bằng cách áp dụng quy tắc đạo hàm của thương số $\left(\frac{u}{v}\right)'$.
12. *(An/Ev)* Từ kết quả câu 11, hãy chứng minh (induce) một cách đại số rằng: $S'(x) = S(x) \times (1 - S(x))$. 
13. *(An/Ev)* Tính đạo hàm $S'(x)$ khi $x=0$. Trực giác: Độ dốc (gradient) của hàm Sigmoid lớn nhất là tại $x=0$, và nó bằng bao nhiêu?
14. *(An/Ev)* Trong Deep Learning, thuật toán Gradient Descent sẽ cập nhật trọng số (weights) theo công thức $w_{new} = w_{old} - \eta \cdot \text{Gradient}$. Tại sao lại có dấu trừ "$-$" ở đây? (Gợi ý: Đạo hàm chỉ hướng tăng lên hay giảm xuống của hàm?).
15. *(An/Ev)* "Lan truyền ngược" (Backpropagation) trong Neural Networks chính là việc áp dụng liên tiếp quy tắc toán học nào ở câu 3? Giải thích bằng trực giác tại sao lỗi (error) ở đầu ra lại có thể truyền ngược về lớp đầu tiên.
16. *(An/Ev)* Đạo hàm cực đại của Sigmoid (theo câu 13) nhỏ hơn 1. Khi nhân liên tiếp các đạo hàm này thông qua Chain Rule qua 10 lớp mạng ẩn (hidden layers), tích của chúng tiến dần về con số nào?
17. *(An/Ev)* Hệ quả trực tiếp của hiện tượng ở câu 16 lên việc học của mạng nơ-ron là gì? Người ta gọi vấn đề này bằng thuật ngữ tiếng Anh là gì? (Vanishing...).
18. *(An/Ev)* Cho hàm số Loss Function dạng hình cái bát: $L(w) = w^2$. Nếu ta đang ở vị trí $w = 5$, đạo hàm tại đó là $10$. Nếu Learning Rate $\eta = 0.1$, trọng số mới $w_{new}$ sẽ bằng bao nhiêu? Ta đã tiến gần hơn về đáy bát (chỗ $w=0$) chưa?
19. *(An/Ev)* Cho hàm Loss Function $L(w_1, w_2) = (y - w_1 x_1 - w_2 x_2)^2$. Ở đây ta tính Đạo hàm (Derivative) bình thường hay Đạo hàm riêng (Partial Derivative)? Tại sao?
20. *(An/Ev)* Tổng kết trực giác: Việc tính đạo hàm bằng tay (Analytical Calculus) như từ câu 1-12 trong code thực tế của các thư viện như PyTorch/TensorFlow có được áp dụng không? Hệ thống tính đạo hàm tự động (Auto-grad) hoạt động bằng phương pháp nào? (Tính toán đồ thị - Computational Graph).

---

### Prompt 1: Gỡ lỗi (Debug) SymPy

```text
Tôi đang cố gắng sử dụng SymPy để tính đạo hàm riêng (Partial Derivative) của biểu thức x^2 * sin(y) nhưng không biết cách khai báo. Hãy cho tôi một đoạn code ngắn chuẩn.
```
> **Dùng khi:** Bạn gặp khó khăn ở thao tác code của câu 10.

### Prompt 2: Xin trực giác toán học (Math Intuition)

```text
Sử dụng hình ảnh về "Một ngọn núi và một người bịt mắt đi tìm đường xuống thung lũng". Hãy giải thích trực giác về Gradient Descent, khái niệm Đạo hàm (Gradient), và Tốc độ học (Learning Rate).
```
> **Dùng khi:** Bạn cần trực giác để vượt qua dễ dàng câu 14, 18.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ code và kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 3 môn Math for Data Science với trọng tâm là Giải tích, Đạo hàm và Deep Learning.
Hình thức kiểm tra trên lớp sẽ là Quiz trắc nghiệm và vấn đáp gọi tên.

[Dán code và output hoặc câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi:
- Việc tính tay đạo hàm cơ bản và hàm hợp đúng không?
- Áp dụng thư viện Sympy có ra kết quả khớp không?
- Phần giải thích trực giác về Vanishing Gradient và Gradient Descent có lập luận đúng không?

Cuối cùng, đóng vai một Giảng viên khó tính, hãy đặt cho tôi 1 câu hỏi vấn đáp gài bẫy liên quan đến Chain Rule.
```
