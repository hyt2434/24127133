# Báo cáo: So sánh các kỹ thuật và thảo luận

Chương này tổng hợp kết quả của bảy chương phân tích. Mục tiêu là đặt các kỹ thuật **cạnh nhau** để so sánh, rút ra những **bài học chung cho cả hai loại dữ liệu**, nêu rõ **hạn chế**, và đề xuất **pipeline tiền xử lý cuối cùng**. Mọi con số đều lấy từ các notebook. Bản gốc nằm trong `data/processed/*_results.json`.

## 1. Nguyên tắc phương pháp luận

Cả đồ án tuân theo năm nguyên tắc. Đây cũng là tiêu chí để đánh giá một bước tiền xử lý là "tốt":

1. **So sánh có kiểm soát, có đáp án.** Một phương pháp lấp chỉ được đánh giá trên khoảng trống *nhân tạo* có giá trị thật để đối chiếu. Một phép chuẩn hoá chỉ được đánh giá khi mọi yếu tố khác giữ nguyên (ablation).
2. **Kiểm định ý nghĩa, không chỉ so sánh con số.** Diebold–Mariano cho dự báo, McNemar cho phân loại, χ², KS, Kruskal–Wallis và ANOVA cho phân phối. Kèm theo là **kích thước hiệu ứng** ($\eta^2$, $\varepsilon^2$, $D$ của KS, entropy chuẩn hoá) để phân biệt *có ý nghĩa thống kê* với *có ý nghĩa thực tế*.
3. **Chống rò rỉ thông tin.** Mọi tham số (λ của Box–Cox, hồ sơ mùa vụ, $\mu/\sigma$ chuẩn hoá, PCA) được ước lượng **chỉ trên tập train**. Đặc trưng chuỗi thời gian được xây dựng **nhân quả**. Ảnh trùng giữa train và test bị loại.
4. **Kiểm chứng cài đặt.** Phillips–Perron tự cài được đối chiếu với thư viện `arch` (sai khác < 0.1%). SSIM và PSNR được kiểm tra trên các trường hợp đã biết đáp án. Ngưỡng pHash được kiểm tra bằng mắt.
5. **Báo cáo trung thực kết quả âm tính.** Khi một kỹ thuật *không* giúp ích, ta phân tích nguyên nhân thay vì bỏ qua.

## 2. Phần (a) — Chuỗi thời gian: so sánh tổng hợp

### 2.1. Lấp khoảng trống

```{list-table} RMSE (µg/m³) trên 5% khoảng trống nhân tạo — PM2.5, trạm Aotizhongxin
:header-rows: 1
:name: tab-impute

* - Phương pháp
  - A: điểm MCAR
  - B: khối 2–24h
  - Ljung–Box (B)
  - Nhận xét
* - Forward fill
  - 19.76
  - 48.98
  - p ≈ 0
  - Trễ pha, bỏ qua điểm bên phải
* - **Linear**
  - 15.43
  - 38.38
  - p ≈ 0
  - **Tốt nhất trong 4 phương pháp của đề** (đa thức tính cả bậc 2 và 3)
* - Polynomial (d=2)
  - 19.63
  - 42.20
  - p ≈ 0
  - Làm trơn quá mức các biến động nhanh
* - Polynomial (d=3)
  - 19.37
  - 41.73
  - p ≈ 0
  - Như trên
* - Cubic spline
  - 17.60
  - **66.13**
  - p ≈ 0
  - Dao động mạnh trên khoảng trống dài, **nguy hiểm**
* - Trạm lân cận + nội suy phần dư *(mở rộng)*
  - **15.12**
  - **23.09**
  - p ≈ 0 (Q giảm 61%)
  - Giảm RMSE 40% so với Linear ở kịch bản B
```

