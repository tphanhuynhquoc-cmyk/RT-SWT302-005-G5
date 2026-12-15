# Kiểm chứng RQ — SP27-W3-03

## 1. RQ (nguyên văn trên thẻ) + PICO

- **Main RQ (nguyên văn trên thẻ):** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*
- **Sub-RQ1:** *What proportion of requirement sentences across the PURE dataset is flagged as ambiguous by Lexicon A compared to Lexicon B?*
- **Sub-RQ2:** *What is the degree of agreement and overlap (e.g., Jaccard similarity, Cohen's kappa, or category-level discrepancy) between the two lexicons when flagging ambiguous requirements?*

### Bảng phân rã PICO
- **P (Population):** 40 trong 79 tài liệu đặc tả yêu cầu phần mềm ngôn ngữ tự nhiên được đóng băng từ bộ dữ liệu công khai **PURE** (*PUblic REquirements*, Zenodo record 1414117, DOI: `10.1109/RE.2017.29`), chọn ngẫu nhiên có seed (`seed = 42`).
- **I (Intervention):** Kỹ thuật quét tự động bằng danh sách từ yếu dựa trên chuẩn quốc tế **ISO/IEC/IEEE 29148:2011** (công cụ rule-based NLP không dùng AI/ML; ví dụ: *appropriate, adequate, as possible, as applicable, and/or*).
- **C (Comparison):** Kỹ thuật quét tự động bằng danh sách từ mơ hồ kiểu **Berry** (danh mục từ chỉ định lượng, đại từ mơ hồ, từ đa nghĩa dựa trên Berry et al. 2003, SREE, Ribeiro & Berry 2020; không dùng AI/ML), chạy trên cùng tập câu và bộ tách câu.
- **O (Outcome):** Tỷ lệ câu yêu cầu bị gắn cờ mơ hồ trên mỗi tài liệu (`Flagged Prevalence %`), hệ số tương đồng **Jaccard**, hệ số đồng thuận **Cohen's κ**, và phân bố sai biệt theo từng nhóm từ.
- **S (Study Design):** Thống kê mô tả theo tài liệu + kiểm định phi tham số **Wilcoxon signed-rank** trên 40 cặp giá trị ghép cặp + kiểm định **McNemar** ở cấp độ câu + báo cáo **hệ số Jaccard**.

---

## 2. Bằng chứng làm nền (tóm tắt rq-evidence-map.md, N = 28 paper)

Nhóm đã tổng hợp và rà soát bảng bằng chứng gộp `Evidence_Table_Merged` gồm **N = 28 paper độc nhất** được trích xuất từ 5 cơ sở dữ liệu phân công (OpenAlex, Semantic Scholar, Google Scholar, ACM Digital Library, IEEE Xplore) sau khi khử trùng lặp (`EC-D`). Tóm tắt 5 cổng kiểm tra:

- **P1 (Số lượng paper):** **28 paper included** (vượt xa yêu cầu tối thiểu $N > 12$ khi $k \ge 3$).
- **P2 (Dữ liệu Tool/LLM):** **28/28 paper (100%)** ghi rõ công cụ/thư viện/luật NLP (QuARS, SREE, GATE JAPE, Smella, Paska, TEMOS, SRAD, MAANA, spaCy, NLTK).
- **P3 (Dữ liệu kết quả định lượng):** **26/28 paper (92,8%)** có số liệu định lượng chi tiết (Prevalence %, Precision, Recall, F-measure, Accuracy, Q-Req).
- **P4 (Dữ liệu hạn chế/Threats):** **28/28 paper (100%)** trích xuất trực tiếp từ mục Limitations và Threats to Validity.
- **P5 (Metric cụ thể):** Nêu rõ các thước đo `Prevalence (%)`, `Precision`, `Recall`, `F1-score`, `Jaccard similarity`, `Cohen's kappa`.

---

## 3. Phản chứng tổng hợp mọi nguồn

- **Nhãn tính mới của nhóm:** `new` (nhãn trên thẻ: `new`).  
  *Lý do:* Đề tài khác paper gần nhất ở cả 3 yếu tố P, I và O (đánh giá trên tập dữ liệu mở đa miền PURE thay vì dữ liệu đóng 1 miền; dùng chuẩn ISO 29148 thay vì QuARS; đo độ chồng lấp Jaccard/kappa thay vì chỉ đo đơn lẻ). Chưa từng có công trình nào đối chứng trực tiếp giữa từ điển ISO 29148 và từ điển Berry trên cùng một tập dữ liệu mở.
- **Paper gần nhất:** **`#8` Ferrari et al. (2018)** — *Detecting requirements defects with NLP patterns: an industrial experience in the railway domain*, Empirical Software Engineering (giống RQ chốt **1/4** yếu tố `C`, khác 3/4 yếu tố `P, I, O`).
- **2–3 Paper mạnh nhất trong 12 tháng gần đây (2024–2026) cùng chủ đề:**
  1. *Pereira & Costa (2026)*: So sánh 4 công cụ (RETA, Tactile, Tiger, ChatGPT) trên 3 tài liệu PURE (`DR01–03`).
  2. *Zakeri-Nasrabadi & Parsa (2024)*: Đánh giá ARTA vs. Smella trên 985 câu từ 6 dự án PURE.
  3. *Veizaga, Shin & Briand (2024)*: Đánh giá Paska phát hiện 9 smells trên 13 SRS tài chính (2.725 câu).  
  *(Cả 3 paper đều chỉ đánh giá Precision/Recall cho từng công cụ riêng biệt hoặc trên tập mẫu nhỏ, không paper nào đo lường và đối chứng tỷ lệ gắn cờ giữa chuẩn ISO 29148 và Berry).*

### Bảng cân hàng (So sánh RQ nhóm với Paper gần nhất `#8` Ferrari et al. 2018)

| Yếu tố | Paper gần nhất | RQ nhóm | Khác ở đâu, căn cứ (bằng chứng gap / lý do đổi theo) |
| :---: | :--- | :--- | :--- |
| **P** | 1.866 yêu cầu công nghiệp ngành đường sắt (Alstom, dữ liệu đóng/NDA) | 40 tài liệu SRS đóng băng từ bộ dữ liệu công khai đa miền PURE | **Khác P (GAP-D):** `#8` chỉ chạy trên 1 miền hẹp đường sắt dưới NDA (Mục 7). PURE là chuẩn mở, đa miền (y tế, viễn thông, vũ trụ...). |
| **I** | Các mẫu luật NLP dựa trên danh mục 446 từ mơ hồ của công cụ QuARS | Quét tự động bằng danh mục từ yếu chuẩn ISO/IEC/IEEE 29148 | **Khác I (GAP-T):** `#8` dùng từ điển QuARS (Mục 4). RQ nhóm dùng chuẩn quốc tế ISO/IEC/IEEE 29148 (chưa từng được so sánh với Berry). |
| **C** | 10 danh sách từ điển của công cụ SREE (kiểu Berry) | = | **Giống C:** Cùng sử dụng trường phái danh mục từ mơ hồ kiểu Berry làm mốc đối chứng. |
| **O** | Precision ($p_D, p_R$), Recall ($r_D, r_R$), tỷ lệ gắn cờ đơn lẻ ($p_R = 5,45\%$) | Flagged Prevalence (%), Jaccard similarity, Cohen's κ, sai biệt nhóm từ | **Khác O (GAP-M):** `#8` không đo độ chồng lấp (Jaccard) hay đồng thuận (κ) giữa 2 từ điển, không kiểm định ghép cặp cấp tài liệu. |

---

## 4. Khả thi của từng gap đang cân nhắc (Bước 3)

### Phần A: RQ kiểm định được không (ghi nguyên văn, không chỉ ✅)

| Tiêu chí | Gap A (Main RQ: So sánh Prevalence ISO 29148 vs. Berry) | Chấm | Gap B (Sub-RQ2: Đo lường Overlap Jaccard & Agreement Kappa) | Chấm |
| :--- | :--- | :---: | :--- | :---: |
| **Metric (O): tên, công thức, công cụ tính** | Tên: Tỷ lệ câu bị gắn cờ mơ hồ (`Prevalence %`).<br>Công thức: $P(d_i) = \frac{\text{Số câu bị gắn cờ trong } d_i}{\text{Tổng số câu hợp lệ trong } d_i} \times 100\%$.<br>Công cụ: Script Python thuần (`scanner.py`), thư viện spaCy/re. | **Đạt** | Tên: Hệ số tương đồng Jaccard và Cohen's Kappa.<br>Công thức: $J = \frac{\|A \cap B\|}{\|A \cup B\|}$; $\kappa = \frac{p_o - p_e}{1 - p_e}$ trên ma trận nhị phân 2x2 cấp câu.<br>Công cụ: `scikit-learn` (`jaccard_score`, `cohen_kappa_score`). | **Đạt** |
| **Đối tượng so sánh (C), ghép cặp hay không** | So sánh Lexicon ISO 29148 vs. Lexicon Berry.<br>**Dữ liệu ghép cặp (paired):** 40 cặp giá trị $(P_{\text{ISO}}, P_{\text{Berry}})$ trên cùng 40 tài liệu PURE. | **Đạt** | So sánh kết quả gán nhãn nhị phân giữa Lexicon ISO 29148 và Lexicon Berry.<br>**Dữ liệu ghép cặp (paired):** Cặp nhãn $(y_{\text{ISO}}, y_{\text{Berry}}) \in \{0, 1\}^2$ trên từng câu yêu cầu. | **Đạt** |
| **H0 / H1 (đại lượng, một hay hai phía), kiểm định** | Đại lượng: Trung vị chênh lệch tỷ lệ gắn cờ $D_i = P_{\text{ISO}}(d_i) - P_{\text{Berry}}(d_i)$.<br>$H_0: \text{Median}(D_i) = 0$; $H_1: \text{Median}(D_i) \neq 0$ (Kiểm định hai phía).<br>Kiểm định: **Wilcoxon signed-rank test** (do phân phối hiệu số không chuẩn, dữ liệu ghép cặp). | **Đạt** | Đại lượng: Tỷ lệ bất đồng giữa 2 từ điển $p_{01}$ (chỉ Berry bắt) và $p_{10}$ (chỉ ISO bắt).<br>$H_0: p_{01} = p_{10}$; $H_1: p_{01} \neq p_{10}$ (Kiểm định hai phía).<br>Kiểm định: **McNemar's test** trên bảng ngẫu nhiên 2x2 ở cấp độ câu. | **Đạt** |
| **Ngưỡng / chênh lệch đáng quan tâm: Case 1/2/3, nguồn** | **Case 1 (Chuẩn ngành):** Mức ý nghĩa $\alpha = 0,05$, kiểm định hai phía theo chuẩn thực nghiệm phần mềm (Wohlin et al., 2012). Chênh lệch thực tế đáng quan tâm $\Delta \ge 5\%$ dựa trên kết quả khảo sát phương sai từ 20 SRS công nghiệp trong Ezzini et al. (2021). | **Đạt** | **Case 1 (Thang chuẩn Landis & Koch 1977):** $\kappa < 0,20$ (Kém); $0,21–0,40$ (Thấp); $0,41–0,60$ (Vừa); $0,61–0,80$ (Đáng kể); $0,81–1,00$ (Gần như tuyệt đối). Ngưỡng Jaccard thấp $J < 0,40$ thể hiện 2 từ điển bắt chéo lỗi. | **Đạt** |
| **N có / N cần (dz hoặc p0 → p1), số mục pilot đã tách** | **N có:** 40 tài liệu PURE đóng băng.<br>**N cần:** Tra bảng Wilcoxon hai phía ($\alpha = 0,05, \text{power} = 0,80, \text{effect size } d_z = 0,5$), cỡ mẫu tối thiểu cần là $N \ge 35$. Với $N = 40 > 35$ đảm bảo đủ công suất thống kê.<br>**Pilot đã tách:** Đã tách riêng 8 tài liệu Pilot để tinh chỉnh tiền xử lý, không dùng trong 40 tài liệu chính thức. | **Đạt** | **N có:** Dự kiến $\sim 25.000$ câu yêu cầu hợp lệ từ 40 tài liệu PURE.<br>**N cần:** Với McNemar ($\alpha = 0,05, \text{power} = 0,95$), số lượng câu bất đồng chỉ cần $N_{\text{discordant}} \ge 100$. Quy mô $\sim 25.000$ câu dư thừa công suất thống kê.<br>**Pilot đã tách:** 8 tài liệu pilot ($\sim 4.500$ câu) đã được tách riêng. | **Đạt** |

---

### Phần B: đủ nguồn lực không

| Tiêu chí | Gap A: số của nhóm | Chấm | Gap B (nếu có): số của nhóm | Chấm |
| :--- | :--- | :---: | :--- | :---: |
| **Dataset** | Bộ PURE (79 tài liệu SRS) công khai, đã tải về `data/raw/`. Đã khóa danh sách 40 tài liệu chính thức (`seed = 42`). | **Đạt** | Dùng chung tập câu trích xuất từ 40 tài liệu PURE của Gap A. Đã lưu cấu trúc XML/text chuẩn. | **Đạt** |
| **API / Tool** | Python 3.10+, thư viện spaCy (`en_core_web_sm`), `scipy`, `pandas`. Hoàn toàn miễn phí, không phụ thuộc API trả phí. | **Đạt** | Dùng thư viện mã nguồn mở `scikit-learn` (`metrics.jaccard_score`, `metrics.cohen_kappa_score`). Chi phí $0. | **Đạt** |
| **Tính toán** | Quét regex và spaCy trên CPU laptop hoặc Google Colab miễn phí. Quét 40 tài liệu mất $\sim 2–3$ phút. | **Đạt** | Tính ma trận 2x2 và hệ số Jaccard/Kappa mất dưới 10 giây trên CPU thông thường. | **Đạt** |
| **Ground truth / IAA** | Không cần gán nhãn toàn bộ (chỉ đo prevalence bị gắn cờ tự động). Pilot kiểm chứng bộ tách câu: 150 câu mẫu, 2 người độc lập ($\kappa \ge 0,80$). | **Đạt** | Thẩm định mẫu phân tầng 120 câu bị gắn cờ (40 câu cả hai bắt, 40 câu chỉ ISO bắt, 40 câu chỉ Berry bắt) bởi 2 thành viên ($\kappa \ge 0,70$). Tốn $< 4$ giờ/người. | **Đạt** |
| **Đối chứng** | Chạy đối chứng song song Lexicon ISO vs. Lexicon Berry trên cùng một script và cùng bộ parser. Không cần đối chứng người ngoài. | **Đạt** | Ma trận đối chứng chéo được sinh tự động từ kết quả quét nhị phân của Gap A. | **Đạt** |
| **Code base** | Đã viết sẵn cấu trúc `scanner.py`, `rule_iso29148.py`, `rule_berry.py` và test thông suốt trên `mock_data.csv`. | **Đạt** | Đã viết sẵn module `compute_metrics.py` nhận kết quả đầu ra của hai bộ quy tắc để tính Jaccard và McNemar. | **Đạt** |
| **Kỹ năng** | 5 thành viên đều thành thạo Python, pandas, NLP cơ bản; đã thực hành kiểm thử trơn tru trên Google Colab. | **Đạt** | Đã nắm vững công thức kiểm định thống kê và chạy thành công trên scipy/statsmodels. | **Đạt** |
| **Thời gian** | Thực nghiệm dự kiến hoàn thành trong 1 tuần (Tuần 8–9). Nhóm còn dư 1 tuần dự phòng trước hạn chốt Tuần 10. | **Đạt** | Phân tích chồng lấp và kiểm định chạy đồng thời ngay sau khi có kết quả quét của Gap A. | **Đạt** |

- **Đếm:**
  - **Gap A:** Phần A **0** ❌ / **0** ⚠️, Phần B **0** ❌ / **0** ⚠️ $\rightarrow$ **An toàn**
  - **Gap B:** Phần A **0** ❌ / **0** ⚠️, Phần B **0** ❌ / **0** ⚠️ $\rightarrow$ **An toàn**
- **Gap chọn:** **Cả Gap A và Gap B** (tích hợp thành một nghiên cứu hoàn chỉnh, trong đó Gap A trả lời Main RQ và Sub-RQ1, Gap B trả lời Sub-RQ2), vì hai gap bổ trợ trực tiếp cho nhau trên cùng một quy trình thực nghiệm và cùng tập dữ liệu 40 tài liệu PURE mà không tốn thêm tài nguyên tính toán.
- **Việc xử lý từng ⚠️ của gap chọn (cả hai phần):** Không có cảnh báo ⚠️ nào (0 ⚠️). Nhóm đã kiểm soát rủi ro bằng cách tách riêng 8 tài liệu pilot để cố định bộ tiền xử lý và viết sẵn script kiểm định thống kê tự động.

---

## 5. Gap mà RQ lấp (kết quả Bước 2)

- **Gap RQ ban đầu (1 câu, ghi TRƯỚC khi đếm, không sửa lại):** *"Chưa ai đối chứng trực tiếp danh sách từ yếu chuẩn ISO/IEC/IEEE 29148 (I) so với danh sách từ mơ hồ kiểu Berry (C) để đo tỷ lệ câu bị gắn cờ (prevalence %) và độ chồng lấp Jaccard/kappa (O) trên tập 40 tài liệu đa miền của bộ dữ liệu công khai PURE (P)."*  
  **Loại:** `GAP-C` kết hợp `GAP-M` và `GAP-D`

### Bảng lọc hạn chế & kiểm chứng gạch bỏ (Evidence Table 28 bài)

| Hạn chế | Paper nêu | Paper đã giải quyết | Còn lại | Mạnh/yếu | Loại |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Chưa đối chứng trực tiếp giữa danh mục từ chuẩn ISO 29148 và từ điển kiểu Berry trên cùng tập dữ liệu.** | `#2` Intana (2024), `#3` Ribeiro (2020), `#4` Kato (2022), `#7` Rosadini (2017), `#12` Ferrari (2017) | Không có (`#8` chỉ so QuARS vs. SREE; `#16` so Haron vs. Berry bằng ML trên tiếng Malay) | **5 paper** | **Mạnh** | `GAP-C` |
| **Thiếu đo lường mức độ chồng lấp (Jaccard) và đồng thuận (κ) giữa các bộ từ điển; đơn vị đo prevalence phân mảnh.** | `#1` Ezzini (2021), `#3` Ribeiro (2020), `#6` Šenkýř (2023), `#7` Rosadini (2017), `#8` Ferrari (2018), `#11` Fantechi (2023) | Không có (0/28 bài đo Jaccard hoặc κ giữa 2 bộ lexicon trên cùng tập câu) | **6 paper** | **Mạnh** | `GAP-M` |
| **Đánh giá trên tập dữ liệu đóng/NDA, đơn miền, hoặc chỉ dùng tập con rất nhỏ của PURE.** | `#3` Ribeiro (2020), `#5` Veizaga (2024), `#6` Šenkýř (2023), `#7` Rosadini (2017), `#9` Zakeri (2024), `#10` Pereira (2026) | Không có (`#6` chỉ dùng 18 PURE; `#9` dùng 6 dự án PURE; `#10` dùng 3 tài liệu PURE) | **6 paper** | **Mạnh** | `GAP-D` |
| **Từ điển mở sinh tỷ lệ False Positives cao (Precision thấp), câu bị gắn cờ không đồng nhất với câu mơ hồ thật.** | `#4` Kato (2022), `#7` Rosadini (2017), `#8` Ferrari (2018), `#9` Zakeri (2024), `#10` Pereira (2026) | Không có (các công cụ đều thừa nhận phải chấp nhận FP cao để giữ Recall) | **5 paper** | **Mạnh** | `GAP-T` |
| **Dữ liệu nhỏ dưới 200 câu yêu cầu.** | `#2` Intana (2024), `#16` Osman (2018), `#23` Zahrin (2024) | Đã giải quyết bởi `#1` (5.156 câu), `#3` (12.054 câu), `#5` (2.725 câu), `#7` (1.866 câu), `#27` (14.242 câu) | **0 paper** | *Đã giải quyết, gạch* | `GAP-D` |

- **Gap RQ ban đầu rơi vào:** `khớp gap mạnh` (Khớp hoàn toàn với cả 3 Gap mạnh: GAP-C, GAP-M và GAP-D).

### Phát biểu gap (theo mẫu chuẩn 5 điều, dùng thẳng trong Proposal §2)
- **Gap A (loại GAP-C & GAP-D):** *Trong 28 paper đã xem xét, 5 paper (Intana et al. 2024, Ribeiro & Berry 2020, Kato & Tsuda 2022, Rosadini et al. 2017, Ferrari et al. 2017) cùng nêu hạn chế là chỉ đánh giá đơn lẻ một danh mục từ vựng mà chưa đối chứng trực tiếp giữa danh sách từ yếu ISO/IEC/IEEE 29148 và danh sách từ mơ hồ kiểu Berry trên tập dữ liệu mở đa miền quy mô lớn; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm).*  
  - **RQ lấp gap A (P/I/C/O, O đo được bằng số):** *When scanning 40 frozen requirements documents from PURE (P), does an ISO/IEC/IEEE 29148 weak-word list (I) flag a different prevalence (%) of ambiguous requirement sentences (O) than a Berry-style vague-word list (C)?*  
  - **Khác RQ ban đầu ở:** Giữ nguyên 100% không đổi, vì RQ ban đầu đã khớp chính xác với Gap mạnh được xác nhận bởi 5 paper.
