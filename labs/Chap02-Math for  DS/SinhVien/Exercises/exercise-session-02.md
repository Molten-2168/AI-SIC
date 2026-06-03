# BÀI TẬP BUỔI 02
## Chủ đề: Vector và Ma trận

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Quiz trắc nghiệm & Tính toán nhanh.
> Bài tập này được thiết kế để luyện tập tính toán ma trận bằng tay và dùng Numpy.

### Mục tiêu học thuật
- CLO2: Tính toán được phép toán trên vector, ma trận và độ tương đồng cosine.

### Dataset sử dụng trong buổi này
| Tên dataset | Cách tải | Mục đích |
|---|---|---|
| Không yêu cầu | Sinh ngẫu nhiên bằng `numpy` | Minh họa phép toán tuyến tính |

### Thiết lập môi trường
```python
# Cài đặt nếu chưa có
# pip install numpy matplotlib

import numpy as np
import matplotlib.pyplot as plt
```

---

#### PHẦN 1: TÍNH TÓAN TAY (TÍNH NGUYÊN BẢN)

1. *(R/U)* Định nghĩa Không gian Vector (Vector Space) trong ngữ cảnh của Dữ liệu (Mỗi dòng dữ liệu là một vector). Chiều của vector tương ứng với cái gì trong dataset?
2. *(R/U)* Cho ma trận $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$. Viết bằng tay ma trận chuyển vị $A^T$.
3. *(R/U)* Cho hai ma trận $A = \begin{bmatrix} 1 & 2 \end{bmatrix}$ (kích thước 1x2) và $B = \begin{bmatrix} 3 \\ 4 \end{bmatrix}$ (kích thước 2x1). Tính bằng tay tích ma trận $AB$.
4. *(R/U)* Tính bằng tay chuẩn L2 (Euclidean Norm) của vector $v = [3, 4]$.

---

#### PHẦN 2: THỰC HÀNH CODE NUMPY

5. *(Ap)* Dùng `numpy` (hàm `np.array`), khởi tạo ma trận $A$ ở câu 2. In ra thuộc tính `A.shape` để xem kích thước.
6. *(Ap)* In ra ma trận chuyển vị của $A$ trong Numpy bằng cú pháp `A.T`. Kết quả có giống câu 2 không?
7. *(Ap)* Khởi tạo $A$ và $B$ như ở câu 3 bằng `np.array`. Sử dụng `np.dot(A, B)` hoặc toán tử `@` để nhân ma trận. So sánh kết quả với câu 3.
8. *(Ap)* Dùng `numpy.linalg.norm()` tính chuẩn L2 của vector $v = [3, 4]$. So sánh với kết quả câu 4.
9. *(Ap)* Định nghĩa ma trận đơn vị (Identity Matrix) $I$ kích thước 2x2 bằng `np.eye(2)`. Lấy ma trận $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ nhân với $I$. Kết quả có thay đổi không?
10. *(Ap)* Dùng `np.linalg.inv(A)` để tìm ma trận nghịch đảo $A^{-1}$. Sau đó lấy $A$ nhân với $A^{-1}$ (dùng `np.dot`), kết quả nhận được có phải là ma trận đơn vị $I$ không? Ghi nhận nếu có sai số nhỏ do dấu phẩy động (float).

---

#### PHẦN 3: TRỰC GIÁC HÌNH HỌC & ĐÁNH GIÁ CHUYÊN SÂU