**Kết luận.** Với khoảng trống ngắn và rải rác, nội suy tuyến tính là đủ, vì ρ(1) = 0.97 nên hai điểm kề nhau đã chứa gần hết thông tin. Với khoảng trống dài, mọi phương pháp chỉ dựa vào *thời gian* đều thất bại, và sai số của chúng *có hệ thống* (Ljung–Box bác bỏ). Chỉ thông tin *không gian* từ trạm lân cận (r = 0.96) mới khôi phục được động lực bên trong khoảng trống. Lựa chọn này quan trọng vì khoảng thiếu thực tế dài nhất kéo dài **343 giờ (17–31/12/2014)**, và 5 đoạn dài từ 24 giờ trở lên chiếm 52% số giờ thiếu. Đây là sự cố thiết bị: cả 6 chất ô nhiễm cùng mất dữ liệu trong khi các biến khí tượng vẫn đủ, và các trạm khác vẫn đo bình thường. Ở mức từng giờ, cơ chế thiếu **không phải MCAR** vì các giờ thiếu dồn thành khối. Tuy nhiên tháng 12 thiếu nhiều (12.4%) chỉ do riêng năm 2014 (các năm khác 0.1–1.2%), nên đây không phải quy luật theo mùa: χ² cho p ≈ 10⁻²⁸¹ nhưng Cramér's V chỉ 0.196, và giảm còn 0.082 khi bỏ đoạn 343 giờ. Cũng không có dấu hiệu MNAR, vì lúc trạm hỏng thì trạm lân cận đo mức ô nhiễm thấp hơn trung bình.

### 2.2. Tính dừng và phép biến đổi

| Chuỗi | ADF | PP | KPSS | ρ(1) | Kết luận |
|---|---|---|---|---|---|
| Gốc (giờ) | bác bỏ | bác bỏ | không bác bỏ | 0.97 | Không có nghiệm đơn vị |
| Box–Cox (λ ≈ 0.16) | bác bỏ | bác bỏ | **bác bỏ** (p ≈ 0.01) | 0.96 | Lộ ra mùa vụ tất định |
| Sai phân bậc 1 | bác bỏ | bác bỏ | không bác bỏ | 0.23 | Dừng |
| **Box–Cox + sai phân bậc 1** | bác bỏ | bác bỏ | không bác bỏ | **0.05** | **Dừng, gần nhiễu trắng** |
| Sai phân bậc 2 | bác bỏ | bác bỏ | không bác bỏ | **−0.33** | **Sai phân quá mức**: phương sai tăng 54% |

Kết quả quan trọng nhất là chuỗi gốc **qua được cả ba kiểm định**, nhưng vẫn **không dừng yếu**:

* phương sai tỉ lệ với mức (tương quan giữa mean và std trượt ≈ 0.85);
* mùa vụ năm rất mạnh.

Kiểm định nghiệm đơn vị không phát hiện được hai đặc điểm này. KPSS chỉ "nhìn thấy" mùa vụ *sau khi* Box–Cox nén các đỉnh cực đoan lại. Bài học: **"qua được kiểm định tính dừng" không có nghĩa là "không cần biến đổi"**. Phải đọc kết quả kiểm định cùng với thống kê trượt và đồ thị.

### 2.3. Phân rã

| Phương pháp (chuỗi giờ, chu kỳ 24h) | RVR | $F_T$ | $F_S$ | Mất điểm ở 2 đầu | Mùa vụ thay đổi theo thời gian |
|---|---|---|---|---|---|
| Cổ điển – cộng | 0.172 | 0.83 | 0.030 | 24 | Không |
| Cổ điển – nhân | 0.171 | 0.78 | 0.039 | 24 | Không |
| STL (thang gốc) | 0.392 | 0.60 | 0.036 | 0 | Có |
| **STL (thang Box–Cox)** | 0.277 | 0.69 | **0.079** | **0** | **Có** |

Nếu chỉ nhìn RVR, phân rã cổ điển có vẻ tốt nhất. Thực ra RVR thấp vì xu hướng (trung bình trượt 24h) quá linh hoạt và **hấp thụ luôn các đợt ô nhiễm**. Chỉ số đúng để đánh giá *chất lượng tách mùa vụ* là $F_S$, và theo chỉ số này STL trên thang Box–Cox tốt nhất. STL còn cho thấy biên độ chu kỳ ngày vào **mùa đông gấp 2.8 lần mùa hè**, điều mà phân rã cổ điển không thể biểu diễn. Với chu kỳ 365 ngày (chỉ có 4 chu kỳ), cấu hình STL mặc định **quá khớp ở hai đầu**: phương sai phần dư năm đầu và năm cuối chỉ ≈ 0.02. Ta phải dùng `seasonal_deg=0`. Bài học: **luôn kiểm tra phần dư của phân rã**.

