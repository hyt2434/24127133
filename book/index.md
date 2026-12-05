# Tiền xử lý dữ liệu: Chuỗi thời gian & Ảnh số

| | |
|---|---|
| **Sinh viên** | Hoàng Yến Trang |
| **MSSV** | 24127133 |
| **Học phần** | Khai thác dữ liệu và ứng dụng (HCMUS), đồ án cá nhân |
| **Đề bài** | [Data Preprocessing Project](https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/) |

## Câu hỏi của đồ án

Tiền xử lý thường được xem là bước "dọn dẹp" trước khi làm việc chính. Đồ án này coi mỗi bước tiền xử lý là một **giả thuyết cần kiểm chứng**: lấp khoảng trống bằng nội suy tuyến tính có thật sự tốt hơn spline không, đổi ảnh sang không gian LAB có giúp bộ phân loại không, hay một đặc trưng phân rã có làm dự báo tốt lên thật hay chỉ nhờ nhìn trộm tương lai. Câu hỏi xuyên suốt là: *bước tiền xử lý này thực sự đóng góp bao nhiêu, và vì sao?*

Để trả lời, mỗi kỹ thuật đều có ba phần: **lý thuyết** giải thích vì sao nó có thể giúp, **con số** đo được trên dữ liệu thật, và **kiểm định thống kê** cho biết khác biệt đó có đáng tin không. Kết quả cuối cùng cho thấy tiền xử lý đóng góp rõ rệt ở cả hai phần. Dự báo PM2.5 của mô hình cuối tốt hơn cách đoán "giờ sau bằng giờ trước" từ 6.8% (1 giờ) đến 19.2% (24 giờ). Phân loại ảnh tăng 12.4 điểm phần trăm độ chính xác so với cấu hình ban đầu.

## Hai bộ dữ liệu

**Phần (a), chuỗi thời gian.** Bộ [Beijing Multi-Site Air-Quality](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) (UCI #501) ghi nồng độ chất ô nhiễm và thời tiết theo giờ tại 12 trạm ở Bắc Kinh, từ 03/2013 đến 02/2017. Đồ án chọn trạm Aotizhongxin (35 064 giờ) và biến PM2.5. Chuỗi có đủ những khó khăn điển hình: giá trị thiếu, cả rải rác lẫn thành khối dài nhiều ngày, mùa vụ chồng nhau theo ngày và theo năm, phương sai tăng theo mức ô nhiễm, và nhiều đợt tăng đột biến.

**Phần (b), ảnh số.** Bộ [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) (Kaggle) gồm 17 034 ảnh phong cảnh 150×150 thuộc 6 lớp: buildings, forest, glacier, mountain, sea, street (14 034 ảnh train, 3 000 ảnh test). Bộ này có ảnh sai kích thước, ảnh trùng lặp giữa train và test, và vài cặp lớp rất dễ nhầm (glacier với mountain, buildings với street).

## Đánh giá một bước tiền xử lý như thế nào

* **Có đáp án để chấm.** Phương pháp lấp được thử trên khoảng trống tạo nhân tạo, nơi biết giá trị thật. Kỹ thuật xử lý ảnh được thử bằng ablation, mỗi lần chỉ đổi đúng một bước.
* **Không chỉ so hai con số.** Dự báo được so bằng kiểm định Diebold–Mariano, phân loại bằng McNemar, phân phối bằng KS, Kruskal–Wallis hoặc ANOVA. Kích thước hiệu ứng ($\eta^2$, $\varepsilon^2$, Cramér's V) được báo cáo kèm theo, vì với hàng chục nghìn điểm dữ liệu thì p-value gần như luôn nhỏ.
* **Không để tương lai lọt vào quá khứ.** Chuỗi thời gian được chia train/test theo thứ tự thời gian và mọi đặc trưng chỉ dùng thông tin quá khứ. Box–Cox, chuẩn hoá và PCA chỉ học trên train. Ảnh trùng giữa train và test được tìm bằng pHash và loại bỏ.
* **Tự cài thì phải đối chiếu.** Phillips–Perron, SSIM, PSNR và pHash được tự viết, rồi so với thư viện hoặc với trường hợp biết trước kết quả.
* **Kết quả âm tính cũng là kết quả.** Augmentation không giúp được hồi quy logistic hay k-NN, và cách lấp khoảng trống không làm đổi kết quả dự báo. Book giải thích vì sao thay vì bỏ qua.

## Đọc book theo thứ tự nào

Các chương nên đọc theo thứ tự, vì chương sau dùng kết luận của chương trước.

| Chương | Nội dung chính |
|---|---|
| [](01_ts_eda.ipynb) | Xu hướng, mùa vụ, nhiễu, ACF/PACF, thống kê trượt |
| [](02_ts_gaps_stationarity.ipynb) | Cơ chế thiếu, 4 phương pháp lấp của đề và một phương pháp dùng trạm lân cận, ADF/KPSS/Phillips–Perron, log, Box–Cox, sai phân |
| [](03_ts_decomposition_features_anomaly.ipynb) | Phân rã cộng, nhân, STL, đặc trưng chu kỳ và ngày lễ, 4 cách phát hiện bất thường |
| [](04_ts_forecasting_granger.ipynb) | Đặc trưng nhân quả, Random Forest nhiều tầm dự báo, ablation, Granger |
| [](05_image_eda.ipynb) | Phân phối pixel, cân bằng lớp, ảnh trùng lặp, độ sáng và tương phản |
| [](06_image_preprocessing.ipynb) | Resize (SSIM/PSNR), không gian màu, chuẩn hoá (KS), augmentation (t-SNE) |
| [](07_image_ablation_pca_edges.ipynb) | Ablation, PCA, phát hiện biên (ANOVA), pipeline cuối |
| [](report.md) | Đặt kết quả hai phần cạnh nhau, bài học chung, hạn chế |
| [](references.md) | Bài báo và tài liệu đã dùng |

Trong mỗi notebook, ô đầu tiên liệt kê các yêu cầu của đề mà chương đó giải quyết. Sau mỗi kết quả là một mục **Nhận xét** phân tích con số vừa in ra. Mọi con số đều do code tính, được lưu trong `data/processed/<chương>_results.json` để kiểm tra lại.

## Chạy lại

`README.md` của repository hướng dẫn cài môi trường (`requirements.txt` ghi phiên bản cố định), chạy lại notebook và build book. Dữ liệu được tải tự động khi chạy, mọi phép ngẫu nhiên dùng `SEED = 42`.
