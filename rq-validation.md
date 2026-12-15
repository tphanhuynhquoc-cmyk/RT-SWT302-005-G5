# Báo cáo Thẩm định Câu hỏi Nghiên cứu & Khả thi RBL-2 (`team-synthesis/rq-validation.md`)

- **Đề tài:** `SP27-W3-03` — *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Nhóm thực hiện:** `RT-SWT302-005-G5`
- **Thành viên:** Lê Hồng Đăng Khoa (OpenAlex), Nguyễn Phú An (Semantic Scholar), Nguyễn Phước Việt (Google Scholar), Nguyễn Đăng Huy (ACM), Phan Huỳnh Quốc Thái (IEEE).
- **Mục tiêu:** Xác định bài toán phản chứng, chốt paper gần nhất, kiểm định bảng gap và rà soát khả thi (Bảng A & B) trước khi khóa RQ và viết Proposal v1.0.

---

## BƯỚC 1: KIỂM TRA 5 CỔNG EVIDENCE TABLE GỘP (`P1–P5`)

Bảng bằng chứng gộp `Evidence_Table_Merged` (gồm 28 bài báo độc nhất từ 5 cơ sở dữ liệu) đã được rà soát và vượt qua toàn bộ 5 cổng kiểm tra:

| Cổng | Tiêu chí Pass | Giá trị thực tế của nhóm | Kết quả |
| :---: | :--- | :--- | :---: |
| **P1** | > 12 paper included (khi k >= 3) | **28 paper included** độc nhất (sau khi khử 7 bài trùng `EC-D`). | **PASS** |
| **P2** | Cột Tool/LLM: > 90% hàng có dữ liệu | **28/28 hàng (100%)** ghi rõ công cụ/thư viện/luật NLP. | **PASS** |
| **P3** | Cột Kết quả: > 50% hàng có con số | **26/28 hàng (92,8%)** có số liệu định lượng (%, P, R, F1, τ, Q-Req). | **PASS** |
| **P4** | Cột Hạn chế: > 50% hàng có dữ liệu | **28/28 hàng (100%)** trích xuất từ Threats to Validity / Limitations. | **PASS** |
| **P5** | Cột Metric: nêu cụ thể | Báo cáo rõ: `Prevalence (%)`, `Jaccard`, `Cohen's κ`, `Precision`, `Recall`. | **PASS** |

---

## BƯỚC 2: ĐỐI CHIẾU PAPER VỚI RQ — PHẢN CHỨNG & BẢNG CÂN HÀNG

### 2.1. Xác định Paper gần nhất trong 28 paper
- **Paper gần nhất:** **`#8` Ferrari et al. (2018)** — *Detecting requirements defects with NLP patterns: an industrial experience in the railway domain*, Empirical Software Engineering.
- **Lý do chọn làm Paper gần nhất:** Đây là nghiên cứu duy nhất trong toàn bộ 28 bài thực hiện **đối chứng trực tiếp hai bộ từ điển (QuARS vs. SREE)** trên dữ liệu yêu cầu thực tế (1.866 câu đường sắt) và có đo lường tỷ lệ câu bị gắn cờ (`p_R = 5,45%` ở SREE và `6,24%` ở Patterns), đạt 3/4 yếu tố PICO (I, C, O).
- **2–3 Paper mạnh nhất trong 12 tháng gần đây (2024–2026) cùng chủ đề:**
  1. *Pereira & Costa (2026)*: So sánh 4 công cụ (RETA, Tactile, Tiger, ChatGPT) trên 3 tài liệu PURE (`DR01–03`).
  2. *Zakeri-Nasrabadi & Parsa (2024)*: Đánh giá ARTA vs. Smella trên 985 câu từ 6 dự án PURE.
  3. *Veizaga, Shin & Briand (2024)*: Đánh giá Paska phát hiện 9 smells trên 13 SRS tài chính (2.725 câu).
  *(Các paper mới này chỉ đo Precision/Recall trên các công cụ riêng lẻ hoặc tập con rất nhỏ của PURE, không paper nào đo lường và đối chứng tỷ lệ gắn cờ giữa chuẩn ISO 29148 và Berry).*