### 2.4. Phát hiện bất thường

| Phương pháp | Điểm theo ngưỡng kinh điển | PM2.5 trung vị (top 1%) | Loại bất thường phát hiện |
|---|---|---|---|
| Z-score (khử mùa, thang gốc) | 1.77% (kỳ vọng 0.27%) | 427 | Mức cực đoan: các đợt khói bụi mùa đông |
| Isolation Forest (cửa sổ 24h) | 1.00% | 12 | Hình dạng bất thường: cú giảm sập khi có gió lạnh |
| STL residual (3σ MAD) | **12.5%** (đuôi dày, kurtosis ≈ 7) | 10 | Thay đổi đột ngột tương đối |
| 1D Autoencoder | 1.25% | 17 | Thay đổi đột ngột; pha giảm của các đỉnh |

Bốn phương pháp có Jaccard rất thấp (≤ 0.09) nhưng tương quan hạng dương (tới 0.50). Chúng **không mâu thuẫn mà bổ sung cho nhau**, vì mỗi phương pháp định nghĩa "bất thường" theo một cách khác. Yếu tố quyết định là **phép biến đổi**: trên thang Box–Cox (gần log), giảm từ 200 xuống 10 là thay đổi 20 lần, nổi bật hơn tăng từ 200 lên 400. Khi ≥ 3 phương pháp đồng thuận, ta tìm được cả **lỗi cảm biến** (24/06/2014: PM2.5 tăng từ 3 lên 463 trong 1 giờ vào mùa hè) lẫn **sự kiện thật** (01/12/2015, một trong những đợt khói bụi nặng nhất lịch sử Bắc Kinh). Hai loại này phải được xử lý khác nhau: lỗi thì sửa, sự kiện thì giữ lại.

### 2.5. Dự báo: bằng chứng định lượng cho tiền xử lý

| Cấu hình (RMSE test, µg/m³) | $t+1$ | $t+6$ | $t+24$ |
|---|---|---|---|
| Persistence | 19.14 | 55.50 | 90.67 |
| RF chỉ dùng trễ ($p=2$ từ PACF) | 18.62 | 54.12 | 79.25 |
| **RF đầy đủ** (+ thống kê trượt, thời gian, phân rã nhân quả, ngoại sinh) | **17.84** | **48.67** | **73.27** |
| Cải thiện so với persistence | 6.8% | 12.3% | **19.2%** |

Bảng dưới đây ghi lại tác động của từng lựa chọn tiền xử lý lên dự báo $t+1$. Các so sánh được kiểm định bằng Diebold–Mariano.

| Lựa chọn | Tác động lên RMSE $t+1$ | Ý nghĩa |
|---|---|---|
| Đặc trưng đầy đủ so với chỉ dùng trễ | −4.2% | DM = −6.08, p < 10⁻⁴ |
| Mục tiêu Box–Cox so với thang gốc | +1.7% (tệ hơn) | p = 0.025; sai lệch khi biến đổi ngược |
| $p = 24$ so với $p = 2$ (từ PACF) | +0.2% | Không cải thiện; PACF chọn đúng |
| Lấp bằng trạm lân cận so với tuyến tính | ≈ 0 | p = 0.77 |
| Đặc trưng STL **hai phía** (rò rỉ) | **−4.2%** | Cải thiện **giả** |

Hai kết quả cần thảo luận. Thứ nhất, **phương pháp lấp không ảnh hưởng tới dự báo**. Lý do: tập test chỉ chấm trên giờ quan sát thật, và giá trị lấp chỉ chiếm 2.6% dữ liệu. Giá trị của phương pháp trạm lân cận nằm ở việc *tái tạo chuỗi* chính xác hơn (cho EDA, phân rã, thống kê mô tả), không nằm ở dự báo. Thứ hai, **rò rỉ từ STL hai phía** tạo ra mức "cải thiện" lớn bằng toàn bộ đóng góp của các nhóm đặc trưng thật cộng lại. Nếu không kiểm soát, ta đã báo cáo một kết quả không thể tái tạo khi triển khai thực tế.

