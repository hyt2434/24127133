# Tiền xử lý dữ liệu: Chuỗi thời gian & Ảnh số

**Đồ án cá nhân — Khai thác dữ liệu và ứng dụng**

Sinh viên: **Hoàng Yến Trang** · MSSV: **24127133**

---

Book này trình bày một quy trình tiền xử lý dữ liệu **có kiểm chứng định lượng** cho hai loại dữ liệu:

* **chuỗi thời gian:** chất lượng không khí Bắc Kinh theo giờ;
* **ảnh số:** Intel Image Classification, gồm 6 lớp cảnh tự nhiên.

Mục tiêu không dừng ở việc "làm sạch" dữ liệu. Mỗi kỹ thuật đều được **giải thích bằng lý thuyết**, **đo lường bằng thống kê** và **so sánh có kiểm soát** với các phương án khác, để trả lời câu hỏi: *bước tiền xử lý này thực sự đóng góp bao nhiêu, và vì sao?*

## Dữ liệu

| | Phần (a) — Chuỗi thời gian | Phần (b) — Ảnh số |
|---|---|---|
| Bộ dữ liệu | [Beijing Multi-Site Air-Quality](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) (UCI #501) | [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) (Kaggle) |
| Quy mô | 12 trạm × 35 064 giờ (03/2013 – 02/2017); dùng trạm Aotizhongxin, mục tiêu PM2.5 | 17 034 ảnh RGB 150×150, gồm 14 034 ảnh train và 3 000 ảnh test |
| Biến / lớp | 6 chất ô nhiễm và 6 biến khí tượng | buildings, forest, glacier, mountain, sea, street |

## Cấu trúc book

**Phần (a) — Chuỗi thời gian**
1. {doc}`01_ts_eda`: xu hướng, mùa vụ, nhiễu; ACF/PACF; thống kê trượt.
2. {doc}`02_ts_gaps_stationarity`: lấp khoảng trống (4 phương pháp của đề, trong đó đa thức gồm bậc 2 và 3, kèm một phương pháp mở rộng dùng trạm lân cận); kiểm định ADF, KPSS, Phillips–Perron; log, Box–Cox, sai phân.
3. {doc}`03_ts_decomposition_features_anomaly`: phân rã cộng, nhân và STL; đặc trưng chu kỳ, ngày lễ, cửa sổ trượt; phát hiện bất thường bằng 4 phương pháp.
4. {doc}`04_ts_forecasting_granger`: ma trận đặc trưng nhân quả; Random Forest dự báo $t+1$ kèm ablation; Granger causality.

**Phần (b) — Ảnh số**

5. {doc}`05_image_eda`: phân phối pixel, mất cân bằng lớp, ảnh trùng lặp (pHash), độ sáng và tương phản.
6. {doc}`06_image_preprocessing`: resize kèm SSIM/PSNR, không gian màu kèm PCA, chuẩn hoá kèm kiểm định KS, augmentation kèm t-SNE.
7. {doc}`07_image_ablation_pca_edges`: ablation study, PCA và t-SNE, phát hiện biên kèm ANOVA, pipeline cuối cùng.

**Báo cáo**
* {doc}`report`: so sánh tổng hợp, thảo luận và kết luận.
* {doc}`references`: tài liệu tham khảo.

## Cách đọc

Mỗi kỹ thuật được trình bày theo ba bước:
1. **ô markdown lý thuyết**, có công thức;
2. **ô code** cài đặt, có chú thích;
3. **ô markdown "Nhận xét"** phân tích kết quả.

Mọi con số đều được in ra trong notebook, lưu trong biến `results`, và ghi vào `data/processed/<chương>_results.json` để có thể kiểm tra lại. Cuối mỗi chương có bảng **Tóm tắt**. Chương {doc}`report` tổng hợp và đối chiếu các kết luận của cả hai phần.

## Tái lập kết quả

Xem `README.md` của repository để biết cách cài đặt môi trường (`requirements.txt` ghi phiên bản cố định), cách chạy lại notebook và cách build book. Dữ liệu được tải tự động trong notebook. Mọi phép ngẫu nhiên dùng `SEED = 42`.
