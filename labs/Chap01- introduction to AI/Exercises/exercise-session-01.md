# BÀI TẬP BUỔI 01
## Chủ đề: Nền tảng AI & ML

> **🎯 Hình thức kiểm tra trên lớp buổi này:** Vấn đáp cá nhân.
> Bài tập này được thiết kế để luyện tập đúng trọng tâm kiểm tra.

### Mục tiêu học thuật
- CLO1: Trình bày và phân biệt các khái niệm nền tảng của AI, ML, DL.

### Dataset sử dụng trong buổi này
| Tên dataset | Cách tải | Mục đích |
|---|---|---|
| Iris | `from sklearn.datasets import load_iris` | Minh họa bài toán phân loại cơ bản |

### Thiết lập môi trường
```python
# Cài đặt nếu chưa có
# pip install scikit-learn pandas matplotlib seaborn

import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_iris
```

### Cấu trúc thư mục làm việc
```
[Project root]/
├── data/         ← Đặt file CSV tải về tại đây
├── notebooks/    ← Chạy Jupyter Notebook tại đây
└── output/       ← Lưu biểu đồ và model tại đây
```

---

#### PHẦN 1: THIẾT LẬP & KHÁI NIỆM NỀN TẢNG

1. *(R/U)* Giải thích bằng lời của bạn: Trí tuệ nhân tạo (AI) khác với Lập trình truyền thống ở điểm cốt lõi nào?
2. *(R/U)* Phân biệt Machine Learning (ML) và Deep Learning (DL). Tại sao DL lại cần nhiều dữ liệu hơn ML?
3. *(R/U)* Nêu 2 ví dụ thực tế về Học có giám sát (Supervised Learning) trong ngành bán lẻ.
4. *(R/U)* Nêu 2 ví dụ thực tế về Học không giám sát (Unsupervised Learning) trong ngành ngân hàng.

---

#### PHẦN 2: THỰC HÀNH KỸ THUẬT CODE (MINH HỌA)

5. *(Ap)* Sử dụng Python và thư viện Sklearn, tải dataset Iris bằng lệnh `load_iris(return_X_y=True)`. In ra 5 dòng đầu tiên của ma trận X.
6. *(Ap)* Dựa vào kết quả ở câu 5, dataset này có bao nhiêu đặc trưng (features)?
7. *(Ap)* In ra các giá trị duy nhất trong mảng nhãn `y` của dataset Iris.
8. *(Ap)* Viết một đoạn code ngắn bằng Python (không cần dùng Sklearn) định nghĩa một hàm `is_spam(email_text)` sử dụng các luật if-else (không phải ML).

---

#### PHẦN 3: PHÂN TÍCH, DIỄN GIẢI & PHẢN BIỆN

9. *(An/Ev)* Cho một hệ thống tư vấn phim như Netflix. Hệ thống này có thể sử dụng cả Học có giám sát và Học không giám sát không? Phân tích một kịch bản sử dụng cả hai.
10. *(An/Ev)* Bạn được giao nhiệm vụ dự đoán giá nhà dựa trên lịch sử giao dịch. Đây là bài toán Classification hay Regression? Vì sao?
11. *(An/Ev)* Một sinh viên lập luận rằng: "Data Mining và Machine Learning là một, chỉ khác tên gọi". Bạn đồng ý hay phản đối? Trình bày lý do.
12. *(An/Ev)* Trong ví dụ phân loại chó và mèo, nếu hình ảnh đầu vào rất mờ, mô hình ML sẽ dựa vào đâu để dự đoán? Điều này phản ánh hạn chế gì của ML?
13. *(An/Ev)* Tại sao Google Dịch (Google Translate) ban đầu dùng mô hình thống kê (Statistical) nhưng sau đó chuyển sang Deep Learning? Lập luận dựa trên sự phức tạp của ngôn ngữ.
14. *(An/Ev)* Phân biệt giữa "Dữ liệu" (Data) và "Đặc trưng" (Feature) trong bối cảnh huấn luyện mô hình dự đoán khả năng khách hàng trả nợ.
15. *(An/Ev)* Một hệ thống phát hiện gian lận thẻ tín dụng đánh dấu một giao dịch hợp lệ là gian lận. Đây là lỗi loại gì (False Positive hay False Negative) và hệ quả kinh doanh của nó là gì?
16. *(An/Ev)* Ngược lại với câu 15, nếu hệ thống bỏ qua một giao dịch gian lận thực sự, hệ quả kinh doanh nào sẽ tồi tệ hơn? Phản biện.
17. *(An/Ev)* Giả sử bạn không có nhãn (không biết giao dịch nào là gian lận). Bạn dùng Học không giám sát. Rủi ro lớn nhất của phương pháp này khi áp dụng vào thực tế là gì?
18. *(An/Ev)* Đoạn code sau thuộc về Lập trình truyền thống hay Machine Learning? Giải thích.
```python
def predict_salary(years_experience):
    return 1000 + 500 * years_experience
```
19. *(An/Ev)* Cùng với câu 18, làm thế nào để chuyển đổi hàm `predict_salary` thành một mô hình Machine Learning?
20. *(An/Ev)* Tổng kết lại, nếu một quy trình nghiệp vụ có 10 quy tắc rõ ràng, bạn sẽ chọn Lập trình truyền thống hay Machine Learning để tự động hóa nó? Tại sao?

---

### Prompt 1: Nắm bắt ranh giới khái niệm

```text
Hãy phân tích rõ sự khác nhau giữa Data Mining và Machine Learning trong ngữ cảnh phân tích dữ liệu khách hàng CRM. Đưa ra một ví dụ cụ thể về một bài toán CRM mà cả hai phương pháp đều có thể giải quyết nhưng cách tiếp cận khác nhau. Cuối cùng, hãy đặt cho tôi 1 câu hỏi kiểm tra mức độ hiểu.
```
> **Dùng khi:** Bạn đang phân vân ở câu số 11 và muốn làm rõ ranh giới thuật ngữ trước khi trả lời.

### Prompt 2: Lỗi tư duy trong phân loại vấn đề

```text
Khi phân loại các bài toán thành Supervised và Unsupervised Learning, sinh viên thường mắc phải 3 lỗi tư duy phổ biến nhất là gì? Trình bày rõ ràng và đưa ra 1 tình huống bẫy liên quan đến bài toán phân khúc thị trường để tôi tự đoán xem nó thuộc loại nào.
```
> **Dùng khi:** Bạn muốn kiểm tra lại kiến thức trước khi bước vào câu 9 và các câu phân tích tình huống phức tạp.

---

### Hướng dẫn tự chấm điểm (dùng AI)

Copy toàn bộ code và kết quả của bạn, paste vào AI với prompt sau:

```text
Tôi vừa hoàn thành bài tập buổi 1 môn Machine Learning với chủ đề Nền tảng AI & ML.
Hình thức kiểm tra trên lớp sẽ là Vấn đáp cá nhân.

[Dán code và output hoặc câu trả lời tự luận của bạn vào đây]

Hãy đánh giá bài làm của tôi theo các tiêu chí sau:
- Giải thích output chính xác không?
- Phản biện giả định có căn cứ không?
- Kết nối được với ứng dụng thực tế không?

Cuối cùng, đặt cho tôi 1 câu hỏi mà bạn cho rằng giảng viên sẽ hỏi vấn đáp nếu nhìn vào bài làm này.
```
