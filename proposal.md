# RESEARCH PROPOSAL
## Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons

- **Mã đề tài (Topic Code):** `SP27-W3-03` (Extension Study)
- **Nhóm nghiên cứu:** `RT-SWT302-005-G5`
- **Thành viên thực hiện:**
  - Lê Hồng Đăng Khoa (SE203548)
  - Nguyễn Phú An (SE190329)
  - Nguyễn Phước Việt (SE203446)
  - Nguyễn Đăng Huy (SE203670)
  - Phan Huỳnh Quốc Thái (SE205325)
- **Giảng viên hướng dẫn:** Lê Thị Quỳnh Chi
- **Đơn vị:** Bộ môn Kỹ thuật Phần mềm (Software Engineering) – Đại học FPT
- **Ngày nộp:** 16/12/2026 | **Phiên bản:** 1.0 (Final Proposal)
- **Cam kết xung đột lợi ích & Tài trợ:** Nghiên cứu độc lập, phi lợi nhuận, mã nguồn mở. Sử dụng tập dữ liệu công khai PURE (Zenodo: 1414117); tổng chi phí API và bản quyền phần mềm là **$0.00**.

---

## §1. Tóm tắt Nghiên cứu (Executive Summary)

Đặc tả yêu cầu phần mềm (Software Requirements Specification - SRS) viết bằng ngôn ngữ tự nhiên (Natural Language - NL) là phương tiện giao tiếp phổ quát giữa khách hàng và đội ngũ kỹ thuật. Tuy nhiên, tính mơ hồ cố hữu của NL là nguồn cơn của 40%–60% lỗi phát sinh trong vòng đời phát triển phần mềm, gây đội chi phí kiểm thử lên tới 30%–50% ngân sách dự án. Để hỗ trợ rà soát chất lượng sớm theo mô hình kiểm thử dịch trái (Shift-Left Testing), hai trường phái từ điển phát hiện mơ hồ kinh điển đã được áp dụng: **(1)** Danh mục từ yếu quy chuẩn công nghiệp theo **ISO/IEC/IEEE 29148** (tập trung vào các thuật ngữ định tính, lỏng lẻo, khó đo lường) và **(2)** Danh mục từ chỉ báo mơ hồ theo trường phái ngôn ngữ học RE của **Daniel M. Berry** (mở rộng sang các từ hạn định, lượng từ, đại từ chỉ định và liên từ gây nhập nhằng phạm vi).