11. *(An/Ev)* Cho hai vector $u = [1, 0]$ và $v = [0, 1]$. Tính Tích vô hướng (Inner Product/Dot Product) của chúng bằng tay. Kết quả bằng 0 nghĩa là gì trong hình học?
12. *(An/Ev)* Sử dụng `np.dot()` để xác nhận lại câu 11. Trực giác: Nếu 2 đặc trưng (features) của một dữ liệu có tích vô hướng (hoặc hệ số tương quan) bằng 0, chúng có phụ thuộc vào nhau không?
13. *(An/Ev)* Công thức độ tương đồng Cosine (Cosine Similarity) giữa 2 vector $u, v$ là: $\cos(\theta) = \frac{u \cdot v}{||u|| ||v||}$. Hãy tự viết một hàm Python `cosine_sim(u, v)` tính độ tương đồng này bằng Numpy.
14. *(An/Ev)* Dùng hàm `cosine_sim` để tính Cosine Similarity giữa 2 người dùng có hành vi xem phim (mỗi phần tử là số giờ xem 1 thể loại phim): User A = $[5, 0, 0]$, User B = $[100, 0, 0]$. Kết quả bằng bao nhiêu?
15. *(An/Ev)* Theo câu 14, mặc dù số giờ xem phim chênh lệch cực lớn (Euclidean Distance rất lớn), Cosine Similarity lại rất cao. Tại sao thuật toán gợi ý (Recommender System) lại thích Cosine hơn Euclidean trong trường hợp này?
16. *(An/Ev)* Một ma trận $A$ được xem là Phép biến đổi tuyến tính (Linear Transformation). Giả sử $A = \begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$. Nó biến vector $v = [1, 1]$ thành vector nào? Phép biến đổi này có ý nghĩa hình học là gì? (Gợi ý: kéo dãn theo trục x, y).
17. *(An/Ev)* Tính tay (hoặc dùng `np.linalg.det(A)`) định thức của ma trận $A = \begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$. Định thức bằng bao nhiêu? 
18. *(An/Ev)* Định thức bằng 0 có ý nghĩa gì đối với tính có thể nghịch đảo của ma trận đó? (Hỏi hàm `inv` của Numpy xem nó báo lỗi gì). Trực giác hình học của việc Det=0 là không gian bị "xẹp" xuống chiều thấp hơn đúng không?
19. *(An/Ev)* Dùng `np.linalg.eig(A)` để tìm Trị riêng (Eigenvalues) và Vector riêng (Eigenvectors) của ma trận $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. In kết quả ra màn hình.
20. *(An/Ev)* Tóm tắt bằng trực giác: Vector riêng (Eigenvector) của một ma trận đại diện cho hướng nào trong không gian khi thực hiện phép biến đổi tuyến tính? Tại sao thuật toán PCA (Principal Component Analysis) lại giữ lại các Vector riêng có Trị riêng (Eigenvalue) lớn nhất?

---

### Prompt 1: Gỡ lỗi (Debug) Numpy

```text
Khi nhân 2 ma trận bằng cú pháp A * B trong Numpy, nó thực hiện phép nhân từng phần tử (element-wise) chứ không phải nhân ma trận đại số tuyến tính (dot product). Hãy chỉ cho tôi cách dùng đúng và đưa ra một ví dụ minh họa bằng code.
```
> **Dùng khi:** Bạn tính tay ra kết quả một kiểu, mà Numpy lại ra một kiểu khác ở câu 7.

### Prompt 2: Xin trực giác toán học (Math Intuition)

```text
Giải thích Eigenvectors và Eigenvalues bằng ví dụ hình học trực quan nhất (như việc kéo dãn một tấm bạt cao su). Đừng dùng công thức toán phức tạp, hãy làm cho học sinh cấp 2 cũng hiểu được.
```
> **Dùng khi:** Bạn bị "ngợp" ở câu 19, 20 và không hiểu ý nghĩa của các con số được Numpy sinh ra.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ code và kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 2 môn Math for Data Science với trọng tâm là tính toán Ma trận và Vector.
Hình thức kiểm tra trên lớp sẽ là Quiz trắc nghiệm và tính tay nhanh.

[Dán code và output hoặc câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi:
- Code thực hiện phép nhân, nghịch đảo, định thức đã chuẩn Numpy chưa?
- Phần giải thích trực giác của Cosine Similarity có hợp lý không?
- Phần trực giác hình học về Định thức = 0 và Eigenvector giải thích đúng không?

Cuối cùng, cho tôi 1 bài toán nhân ma trận 2x2 ngẫu nhiên để tôi tự tính nhẩm thử nghiệm.
```