### 2.2. Bảng cân hàng (So sánh RQ nhóm với Paper gần nhất `#8` Ferrari et al. 2018)
*(Bảng này dùng làm slide đầu tiên khi thuyết trình về Gap)*

| Yếu tố | Paper gần nhất: `#8` Ferrari et al. (2018) | RQ nhóm (`SP27-W3-03`) | Khác ở đâu, căn cứ |
| :---: | :--- | :--- | :--- |
| **P** | 1.866 yêu cầu công nghiệp ngành đường sắt (Alstom, đóng/NDA) | 40 tài liệu SRS đóng băng từ bộ dữ liệu công khai đa miền **PURE** | **Khác P (GAP-D):** `#8` chỉ chạy trên 1 miền hẹp đường sắt dưới NDA (Mục 7). PURE là chuẩn mở, đa miền (y tế, viễn thông, vũ trụ...). |
| **I** | Các mẫu luật NLP dựa trên danh mục 446 từ mơ hồ của QuARS | Quét tự động bằng danh mục từ yếu chuẩn **ISO/IEC/IEEE 29148** | **Khác I (GAP-T):** `#8` dùng từ điển QuARS (Mục 4). RQ nhóm dùng chuẩn quốc tế ISO/IEC/IEEE 29148 (chưa được so sánh với Berry). |
| **C** | 10 danh sách từ điển của công cụ SREE (kiểu Berry) | Danh mục từ mơ hồ kiểu **Berry** (Berry et al., 2003; SREE; Ribeiro 2020) | **Giống C:** Cùng sử dụng trường phái từ mơ hồ kiểu Berry làm mốc đối chứng. |
| **O** | Precision (p_D, p_R), Recall (r_D, r_R), tỷ lệ gắn cờ đơn lẻ | Flagged Prevalence (%), **Jaccard similarity**, **Cohen's κ**, sai biệt nhóm từ | **Khác O (GAP-M):** `#8` không đo độ chồng lấp (Jaccard) hay đồng thuận (κ) giữa 2 từ điển, không kiểm định ghép cặp cấp tài liệu. |

- **Kết luận Nhãn tính mới của đề tài:** Khác paper gần nhất ở 3 yếu tố (P, I, O) có lý do căn cứ học thuật rõ ràng -> **`MỚI (NEW) trong phạm vi tài liệu đã tìm`**.

---

## BƯỚC 3: BẢNG LỌC HẠN CHẾ & GHI NHẬN GAP MẠNH

### 3.1. Câu Gap RQ ban đầu (Ghi trước khi gộp và đếm)
> *"Chưa ai đối chứng trực tiếp danh sách từ yếu chuẩn ISO/IEC/IEEE 29148 (I) so với danh sách từ mơ hồ kiểu Berry (C) để đo tỷ lệ câu bị gắn cờ (prevalence %) và độ chồng lấp Jaccard/kappa (O) trên tập 40 tài liệu đa miền của bộ dữ liệu công khai PURE (P)."* — **Thuộc loại: GAP-C kết hợp GAP-M và GAP-D.**

### 3.2. Bảng tổng hợp hạn chế & kiểm chứng gạch bỏ (Evidence Table 28 bài)