### 2.6. Granger causality

Sau khi lấy Δlog/Δ (cả 10 chuỗi đều dừng theo ADF và KPSS), dùng VAR với $L = 9$ (AIC) và hiệu chỉnh Bonferroni ($\alpha = 5.6\cdot10^{-4}$):

* Granger **từng cặp** cho **39 cạnh**.
* Granger **có điều kiện** chỉ còn **18 cạnh**. Phần lớn các cạnh từng cặp là giả, do các chất ô nhiễm có chung nguyên nhân khí tượng.
* Các quan hệ còn lại có ý nghĩa vật lý:
  - **tốc độ gió → mọi chất ô nhiễm**;
  - **áp suất → PM2.5, NO2, CO**;
  - **nhiệt độ và điểm sương → SO2** (do sưởi bằng than).
* PM2.5 **không** Granger-gây ra biến khí tượng nào khi đã có điều kiện.

Cần nhớ rằng Granger chỉ đo *tính dự báo được*, không đo nhân quả thực. Cạnh O3 → TEMP gần như chắc chắn phản ánh biến ẩn là bức xạ mặt trời.

## 3. Phần (b) — Ảnh số: so sánh tổng hợp

### 3.1. Phân tích dữ liệu

| Vấn đề | Kết quả | Xử lý |
|---|---|---|
| Mất cân bằng | max/min = 1.15 (train), 1.27 (test), dưới ngưỡng 3; χ² vẫn có ý nghĩa nhưng entropy chuẩn hoá = 0.999 | Không cân bằng lại; báo cáo F1-macro |
| Trùng lặp (pHash, Hamming ≤ 6) | 0.68% ảnh dư thừa; **29 nhóm rò rỉ train–test**; **15 cặp trùng nhưng khác nhãn** (glacier–mountain, buildings–street) | Loại 131 ảnh |
| Độ sáng / tương phản | Khác biệt lớn giữa lớp: $\varepsilon^2$ = 0.26 (sáng: glacier 132, forest 85) và 0.14 (tương phản) | Tránh chuẩn hoá theo từng ảnh với LR |
| Phân phối pixel | Đa đỉnh, không chuẩn; forest và glacier khác biệt nhất (Jensen–Shannon 0.19, 0.13) | Dùng kiểm định phi tham số; giữ thông tin màu |

### 3.2. Các kỹ thuật tiền xử lý: chỉ số nội tại và hiệu quả phân loại

| Kỹ thuật | Chỉ số nội tại (chương 6) | Hiệu quả phân loại (chương 7) | Có nhất quán không? |
|---|---|---|---|
| Resize 128 → 64 → 32 | SSIM 0.88 → 0.65 → 0.46 | F1 (LR) gần như không đổi: 0.540 (32), 0.537 (64), 0.535 (96) | **Không.** SSIM đo chi tiết tần số cao, nhưng PCA và bộ phân loại tuyến tính không dùng tới |
| Nội suy NEAREST so với AREA | SSIM thấp hơn 0.20 (răng cưa) | −0.4 điểm F1, không có ý nghĩa | Một phần: EVR của PCA-100 giảm (0.90 → 0.76), nhưng độ chính xác không đổi |
| Gray so với RGB | EVR$_{50}$ của Gray **cao hơn** (0.799 so với 0.795); Fisher thấp hơn 30% | **−12.7 điểm F1** (p ≈ 0) | **EVR sai hướng; Fisher đúng hướng** |
| LAB | EVR 0.782; Fisher 0.157 | Tốt nhất, đặc biệt k-NN (+8.8 điểm F1) | Không thể dự đoán từ EVR hay Fisher; lý do là LAB đồng đều về cảm nhận nên khoảng cách Euclid có ý nghĩa |
| Chuẩn hoá affine toàn cục | KS tầng 2: hình dạng giữ nguyên (p = 0.74) | k-NN cho kết quả **giống hệt nhau**; LR chỉ khác số vòng lặp | **Có**, đúng lý thuyết bất biến |
| Z theo từng ảnh | Đổi hình dạng (p = 0.0495); xoá 82% khác biệt độ sáng giữa lớp | LR −1.9 (p = 0.008); **k-NN +7.2** (p ≈ 0) | Phụ thuộc bộ phân loại |
| Augmentation | Không lệch phân phối; lật ngang tạo mẫu "mới" nhất | Không có ý nghĩa (≤ 2 điểm) | Mô hình tuyến tính và k-NN không học được bất biến |

