# BÀI TẬP BUỔI 02
## Chủ đề: Quy trình ML & Ứng dụng thực tế

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Thảo luận tình huống kinh doanh & Quiz trắc nghiệm.
> Bài tập này được thiết kế để luyện tập đúng trọng tâm kiểm tra.

### Mục tiêu học thuật
- CLO2: Vận dụng quy trình 6 bước trong ML.
- CLO3: Phân tích hạn chế và ứng dụng của ML.

### Dataset sử dụng trong buổi này
| Tên dataset | Cách tải | Mục đích |
|---|---|---|
| Titanic | Link Kaggle: https://www.kaggle.com/c/titanic/data | Thực hành phân tích quy trình tiền xử lý cơ bản |

### Thiết lập môi trường
```python
# Cài đặt nếu chưa có
# pip install scikit-learn pandas matplotlib seaborn

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

### Cấu trúc thư mục làm việc
```
[Project root]/
├── data/         ← Đặt file CSV tải về (ví dụ titanic.csv) tại đây
├── notebooks/    ← Chạy Jupyter Notebook tại đây
└── output/       ← Lưu biểu đồ và model tại đây
```

---

#### PHẦN 1: THIẾT LẬP & KHÁI NIỆM NỀN TẢNG

1. *(R/U)* Liệt kê đúng thứ tự 6 bước trong quy trình phân tích dữ liệu bằng Machine Learning.
2. *(R/U)* Trong 6 bước trên, bước nào thường tiêu tốn nhiều thời gian của Data Scientist nhất? Giải thích ngắn gọn.
3. *(R/U)* Phân biệt khái niệm Overfitting (quá khớp) và Underfitting (chưa khớp).
4. *(R/U)* Nêu 2 nguyên nhân phổ biến dẫn đến việc mô hình bị Underfitting.

---

#### PHẦN 2: THỰC HÀNH KỸ THUẬT CODE

5. *(Ap)* Sử dụng Pandas, viết đoạn code đọc file `../data/titanic.csv` và in ra 5 dòng đầu tiên.
6. *(Ap)* Viết code để kiểm tra xem trong tập dữ liệu Titanic, cột nào chứa giá trị thiếu (missing values) và số lượng là bao nhiêu.
7. *(Ap)* Điền giá trị thiếu của cột "Age" bằng giá trị trung vị (median) của cột đó. In ra màn hình số lượng giá trị thiếu sau khi điền.
8. *(Ap)* Đoạn code sau in ra kết quả gì? Giải thích tại sao. (Không chạy thử)
```python
import pandas as pd
df = pd.DataFrame({'A': [1, 2, None], 'B': [4, None, 6]})
print(df.dropna().shape)
```

---

#### PHẦN 3: XỬ LÝ VÀ PHÂN TÍCH DỮ LIỆU

9. *(Ap)* Vẽ biểu đồ phân phối (histogram) cho cột "Age" của dataset Titanic sau khi đã xử lý missing values. Nhớ thêm tiêu đề và nhãn trục.
10. *(An/Ev)* Dựa vào biểu đồ ở câu 9, lứa tuổi nào chiếm đa số trên chuyến tàu Titanic? Điều này ảnh hưởng thế nào đến việc huấn luyện mô hình dự đoán tỷ lệ sống sót?

---

#### PHẦN 4: PHÂN TÍCH, DIỄN GIẢI & PHẢN BIỆN

11. *(An/Ev)* Cho tình huống: Một mô hình dự đoán giá cổ phiếu đạt độ chính xác 99% trên tập huấn luyện (training data) nhưng dự đoán sai hoàn toàn khi giao dịch thực tế. Đây là lỗi gì? Tại sao lại xảy ra?
12. *(An/Ev)* Tình huống: Trong quá trình thu thập dữ liệu (bước 2), nếu bạn vô tình bỏ sót nhóm khách hàng độ tuổi > 60, hệ lụy gì sẽ xảy ra ở bước Đánh giá mô hình (bước 5)?
13. *(An/Ev)* Phản biện: "Machine Learning luôn mang lại kết quả khách quan vì nó dựa hoàn toàn vào toán học và dữ liệu số". Bạn đồng ý hay không? Nêu ví dụ về thiên lệch dữ liệu (Data Bias).
14. *(An/Ev)* Tại sao các ứng dụng Computer Vision (như nhận diện khuôn mặt) thường đòi hỏi dữ liệu huấn luyện (Training Data) khổng lồ hơn rất nhiều so với phân tích dữ liệu bảng (Tabular Data)?
15. *(An/Ev)* Nếu bạn đang xây dựng mô hình AI dự đoán thời tiết, theo bạn, việc làm sạch dữ liệu (Data Preprocessing) đối với các cảm biến nhiệt độ ngoài trời có thể bao gồm những công việc cụ thể nào?
16. *(An/Ev)* Phân tích ứng dụng NLP (Natural Language Processing) trong trợ lý ảo Siri/Alexa. Tại sao việc hiểu ngữ cảnh (Context) lại là một thách thức lớn hơn so với nhận diện âm thanh cơ bản?
17. *(An/Ev)* Một kỹ sư loại bỏ các đặc trưng (features) có độ tương quan (correlation) rất cao với nhau trước khi huấn luyện mô hình. Hành động này nhằm giải quyết vấn đề gì?
18. *(An/Ev)* Đánh giá tầm quan trọng của việc tách dữ liệu thành Train set và Test set. Điều gì xảy ra nếu ta đánh giá mô hình bằng chính Train set?
19. *(An/Ev)* Giải thích sự khác nhau giữa Nhiễu dữ liệu (Data Noise) và Ngoại lai (Outlier). Cái nào nguy hiểm hơn trong quá trình mô hình hóa?
20. *(An/Ev)* Tóm lại, trong ứng dụng y tế chẩn đoán qua hình ảnh X-quang, một mô hình bị Underfitting và một mô hình bị Overfitting, mô hình nào gây ra rủi ro y tế lớn hơn? Lập luận y khoa.

---

### Prompt 1: Nắm bắt quy trình ML

```text
Đóng vai một Kỹ sư Dữ liệu, hãy giải thích chi tiết tại sao bước Tiền xử lý dữ liệu (Data Preprocessing) trong Machine Learning trên bộ dữ liệu Titanic lại tốn thời gian nhất. Đưa ra 1 ví dụ cụ thể về hậu quả nếu bỏ qua bước này. Sau đó, đặt cho tôi 1 câu hỏi trắc nghiệm kiểm tra.
```
> **Dùng khi:** Bạn đang mắc kẹt ở câu 2 và 12, cần hiểu sâu về hệ lụy của dữ liệu xấu.

### Prompt 2: Hiểu sâu về Overfitting

```text
Phân tích hiện tượng Overfitting trong Machine Learning bằng một sự kiện có thật hoặc một ví dụ cực kỳ dễ hiểu. Làm thế nào để một kỹ sư phát hiện ra mô hình đang bị Overfitting sớm nhất có thể? Cuối cùng, hãy đưa ra một tình huống ngắn để tôi tự đoán xem đó là Overfitting hay Underfitting.
```
> **Dùng khi:** Bạn chuẩn bị làm câu 11 và 20, cần phân biệt rõ hiện tượng học vẹt trong Machine Learning.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ mã nguồn và kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 2 môn Machine Learning với chủ đề Quy trình ML & Ứng dụng thực tế.
Hình thức kiểm tra trên lớp sẽ là Thảo luận tình huống kinh doanh & Quiz trắc nghiệm.

[Dán code và output hoặc câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi theo các tiêu chí sau:
- Code ngắn cho kết quả đúng không?
- Pipeline chạy không lỗi không?
- Giải thích khái niệm chính xác không?
- Các bước giải quyết vấn đề có logic không?

Cuối cùng, đặt cho tôi 1 câu hỏi dạng Quiz trắc nghiệm tình huống liên quan đến Overfitting/Underfitting.
```
