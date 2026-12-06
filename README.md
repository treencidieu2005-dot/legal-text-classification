# Code & Dữ liệu Thực nghiệm — Phân loại Văn bản Pháp lý

Kho lưu trữ phục vụ mục **(iii) Link GitHub** (code & dữ liệu thực nghiệm) cho bài tiểu luận môn **Nhập môn học máy** (GVHD: **TS. Lê Quang Hùng** — `lequanghung@qnu.edu.vn`).

## 1. Code thực nghiệm
* File notebook `.ipynb` trên Google Colab thực hiện tiền xử lý dữ liệu, trích xuất đặc trưng TF-IDF (`max_features=5000`, `ngram_range=(1, 2)`, `stop_words='english'`, `sublinear_tf=True`) và huấn luyện/đánh giá các mô hình.

## 2. Dữ liệu thực nghiệm
* **Tên tệp:** `legal_text_classification.csv` (24.985 bản ghi gốc; 17.920 mẫu sau tiền xử lý/lọc trùng, nhãn `case_outcome`).
* **Link dữ liệu:** [Legal Citation Text Classification trên Kaggle](https://www.kaggle.com/datasets/shivamb/legal-citation-text-classification) *(tệp `.csv` có dung lượng lớn nên được dẫn nguồn trực tiếp từ Kaggle thay vì đẩy thẳng lên GitHub)*.

## 3. Cách chạy lại trên Google Colab
1. Tải tệp `legal_text_classification.csv` từ link Kaggle ở Mục 2 về máy hoặc Google Drive.
2. Mở file `.ipynb` trong repository bằng **Google Colab**, tải `legal_text_classification.csv` lên phiên làm việc Colab và chạy tuần tự các cell.