| Hạn chế cụ thể các paper nêu (viết gọn) | Paper nêu | Paper khác đã giải quyết (cột Tin cậy >= Vừa) | Còn lại | Kết luận |
| :--- | :--- | :--- | :---: | :---: |
| **Hạn chế 1 (GAP-C):** Chưa so sánh đối chứng giữa danh mục từ chuẩn ISO 29148 và từ điển kiểu Berry. | `#2` Intana (2024), `#3` Ribeiro (2020), `#4` Kato (2022), `#7` Rosadini (2017), `#12` Ferrari (2017) | Không có (`#8` chỉ so QuARS vs. SREE; `#16` so Haron vs. Berry bằng ML trên tiếng Malay) | **5 paper** | **GAP MẠNH (GAP-C)** |
| **Hạn chế 2 (GAP-M):** Thiếu đo lường mức độ chồng lấp (Jaccard), đồng thuận (κ) giữa các bộ từ điển; đơn vị đo prevalence phân mảnh. | `#1` Ezzini (2021), `#3` Ribeiro (2020), `#6` Šenkýř (2023), `#7` Rosadini (2017), `#8` Ferrari (2018), `#11` Fantechi (2023) | Không có (0/28 bài đo Jaccard hoặc κ giữa 2 bộ lexicon trên cùng tập câu) | **6 paper** | **GAP MẠNH (GAP-M)** |
| **Hạn chế 3 (GAP-D):** Đánh giá trên tập dữ liệu đóng/NDA, đơn miền, hoặc chỉ dùng tập con rất nhỏ của PURE. | `#3` Ribeiro (2020), `#5` Veizaga (2024), `#6` Šenkýř (2023), `#7` Rosadini (2017), `#9` Zakeri (2024), `#10` Pereira (2026) | Không có (`#6` chỉ dùng 18 PURE; `#9` dùng 6 dự án PURE; `#10` dùng 3 tài liệu PURE) | **6 paper** | **GAP MẠNH (GAP-D)** |
| **Hạn chế 4 (GAP-T):** Từ điển mở sinh tỷ lệ False Positives rất cao (Precision thấp), câu bị gắn cờ không đồng nhất với câu mơ hồ thật. | `#4` Kato (2022), `#7` Rosadini (2017), `#8` Ferrari (2018), `#9` Zakeri (2024), `#10` Pereira (2026) | Không có (các công cụ đều thừa nhận phải chấp nhận FP cao để giữ Recall) | **5 paper** | **GAP MẠNH (GAP-T)** |
| **Hạn chế 5:** Dữ liệu nhỏ dưới 200 câu yêu cầu. | `#2` Intana (2024), `#16` Osman (2018), `#23` Zahrin (2024) | Đã giải quyết bởi `#1` (5.156 câu), `#3` (12.054 câu), `#5` (2.725 câu), `#7` (1.866 câu), `#27` (14.242 câu) | **0 paper** | *Đã giải quyết, gạch* |

- **Đối chiếu với câu Gap ban đầu:** Câu gap ban đầu khớp hoàn toàn với **Hạn chế 1 (GAP-C), Hạn chế 2 (GAP-M) và Hạn chế 3 (GAP-D)**. Toàn bộ đều là **GAP MẠNH** (được từ 5–6 bài báo độc lập cùng ghi nhận).

---

## BƯỚC 4: PHÁT BIỂU CÁC GAP MẠNH & CÂU HỎI RQ TƯƠNG ỨNG

### 4.1. GAP MẠNH 1 (GAP-C — Gap chốt của Đề tài)
- **Phát biểu gap (chuẩn 5 điều):** *"Trong 28 paper đã xem xét, 5 paper (Intana et al. 2024, Ribeiro & Berry 2020, Kato & Tsuda 2022, Rosadini et al. 2017, Ferrari et al. 2017) cùng nêu hạn chế là chỉ đánh giá đơn lẻ một danh mục từ vựng mà chưa đối chứng trực tiếp giữa danh sách từ yếu ISO/IEC/IEEE 29148 và danh sách từ mơ hồ kiểu Berry; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm)."*
- **Vì sao gap còn trống:** Do chuẩn ISO 29148 và các nghiên cứu của Berry phát triển ở hai nhánh độc lập (chuẩn kỹ nghệ công nghiệp vs. nghiên cứu thực nghiệm hàn lâm), chưa có nhóm nghiên cứu nào đặt cả 2 bộ quy tắc lên cùng một bộ tiêu chuẩn mở.
- **RQ lập gap:** Main RQ và Sub-RQ1.
- **Câu lợi ích nếu lấp gap:** *"Nhóm muốn biết tỷ lệ câu bị gắn cờ giữa ISO 29148 và Berry khác biệt bao nhiêu % trên 40 tài liệu PURE, để giúp các kỹ sư yêu cầu (requirements engineers) và quản lý chất lượng (QA managers) quyết định nên chọn bộ từ điển nào khi thiết lập quy trình kiểm tra tự động ban đầu; điều hiện nay họ chưa có căn cứ vì các bài trước chỉ thử đơn lẻ từng từ điển. Nếu kết quả cho thấy một từ điển có độ phủ vượt trội thì họ ưu tiên áp dụng từ điển đó; nếu không thấy sự khác biệt có ý nghĩa thống kê thì họ có thể sử dụng linh hoạt bộ từ điển gọn nhẹ hơn để tiết kiệm thời gian soát lỗi."*

