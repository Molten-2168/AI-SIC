---
title: "Bài tập thực hành Buổi 03 — Tiền xử lý dữ liệu & Feature Engineering"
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

- **CLO:** CLO2 — Thao tác, làm sạch và tiền xử lý dữ liệu bằng Pandas.
- **Hình thức kiểm tra:** Mini case-study (Trị dữ liệu bẩn).
- **Loại buổi học:** Math-integrated.
- **Dữ liệu sử dụng:** Sử dụng dataset sinh sẵn bằng code hoặc các file CSV tự tạo.

---

# PHẦN 0: Kiến thức Toán Ứng dụng (5 câu)

*Đây là phần kiểm tra kiến thức Toán nền tảng (Toán học Chương 2) cần thiết để hiểu các phương pháp biến đổi dữ liệu.*

**Câu 1:** Công thức tính khoảng cách Euclidean giữa hai điểm $A(x_1, y_1)$ và $B(x_2, y_2)$ trong mặt phẳng 2D là gì?

**Câu 2:** Nếu áp dụng khoảng cách Euclidean vào không gian 3 chiều (VD: Khách hàng có 3 đặc trưng: Tuổi, Lương, Số con), công thức sẽ mở rộng như thế nào?

**Câu 3:** Theo định nghĩa Toán học, hàm Logarit (ví dụ $\log_{10}(x)$) có miền giá trị hợp lệ (Domain) là gì? Điều này có ý nghĩa gì khi áp dụng Logarit vào cột dữ liệu có chứa số âm?

**Câu 4:** Tính chất của hàm Logarit: Nếu $x$ tăng từ $1.000$ lên $1.000.000$ (tăng 1000 lần), thì giá trị của $\log_{10}(x)$ tăng thêm bao nhiêu đơn vị?

**Câu 5:** Hàm $y = e^x$ (Exponential function) và hàm $y = \ln(x)$ (Natural logarithm) có mối quan hệ Toán học như thế nào với nhau? 

---

# PHẦN 1: Tái hiện và Hiểu (Remember / Understand) (5 câu)

**Câu 6:** Trong Pandas, dữ liệu bị thiếu thường được biểu diễn bằng ký hiệu (giá trị) gì?

**Câu 7:** Phương pháp "Imputation" (Điền khuyết) dữ liệu thiếu nghĩa là gì? Nó khác gì so với phương pháp Deletion (Xoá)?

**Câu 8:** Khái niệm "Feature Engineering" (Trích xuất / Tạo đặc trưng) mang ý nghĩa gì trong quy trình phân tích dữ liệu AI?

**Câu 9:** Dữ liệu ngoại lai (Outlier) là gì? Nêu 1 nguyên nhân chủ quan và 1 nguyên nhân khách quan sinh ra dữ liệu ngoại lai.

**Câu 10:** Tại sao trước khi tính khoảng cách (Euclidean) giữa các khách hàng, ta bắt buộc phải chuẩn hoá (Scale) dữ liệu (ví dụ đưa mọi cột về khoảng 0-1)?

---

# PHẦN 2: Vận dụng (Apply - Sinh AI Code) (10 câu)
*Bạn được phép dùng AI để sinh code. Chạy thử và quan sát.*

**Câu 11:** Nhờ AI sinh code tạo một DataFrame Pandas gồm 5 dòng và 3 cột, trong đó có cố ý để ngẫu nhiên 3 ô bị giá trị `NaN`.

**Câu 12:** Viết lệnh Pandas (`isna()` hoặc `isnull()`) để đếm xem mỗi cột trong bảng dữ liệu ở Câu 11 có bao nhiêu ô bị thiếu.

**Câu 13:** Dùng AI viết đoạn code để **xóa bỏ (drop)** tất cả các dòng có chứa bất kỳ giá trị `NaN` nào.

**Câu 14:** Thay vì xoá, hãy viết lệnh để **điền (fill)** tất cả các ô bị `NaN` bằng con số `0`.
**Câu 15:** Nhờ AI sinh code điền các ô `NaN` của cột thứ nhất bằng giá trị **Trung vị (Median)** của chính cột đó.

**Câu 16:** Tạo một DataFrame có chứa 2 dòng giống hệt nhau (Duplicate). Viết lệnh dùng hàm `drop_duplicates()` để xoá dòng bị trùng.

**Câu 17:** Nhờ AI sinh đoạn code tạo một cột tên `Doanh_thu` với các số cực lớn (ví dụ: 1 triệu, 5 triệu, 20 triệu). Sau đó tạo một cột mới tên `Log_Doanh_thu` bằng cách dùng hàm `np.log10()` lên cột cũ.

