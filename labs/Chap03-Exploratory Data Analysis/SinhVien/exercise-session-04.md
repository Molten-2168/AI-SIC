---
title: "Bài tập thực hành Buổi 04 — Trực quan hóa dữ liệu"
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

- **CLO:** CLO3 — Trực quan hóa dữ liệu bằng Matplotlib và Seaborn phù hợp với từng loại dữ liệu.
- **Hình thức kiểm tra:** Demo sản phẩm (Vẽ và thuyết trình biểu đồ).
- **Loại buổi học:** Code-heavy.
- **Dữ liệu sử dụng:** Khuyến nghị dùng dataset `tips` (tiền bo tại nhà hàng) bằng lệnh:
  ```python
  import seaborn as sns
  df = sns.load_dataset('tips')
  ```

---

# PHẦN 1: Tái hiện và Hiểu (Remember / Understand) (5 câu)

**Câu 1:** Trong lĩnh vực trực quan hoá dữ liệu (Data Visualization), Bar Chart (Biểu đồ cột) thường được dùng tốt nhất cho mục đích gì?
**Câu 2:** Sự khác biệt cốt lõi giữa Line Chart (Biểu đồ đường) và Scatter Plot (Biểu đồ phân tán) là gì?
**Câu 3:** Khái niệm "Outlier" (Điểm bất thường) thường có thể được nhìn thấy rõ ràng nhất thông qua loại biểu đồ nào? (Gợi ý: Boxplot hoặc Scatter Plot).
**Câu 4:** Thư viện Matplotlib và thư viện Seaborn có mối quan hệ như thế nào trong hệ sinh thái Python? Tại sao người ta thường ưu tiên dùng Seaborn cho báo cáo?
**Câu 5:** Khi một đồ thị hàm số (ví dụ $y = f(x)$) được vẽ lên mặt phẳng toạ độ Descartes, trục hoành (X) và trục tung (Y) đại diện cho các loại biến số nào (độc lập / phụ thuộc)?

---

# PHẦN 2: Vận dụng (Apply - Sinh AI Code) (10 câu)
*Bạn đóng vai trò "Giám đốc nghệ thuật", hãy yêu cầu AI "Hoạ sĩ" vẽ ra các biểu đồ. Hãy chú ý đọc code để xem AI dùng lệnh gì.*

**Câu 6:** Yêu cầu AI sinh code tải tập dữ liệu `tips` từ Seaborn và hiển thị thử 5 dòng đầu.
**Câu 7:** Dùng AI viết lệnh vẽ một biểu đồ **Histogram** (Biểu đồ phân phối) cho cột `total_bill` (Tổng hoá đơn). Đặt tiêu đề cho biểu đồ.
**Câu 8:** Nhờ AI sinh code vẽ biểu đồ **Bar Chart** (Biểu đồ cột) thể hiện giá trị hoá đơn trung bình theo giới tính (cột `sex`). Dùng Seaborn (`sns.barplot`).
**Câu 9:** Viết lệnh (dùng thư viện Matplotlib hoặc Seaborn) vẽ biểu đồ **Scatter Plot** thể hiện mối quan hệ giữa `total_bill` (Trục X) và `tip` (Trục Y).
**Câu 10:** Nhờ AI nâng cấp biểu đồ Scatter Plot ở Câu 9 bằng cách **tô màu khác nhau (dùng tham số `hue`)** cho nam và nữ.
**Câu 11:** Viết đoạn code vẽ biểu đồ **Boxplot** cho cột `tip` phân theo các ngày trong tuần (cột `day`).
**Câu 12:** Dùng AI sinh code vẽ một biểu đồ **Heatmap** (Bản đồ nhiệt) thể hiện ma trận tương quan (`df.corr()`) của tất cả các biến số trong bảng `tips`.
**Câu 13:** Yêu cầu AI vẽ một biểu đồ **Line Chart** (Biểu đồ đường) giả định về doanh thu trong 12 tháng. Đổi màu đường thẳng thành màu đỏ và tăng độ dày của đường.
**Câu 14:** Dùng code để tạo ra một khung ảnh chứa **2 biểu đồ nằm cạnh nhau** (Subplots). Biểu đồ 1 là Bar chart, biểu đồ 2 là Scatter plot.
**Câu 15:** Yêu cầu AI sinh code lưu (export) biểu đồ Scatter plot ở Câu 10 ra thành một file ảnh định dạng `.png` hoặc `.jpg`.

---