Bài học trung tâm của phần (b): **các chỉ số nội tại (SSIM, EVR) không thay thế được đánh giá trên tác vụ cuối**.

* EVR cao nhất thuộc về Gray, nhưng Gray lại là lựa chọn tệ nhất cho phân loại.
* SSIM giảm mạnh khi thu nhỏ ảnh, nhưng độ chính xác không đổi.

Một chỉ số tiền xử lý chỉ có ý nghĩa khi nó đo đúng loại thông tin mà mô hình phía sau sử dụng.

### 3.3. PCA, phát hiện biên và pipeline cuối cùng

* **PCA** (13 911 ảnh, 32×32×3): giữ 90% / 95% / 99% phương sai cần 109 / 280 / 847 thành phần. Các thành phần đầu mã hoá **bố cục và màu toàn cục** (độ sáng, gradient trời–đất, đường chân trời). F1 bão hoà ở ≈ 100 thành phần. Chỉ **forest** tách rõ trên t-SNE (silhouette 0.33).
* **Mật độ biên:** ANOVA có $\eta^2$ = 0.40–0.44, và kết luận bền với Welch và Kruskal dù Levene bác bỏ giả định phương sai đồng nhất. Tukey chia các lớp thành 3 nhóm kết cấu. Chỉ 6 con số mật độ biên đã cho F1 = 0.50.
* **Pipeline cuối cùng** gồm LAB PCA-100, histogram màu LAB và mật độ biên. Kết quả là **LR 66.4%, tăng 12.4 điểm so với baseline** (McNemar χ² = 181.5, p ≈ 0). Phần lớn mức cải thiện đến từ **đặc trưng thống kê bất biến** (32 chiều cho 62.1%), không đến từ biến đổi cấp pixel.

### 3.4. Một chuỗi bằng chứng xuyên suốt

Ba phân tích độc lập cùng chỉ về một kết luận:

1. **pHash** (chương 5) tìm ra ảnh trùng nhưng khác nhãn, tập trung ở **glacier–mountain** và **buildings–street**.
2. **Tukey HSD trên mật độ biên** (chương 7) cho thấy *buildings–street* và *mountain–sea* **không khác nhau** về kết cấu.
3. **Ma trận nhầm lẫn** của pipeline cuối cùng có bốn cặp nhầm lẫn nhiều nhất là **buildings–street (154)**, **glacier–mountain (133)**, mountain–sea (132) và glacier–sea (127).

Kết luận chung: các lớp này **chồng lấn về ngữ nghĩa** (sông băng nằm giữa núi, phố luôn có nhà). Đó là giới hạn của **dữ liệu**, và một phần sai số không thể loại bỏ chỉ bằng tiền xử lý hay mô hình tốt hơn.

## 4. Bài học chung cho cả hai loại dữ liệu

**(1) Ý nghĩa thống kê không phải là ý nghĩa thực tế.** Khi $n$ lớn, p-value gần như luôn nhỏ:

* mất cân bằng lớp 1.15 lần vẫn cho χ² có ý nghĩa;
* χ² giữa trạng thái thiếu và tháng cho p ≈ 10⁻²⁸¹, nhưng Cramér's V chỉ 0.196 và con số này đến gần hết từ một sự cố;
* hiệu ứng cuối tuần lên PM2.5 (61 so với 58 µg/m³) vẫn có p < 10⁻⁴;
* với 35 000 điểm, PACF có hàng chục trễ "có ý nghĩa".

