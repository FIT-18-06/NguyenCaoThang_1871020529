# FIT4112: Thực hành Phân lớp (LAB03) và Phân cụm (LAB04)

Repository này chứa phần bài làm hoàn chỉnh cho hai bài LAB của học phần FIT4112, gồm mã nguồn, notebook, dữ liệu, biểu đồ và các bảng kết quả.

## Nội dung từng bài

| Thư mục | Chủ đề | Nội dung chính |
|---|---|---|
| `LAB03/` | Classification (phân lớp) | Decision Tree, Entropy, Gini, Information Gain, KNN, Gaussian Naive Bayes, đánh giá mô hình |
| `LAB04/` | Clustering (phân cụm) | K-Means tự cài đặt, K-Means với scikit-learn, RFM, Elbow, Silhouette, so sánh với Ward |

## Cách chạy kiểm thử

Cần có Python 3.10 trở lên. Mỗi LAB có file `requirements.txt` riêng để cài thư viện.

**LAB03**

```bash
cd LAB03
pip install -r requirements.txt
python -m pytest -q
```

**LAB04**

```bash
cd LAB04
pip install -r requirements.txt
python -m pytest -q
```

## Sử dụng notebook

Các notebook nằm trong `LAB03/notebooks/` và `LAB04/notebooks/`, có thể mở bằng Jupyter hoặc Google Colab. Tất cả đã được chạy sẵn và giữ lại output. Phần mã nguồn chính thức được đặt trong thư mục `src/`.

## Tóm tắt kết quả

| Bài | Kiểm thử công khai | Kết quả nổi bật |
|---|---|---|
| LAB03 | Đạt 8/8 | KNN đạt F1 = 0,7573 (validation) và 0,7423 (test) trên dữ liệu Smart Retail giả lập |
| LAB04 | Đạt 7/7 | K-Means trên RFM chọn K = 2, ứng với Silhouette cao nhất là 0,4811 |

## Lưu ý

- Dữ liệu sử dụng là dữ liệu Smart Retail **giả lập** đi kèm bộ tài liệu thực hành, không phải thông tin của khách hàng thật.
- File `submission.json` chưa được đánh dấu là đã nộp, do trạng thái GitHub chỉ được xác nhận khi repository đã được tạo và push thành công.
