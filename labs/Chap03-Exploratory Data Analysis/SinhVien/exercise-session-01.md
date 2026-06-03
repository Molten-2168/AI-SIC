---
title: "Bài tập thực hành Buổi 01 — NumPy & Nền tảng Đại số tuyến tính"
subtitle: "Exploratory Data Analysis"
author: "Sinh viên"
date: today
lang: vi
format:
  pdf:
    documentclass: article
    papersize: a4
    toc: true
    number-sections: true
    colorlinks: true
---

# Thông tin chung

- **CLO:** CLO1 — Sử dụng NumPy array để xử lý và tính toán số liệu hiệu quả.
- **Hình thức kiểm tra:** Vấn đáp cá nhân (Giải thích dòng code).
- **Loại buổi học:** Math-integrated.
- **Dữ liệu sử dụng:** Dữ liệu mảng (Arrays) tự tạo bằng code.

---

# PHẦN 0: Kiến thức Toán Ứng dụng (5 câu)

*Đây là phần kiểm tra kiến thức Toán nền tảng (Toán học Chương 2) cần thiết để hiểu các lệnh code NumPy bên dưới.*

**Câu 1:** Một vector $\vec{v} = [3, 4]$ trong không gian 2D biểu diễn điều gì? Tính chuẩn (Norm/Độ dài) của vector này theo công thức khoảng cách Euclidean.

**Câu 2:** Tích vô hướng (Inner Product / Dot Product) của hai vector $\vec{a} = [1, 2]$ và $\vec{b} = [3, 4]$ được tính thủ công như thế nào? Kết quả là một số vô hướng (scalar) hay một vector?

**Câu 3:** Ý nghĩa hình học của Tích vô hướng là gì? Nếu tích vô hướng của 2 vector bằng 0, hai vector đó có mối quan hệ hình học như thế nào?

**Câu 4:** Khi nhân ma trận $A$ (kích thước $2 \times 3$) với ma trận $B$ (kích thước $3 \times 4$), ma trận kết quả $C$ sẽ có kích thước bao nhiêu? Tại sao không thể nhân ma trận $2 \times 3$ với ma trận $2 \times 4$?

**Câu 5:** Ma trận chuyển vị (Transpose) của một ma trận $A$ có kích thước $M \times N$ sẽ có kích thước bao nhiêu? Nêu một trường hợp thực tế cần phải chuyển vị ma trận trước khi tính toán.

---

# PHẦN 1: Tái hiện và Hiểu (Remember / Understand) (5 câu)

**Câu 6:** NumPy Array khác biệt cốt lõi như thế nào so với List tiêu chuẩn của Python về mặt lưu trữ dữ liệu trong bộ nhớ máy tính?

**Câu 7:** Vectorization (Tính toán vector hoá) trong NumPy là gì? Tại sao nó giúp code chạy nhanh hơn vòng lặp `for` của Python thuần tuý?

**Câu 8:** Trục (Axis) trong NumPy mảng 2 chiều được quy ước như thế nào? (Axis 0 là chiều nào, Axis 1 là chiều nào?).

**Câu 9:** Cú pháp Slicing (Cắt lát) `arr[start:stop:step]` hoạt động như thế nào? Nếu bỏ trống `start` và `stop`, `arr[::-1]` sẽ làm gì?

**Câu 10:** Hàm `np.arange()` và `np.linspace()` khác nhau ở điểm nào khi dùng để tạo ra một mảng các con số?

---

# PHẦN 2: Vận dụng (Apply) (10 câu)
*Ghi chú: Bạn được phép dùng AI (ChatGPT/Gemini) để sinh code cho các câu hỏi này. Hãy chạy thử trên Jupyter Notebook để ra kết quả.*

**Câu 11:** Nhờ AI sinh đoạn code tạo một ma trận 1D (vector) chứa các số chẵn từ 2 đến 20 bằng NumPy.

**Câu 12:** Nhờ AI sinh code tạo một ma trận ngẫu nhiên (random) kích thước $3 \times 3$ với các giá trị nằm trong khoảng từ 0 đến 1.

**Câu 13:** Dùng AI viết lệnh tính Tích vô hướng (`np.dot`) của 2 vector: $u = [1, 5, 2]$ và $v = [3, 0, 1]$. In kết quả ra màn hình.

**Câu 14:** Dùng AI sinh code tạo hai ma trận $A$ ($2 \times 3$) và $B$ ($3 \times 2$), sau đó nhân hai ma trận này với nhau bằng toán tử `@` hoặc hàm `np.dot()`.

**Câu 15:** Viết code (hoặc nhờ AI) tạo ma trận $C$ kích thước $4 \times 5$, sau đó xuất ra **Ma trận chuyển vị** của $C$ bằng thuộc tính `.T`.

