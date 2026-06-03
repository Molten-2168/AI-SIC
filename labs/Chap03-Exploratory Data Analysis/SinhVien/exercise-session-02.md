---
title: "Bài tập thực hành Buổi 02 — Khám phá dữ liệu với Pandas"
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
- **Hình thức kiểm tra:** Code review nhóm (Chạy file CSV).
- **Loại buổi học:** Code-heavy.
- **Dữ liệu sử dụng:** Khuyến nghị dùng dataset `titanic` bằng lệnh:
  ```python
  import seaborn as sns
  df = sns.load_dataset('titanic')
  ```

---

# PHẦN 1: Tái hiện và Hiểu (Remember / Understand) (5 câu)

**Câu 1:** Trong thư viện Pandas, sự khác biệt cơ bản giữa `Series` và `DataFrame` là gì?

**Câu 2:** Lệnh `df.head()` và `df.tail()` thường được dùng để làm gì trong bước đầu tiên khi vừa tải dữ liệu?

**Câu 3:** Khái niệm "Index" (Chỉ mục) trong Pandas dùng để giải quyết bài toán gì khi truy xuất dữ liệu?

**Câu 4:** Khi ghép hai bảng (Merging), sự khác nhau giữa `Inner Join` và `Outer Join` (dùng thuộc tính `how`) là gì?

**Câu 5:** Lệnh `df.info()` cung cấp cho chúng ta những thông tin kỹ thuật gì về tập dữ liệu? (Liệt kê ít nhất 3 loại thông tin).

---

# PHẦN 2: Vận dụng (Apply - Sinh AI Code) (10 câu)
*Bạn được phép dùng AI (ChatGPT/Gemini) để sinh code cho các câu hỏi này. Tự chạy code trên Jupyter Notebook và quan sát kết quả.*

**Câu 6:** Viết code tải dataset `titanic` từ thư viện `seaborn` và gán vào biến `df`. Hiển thị 5 dòng đầu tiên của bảng.

**Câu 7:** Dùng AI viết lệnh hiển thị các giá trị thống kê mô tả cơ bản của bảng `df` (sử dụng lệnh `describe`).

**Câu 8:** Viết code để chọn (trích xuất) riêng hai cột là `age` (tuổi) và `fare` (giá vé) từ DataFrame gốc.

**Câu 9:** Nhờ AI viết lệnh tìm độ tuổi trung bình (`mean`) của toàn bộ hành khách trên chuyến tàu Titanic.

**Câu 10:** Viết code lọc ra danh sách những hành khách có giá vé (`fare`) lớn hơn 50. Có bao nhiêu hành khách như vậy?

**Câu 11:** Nhờ AI sinh code đếm số lượng hành khách nam và hành khách nữ trên tàu (sử dụng cột `sex` và hàm `value_counts()`).

**Câu 12:** Dùng hàm `groupby` để tính giá vé trung bình (`fare`) theo từng hạng vé (`class`).

**Câu 13:** Viết code sắp xếp (`sort_values`) bảng dữ liệu theo độ tuổi (`age`) từ trẻ nhất đến già nhất.

**Câu 14:** Dùng AI sinh đoạn code tạo ra 2 DataFrame giả ngẫu nhiên (chứa cột `ID` và `Lương`). Sau đó dùng lệnh `pd.merge()` để gộp 2 bảng này theo cột `ID`.

**Câu 15:** Dùng hàm `pd.concat()` để nối 2 DataFrame ở Câu 14 theo chiều dọc (axis=0).

---

# PHẦN 3: Phân tích và Đánh giá (Analyze / Evaluate) (15 câu)
*Trọng tâm của buổi học: Giải thích tại sao AI lại code như vậy và kết quả (output) có ý nghĩa kinh doanh / logic gì.*

**Câu 16:** Nhìn vào kết quả của lệnh `df.describe()` (Câu 7). Tại sao cột `survived` (Sống sót) lại có giá trị lớn nhất (max) là 1 và nhỏ nhất (min) là 0? Ý nghĩa của điều này là gì?