Đồ án vì vậy luôn kèm **kích thước hiệu ứng**, và dùng **ngưỡng thực tế** khi cần, ví dụ |PACF| > 0.05 khi chọn $p$. Ở chiều ngược lại, chọn **độ phân giải phù hợp** cũng là một bước tiền xử lý. Granger trên chuỗi *ngày* phân biệt được quan hệ mạnh và yếu, còn trên chuỗi *giờ* thì mọi kiểm định đều có ý nghĩa.

**(2) Chỉ số đánh giá phải khớp với mục đích sử dụng.** Ví dụ:

* RVR thấp nhưng tách mùa vụ kém (phân rã cổ điển);
* EVR cao nhưng mất thông tin phân loại (Gray);
* SSIM giảm mạnh nhưng không ảnh hưởng tới phân loại;
* RMSE lấp tốt hơn 40% nhưng không đổi kết quả dự báo.

Mỗi bước tiền xử lý cần được đánh giá **bằng chỉ số của tác vụ mà nó phục vụ**.

**(3) Rò rỉ thông tin là rủi ro lớn nhất, và thường không thấy được.** Đồ án gặp ba dạng rò rỉ:

* **rò rỉ thời gian:** STL hai phía làm RMSE giảm 4.2% một cách giả tạo;
* **rò rỉ dữ liệu:** ảnh trùng giữa train và test thổi phồng k-NN thêm 9.7 điểm trên nhóm ảnh bị trùng;
* **rò rỉ tham số:** λ của Box–Cox, $\mu/\sigma$ chuẩn hoá và PCA, nếu được ước lượng trên toàn bộ dữ liệu.

Cả ba đều làm kết quả *đẹp hơn*, vì vậy càng khó phát hiện nếu không chủ động kiểm soát.

**(4) Phép biến đổi định nghĩa lại bài toán.** Có ba ví dụ trong đồ án:

* Box–Cox biến "bất thường" từ *mức cực đoan* thành *thay đổi tương đối*;
* chuẩn hoá theo từng ảnh xoá tín hiệu độ sáng;
* dự báo trên thang Box–Cox rồi biến đổi ngược cho ra *trung vị* thay vì *trung bình* (sai lệch khi biến đổi ngược).

Phép biến đổi không trung tính: nó quyết định mô hình "thấy" được gì.

**(5) Tiền xử lý phải phù hợp với mô hình phía sau.** Ví dụ:

* k-NN bất biến với chuẩn hoá affine toàn cục, nhưng rất nhạy với không gian màu và với việc chuẩn hoá từng thành phần chính (whitening);
* Z theo từng ảnh hại LR nhưng giúp k-NN;
* augmentation vô hiệu với mô hình tuyến tính.

Không tồn tại một pipeline "tốt nhất" tách rời khỏi mô hình.

**(6) Kiến thức miền là không thể thay thế.** Kiến thức miền đã giúp đồ án:

* giải thích mùa vụ (sưởi than, lớp biên khí quyển);
* xây dựng đặc trưng sự kiện có hiệu ứng lớn (kiểm soát khí thải APEC/Duyệt binh: −72%; giao thừa: ×2.6);
* phân biệt lỗi cảm biến với sự kiện thật trong phát hiện bất thường;
* nhận ra rằng nhầm lẫn giữa các lớp ảnh bắt nguồn từ ngữ nghĩa của nhãn.

## 5. Hạn chế và hướng phát triển