**Câu 16:** Nhờ AI sinh code tìm giá trị lớn nhất (`max`), giá trị nhỏ nhất (`min`) và giá trị trung bình (`mean`) của ma trận $C$ vừa tạo.

**Câu 17:** Viết đoạn code tạo một ma trận kích thước $5 \times 5$. Sau đó dùng kỹ thuật Slicing để trích xuất toàn bộ cột thứ 3 của ma trận đó.

**Câu 18:** Viết code dùng Slicing trích xuất một ma trận con kích thước $2 \times 2$ nằm ở góc trên cùng bên trái của ma trận $5 \times 5$ ở Câu 17.

**Câu 19:** Dùng hàm `np.reshape()` để biến một mảng 1D có 12 phần tử thành một ma trận 2D kích thước $3 \times 4$.

**Câu 20:** Viết code để cố ý tạo ra lỗi `ValueError: shapes not aligned` bằng cách nhân 2 ma trận không tuân thủ quy tắc kích thước. (Gợi ý: Nhân ma trận $2 \times 2$ với ma trận $3 \times 3$).

---

# PHẦN 3: Phân tích và Đánh giá (Analyze / Evaluate) (12 câu)
*Trọng tâm của buổi học: Giải thích tại sao AI lại code như vậy và kết quả có ý nghĩa gì, dựa trên nền tảng Toán học.*

**Câu 21:** Khi bạn đưa đoạn code từ Câu 20 vào chạy, máy tính báo lỗi chính xác là gì? Dựa vào kiến thức Toán (Câu 4), hãy giải thích cho giảng viên tại sao máy lại báo lỗi đó.

**Câu 22:** Đọc đoạn code sau do AI sinh ra: `np.dot(user_vector, item_matrix)`. Nếu `user_vector` đại diện cho sở thích của một người dùng, và `item_matrix` chứa đặc trưng của các bộ phim, phép toán này đang tính toán điều gì trong thực tế? (Gợi ý: Hệ thống gợi ý).

**Câu 23:** Mở Jupyter Notebook, tạo một List Python chứa 1 triệu con số ngẫu nhiên, và một NumPy Array chứa 1 triệu con số tương tự. Nhờ AI đo thời gian để tính tổng của List so với Array. Giải thích kết quả thời gian chạy.

**Câu 24:** Một đoạn code có dòng: `matrix = np.random.rand(100, 3)`. Theo bạn, con số 100 đại diện cho gì và con số 3 đại diện cho gì nếu đây là dữ liệu lưu trữ thông tin của khách hàng (Chiều cao, Cân nặng, Tuổi)?

**Câu 25:** Nhìn vào dòng lệnh: `X_subset = X[:, -1]`. Toán tử `-1` trong Slicing có ý nghĩa gì? Tại sao người ta lại hay trích xuất cột cuối cùng của ma trận dữ liệu (thường gọi là nhãn y)?

**Câu 26:** Cho $A$ là ma trận $3 \times 3$. Đoạn code `A * A` và đoạn code `np.dot(A, A)` cho ra kết quả hoàn toàn khác nhau. Tại sao? Hãy phân tích bản chất Toán học của từng đoạn code.

**Câu 27:** Khi gọi `arr.sum(axis=0)` và `arr.sum(axis=1)` trên ma trận chi phí của một cửa hàng (Các dòng là Ngày, Các cột là Loại chi phí). Kết quả của từng lệnh mang ý nghĩa nghiệp vụ (business meaning) gì?

**Câu 28:** Trong Machine Learning, tại sao trọng số (Weights) của mạng nơ-ron thường được khởi tạo bằng `np.random.randn()` thay vì khởi tạo bằng ma trận toàn số 0 `np.zeros()`?

**Câu 29:** Nếu bạn cố cộng một vector $1 \times 3$ vào một ma trận $4 \times 3$, NumPy sẽ không báo lỗi mà tự động thực hiện khái niệm "Broadcasting". Hãy tìm hiểu và giải thích khái niệm Toán học - Lập trình này.

**Câu 30:** Nhìn lại kết quả tính Tích vô hướng ở Câu 13. Nếu kết quả là số âm, nó báo hiệu điều gì về góc giữa hai vector đó trên mặt phẳng toạ độ?

**Câu 31:** Đoạn code: `B = A.T`. Khi bạn thay đổi một phần tử trong ma trận $B$, ma trận gốc $A$ có bị thay đổi theo không? Tại sao? (Tìm hiểu về khái niệm View vs Copy trong NumPy).

**Câu 32:** Nếu hệ thống của bạn có một ma trận điểm số gồm 10,000 học sinh (dòng) và 50 bài kiểm tra (cột). Phép toán `np.mean(scores, axis=1)` sẽ cho bạn biết điều gì, và `np.mean(scores, axis=0)` sẽ cho bạn biết điều gì?