Hiện nay, cộng đồng Kỹ thuật Yêu cầu (Requirements Engineering - RE) đang thiếu một nghiên cứu thực nghiệm đối chứng trực tiếp: **Chưa rõ mức độ chênh lệch về tỷ lệ câu bị gắn cờ cảnh báo (Flagged Prevalence %), cũng như mức độ đồng thuận phân loại câu (Cohen's $\kappa$) và trùng lặp tập hợp (Jaccard similarity) giữa hai bộ từ điển này trên cùng một tập dữ liệu mở đa miền.**

Đề tài này thực hiện một nghiên cứu thực nghiệm mở và tất định ($K = 3$ lần chạy) nhằm so sánh đối đầu hai bộ từ điển trên **40 tài liệu SRS đóng băng từ bộ chuẩn công khai PURE (PUblic REquirements dataset)**. Phương pháp luận dựa trên việc tách câu tự động bằng `spaCy`, lọc câu yêu cầu hợp lệ bằng heuristic cú pháp, và quét từ khóa bằng biểu thức chính quy (Regex) có ranh giới từ nghiêm ngặt. Sự sai biệt được kiểm định thống kê ghép cặp phi tham số bằng **Wilcoxon signed-rank test** ($\alpha = 0,05$) ở cấp độ tài liệu, kết hợp kiểm định đối xứng **McNemar test** ở cấp độ câu, đồng thời phân tích chi tiết độ lệch pha theo từng nhóm từ loại (category-level discrepancy). Nghiên cứu công khai toàn bộ 40 tài liệu đóng băng (kèm mã hash SHA-256 và random seed), danh mục từ khóa nguyên văn và toàn bộ mã nguồn script nhằm đảm bảo khả năng tái lập độc lập 100%.

*Từ khóa:* Requirements Engineering, Lexical Ambiguity, Weak Words, ISO/IEC/IEEE 29148, Berry Lexicon, PURE Dataset, Flagged Prevalence, Jaccard Similarity, Wilcoxon Signed-Rank Test, Reproducibility.

---

## §2. Đặt vấn đề & Khoảng trống Nghiên cứu (Problem Statement & Research Gap)

### 2.1. Bối cảnh và Thực trạng Y văn (Evidence-based Literature Synthesis)
Qua quá trình rà soát văn hiến hệ thống (SLR) trên **28 bài báo khoa học duy nhất** được sàng lọc và thẩm định nghiêm ngặt theo tiêu chuẩn IC/EC từ 5 cơ sở dữ liệu lớn (IEEE Xplore, ACM DL, Springer, ScienceDirect, Scopus), nhóm nghiên cứu xác lập các rào cản thực nghiệm sau:

1. **Sự cô lập giữa hai trường phái từ điển (Lexicon Gap):**
   - Bộ tiêu chuẩn kỹ thuật công nghiệp **ISO/IEC/IEEE 29148** chỉ được thử nghiệm đơn lẻ trên các ngôn ngữ địa phương như tiếng Thái (#2 Intana et al., 2024 - 250 câu) hoặc tiếng Trung (#26 Wang et al., 2025 - 72 câu), hoàn toàn chưa từng được chạy trên ngữ liệu tiếng Anh đa miền quy mô lớn.
   - Ngược lại, trường phái từ điển ngôn ngữ học của Berry cùng các công cụ phát triển từ nó như QuARS, SREE (#3 Ribeiro & Berry, 2020; #7 Rosadini et al., 2017; #8 Ferrari et al., 2018; #11 Fantechi et al., 2023; #12 Ferrari et al., 2017) được nghiên cứu sâu nhưng lại bị đóng kín trong các tập dữ liệu công nghiệp dưới thỏa thuận bảo mật thương mại nghiêm ngặt (NDA từ Alstom, Mercedes-Benz, tài chính).
   - **0/28 bài báo** so sánh đối đầu trực tiếp giữa ISO 29148 và Berry-style trên cùng một tập câu yêu cầu.
2. **Khai thác tập chuẩn mở PURE còn rời rạc và manh mún (Dataset Gap):**
   - Kho ngữ liệu mở PURE (Ferrari et al., 2017) là bộ chuẩn công khai lớn nhất với 79 tài liệu SRS thuộc nhiều ngành. Tuy nhiên, **chỉ có đúng 3/28 bài báo** thực hiện kiểm thử chính trên PURE và đều chỉ dùng những lát cắt rất nhỏ: #6 Šenkýř & Kroha (2023) dùng 18 tài liệu (P01–P18); #9 Zakeri-Nasrabadi & Parsa (2024) dùng 6 dự án (985 câu); #10 Pereira & Costa (2026) dùng đúng 3 tài liệu (DR01–DR03, 265 câu). Chưa từng có công trình nào khai thác quy mô 40 tài liệu SRS đa miền.
3. **Sự phân mảnh và biến dạng về thước đo Prevalence (Metric Gap):**
   - Các công trình trước đây đo lường tỷ lệ mơ hồ bằng các thước đo hoàn toàn không tương thích: đo theo số trang tài liệu ở #3 Ribeiro & Berry (trung bình 1 lỗi / 15.38 trang); đo theo text segment ở #1 Ezzini et al. (57% segments); hoặc điểm gộp $Q\text{-Req}$ ở #6 Šenkýř & Kroha (chênh lệch từ 2 đến 140 điểm).
   - Đáng báo động hơn, các nghiên cứu học máy và mô hình ngôn ngữ lớn (LLM) gần đây (#13 Beer et al., 2017; #19 Berhanu & Alemneh, 2023; #20 Unterbusch & Vogelsang, 2026; #21 Subedi et al., 2021; #28 Poulsen et al., 2026) đều chủ động tiêm lỗi nhân tạo hoặc can thiệp ép cân bằng mẫu 50/50 (#20 cân bằng 633/633, #21 cân bằng 242/241, #28 tiêm 246 lỗi GPT-4.1 mini), khiến dữ liệu bị sai lệch hoàn toàn so với phân phối xuất hiện tự nhiên của câu mơ hồ trong thực tế.
4. **Khoảng trống tuyệt đối về đo lường đồng thuận liên từ điển (Inter-lexicon Agreement Gap):**
   - Trong 28 bài báo, toàn bộ các nghiên cứu có báo cáo hệ số Cohen's $\kappa$ (#1: 0.37/0.78; #5: 0.89; #7: 0.8225; #8: 0.79–0.82; #9: 0.90; #24: 0.38/0.83; #27: 0.79–0.83) **100% đều là đo độ đồng thuận giữa con người với con người** (giữa các annotators hoặc kỹ sư thẩm định).
   - **Tuyệt đối 0/28 bài báo tính hệ số Cohen's $\kappa$ hay Jaccard similarity giữa hai bộ từ điển/công cụ** để xác định xem hai trường phái này có thực sự "bắt trùng" cùng một nhóm câu yêu cầu hay không.
5. **Nhiễu cảnh báo giả (False Positives) và biến thiên tài liệu:**
   - Các công cụ từ điển mở luôn tạo ra lượng cảnh báo giả rất lớn (Precision < 10% ở #4 Kato & Tsuda; SREE Precision chỉ 5.45% ở #8 Ferrari et al.; RETA Precision chỉ 14.29% ở #10 Pereira & Costa; rubric ISO khiến LLM sinh 107 FPs trên văn bản chuẩn NASA ở #28 Poulsen et al.). Do đó, **câu bị gắn cờ (flagged) tuyệt đối không đồng nhất với câu thực sự có lỗi trong thực tế (truly ambiguous)**.
   - Đồng thời, tỷ lệ gắn cờ dao động cực đoan tùy theo phong cách viết và độ dài của từng SRS (chênh lệch 17 lần ở #3, chênh lệch 11 lần ở #12, chỉ số $IPA$ chênh 114 lần ở #6). Tuy nhiên, **0/28 bài báo** thực hiện kiểm định ghép cặp phi tham số Wilcoxon signed-rank trên 40 cặp tài liệu để kiểm soát biến thiên này.
6. **Cuộc khủng hoảng về tính minh bạch và khả năng tái lập (Reproducibility Gap):**
   - Có tới **20/28 bài báo (chiếm 71.4%)** không công khai mã nguồn công cụ hoặc bộ luật chạy được. Dữ liệu phần lớn bị ràng buộc bởi NDA hoặc rào cản ngôn ngữ địa phương.

### 2.2. Phát biểu Khoảng trống Nghiên cứu Chốt (Core Research Gap)
Từ những bằng chứng thực nghiệm trên, nhóm nghiên cứu xác định khoảng trống học thuật cốt lõi:
> **Core Research Gap:** *"Hiện nay, chưa có nghiên cứu thực nghiệm có khả năng tái lập độc lập trên bộ ngữ liệu chuẩn công khai **PURE (gồm 40 tài liệu SRS đa miền)** nhằm so sánh trực tiếp **tỷ lệ câu bị gắn cờ chuẩn hóa (Flagged Prevalence % cấp câu)**, thực hiện **kiểm định thống kê sai biệt ghép cặp theo tài liệu (Wilcoxon signed-rank test)**, và đo lường **mức độ đồng thuận, chồng lấp liên từ điển (Jaccard similarity, Cohen's $\kappa$, sai biệt theo nhóm từ)** giữa danh sách từ yếu theo chuẩn quốc tế **ISO/IEC/IEEE 29148** và danh sách từ chỉ báo mơ hồ theo trường phái **Berry**."*

### 2.3. Lợi ích Thực tiễn & Đóng góp Khoa học
- **Ý nghĩa thực tiễn đối với Kỹ thuật Phần mềm (SE/RE):** Cung cấp cơ sở định lượng khách quan cho các kỹ sư chất lượng (QA/Test Engineers) khi lựa chọn bộ công cụ kiểm thử tĩnh tự động sớm (Static Requirements Smells Checking):
  - Nếu hai bộ từ điển có độ đồng thuận và trùng lặp cao (Jaccard cao, $\kappa$ cao) và không có sự khác biệt có ý nghĩa thống kê ($p \ge 0,05$), doanh nghiệp có thể ưu tiên chọn bộ từ điển gọn nhẹ hơn (ISO 29148) để giảm thiểu chi phí rà soát cảnh báo giả.
  - Nếu hai bên có độ lệch pha lớn (Jaccard thấp), bắt buộc quy trình kiểm thử phải tích hợp cả hai danh mục từ khóa bổ trợ cho nhau để tránh bỏ sót các nguy cơ mơ hồ tiềm ẩn.
- **Đóng góp học thuật:**
  1. Thiết lập bộ dữ liệu thực nghiệm chuẩn hóa đầu tiên về tỷ lệ Flagged Prevalence (%) cấp câu, hệ số Jaccard và Cohen's $\kappa$ giữa ISO 29148 và Berry trên 40 tài liệu PURE.
  2. Bảng phân tích sai biệt chi tiết theo từng nhóm từ loại (category-level discrepancy: từ định tính, từ yếu, đại từ, lượng từ, liên từ) giải thích cơ chế xung đột ngữ nghĩa giữa chuẩn công nghiệp và trường phái ngôn ngữ học.
  3. Đóng góp gói hiện vật mở (Artifact Package) gồm danh sách 40 SRS đóng băng kèm mã hash SHA-256, script Python/spaCy và log thực nghiệm có khả năng tái lập 100%.

---

## §3. Related Work & Tính mới của Đề tài

### 3.1. Phân loại các Hướng Nghiên cứu Liên quan trong SLR
- **Nhóm chuẩn hóa chất lượng & Tiêu chuẩn ISO/IEEE:** Intana et al. (2024), Asadabadi et al. (2020), Wang et al. (2025).
- **Nhóm từ điển kinh điển Berry / QuARS / SREE:** Ribeiro & Berry (2020), Rosadini et al. (2017), Ferrari et al. (2018), Fantechi et al. (2017, 2023), Ferrari et al. (2017).
- **Nhóm khai thác bộ chuẩn PURE:** Šenkýř & Kroha (2023), Zakeri-Nasrabadi & Parsa (2024), Pereira & Costa (2026).
- **Nhóm công cụ AI/ML/LLM hiện đại:** Unterbusch & Vogelsang (2026), Subedi et al. (2021), Beqiri et al. (2024), Alotaibi (2026), Poulsen et al. (2026).

### 3.2. Bảng Đối chiếu Cân hàng PICO với Nghiên cứu Gần nhất (#8 Ferrari et al., 2018 - EMSE)

| Thành phần PICO | Nghiên cứu nền tảng gần nhất (#8 Ferrari et al., 2018) | Đề tài đề xuất của nhóm (`SP27-W3-03`) | Phân loại Khác biệt (Gap Type) |
| :--- | :--- | :--- | :--- |
| **Population (P)** | 1.866 câu yêu cầu công nghiệp ngành đường sắt Alstom (Dữ liệu đơn miền, đóng/NDA). | **40 tài liệu SRS đa miền** (hàng chục nghìn câu tiếng Anh) từ kho chuẩn công khai **PURE**. | **Dataset Gap:** Chuyển đổi từ dữ liệu đóng đơn miền sang tập chuẩn công khai đa miền, loại bỏ hoàn toàn rào cản NDA. |
| **Intervention (I)** | Mẫu luật NLP kết hợp từ điển QuARS (446 từ mơ hồ). | Danh mục từ yếu chuẩn quốc tế **ISO/IEC/IEEE 29148:2011/2018** (30 từ/cụm từ). | **Technique Gap:** Đưa chuẩn quốc tế chính thống vào làm đối tượng nghiên cứu thực nghiệm. |
| **Comparison (C)** | 10 từ điển chỉ báo của công cụ SREE (trường phái Berry). | Danh sách từ mơ hồ kiểu **Berry-style lexicon** (36 từ/cụm từ thuộc 5 nhóm cue-words). | **Tương đồng C:** Kế thừa vững chắc trường phái Berry làm hệ quy chiếu đối chứng kinh điển. |
| **Outcome (O)** | Precision và Recall phát hiện lỗi so với 3 kỹ sư thẩm định Alstom; Cohen's $\kappa$ giữa 2 kỹ sư. | **Flagged Prevalence (%) chuẩn hóa cấp câu, Jaccard similarity, Cohen's $\kappa$ liên từ điển, và Category Discrepancy**. | **Metric Gap:** Chuẩn hóa đơn vị đo tự nhiên cấp câu và đo lường sự trùng lặp/đồng thuận giữa hai bộ từ điển. |

**Kết luận tính mới:** Đề tài là một **nghiên cứu mở rộng thực nghiệm độc lập và hoàn toàn mới (Novel Empirical Extension Study)**, giải quyết trọn vẹn các điểm mù về dữ liệu đóng và sự phân mảnh thước đo trong y văn.

---

## §4. Câu hỏi Nghiên cứu & Giả thuyết Thống kê (RQs & Hypotheses)

### 4.1. Hệ thống Câu hỏi Nghiên cứu (Research Questions)
Bám sát trực tiếp vào bản mô tả đề tài gốc `SP27-W3-03`:

* **Main RQ:** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*  
  *(Khi quét 40 tài liệu yêu cầu cố định từ PURE, danh sách từ yếu theo ISO/IEC/IEEE 29148 và danh sách từ mơ hồ kiểu Berry cho tỷ lệ xuất hiện (prevalence %) câu yêu cầu bị đánh dấu mơ hồ khác nhau có ý nghĩa thống kê không?)*
* **Sub-RQ1 (So sánh Tỷ lệ Gắn cờ):** *What proportion of requirement sentences across the 40 PURE documents is flagged as ambiguous by Lexicon A (ISO/IEC/IEEE 29148) compared to Lexicon B (Berry-style)?*  
  *(Tỷ lệ % câu yêu cầu bị gắn cờ bởi Lexicon A (ISO 29148) so với Lexicon B (Berry) trên 40 tài liệu PURE là bao nhiêu?)*
* **Sub-RQ2 (Mức độ Trùng lặp & Đồng thuận Liên từ điển):** *What is the degree of agreement and overlap (measured by Jaccard similarity, Cohen's kappa, and category-level discrepancy) between the two lexicons when flagging ambiguous requirement sentences?*  
  *(Mức độ đồng thuận và trùng lặp—đo bằng Jaccard similarity, Cohen's $\kappa$ liên từ điển và sai biệt theo nhóm từ loại—giữa hai bộ từ điển khi gắn cờ câu yêu cầu là bao nhiêu?)*

### 4.2. Giả thuyết Thống kê (Statistical Hypotheses)
Nghiên cứu thiết lập hệ thống kiểm định hai phía ($\alpha = 0,05$):

#### 1. Kiểm định cấp tài liệu (Document-level - Trả lời Main RQ):
Sử dụng kiểm định phi tham số ghép cặp **Wilcoxon signed-rank test** trên 40 cặp giá trị Prevalence (%) của 40 tài liệu PURE:
- **Giả thuyết $H_0$:** $P(\text{ISO}) = P(\text{Berry})$  
  *(Tỷ lệ câu bị đánh dấu mơ hồ bởi danh sách từ yếu ISO/IEC/IEEE 29148 không khác biệt có ý nghĩa thống kê so với danh sách từ mơ hồ kiểu Berry trên 40 tài liệu PURE; $\text{Median}(P_{\text{ISO}} - P_{\text{Berry}}) = 0$).*
- **Giả thuyết $H_1$:** $P(\text{ISO}) \neq P(\text{Berry})$  
  *(Tỷ lệ câu bị đánh dấu mơ hồ bởi danh sách từ yếu ISO/IEC/IEEE 29148 có sự khác biệt có ý nghĩa thống kê so với danh sách từ mơ hồ kiểu Berry trên 40 tài liệu PURE; $\text{Median}(P_{\text{ISO}} - P_{\text{Berry}}) \neq 0$).*

#### 2. Kiểm định cấp câu (Sentence-level - Trả lời Sub-RQ2):
Sử dụng kiểm định đối xứng **McNemar test** trên bảng ngẫu nhiên $2 \times 2$ tổng hợp toàn bộ các câu yêu cầu hợp lệ ($N$ câu):
- **Giả thuyết $H_{0,\text{McNemar}}$:** $p_{10} = p_{01}$ *(Tỷ lệ các câu chỉ bị gắn cờ bởi riêng ISO bằng tỷ lệ các câu chỉ bị gắn cờ bởi riêng Berry — tính đối xứng hoàn hảo trong việc gán nhãn).*
- **Giả thuyết $H_{1,\text{McNemar}}$:** $p_{10} \neq p_{01}$ *(Có sự bất đối xứng đáng kể về xác suất gán nhãn giữa hai bộ từ điển).*

### 4.3. Ngưỡng Thực tiễn (Practical Acceptance Criterion)
Theo quy định thiết kế của đề tài, bên cạnh ý nghĩa thống kê thuần túy ($p$-value), nghiên cứu thiết lập một **ngưỡng chênh lệch thực tiễn $\theta$ (Practical Threshold)** được xác định trước thông qua thử nghiệm sơ bộ (Mini-pilot 8 tài liệu P01–P08):
- Ngưỡng $\theta$ được ấn định là **$\theta = 5,0\%$**.
- Một sự khác biệt chỉ được xem là có giá trị thực tiễn đối với kỹ sư QA/RE nếu thỏa mãn đồng thời hai điều kiện:
  1. Bác bỏ $H_0$ với $p < 0,05$ (Wilcoxon signed-rank test).
  2. Khoảng tin cậy 95% (95% Confidence Interval) của độ lệch trung vị vượt qua ngưỡng thực tiễn: $|\Delta_{\text{median}}| \ge \theta$.

### 4.4. Phạm vi Nghiên cứu (Scope & Boundaries)
- **Trong phạm vi (In-scope):** Toàn bộ câu văn bản tiếng Anh trích xuất từ 40 tài liệu SRS thuộc kho chuẩn mở PURE; hai danh mục từ vựng nguyên văn được định nghĩa trước; phương pháp quét hoàn toàn tất định bằng Regex và thư viện `spaCy`.
- **Ngoài phạm vi (Out-of-scope):** Không tiến hành thẩm định thủ công Ground Truth cho toàn bộ hàng chục nghìn câu của 40 SRS (nghiên cứu khảo sát **Flagged Prevalence**, không đồng nhất câu bị gắn cờ là chắc chắn mơ hồ trong thực tế); không can thiệp bằng mô hình sinh văn bản LLM nhằm tránh rủi ro hallucination và phá vỡ tính tất định.

---

## §5. Quy trình Thực nghiệm (Experiment Protocol)

### 5.1. Dữ liệu Nghiên cứu & Chiến lược Đóng băng (Dataset Freezing)
- **Nguồn dữ liệu:** Kho lưu trữ mở PURE (Ferrari et al., 2017) gồm 79 tài liệu SRS định dạng XML/HTML/PDF (Zenodo record: `1414117`, DOI: `10.1109/RE.2017.29`, License: CC BY 4.0).
- **Phân tách tập Mini-pilot:** Trích riêng 8 tài liệu (P01 đến P08, tương ứng tập kiểm thử sơ bộ của Šenkýř & Kroha 2023) để hiệu chuẩn bộ tách câu và thiết lập ngưỡng $\theta$. Toàn bộ 8 tài liệu này bị loại khỏi tập chính thức.
- **Quy trình lấy mẫu 40 tài liệu:** Trên 71 tài liệu còn lại, chạy thuật toán chọn ngẫu nhiên có cố định mã **Random Seed = 42** trong Python để rút ra danh sách **40 tài liệu SRS đóng băng chính thức**. Danh sách tên file và mã băm SHA-256 của từng file được công bố công khai trong thư mục `/dataset_frozen`.