| Hạn chế | Ảnh hưởng | Hướng khắc phục |
|---|---|---|
| Chỉ dùng một trạm làm chuỗi mục tiêu | Kết luận chưa được kiểm chứng trên các trạm khác | Lặp lại pipeline cho 12 trạm; dùng mô hình không gian–thời gian |
| Khoảng trống nhân tạo là MCAR, trong khi khoảng thiếu thật dồn thành các khối dài do sự cố thiết bị | Sai số lấp thực tế có thể lớn hơn ước lượng | Mô phỏng khoảng trống theo đúng phân phối độ dài của các khối thiếu thật |
| Bất thường không có nhãn thật | Không tính được precision/recall | Đối chiếu nhật ký sự kiện, PM10 và các trạm lân cận để gán nhãn một phần |
| Granger tuyến tính, độ phân giải ngày | Bỏ sót tác động phi tuyến và tác động trong ngày | Granger phi tuyến, transfer entropy, hoặc VAR theo giờ có mùa vụ |
| Ablation ảnh dùng mẫu con 6 000 ảnh và bộ phân loại đơn giản | Kết luận về augmentation và resize *chỉ đúng với mô hình tuyến tính và k-NN* | Lặp lại với CNN nhỏ, nơi augmentation và độ phân giải được kỳ vọng có tác dụng |
| Ngưỡng pHash ưu tiên độ chính xác | Bỏ sót một số ảnh chụp liên tiếp ($d=8$) | Kết hợp pHash với đặc trưng sâu (embedding) để phát hiện ảnh gần trùng |

## 6. Pipeline tiền xử lý đề xuất

**Chuỗi thời gian (PM2.5 theo giờ):**
1. Lấp khoảng trống bằng **trạm lân cận và nội suy phần dư**. Nếu không có dữ liệu không gian, dùng **nội suy tuyến tính**. Tránh dùng spline với khoảng trống dài.
2. Biến đổi **Box–Cox**, với λ ước lượng trên train, để ổn định phương sai.
3. Phân rã **STL** (chu kỳ 24h, `robust=True`). Với chu kỳ dài nhưng ít chu kỳ, dùng `seasonal_deg=0`.
4. Phát hiện bất thường bằng **đồng thuận nhiều phương pháp**, sau đó dùng kiến thức miền để sửa lỗi đo và giữ lại sự kiện thật.
5. Xây dựng đặc trưng **nhân quả**: các trễ (chọn bằng PACF), thống kê trượt chỉ dùng quá khứ, sin/cos, cờ sự kiện, mùa vụ dự kiến từ train, và khí tượng trễ 1 bước.
6. Với mô hình đòi hỏi tính dừng (VAR, Granger): dùng **Box–Cox (hoặc log) + sai phân bậc 1**, không dùng sai phân bậc 2.

**Ảnh (bộ phân loại cổ điển):**
1. **Khử trùng lặp** bằng pHash: loại nhóm có nhãn mâu thuẫn, loại bản trùng trong train, giữ một đại diện cho mỗi nhóm.
2. Resize bằng **INTER_AREA**. Với PCA và bộ phân loại tuyến tính, 32–64 px là đủ.
3. Dùng **không gian LAB**; không chuyển sang ảnh xám.
4. Chuẩn hoá **theo kênh**, tham số ước lượng trên train. Chỉ dùng chuẩn hoá theo từng ảnh khi bộ phân loại dựa trên khoảng cách.
5. Ghép **đặc trưng thống kê bất biến** (histogram màu, mật độ biên, độ sáng/tương phản) với PCA của pixel.
6. Chỉ dùng augmentation khi mô hình có khả năng học bất biến (CNN).

## 7. Kết luận

Tiền xử lý không phải một chuỗi thao tác cố định, mà là một tập **các quyết định cần được kiểm chứng**. Đồ án cho thấy:

* những kỹ thuật "hiển nhiên đúng" có thể không giúp ích: augmentation và tăng độ phân giải với mô hình tuyến tính, phương pháp lấp tốt hơn với bài toán dự báo $t+1$;
* những chỉ số "hiển nhiên hợp lý" có thể dẫn sai hướng: EVR với ảnh xám, RVR với phân rã cổ điển;
* đóng góp lớn nhất thường đến từ việc **hiểu dữ liệu**, không đến từ một thuật toán phức tạp. Ví dụ là cơ chế thiếu theo mùa, thông tin không gian của các trạm lân cận, rò rỉ thời gian, ảnh trùng khác nhãn, và tín hiệu màu và kết cấu.

Các con số chính của đồ án:

* dự báo PM2.5 tốt hơn persistence **6.8% đến 19.2%** tuỳ tầm dự báo;
* phân loại ảnh tăng **+12.4 điểm** so với baseline.

Mỗi con số đều đi kèm kiểm định ý nghĩa thống kê, và được giải thích bằng cơ chế của dữ liệu.
