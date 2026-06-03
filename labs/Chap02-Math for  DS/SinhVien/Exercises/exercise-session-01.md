# BÀI TẬP BUỔI 01
## Chủ đề: Cơ bản về Toán & Môi trường Python

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Quiz trắc nghiệm nhanh.
> Bài tập này được thiết kế để luyện tập kỹ năng tính toán tay và code Numpy cho trực giác toán học (Math-intuition).

### Mục tiêu học thuật
- CLO1: Thiết lập môi trường Anaconda và vận dụng đại số, dãy số, hàm số.

### Dataset sử dụng trong buổi này
| Tên dataset | Cách tải | Mục đích |
|---|---|---|
| Không yêu cầu | Sinh ngẫu nhiên bằng `numpy` | Minh họa tính toán đại số cơ bản |

### Thiết lập môi trường
```python
# Cài đặt nếu chưa có
# pip install numpy matplotlib

import numpy as np
import matplotlib.pyplot as plt
import math
```

### Cấu trúc thư mục làm việc
```
[Project root]/
├── notebooks/    ← Chạy Jupyter Notebook tại đây
└── output/       ← Lưu biểu đồ tại đây
```

---

#### PHẦN 1: THIẾT LẬP & LÝ THUYẾT NỀN TẢNG (TÍNH TAY)

1. *(R/U)* Phân biệt một Biểu thức toán học (Expression) và một Phương trình (Equation).
2. *(R/U)* Cho phương trình $2x + 3 = 11$. Đây là phương trình bậc mấy? Giải bằng tay tìm $x$.
3. *(R/U)* Cho hàm số $f(x) = 3x^2 + 2x - 1$. Tính tay $f(2)$.
4. *(R/U)* Cho một cấp số cộng có số hạng đầu $a_1 = 3$ và công sai $d = 2$. Tính tay số hạng thứ 5 ($a_5$) và tổng của 5 số hạng đầu tiên ($S_5$).

---

#### PHẦN 2: THỰC HÀNH KỸ THUẬT CODE (NUMPY)

5. *(Ap)* Viết code Python dùng vòng lặp (hoặc list comprehension) để tạo một list gồm 5 số hạng đầu tiên của cấp số cộng ở câu 4 và in ra tổng của chúng.
6. *(Ap)* Cho 2 điểm $A(1, 2)$ và $B(4, 6)$. Tính bằng tay khoảng cách Euclidean giữa A và B.
7. *(Ap)* Viết code Python (không dùng thư viện ngoài toán cơ bản) tính khoảng cách Euclidean ở câu 6. So sánh kết quả.
8. *(Ap)* Cho 2 tập hợp: $A = \{1, 2, 3, 4, 5\}$ và $B = \{4, 5, 6, 7\}$. Tính bằng tay (hoặc bằng mắt) $A \cap B$ và $A \cup B$.
9. *(Ap)* Viết code Python sử dụng kiểu dữ liệu `set` để giải câu 8. In ra kết quả giao (intersection) và hợp (union).
10. *(Ap)* Viết một hàm số Python `sigmoid(x)` sử dụng `math.exp()` để tính giá trị của hàm Sigmoid: $S(x) = \frac{1}{1 + e^{-x}}$. Gọi hàm với $x = 0$. Kết quả bằng bao nhiêu?

---

#### PHẦN 3: PHÂN TÍCH, DIỄN GIẢI TRỰC GIÁC TOÁN HỌC