### 4.2. GAP MẠNH 2 (GAP-M)
- **Phát biểu gap (chuẩn 5 điều):** *"Trong 28 paper đã xem xét, 6 paper (Ezzini et al. 2021, Ribeiro & Berry 2020, Šenkýř & Kroha 2023, Rosadini et al. 2017, Ferrari et al. 2018, Fantechi et al. 2023) cùng nêu hạn chế là thiếu các chỉ số định lượng mức độ chồng lấp và đồng thuận giữa các bộ từ điển ở cấp độ câu yêu cầu; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm)."*
- **Vì sao gap còn trống:** Các nghiên cứu trước chủ yếu quan tâm đến việc so sánh công cụ tự động với nhãn chuyên gia người (tính Precision/Recall), bỏ qua việc đo lường sự tương đồng nội tại giữa các công cụ/từ điển với nhau.
- **RQ lập gap:** Sub-RQ2 (Đo lường Jaccard similarity, Cohen's κ, và category discrepancy).
- **Câu lợi ích nếu lấp gap:** *"Nhóm muốn biết mức độ trùng lặp Jaccard và Cohen's kappa giữa hai từ điển là bao nhiêu, để giúp các nhà phát triển công cụ kiểm thử yêu cầu hiểu rõ hai từ điển đang cùng bắt một tập câu hay bắt chéo các nhóm lỗi khác nhau; điều hiện nay họ chưa rõ vì chưa có nghiên cứu đo lường tương đồng. Nếu độ trùng lặp thấp thì nhóm kỹ sư sẽ phối hợp cả hai từ điển để tăng độ bao phủ; nếu độ trùng lặp rất cao thì chỉ cần dùng một từ điển đại diện."*

---

## BƯỚC 5: RÀ SOÁT TÍNH KHẢ THI LẦN CUỐI (BẢNG A & BẢNG B)

### Bảng A: RQ có kiểm định được không?

| Tiêu chí | Nội dung cụ thể của nhóm (`SP27-W3-03`) | Đánh giá |
| :--- | :--- | :---: |
| **Metric (O)** | • P(d_i) = (Số câu bị gắn cờ / Tổng số câu hợp lệ) * 100%<br>• Jaccard = |A ∩ B| / |A ∪ B|<br>• Cohen's κ tính theo ma trận nhị phân 2x2.<br>*(Công thức chuẩn toán học, tính tự động hoàn toàn bằng Python/scikit-learn).* | ✅ **An toàn** |
| **Đối tượng so sánh (C)** | Chạy Lexicon A (ISO 29148) và Lexicon B (Berry) song song trên cùng 40 tài liệu PURE -> **Dữ liệu ghép cặp (paired)** trên từng tài liệu và trên từng câu. | ✅ **An toàn** |
| **Giả thuyết H0 / H1** | • Cấp tài liệu (Main RQ): H0: Median(P_A - P_B) = 0 vs. H1: Median(P_A - P_B) != 0 (Kiểm định Wilcoxon signed-rank 2 phía).<br>• Cấp câu (Sub-RQ2): H0: p_10 = p_01 vs. H1: p_10 != p_01 (Kiểm định McNemar).<br>*(Đại lượng kiểm định rõ ràng, khớp 100% với kiểm định đã chọn).* | ✅ **An toàn** |
| **Ngưỡng kiểm định** | • Mức ý nghĩa α = 0,05 (Case 1: Chuẩn SE theo Wohlin et al. 2012).<br>• Thang đánh giá Cohen's κ theo Landis & Koch 1977 (Case 1).<br>• Ngưỡng lọc câu hợp lệ >= 4 từ từ mini-pilot 8 tài liệu (Case 3). | ✅ **An toàn** |
| **Cỡ mẫu N** | • Đề tài chọn **N = 40 tài liệu PURE**.<br>• Theo bảng tra mẫu kiểm định Wilcoxon hai phía (α = 0,05, power = 0,8), cỡ mẫu tối thiểu cần là N >= 35. Với N = 40, tập dữ liệu vượt mức yêu cầu tối thiểu. | ✅ **An toàn** |
| **TỔNG KẾT PHẦN A** | **0 lỗi ❌, 0 cảnh báo ⚠️, 5/5 tiêu chí đạt An toàn.** | ✅ **PASS** |

### Bảng B: Đủ nguồn lực thực hiện không?

| Tiêu chí | Tình trạng tài nguyên cụ thể của nhóm | Đánh giá |
| :--- | :--- | :---: |
| **Dataset** | Bộ PURE (79 tài liệu SRS) công khai, đã tải toàn bộ về `data/raw/`. Đã lập danh sách 8 tài liệu Pilot và 40 tài liệu chính thức bằng `seed = 42`. | ✅ **An toàn** |
| **API / Tool** | Sử dụng Python thuần và thư viện nguồn mở spaCy (`en_core_web_sm`), không phụ thuộc API trả phí. Chi phí = $0. | ✅ **An toàn** |
| **Tính toán** | Chạy regex và spaCy trên CPU laptop hoặc Google Colab miễn phí. Quét 40 tài liệu (~25.000 câu) mất khoảng 2–3 phút. | ✅ **An toàn** |
| **Ground truth / IAA** | Gán nhãn kiểm chứng lọc câu (150 câu mẫu, 2 người độc lập, κ >= 0,80) và thẩm định 120 câu bị gắn cờ phân tầng (κ >= 0,70). Tổng thời gian làm tay < 4 giờ/người. | ✅ **An toàn** |
| **Đối chứng** | Chạy tự động song song cả 2 lexicon trên cùng tập file, không cần đối chứng người ngoài. | ✅ **An toàn** |
| **Code base** | Đã viết sẵn cấu trúc `scanner.py`, `compute_metric.py` và test thông suốt trên tập `mock_data.csv`. | ✅ **An toàn** |
| **Kỹ năng** | Thành viên thành thạo Python, pandas, scipy, spaCy; đã kiểm thử code trên Colab. | ✅ **An toàn** |
| **Thời gian** | Thực nghiệm dự kiến hoàn thành trong Tuần 8–9, còn dư 1 tuần dự phòng trước hạn chốt Tuần 10. | ✅ **An toàn** |
| **TỔNG KẾT PHẦN B** | **0 lỗi ❌, 0 cảnh báo ⚠️, 8/8 tiêu chí đạt An toàn.** | ✅ **PASS** |

---

## BƯỚC 6: KẾT LUẬN & KIỂM TRA CHECKLIST TRƯỚC KHI NỘP

- [x] Mỗi người có bảng đối chiếu P/I/C/O và hạn chế với từng paper từ nguồn của mình.
- [x] Nhóm đã ghi gap RQ ban đầu bằng một câu trước khi đếm và khớp với Gap mạnh.
- [x] Nhóm có bảng lọc hạn chế: đã gạch các hạn chế được paper khác giải quyết, chỉ giữ lại các Gap mạnh (> 3 paper).
- [x] Nhóm có N = 28 paper (> 12), không cần kích hoạt tìm kiếm bổ sung L1–L3.
- [x] Nhãn tính mới của đề tài được xác định là `Mới (New)` kèm lý do căn cứ.
- [x] Đã chọn Paper gần nhất (`#8` Ferrari et al. 2018) và hoàn thành Bảng cân hàng 4 cột.
- [x] Đã so sánh với 3 paper mạnh nhất trong 12 tháng gần đây (Pereira 2026, Zakeri 2024, Veizaga 2024).
- [x] Bảng A (Kiểm định) đạt 100% An toàn, H0/H1 khớp kiểm định Wilcoxon signed-rank và McNemar, cỡ mẫu N = 40 > 35.
- [x] Bảng B (Nguồn lực) đạt 100% An toàn, không có mục nào ❌.
- [x] Các gap mạnh đều phát biểu đúng mẫu chuẩn 5 điều và có câu trả lời "Vì sao gap còn trống".
- [x] Mỗi gap mạnh đều có "Câu lợi ích nếu lấp gap" nêu rõ đối tượng thụ hưởng và hành động cụ thể theo 2 hướng kết quả.