# PHẦN 3: Phân tích và Đánh giá (Analyze / Evaluate) (15 câu)
*Trọng tâm: Kể chuyện bằng dữ liệu (Data Storytelling). Nhìn biểu đồ AI vẽ ra và giải thích được insight kinh doanh.*

**Câu 16:** Nhìn vào biểu đồ Histogram của `total_bill` (Câu 7). Hình dáng phân phối bị lệch sang trái hay phải? Nó nói lên điều gì về thói quen chi tiêu của đa số khách hàng tại nhà hàng này?
**Câu 17:** Dựa vào biểu đồ Scatter Plot (Câu 9). Mối quan hệ giữa "Tổng hoá đơn" và "Tiền bo" là tỷ lệ thuận hay tỷ lệ nghịch? Về mặt Toán học, đường xu hướng đi qua các điểm này sẽ có độ dốc (Slope) dương hay âm?
**Câu 18:** Khi nhìn vào biểu đồ Scatter Plot có phân màu theo giới tính (Câu 10), bạn có kết luận được giới tính nào thường xuyên hào phóng cho tiền bo cao hơn không? Tại sao?
**Câu 19:** Đọc code do AI sinh ra ở Câu 8: `sns.barplot(x='sex', y='total_bill', data=df)`. Chữ `x` và `y` trong code tương ứng với trục hoành và trục tung. Tại sao biến danh mục (Categorical - Giới tính) lại thường được đặt ở trục X trong biểu đồ cột?
**Câu 20:** Phân tích biểu đồ Boxplot ở Câu 11. Ngày nào trong tuần có mức độ dao động (phân tán) của tiền bo lớn nhất? Những chấm tròn nằm ngoài râu của Boxplot đại diện cho điều gì?
**Câu 21:** Trên Heatmap (Bản đồ nhiệt) ở Câu 12. Ý nghĩa của con số có giá trị gần bằng `1.0` (màu rất đậm) giữa hai biến là gì? Nó giúp ích gì cho thuật toán AI sau này?
**Câu 22:** Nếu bạn trình bày báo cáo cho sếp lớn, và sếp bị chứng mù màu (Color-blind). Đọc code AI sinh ra, bạn sẽ chỉnh sửa tham số (parameter) nào trong thư viện Seaborn để sếp có thể phân biệt được các cột biểu đồ?
**Câu 23:** Bạn nhờ AI vẽ Pie Chart (Biểu đồ tròn) thể hiện thị phần của 20 hãng ô tô. Kết quả trông như một cái "bánh pizza vỡ vụn". Giải thích lý do tại sao Pie Chart là thảm hoạ nếu có quá nhiều danh mục, và đề xuất loại biểu đồ thay thế.
**Câu 24:** Một biểu đồ Scatter Plot hoàn hảo nhưng lại không có nhãn trục X (`plt.xlabel`) và nhãn trục Y (`plt.ylabel`). Từ góc độ một người quản lý đọc báo cáo, bạn đánh giá sự thiếu sót này nghiêm trọng như thế nào?
**Câu 25:** Nhìn vào hàm `plt.subplots(1, 2)` (Câu 14). Giải thích ý nghĩa của con số `1` và `2` trong code bằng ngôn ngữ hình ảnh.
**Câu 26:** Trong đồ thị phân tán (Scatter plot), nếu tất cả các điểm dữ liệu tạo thành một đường tròn (không đi theo đường thẳng). Điều này có nghĩa là không có bất cứ quy luật Toán học nào giữa X và Y. Đúng hay Sai? Giải thích dựa vào hàm số đường tròn.
**Câu 27:** Đọc dòng code: `plt.ylim(0, 100)`. Lệnh này có tác dụng can thiệp gì vào trực quan của biểu đồ? Việc AI không thiết lập giới hạn trục Y (từ số 0) có thể gây ra hiện tượng "lừa dối thị giác" (Misleading graph) như thế nào?
**Câu 28:** Một sinh viên dùng Line Chart (Biểu đồ đường) để vẽ sự khác biệt về doanh số giữa 4 chi nhánh: Hà Nội, Đà Nẵng, Huế, TP.HCM. Hãy chỉ trích sự sai lầm trong việc chọn biểu đồ này.
**Câu 29:** Nếu biểu đồ Bar chart có quá nhiều cột khiến nhãn chữ bị đè lên nhau. Bạn sẽ yêu cầu AI viết thêm lệnh gì trong Matplotlib để xoay chữ đi một góc 45 độ (rotation)?
**Câu 30:** Tóm lại, AI có thể viết code vẽ hình trong 1 giây, nhưng tư duy phân tích của bạn (Con người) đóng vai trò gì trong suốt quá trình Data Storytelling này?