11. *(An/Ev)* Sử dụng Python và thư viện `matplotlib`, vẽ đồ thị của hàm $y = x^2$ với $x$ chạy từ $-10$ đến $10$. Nhìn vào đồ thị, hàm này đạt cực tiểu (giá trị nhỏ nhất) tại $x$ bằng bao nhiêu?
12. *(An/Ev)* Sử dụng hàm `sigmoid(x)` bạn vừa viết ở câu 10, kết hợp với `matplotlib` để vẽ đồ thị hàm Sigmoid với $x$ chạy từ $-10$ đến $10$. Đồ thị có hình gì?
13. *(An/Ev)* Dựa vào đồ thị Sigmoid, nếu $x$ tiến tới $+\infty$, giá trị $y$ tiến tới bao nhiêu? Nếu $x$ tiến tới $-\infty$, $y$ tiến tới bao nhiêu? 
14. *(An/Ev)* Trong ngữ cảnh của Machine Learning, hàm Sigmoid thường được dùng ở lớp cuối của bài toán phân loại nhị phân (Ví dụ: Dự đoán Email là Thư rác / Không phải thư rác). Dựa vào khoảng giá trị của đồ thị ở câu 13, giải thích tại sao nó lại phù hợp để đại diện cho "Xác suất" (Probability).
15. *(An/Ev)* Một kỹ sư dùng hàm $y = 2x$ thay vì hàm Sigmoid để biểu diễn xác suất. Điểm vô lý về mặt toán học ở đây là gì nếu $x = 10$?
16. *(An/Ev)* Trong hàm mũ $y = e^x$, cơ số $e \approx 2.718$ (Hằng số Euler). Tại sao trong toán học và tự nhiên, người ta ưu tiên dùng cơ số $e$ thay vì cơ số 2 hay 10? (Gợi ý: Liên quan đến tốc độ tăng trưởng liên tục).
17. *(An/Ev)* Viết hàm số Python tính Logarit tự nhiên $\ln(x)$ (sử dụng `math.log(x)`). Vẽ đồ thị hàm số này với $x$ từ $0.1$ đến $10$. Đồ thị $\ln(x)$ và đồ thị $e^x$ có tính đối xứng qua đường thẳng nào?
18. *(An/Ev)* Tại sao ta không thể tính $\ln(0)$ hoặc $\ln(-5)$? Hàm `math.log()` trong Python sẽ báo lỗi gì khi bạn truyền vào số âm? Thử và ghi lại lỗi.
19. *(An/Ev)* Một dataset có một đặc trưng (feature) như "Thu nhập" bị lệch cực kỳ lớn (người kiếm 10 triệu, người kiếm 100 tỷ). Nếu ta áp dụng hàm $\log(x)$ lên toàn bộ cột "Thu nhập", khoảng cách giữa 10 triệu và 100 tỷ sẽ thay đổi thế nào? Phân tích ý nghĩa của hàm Logarit trong việc giảm phương sai dữ liệu.
20. *(An/Ev)* Tóm lại, bạn đã học qua Đại số đa thức, Hàm mũ, Hàm log, Hàm lượng giác, và Sigmoid. Theo bạn, khi mô phỏng một tín hiệu âm thanh có chu kỳ lặp lại, hàm số nào trong số này là sự lựa chọn duy nhất phù hợp? Tại sao?

---

### Prompt 1: Gỡ lỗi (Debug) kiến thức Toán sang Code

```text
Tôi đang cố gắng viết code Numpy để biểu diễn cấp số cộng nhưng không hiểu tại sao kết quả của `np.arange(3, 12, 2)` lại chỉ ra 5 số mà không phải 6 số. Hãy giải thích cơ chế của `np.arange` so với công thức toán học và sửa lỗi nếu cần.
```
> **Dùng khi:** Bạn đang mắc kẹt ở Phần 2 và không rành hàm Numpy.

### Prompt 2: Xin trực giác toán học (Math Intuition)

```text
Giải thích hàm Logarit $\ln(x)$ bằng trực giác trực quan nhất liên quan đến "thời gian". Nếu hàm mũ $e^x$ nói cho tôi biết "Tôi sẽ có bao nhiêu sau $x$ thời gian tăng trưởng", thì hàm $\ln(x)$ nói cho tôi điều gì?
```
> **Dùng khi:** Bạn cần trực giác sâu để trả lời nhóm câu hỏi từ 16 đến 19.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ code và kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 1 môn Math for Data Science với trọng tâm là Trực giác Toán học.
Hình thức kiểm tra trên lớp sẽ là Quiz trắc nghiệm.

[Dán code và output hoặc câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi theo các tiêu chí:
- Tính toán tay có khớp với kết quả code Python không?
- Lỗi logic code có không?
- Phần phân tích trực giác đồ thị (Sigmoid, Logarit) đã đủ chặt chẽ chưa?

Cuối cùng, đặt cho tôi 1 câu hỏi Quiz trắc nghiệm toán học nhanh về Hàm Sigmoid để tôi tự test bản thân.
```
