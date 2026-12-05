# Đồ án Tiền xử lý dữ liệu: Chuỗi thời gian & Ảnh số

| | |
|---|---|
| **Sinh viên** | Hoàng Yến Trang |
| **MSSV** | 24127133 |
| **Môn học** | Khai thác dữ liệu và ứng dụng — Đồ án cá nhân: Tiền xử lý dữ liệu |
| **Jupyter Book (GitHub Pages)** | <https://hyt2434.github.io/Preprocessing/> |

Đồ án xây dựng và đánh giá định lượng các quy trình tiền xử lý cho hai loại dữ liệu:

* **Phần (a) – Chuỗi thời gian:** chất lượng không khí Bắc Kinh theo giờ (2013–2017). Nội dung gồm lấp khoảng trống, kiểm định tính dừng (ADF/KPSS/Phillips–Perron), phân rã STL, đặc trưng thời gian, phát hiện bất thường, ma trận đặc trưng cho dự báo bằng Random Forest, và Granger causality.
* **Phần (b) – Ảnh số:** Intel Image Classification (6 lớp cảnh tự nhiên). Nội dung gồm thống kê pixel, mất cân bằng lớp, phát hiện ảnh trùng bằng pHash, resize kèm SSIM/PSNR, không gian màu, chuẩn hoá kèm kiểm định KS, augmentation, ablation study, PCA/t-SNE và phát hiện biên kèm ANOVA.

## Dữ liệu

| Bộ dữ liệu | Nguồn công khai | Quy mô | Dùng trong |
|---|---|---|---|
| Beijing Multi-Site Air-Quality | [UCI ML Repository #501](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) | 12 trạm × 35 064 giờ (01/03/2013 – 28/02/2017), 18 cột | Chương 1–4 |
| Intel Image Classification | [Kaggle: puneet6060/intel-image-classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) | khoảng 17 000 ảnh RGB 150×150, 6 lớp (buildings, forest, glacier, mountain, sea, street) | Chương 5–7 |

Dữ liệu thô **không** có trong repository. Mỗi notebook tự tải dữ liệu ở cell đầu tiên:

* Notebook chuỗi thời gian tải file zip từ UCI vào `data/raw/`.
* Notebook ảnh tải qua `kagglehub` vào bộ nhớ đệm của kagglehub.

Một số kết quả trung gian nhỏ (CSV nén, JSON chứa toàn bộ chỉ số) được lưu trong `data/processed/`.

## Cấu trúc repository

```
├── README.md
├── requirements.txt              # phiên bản cố định của mọi thư viện
├── .github/workflows/deploy.yml  # build Jupyter Book và deploy lên GitHub Pages
├── book/                         # nguồn duy nhất của Jupyter Book
│   ├── myst.yml                  # cấu hình Jupyter Book 2: tiêu đề, mục lục, giao diện
│   ├── index.md                  # trang giới thiệu
│   ├── 01_ts_eda.ipynb                         # (a) EDA: xu hướng, mùa vụ, ACF/PACF, thống kê trượt
│   ├── 02_ts_gaps_stationarity.ipynb           # (a) lấp khoảng trống, ADF/KPSS/PP, biến đổi
│   ├── 03_ts_decomposition_features_anomaly.ipynb  # (a) phân rã, đặc trưng thời gian, bất thường
│   ├── 04_ts_forecasting_granger.ipynb         # (a) ma trận đặc trưng, RF dự báo, Granger
│   ├── 05_image_eda.ipynb                      # (b) thống kê pixel, mất cân bằng, pHash, độ sáng/tương phản
│   ├── 06_image_preprocessing.ipynb            # (b) resize SSIM/PSNR, màu, chuẩn hoá KS, augmentation
│   ├── 07_image_ablation_pca_edges.ipynb       # (b) ablation, PCA/t-SNE, phát hiện biên + ANOVA
│   ├── report.md                 # chương báo cáo: so sánh và thảo luận
│   └── references.md
└── data/
    ├── raw/                      # dữ liệu gốc (tự tải, không commit)
    └── processed/                # kết quả trung gian và file *_results.json
```

## Cài đặt môi trường

Yêu cầu Python 3.12 trở lên (đã kiểm thử với Python 3.14.0).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Chạy notebook

Các notebook được viết để chạy **độc lập** trên máy cá nhân, Google Colab hoặc Kaggle. Khi chạy ngoài repo, notebook tự tạo `data/` trong thư mục hiện hành.

```bash
cd book
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=3600 *.ipynb
```

Hai lưu ý:

* Chương 1–4 nên chạy theo thứ tự. Chương 3 và 4 đọc các file trung gian trong `data/processed/` do chương trước tạo ra. Khi chạy độc lập mà thiếu các file này:
  - chương 3 tự tải dữ liệu gốc và lấp khoảng trống bằng nội suy tuyến tính;
  - chương 4 tự tải các file trung gian từ repository này.
* Chương 5–7 cũng vậy: chương 6–7 dùng `img_meta.csv.gz` (danh sách ảnh đã khử trùng lặp) do chương 5 tạo ra. Nếu thiếu file này, các chương đó dùng toàn bộ ảnh, không khử trùng lặp.
* Mọi kết quả số (p-value, RMSE, SSIM, F1, …) đều được in ra, lưu trong biến `results` của notebook, và ghi vào `data/processed/<notebook>_results.json`.

## Build Jupyter Book

Book dùng Jupyter Book 2 (engine MyST), cần cài thêm Node.js 18 trở lên.

```bash
cd book
jupyter-book start          # xem trước tại http://localhost:3000, tự cập nhật khi sửa file
jupyter-book build --html   # xuất trang tĩnh ra book/_build/html
```

Notebook được commit **kèm output** đã thực thi. Jupyter Book 2 mặc định không chạy lại notebook khi build, nên bước build (kể cả trên GitHub Actions) chỉ render, không chạy lại các tính toán nặng.

Mỗi lần push lên nhánh `main`, workflow `.github/workflows/deploy.yml` tự build và deploy lên GitHub Pages. Cần bật sẵn: *Settings → Pages → Source: GitHub Actions*.

## Tài nguyên ngoài

* Hướng dẫn đồ án: <https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/>
* Dữ liệu: các liên kết trong bảng *Dữ liệu* ở trên.
* Tài liệu tham khảo học thuật: xem chương *Tài liệu tham khảo* trong book.