**Câu 17:** Cũng từ lệnh `df.describe()`, so sánh giá trị Trung bình (Mean) và Trung vị (50% / Median) của cột giá vé (`fare`). Tại sao con số Mean lại cao hơn hẳn so với Median? Điều này phản ánh sự thật gì về cơ cấu giá vé trên chuyến tàu?

**Câu 18:** Nếu một sinh viên dùng lệnh `df['age'].mean()` để báo cáo: "Tuổi trung bình trên tàu là X". Bạn phát hiện cột độ tuổi có chứa dữ liệu bị thiếu (NaN). Phép toán `mean()` của Pandas đã xử lý những người bị thiếu tuổi này như thế nào ngầm bên dưới?

**Câu 19:** Đọc lệnh do AI sinh ra: `df[df['age'] > 30]`. Tại sao lệnh lọc này lại cần viết tên biến `df` lặp lại 2 lần? (Tìm hiểu khái niệm Boolean Masking).

**Câu 20:** Khi bạn dùng lệnh `groupby('class')['fare'].mean()` (Câu 12), kết quả output là một Series. Làm sao để biến Series này trở lại thành một DataFrame có giao diện đẹp, phẳng? (Gợi ý: Tìm hiểu hàm `reset_index()`).

**Câu 21:** Đọc đoạn code: `pd.merge(df1, df2, on='ID', how='left')`. Hãy giải thích cho giảng viên chữ `how='left'` mang ý nghĩa kinh doanh gì nếu `df1` là Bảng nhân sự và `df2` là Bảng lương.

**Câu 22:** Khi bạn thực hiện lệnh ở Câu 15 (nối theo chiều dọc `concat(axis=0)`), nếu bảng 1 có cột `A` nhưng bảng 2 không có cột `A`. Chuyện gì sẽ xảy ra với dữ liệu ở cột `A` của bảng 2 trong bảng kết quả?

**Câu 23:** Cột `embarked` có kiểu dữ liệu (dtype) là `object` hoặc `category`. Lệnh `describe()` thông thường sẽ bỏ qua cột này. Làm sao để xem thống kê mô tả (như tìm giá trị xuất hiện nhiều nhất - top) của các cột chữ?

**Câu 24:** Một người phân tích cho rằng: "Đàn ông trả tiền vé đắt hơn phụ nữ". Dựa vào kỹ năng `groupby` của Pandas, hãy yêu cầu AI viết 1 dòng code chứng minh hoặc bác bỏ nhận định này. Bạn giải thích kết quả con số đó thế nào?

**Câu 25:** Nhìn vào kết quả Câu 11. Hàm `value_counts(normalize=True)` khác gì so với `value_counts()` thông thường? Trong trường hợp nào sếp của bạn muốn xem `normalize=True` hơn?

**Câu 26:** Nếu cột `age` ban đầu có dạng chuỗi văn bản (String) ví dụ `"25 tuổi"`, lệnh `mean()` sẽ báo lỗi. Bạn sẽ nhờ AI sửa lỗi này như thế nào bằng Pandas?

**Câu 27:** Trong kết quả merge (gộp bảng), tự nhiên bạn thấy xuất hiện các cột có đuôi là `_x` và `_y` (ví dụ `Name_x`, `Name_y`). Nguyên nhân xảy ra hiện tượng này là gì?

**Câu 28:** Một sinh viên dùng lệnh `df.loc[0:5]` và một người khác dùng `df.iloc[0:5]`. Hãy phân tích sự khác nhau về cơ chế hoạt động của `loc` và `iloc`.

**Câu 29:** Có một kỹ thuật gọi là "Multi-Index" (Chỉ mục đa cấp) trong Pandas khi dùng `groupby` với nhiều cột. Thử dùng lệnh `df.groupby(['class', 'sex'])['survived'].mean()`. Con số output nói lên sự thật kinh hoàng nào về thảm họa Titanic?

**Câu 30:** Khi bạn chạy xong mọi phân tích, bạn muốn lưu bảng dữ liệu đã xử lý ra máy tính để sếp xem. Code Pandas để xuất bảng thành file Excel hoặc CSV là gì?