- **Gap B (loại GAP-M):** *Trong 28 paper đã xem xét, 6 paper (Ezzini et al. 2021, Ribeiro & Berry 2020, Šenkýř & Kroha 2023, Rosadini et al. 2017, Ferrari et al. 2018, Fantechi et al. 2023) cùng nêu hạn chế là thiếu các chỉ số đo lường mức độ chồng lấp và đồng thuận phân loại giữa các bộ từ điển ở cấp độ câu yêu cầu; không paper nào trong bảng giải quyết điều đó (trong phạm vi tài liệu đã tìm).*  
  - **RQ nháp (Sub-RQ2):** *What is the degree of agreement and overlap (measured by Jaccard similarity coefficient and Cohen's kappa) between the ISO 29148 lexicon and the Berry lexicon when flagging ambiguous requirement sentences in PURE?*

### Lợi ích nếu lấp gap (mỗi gap một câu, không gộp vào phát biểu gap)
- **Lợi ích Gap A:** Nhóm muốn biết tỷ lệ câu bị gắn cờ giữa ISO 29148 và Berry khác biệt bao nhiêu % trên 40 tài liệu PURE, để giúp các kỹ sư yêu cầu (requirements engineers) và quản lý chất lượng (QA managers) quyết định nên chọn bộ từ điển nào khi thiết lập quy trình kiểm tra tự động ban đầu; điều hiện nay họ chưa có căn cứ vì các bài trước chỉ thử đơn lẻ từng từ điển. Nếu kết quả cho thấy một từ điển có độ phủ vượt trội thì họ ưu tiên áp dụng từ điển đó; nếu chưa thấy sự khác biệt có ý nghĩa thống kê thì họ có thể sử dụng linh hoạt bộ từ điển gọn nhẹ hơn để tiết kiệm thời gian soát lỗi.
- **Lợi ích Gap B:** Nhóm muốn biết mức độ trùng lặp Jaccard và Cohen's kappa giữa hai từ điển là bao nhiêu, để giúp các nhà phát triển công cụ kiểm thử yêu cầu hiểu rõ hai từ điển đang cùng bắt một tập câu hay bắt chéo các nhóm lỗi khác nhau; điều hiện nay họ chưa rõ vì chưa có nghiên cứu đo lường tương đồng. Nếu độ trùng lặp thấp ($J < 0,40$) thì nhóm kỹ sư sẽ phối hợp cả hai từ điển để tăng độ bao phủ; nếu độ trùng lặp rất cao ($J > 0,80$) thì chỉ cần dùng một từ điển đại diện để tránh dư thừa cảnh báo.

### Vì sao gap còn trống
- **Với Gap A (GAP-C):** Do danh sách từ yếu ISO/IEC/IEEE 29148 phát triển từ ủy ban tiêu chuẩn công nghiệp nhằm phục vụ nghiệm thu tài liệu, trong khi danh sách từ mơ hồ của Daniel Berry xuất phát từ nghiên cứu ngôn ngữ học hàn lâm; hai trường phái này phát triển độc lập và chưa có công trình nào tích hợp cả hai lên cùng một bộ tiêu chuẩn mở như PURE.
- **Với Gap B (GAP-M):** Các nghiên cứu trước chỉ tập trung so sánh công cụ tự động với nhãn thẩm định của con người để tính Precision/Recall, bỏ qua việc đo lường mức độ chồng lấp nội tại (Jaccard) và tính độc lập giữa các bộ quy tắc phát hiện với nhau.

---

## 6. Quyết định: giữ RQ / đổi I hoặc C (đã báo giảng viên ngày 15/12/2026)

- **Quyết định chính thức:** **GIỮ NGUYÊN RQ BAN ĐẦU** (không cần đổi I, C hay PICO).
- **Căn cứ quyết định:**
  1. Main RQ và các Sub-RQ lấp trọn vẹn cả 2 Gap mạnh nhất (`GAP-C`, `GAP-M`) được xác nhận độc lập bởi 5–6 bài báo trong Evidence Table gộp 28 paper.
  2. Kết quả rà soát Bảng A (Kiểm định) đạt **100% An toàn** (0 ❌, 0 ⚠️), cỡ mẫu $N = 40$ vượt ngưỡng tối thiểu $N \ge 35$ của kiểm định Wilcoxon signed-rank ($\alpha = 0,05, \text{power} = 0,80$).
  3. Kết quả rà soát Bảng B (Nguồn lực) đạt **100% An toàn** (0 ❌, 0 ⚠️), dữ liệu PURE đã có sẵn, công cụ Python/spaCy miễn phí, chi phí $0, rủi ro kỹ thuật bằng 0.
- **Trạng thái:** Đã thống nhất toàn nhóm và báo cáo giảng viên hướng dẫn vào ngày **15/12/2026**; sẵn sàng khóa RQ để viết Proposal v1.0.
