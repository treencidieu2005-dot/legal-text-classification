# Ứng dụng Học máy vào Phân loại Văn bản Pháp lý Đa lớp

## 1. Tổng quan bài toán & Dữ liệu
* **Bài toán:** Phân loại văn bản pháp lý đa lớp một nhãn (*multi-class classification*) theo cột `case_outcome` gồm **10 lớp**: *cited*, *referred to*, *applied*, *followed*, *considered*, *discussed*, *distinguished*, *affirmed*, *related*, *approved*.
* **Tập dữ liệu:** `legal_text_classification.csv` (24.985 bản ghi gốc; sau làm sạch và lọc trùng còn **17.920 mẫu sạch**, chia theo tỷ lệ **90% huấn luyện / 10% kiểm tra** có phân tầng với `random_state=42`). Xem chi tiết tại `Dữ liệu.md`.

## 2. Thành phần hiện có trong kho lưu trữ
* `Code.ipynb`: Notebook huấn luyện, đánh giá và so sánh các mô hình thực nghiệm trên Google Colab.
* `Dữ liệu.md`: Thông tin về tập dữ liệu thực nghiệm, nguồn tải và quy trình xử lý dữ liệu.
* `tfidf_vectorizer.joblib` & `bilstm_tokenizer.joblib`: Bộ biến đổi đặc trưng TF-IDF và bộ mã hóa chuỗi từ vựng cho mô hình BiLSTM.
* `model_1_multinomial_nb.joblib`, `model_2_linearsvc.joblib`, `model_3_logistic_regression.joblib`: Các mô hình học máy truyền thống đã lưu.
* *Lưu ý về mô hình `BiLSTM + Softmax` (`.keras`):* Do tệp mô hình học sâu có dung lượng lớn vượt quá giới hạn tải trực tiếp qua trình duyệt trên GitHub nên không đính kèm trực tiếp trong kho này; có thể huấn luyện lại trực tiếp trong `Code.ipynb` *(hoặc dán thêm link Google Drive tại đây nếu bạn lưu riêng: [DÁN_LINK_GOOGLE_DRIVE_NEU_CO])*.

## 3. Kết quả thực nghiệm trên tập kiểm thử (1.901 mẫu)
| Mô hình / Kịch bản | Accuracy | Macro-F1 | Weighted-F1 |
| :--- | :---: | :---: | :---: |
| Multinomial Naïve Bayes | 44.03% | 0.0937 | 0.2824 |
| LinearSVC (No weight) | 43.66% | 0.2733 | 0.4041 |
| LinearSVC (Balanced) | 36.66% | 0.3221 | 0.3824 |
| Logistic Regression (No weight) | 45.87% | 0.1824 | 0.3779 |
| Logistic Regression (Balanced) | 32.82% | 0.3009 | 0.3514 |
| RNN (BiLSTM + Softmax) | 39.19% | 0.2181 | 0.3641 |

## 4. Hướng dẫn chạy lại thực nghiệm
1. Mở tệp `Code.ipynb` bằng **Google Colab** hoặc Jupyter Notebook.
2. Chuẩn bị tệp dữ liệu `legal_text_classification.csv` theo hướng dẫn trong `Dữ liệu.md` và đưa vào môi trường làm việc.
3. Chạy tuần tự các cell để tái lập bước tiền xử lý, trích xuất đặc trưng, huấn luyện các mô hình (bao gồm cả `BiLSTM + Softmax`) và đánh giá kết quả.
