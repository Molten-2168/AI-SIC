# Tài liệu ôn tập: Buổi 02 — Vector và Ma trận
## Chương 2: Math for Data Science

---

### 1. Vector và các phép toán trên Vector

* **Định nghĩa:** Vector là một danh sách có thứ tự các con số, đại diện cho một điểm hoặc một hướng trong không gian đa chiều.
* **Vector Norm (Chuẩn Vector):**
  * *Chuẩn L2 (Euclidean Norm):* $$\|v\|_2 = \sqrt{\sum x_i^2}$$ (Độ dài hình học của vector).
  * *Chuẩn L1 (Manhattan Norm):* $$\|v\|_1 = \sum |x_i|$$ (Tổng trị tuyệt đối các phần tử).
* **Inner Product (Tích vô hướng - Dot Product):**
  * *Công thức:* $$u \cdot v = \sum u_i v_i = \|u\| \|v\| \cos(\theta)$$
  * *Ý nghĩa:* Đo lường mức độ cùng hướng của hai vector.
  * **Orthogonal Condition (Điều kiện trực giao):** Hai vector vuông góc với nhau khi và chỉ khi tích vô hướng của chúng bằng $0$ ($u \cdot v = 0$ do $\cos(90^\circ) = 0$).

---

### 2. Cosine Similarity (Độ tương đồng Cosine)

* **Công thức:**
  $$\text{Cosine Similarity}(u, v) = \cos(\theta) = \frac{u \cdot v}{\|u\| \|v\|}$$
* **Khoảng giá trị:** $[-1, 1]$ (Trong thực tế phân tích văn bản/dữ liệu thường là $[0, 1]$).
* **Ý nghĩa:** Đo lường góc giữa hai vector mà không quan tâm đến độ dài (quy mô) của chúng.
* **Ứng dụng:** Cực kỳ quan trọng trong Hệ gợi ý (Recommendation Systems) như Spotify, Netflix. Ví dụ: So sánh sở thích xem phim của hai người dùng. Dù một người xem rất nhiều phim (vector dài) và một người xem ít (vector ngắn), nếu họ cùng thích một thể loại phim, góc $\theta$ giữa hai vector sẽ nhỏ $\implies$ Cosine Similarity rất cao $\implies$ gợi ý phim chéo cho nhau.

---

### 3. Ma trận và các phép toán trên Ma trận

* **Nhân ma trận:** Ma trận $A$ kích thước $(M \times N)$ nhân với ma trận $B$ kích thước $(N \times P)$ cho ra ma trận $C$ kích thước $(M \times P)$. Số cột của ma trận trước phải bằng số dòng của ma trận sau.
* **Ma trận chuyển vị (Transpose Matrix - $A^T$):** Hoán đổi các hàng thành các cột và ngược lại.
* **Ma trận nghịch đảo (Inverse Matrix - $A^{-1}$):** Thỏa mãn $A \cdot A^{-1} = I$ (Ma trận đơn vị). Chỉ tồn tại khi định thức của ma trận khác $0$ ($\det(A) \neq 0$).
* **Eigenvalues (Trị riêng) & Eigenvectors (Vector riêng):**
  * Phương trình đặc trưng: $$A v = \lambda v$$
  * *Ý nghĩa hình học:* Vector riêng $v$ là vector không bị thay đổi hướng dưới phép biến đổi ma trận $A$ (nó chỉ bị kéo giãn hoặc thu nhỏ theo tỉ lệ là trị riêng $\lambda$).
  * *Ứng dụng:* Cơ sở toán học cho thuật toán giảm chiều dữ liệu PCA (Principal Component Analysis).

---

### 4. Câu hỏi tự kiểm tra nhanh (Ôn tập Quiz)

1. **Tại sao Cosine Similarity phù hợp hơn Euclidean Distance để so sánh độ tương đồng gu phim giữa một người xem 100 bộ phim hành động và một người xem 5 bộ phim hành động?**
   * *Trả lời:* Euclidean Distance sẽ tính khoảng cách rất xa do độ dài vector quá chênh lệch (100 so với 5). Trong khi đó, Cosine Similarity chỉ đo góc giữa hai vector (cùng chỉ về hướng thích phim hành động), góc này bằng $0^\circ \implies \cos(0^\circ) = 1$ (tương đồng tuyệt đối).
2. **Nếu ma trận $A$ có kích thước $2 \times 3$ và ma trận $B$ có kích thước $2 \times 3$, ta có thể thực hiện phép nhân $A \cdot B$ không? Làm thế nào để nhân được?**
   * *Trả lời:* Không thể nhân trực tiếp $A \cdot B$ vì số cột của $A$ ($3$) khác số dòng của $B$ ($2$). Để thực hiện được, ta phải chuyển vị ma trận $B$ thành $B^T$ (kích thước $3 \times 2$), khi đó phép nhân $A \cdot B^T$ hoàn toàn hợp lệ và cho ra ma trận kết quả kích thước $2 \times 2$.