**Câu 18:** Viết code dùng Pandas cắt (bin) một cột `Tuoi` liên tục (từ 1 đến 80) thành 3 nhóm danh mục (Categorical): "Trẻ em", "Thanh niên", "Người già" bằng hàm `pd.cut()`.

**Câu 19:** Nhờ AI sinh code minh hoạ việc tìm 1 Outlier trong một mảng dữ liệu (sử dụng quy tắc Toán học: 1.5 * IQR).

**Câu 20:** Viết code tính khoảng cách Euclidean giữa 2 khách hàng (là 2 dòng dữ liệu mảng NumPy 1D có độ dài bằng nhau) bằng thư viện `scipy.spatial.distance` hoặc `np.linalg.norm`.

---

# PHẦN 3: Phân tích và Đánh giá (Analyze / Evaluate) (12 câu)
*Giải thích sâu sắc lý do Toán học và Nghiệp vụ đằng sau những dòng code vừa chạy.*

**Câu 21:** Nếu một cột trong tập dữ liệu y tế (ví dụ: "Nhịp tim") bị thiếu mất 70% giá trị do lỗi cảm biến. Bạn đề xuất sẽ dùng lệnh `dropna` (xoá cột) hay `fillna` (điền khuyết)? Giải thích lý do từ góc độ an toàn y tế.

**Câu 22:** Khi bạn điền `NaN` bằng Median (Câu 15) thay vì Mean, quyết định này giúp bạn phòng tránh được rủi ro Toán học gì nếu dữ liệu có chứa Outlier?

**Câu 23:** Nhìn vào kết quả của Câu 17. Theo bạn, tại sao các thuật toán Machine Learning (đặc biệt là Regression) lại thích học từ cột `Log_Doanh_thu` hơn là cột `Doanh_thu` nguyên gốc? Giải thích dựa vào tính chất thu hẹp khoảng cách của hàm Logarit (Câu 4).

**Câu 24:** Code `pd.cut()` ở Câu 18 chuyển đổi dữ liệu từ dạng Định lượng (Quantitative) sang dạng Định tính (Qualitative). Việc này làm "mất mát" thông tin chi tiết, tại sao đôi khi ta vẫn phải làm vậy trong phân tích?

**Câu 25:** Đọc đoạn code AI sinh ra: `df.fillna(method='ffill')`. Phương pháp "Forward Fill" này hoạt động như thế nào? Nó cực kỳ hữu ích cho loại dữ liệu nào trong thực tế (Ví dụ: dữ liệu theo thời gian hay dữ liệu độc lập)?

**Câu 26:** Nếu sếp yêu cầu bạn "Tìm ra những giao dịch thẻ tín dụng có dấu hiệu lừa đảo". Tại sao khái niệm "Khoảng cách Euclidean lớn" (giữa giao dịch hiện tại và cụm giao dịch bình thường) lại chính là cốt lõi của bài toán này?

**Câu 27:** Một lập trình viên viết: `df.drop_duplicates(subset=['So_dien_thoai'])`. Lệnh này có ý nghĩa nghiệp vụ gì trong việc làm sạch dữ liệu danh sách khách hàng?
**Câu 28:** Khi cột dữ liệu có số âm, lệnh `np.log()` sẽ báo lỗi `RuntimeWarning: divide by zero / invalid value`. Liên kết với Câu 3 (Toán học), bạn giải thích lỗi này thế nào và đề xuất AI xử lý ra sao (Gợi ý: hàm `log1p`)?

**Câu 29:** Nếu bạn cố tình điền toàn bộ dữ liệu `NaN` bằng số `-999` để làm dấu hiệu nhận biết, việc này sẽ phá hỏng thuật toán AI nào (Gợi ý: thuật toán dựa trên khoảng cách như K-Means hay thuật toán dựa trên luật rẽ nhánh như Decision Tree)?
**Câu 30:** "Tính tuổi của khách hàng dựa trên Cột Năm sinh và Năm hiện tại" — Đây có phải là Feature Engineering không? Giải thích giá trị mang lại của việc này so với việc để máy học tự xử lý số năm sinh.

**Câu 31:** Dựa trên công thức ở Câu 2. Tại sao nếu không chuẩn hoá (Scale), một đặc trưng có đơn vị là Tiền (VND - hàng triệu) sẽ hoàn toàn áp đảo đặc trưng Tuổi (Chỉ vài chục) khi tính khoảng cách Euclidean?

**Câu 32:** Bạn hãy tự đề xuất 1 đặc trưng mới (Feature Engineering) ghép từ 2 cột "Số lần click quảng cáo" và "Số tiền đã mua hàng" để tạo ra 1 chỉ số đánh giá độ "Trung thành" của khách. Lập luận cho đề xuất của bạn.
