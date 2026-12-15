# Research Proposal: Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons

**Mã đề tài:** SP27-W3-03  
**Nhóm nghiên cứu:** RT-SWT302-005-G5  
**Thành viên thực hiện:**
- Lê Hồng Đăng Khoa (SE203548)
- Nguyễn Phú An (SE190329)
- Nguyễn Phước Việt (SE203446)
- Nguyễn Đăng Huy (SE203670)
- Phan Huỳnh Quốc Thái (SE205325)  
**Giảng viên hướng dẫn:** Lê Thị Quỳnh Chi  
**Ngày nộp:** 2026-12-16 | **Phiên bản:** 1.0  
**Xung đột lợi ích và tài trợ:** Không có (nghiên cứu độc lập, mã nguồn mở, sử dụng bộ dữ liệu công khai PURE; chi phí điện toán $0,00).

---

## §1. Giới thiệu sơ lược nghiên cứu (Executive Summary)

Tài liệu đặc tả yêu cầu phần mềm (Software Requirements Specification - SRS) viết bằng ngôn ngữ tự nhiên (Natural Language - NL) là phương tiện giao tiếp cốt lõi giữa các bên liên quan, nhưng bản chất dễ mơ hồ của NL là nguyên nhân dẫn đến 40%–60% lỗi phát sinh trong vòng đời phát triển phần mềm. Để kiểm soát chất lượng, hai trường phái xây dựng danh mục từ vựng cảnh báo đã được áp dụng rộng rãi: **(1)** Danh sách từ yếu mang tính quy chuẩn công nghiệp theo **ISO/IEC/IEEE 29148** (nhắm vào các từ định tính, lỏng lẻo, khó kiểm thử) và **(2)** Danh sách từ chỉ báo mơ hồ theo trường phái ngôn ngữ học của **Daniel M. Berry** (mở rộng sang đại từ, lượng từ, và liên từ gây nhập nhằng phạm vi).

Hiện nay, cộng đồng Kỹ thuật Yêu cầu (RE) đang đối mặt với một khoảng trống đo lường thực nghiệm: **Chưa rõ mức độ chênh lệch về tỷ lệ câu bị gắn cờ cảnh báo (Flagged Prevalence %), cũng như mức độ đồng thuận phân loại câu (Cohen's $\kappa$) và trùng lặp tập hợp (Jaccard similarity) giữa hai bộ từ điển này trên cùng một tập dữ liệu mở đa miền.**

Nghiên cứu này thực hiện quét tự động, song song và tất định (lặp lại $K = 3$ lần) hai bộ từ điển trên **40 tài liệu SRS đóng băng từ bộ dữ liệu chuẩn công khai PURE** (gồm hàng chục nghìn câu yêu cầu tiếng Anh thuộc nhiều lĩnh vực). Nghiên cứu đánh giá sự khác biệt bằng kiểm định thống kê ghép cặp phi tham số **Wilcoxon signed-rank test** ($\alpha = 0,05$) ở cấp độ tài liệu, kết hợp kiểm định **McNemar test** ở cấp độ câu và phân tích sai biệt chi tiết theo từng nhóm từ loại (category-level discrepancy). Toàn bộ 40 tài liệu PURE (kèm mã seed), danh mục từ khóa nguyên văn và mã nguồn kịch bản Python/spaCy được công khai minh bạch nhằm đảm bảo khả năng tái lập 100%.

*Từ khóa:* Requirements Engineering, Lexical Ambiguity, Weak Words, ISO/IEC/IEEE 29148, Berry Lexicon, PURE Dataset, Flagged Prevalence, Reproducibility.

---

## §2. Problem Statement & Research Gap

### 2.1. Bối cảnh và Thực trạng y văn (Literature Review Findings)
Từ quá trình rà soát văn hiến hệ thống (SLR) trên 28 bài báo khoa học duy nhất thuộc 5 cơ sở dữ liệu học thuật, nhóm nghiên cứu ghi nhận các thực trạng thực nghiệm sau:
1. **Sự chia cắt giữa hai trường phái từ điển:** Chuẩn quốc tế ISO 29148 được áp dụng chủ yếu trên ngôn ngữ bản địa như tiếng Thái (#2 Intana et al., 2024 - 250 câu) hoặc tiếng Trung (#26 Wang et al., 2025 - 72 câu) và chưa từng được đối chứng. Trong khi đó, trường phái Berry / QuARS / SREE được nghiên cứu sâu (#3 Ribeiro & Berry, 2020; #7 Rosadini et al., 2017; #8 Ferrari et al., 2018; #11 Fantechi et al., 2023; #12 Ferrari et al., 2017) nhưng lại bị khóa chặt trong các tập dữ liệu công nghiệp đóng dưới thỏa thuận bảo mật NDA (Alstom, Mercedes-Benz, tài chính).
2. **Khai thác tập dữ liệu PURE còn phân mảnh:** Dù PURE là bộ chuẩn công khai lớn nhất gồm 79 tài liệu, **chỉ có 3/28 bài báo** chạy thực nghiệm trên PURE và đều chỉ dùng một tập con rất nhỏ: #6 Šenkýř & Kroha (2023) dùng 18 tài liệu (P01–P18); #9 Zakeri-Nasrabadi & Parsa (2024) dùng 6 dự án (985 câu); #10 Pereira & Costa (2026) dùng đúng 3 tài liệu (265 câu). Chưa có nghiên cứu nào bao phủ quy mô 40 tài liệu đa miền.
3. **Sự phân mảnh và biến dạng về thước đo Prevalence:** Các nghiên cứu đo lường tỷ lệ mơ hồ bằng các đơn vị hoàn toàn không tương thích: đo theo trang (#3 Ribeiro & Berry: 1 PA / 15.38 trang), theo segment (#1 Ezzini et al., 2021: 57% segments), hoặc công thức gộp đa chỉ số (#6 Šenkýř & Kroha: điểm $Q\text{-Req}$ từ 2 đến 140). Nguy hiểm hơn, các nghiên cứu học máy/LLM gần đây (#20 Unterbusch & Vogelsang, 2026; #21 Subedi et al., 2021; #28 Poulsen et al., 2026) chủ động cắt gọt dữ liệu cân bằng nhân tạo 50/50 hoặc tiêm lỗi bằng GPT-4.1 mini, làm mất đi tỷ lệ xuất hiện tự nhiên của yêu cầu mơ hồ cấp câu.
4. **Khoảng trống đo lường liên từ điển:** Toàn bộ các nghiên cứu báo cáo chỉ số Cohen's $\kappa$ (#1: 0.37/0.78; #5: 0.89; #7: 0.8225; #8: 0.79–0.82; #9: 0.90; #24: 0.38/0.83; #27: 0.82) **100% đều là đo độ đồng thuận giữa con người với nhau khi gán nhãn** (annotators/engineers). **Tuyệt đối 0/28 bài báo đo Cohen's $\kappa$ hay Jaccard similarity giữa hai bộ từ điển/công cụ.**
5. **Nhiễu False Positives (FP) và biến thiên tài liệu:** Phương pháp từ điển sinh lượng FP cực lớn (Precision < 10% ở #4 Kato & Tsuda; SREE có Precision chỉ 5.45% ở #8; RETA có Precision 14.29% ở #10) và tỷ lệ gắn cờ dao động cực mạnh theo phong cách viết (chênh 17 lần ở #3, chênh 11 lần ở #12, $IPA$ chênh 114 lần ở #6). Tuy nhiên, **0/28 bài báo** thực hiện kiểm định ghép cặp phi tham số Wilcoxon signed-rank trên 40 cặp tài liệu.
6. **Cuộc khủng hoảng tái lập:** **20/28 bài báo (71.4%)** không công khai mã nguồn hoặc bộ luật chạy được, khiến cộng đồng không thể tái thẩm định kết quả.

### 2.2. Khoảng trống nghiên cứu chốt (Core Research Gap)
> **Khoảng trống nghiên cứu:** *"Hiện chưa có nghiên cứu thực nghiệm có khả năng tái lập độc lập trên bộ chuẩn công khai **PURE (40 tài liệu đa miền)** nhằm so sánh trực tiếp **tỷ lệ câu bị gắn cờ chuẩn hóa (Flagged Prevalence % cấp câu)**, thực hiện **kiểm định thống kê sai biệt ghép cặp theo tài liệu (Wilcoxon signed-rank test)** và đo lường **mức độ đồng thuận, chồng lấp liên từ điển (Jaccard similarity, Cohen's $\kappa$, category-level discrepancy)** giữa danh sách từ yếu chuẩn **ISO/IEC/IEEE 29148** và danh sách từ mơ hồ kiểu **Berry**."*

### 2.3. Lợi ích thực tiễn và Đóng góp khoa học
- **Lợi ích thực tiễn:** Giúp các kỹ sư RE và chuyên viên QA có căn cứ định lượng rõ ràng để ra quyết định: Nên chọn bộ từ điển nào cho quy trình kiểm thử tĩnh tự động sớm (Shift-Left Testing)? Nếu hai từ điển có độ trùng lặp cao (Jaccard cao, $\kappa$ cao) và không có sự khác biệt có ý nghĩa thống kê ($p \ge 0,05$), doanh nghiệp có thể chọn bộ từ điển gọn nhẹ hơn (ISO) để tiết kiệm thời gian rà soát cảnh báo giả. Nếu hai bên lệch pha mạnh (Jaccard thấp), bắt buộc phải tích hợp cả hai để tránh bỏ lọt lỗi.
- **Đóng góp khoa học:**
  1. Cung cấp bộ số liệu thực nghiệm chuẩn hóa đầu tiên về Flagged Prevalence (%), hệ số Jaccard và Cohen's $\kappa$ giữa ISO 29148 và Berry trên 40 tài liệu PURE (kể cả trong kịch bản không bác bỏ giả thuyết $H_0$).
  2. Bảng phân tích sai biệt chi tiết theo từng nhóm từ loại (Vague, Weakness, Referential, Plural/Quantifiers) giải thích cơ chế xung đột ngữ nghĩa giữa hai trường phái.
  3. Gói hiện vật (Artifact Package) gồm 40 tài liệu PURE đóng băng (kèm mã hash SHA-256/seed) và kịch bản Python nguồn mở có khả năng tái lập 100%.

---

## §3. Related Work & Tính mới của Đề tài

### 3.1. Các nhóm nghiên cứu liên quan
- **Nhóm chuẩn hóa chất lượng & ISO/IEEE:** Intana et al. (2024), Asadabadi et al. (2020), Wang et al. (2025).
- **Nhóm từ điển kinh điển Berry / QuARS / SREE:** Ribeiro & Berry (2020), Rosadini et al. (2017), Ferrari et al. (2018), Fantechi et al. (2017, 2023), Ferrari et al. (2017).
- **Nhóm khai thác bộ dữ liệu PURE:** Šenkýř & Kroha (2023), Zakeri-Nasrabadi & Parsa (2024), Pereira & Costa (2026).
- **Nhóm ứng dụng AI/ML/LLM hiện đại:** Unterbusch & Vogelsang (2026), Subedi et al. (2021), Beqiri et al. (2024), Alotaibi (2026), Poulsen et al. (2026).

### 3.2. Bảng đối chiếu cân hàng với bài báo gần nhất (#8 Ferrari et al., 2018 - EMSE)

| Thành phần PICO | Nghiên cứu gần nhất (#8 Ferrari et al., 2018) | Đề tài đề xuất của nhóm (SP27-W3-03) | Đánh giá Khác biệt (Gap Type) |
| :--- | :--- | :--- | :--- |
| **Population (P)** | 1.866 câu yêu cầu công nghiệp ngành đường sắt Alstom (Dữ liệu đơn miền, đóng/NDA). | **40 tài liệu SRS đa miền** (hàng chục nghìn câu tiếng Anh) từ kho ngữ liệu mở **PURE**. | **Khác P (Dataset Gap):** Chuyển từ dữ liệu đóng đơn miền sang dữ liệu mở chuẩn công nghiệp đa miền. |
| **Intervention (I)** | Mẫu luật NLP kết hợp từ điển QuARS (446 từ mơ hồ). | Danh mục từ yếu chuẩn quốc tế **ISO/IEC/IEEE 29148:2011/2018**. | **Khác I (Technique Gap):** Đưa chuẩn quốc tế chính thống vào làm đối tượng nghiên cứu. |
| **Comparison (C)** | 10 từ điển chỉ báo của công cụ SREE (trường phái Berry). | Danh sách từ mơ hồ kiểu **Berry-style lexicon** (5 nhóm cue words). | **Tương đồng C:** Giữ vững trường phái Berry làm hệ quy chiếu đối chứng. |
| **Outcome (O)** | Precision và Recall của việc phát hiện khuyết tật so với chuyên gia đường sắt Alstom. | **Flagged Prevalence (%) cấp câu, hệ số Jaccard, Cohen's $\kappa$, và Category Discrepancy**. | **Khác O (Metric Gap):** Chuẩn hóa tỷ lệ xuất hiện tự nhiên và đo mức độ đồng thuận liên từ điển. |

**Kết luận tính mới:** Đề tài là **MỚI (Extension & Novel Empirical Study)** trong toàn bộ văn hiến đã được rà soát.

---

## §4. Research Questions & Hypotheses

### 4.1. Hệ thống Câu hỏi Nghiên cứu (RQs)
- **Main RQ:** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*  
  *(Khi quét 40 tài liệu yêu cầu cố định từ PURE, danh sách từ yếu theo ISO/IEC/IEEE 29148 và danh sách từ mơ hồ kiểu Berry cho tỷ lệ xuất hiện câu yêu cầu bị đánh dấu mơ hồ khác nhau có ý nghĩa thống kê không?)*
- **Sub-RQ1 (Prevalence Comparison):** *What proportion of requirement sentences across the 40 PURE documents is flagged as ambiguous by Lexicon A (ISO/IEC/IEEE 29148) compared to Lexicon B (Berry-style)?*  
  *(Tỷ lệ % câu yêu cầu bị gắn cờ bởi Lexicon A (ISO 29148) so với Lexicon B (Berry) trên 40 tài liệu PURE là bao nhiêu?)*
- **Sub-RQ2 (Agreement & Discrepancy):** *What is the degree of agreement and overlap (Jaccard similarity, Cohen's kappa, and category-level discrepancy) between the two lexicons when flagging ambiguous requirements?*  
  *(Mức độ đồng thuận và trùng lặp—đo bằng Jaccard similarity, Cohen's $\kappa$ và sai biệt theo nhóm từ loại—giữa hai bộ từ điển khi gắn cờ câu yêu cầu là bao nhiêu?)*

### 4.2. Giả thuyết Thống kê (Statistical Hypotheses)
Nghiên cứu thiết lập hai tầng kiểm định thống kê hai phía ($\alpha = 0,05$):

#### 1. Kiểm định cấp tài liệu (Document-level - Phục vụ Main RQ):
Sử dụng kiểm định phi tham số ghép cặp **Wilcoxon signed-rank test** trên 40 cặp giá trị Prevalence (%) của 40 tài liệu PURE:
- **$H_{0,1}$:** $\text{Median}(P_{\text{ISO}} - P_{\text{Berry}}) = 0$ *(Không có sự khác biệt có ý nghĩa thống kê về trung vị tỷ lệ câu bị gắn cờ giữa Lexicon ISO 29148 và Lexicon Berry trên 40 tài liệu PURE).*
- **$H_{1,1}$:** $\text{Median}(P_{\text{ISO}} - P_{\text{Berry}}) \neq 0$ *(Có sự khác biệt có ý nghĩa thống kê về trung vị tỷ lệ câu bị gắn cờ giữa hai bộ từ điển).*

#### 2. Kiểm định cấp câu (Sentence-level - Phục vụ Sub-RQ2):
Sử dụng kiểm định **McNemar test** trên bảng ngẫu nhiên $2 \times 2$ (phân loại nhị phân trên toàn bộ tập câu gộp):
- **$H_{0,2}$:** $p_{10} = p_{01}$ *(Tỷ lệ các câu chỉ bị gắn cờ bởi ISO bằng tỷ lệ các câu chỉ bị gắn cờ bởi Berry — tính đối xứng phân loại).*
- **$H_{1,2}$:** $p_{10} \neq p_{01}$ *(Có sự bất đối xứng đáng kể trong quyết định gắn cờ giữa hai bộ từ điển).*

### 4.3. Phạm vi Nghiên cứu (Scope & Boundaries)
- **Bao gồm (In-scope):** Các câu yêu cầu bằng tiếng Anh trích xuất từ 40 tài liệu SRS thuộc bộ chuẩn PURE; 2 danh mục từ vựng nguyên văn; quét tự động bằng thuật toán khớp mẫu Regular Expression (Regex) với ranh giới từ chính xác.
- **Không bao gồm (Out-of-scope):** Không tiến hành gán nhãn thủ công Ground Truth cho toàn bộ hàng chục nghìn câu của PURE (đề tài đo *Flagged Prevalence*, không đo *Defect Precision* tuyệt đối); không xem câu bị gắn cờ là chắc chắn có lỗi thực tế; không sử dụng mô hình học sâu (Deep Learning) hay LLM để sinh mã hoặc can thiệp nhãn.

---

## §5. Experiment Protocol (Quy trình Thực nghiệm)

### 5.1. Môi trường & Công cụ Thực nghiệm
- **Ngôn ngữ & Thư viện:** Python v3.10.12, spaCy v3.7.2 (pipeline `en_core_web_sm`), `re` (regex chuẩn Python), `scipy.stats` (v1.11.4 - chạy Wilcoxon), `statsmodels` (chạy McNemar), `scikit-learn` (v1.3.2 - tính Cohen's $\kappa$, Jaccard).
- **Môi trường chạy:** Google Colab / Máy trạm cục bộ (CPU đa nhân, RAM 16GB, không đòi hỏi GPU chuyên dụng).

### 5.2. Danh mục Từ vựng Nguyên văn (Exact Word Lists)
Để đảm bảo tính minh bạch và tái lập, hai bộ từ điển được cố định nguyên văn trước khi chạy:

#### Lexicon A: ISO/IEC/IEEE 29148 Weak-Word List (30 cụm từ/từ)
- **Vague Terms:** *appropriate, adequate, as applicable, as possible, customary, convenient, effective, efficient, normal, ordinary, reasonable, sufficient, typical.*
- **Ambiguous Terms / Quantifiers:** *and/or, etc., etc, including but not limited to, various, several, among others.*
- **Incomplete Clauses:** *TBD, TBA, to be determined, to be defined, as a minimum, at least, not limited to.*
- **Escape Clauses:** *if possible, as far as possible, where practical, if feasible, to the extent practical.*

#### Lexicon B: Berry-Style Ambiguity Lexicon (36 cụm từ/từ)
- **Modifier Cues:** *only, also, just, even, merely.*
- **Referential Cues:** *it, they, them, their, theirs, its, he, she, him, her, this, that, these, those.*
- **Elliptic Cues:** *than, from.*
- **Conditional Cues:** *if so, if not, otherwise.*
- **Plural Quantifiers:** *all, each, every, any, both, several, some, many, few.*

### 5.3. Chiến lược Lấy mẫu & Tiền xử lý Dữ liệu PURE
1. **Phân vùng dữ liệu (Dataset Partitioning):**
   - Kho PURE nguyên bản gồm 79 tài liệu SRS (Zenodo: `1414117`).
   - Tách riêng **8 tài liệu cho Mini-pilot** (P01 đến P08) để tinh chỉnh bộ lọc câu, hoàn toàn không tái sử dụng cho tập chính thức.
   - Trên 71 tài liệu còn lại, sử dụng thuật toán giả ngẫu nhiên có cố định **Random Seed = 42** để bốc trúng **40 tài liệu SRS đóng băng chính thức**.
2. **Quy tắc làm sạch & Trích xuất câu (Sentence Extraction Pipeline):**
   - Chuyển đổi tệp XML/HTML sang văn bản thô.
   - Sử dụng `spaCy Sentencizer` để tách câu tự động.
   - **Bộ lọc câu hợp lệ (Heuristic Filter):** Chỉ giữ lại các câu có độ dài $\ge 4$ từ, có chứa động từ chính (main verb) hoặc trợ động từ khuyết thiếu (modal verb: *shall, must, will, should*). Loại bỏ triệt để tiêu đề mục, bảng mã, số trang và mục lục rác.

### 5.4. Đảm bảo Tính Tất định (Determinism) & Quy trình Quét
- **Kỹ thuật khớp từ:** Sử dụng regex với ranh giới từ nghiêm ngặt `\b(word)\b` và cờ không phân biệt hoa thường `re.IGNORECASE`. Đối với cụm nhiều từ, chuẩn hóa khoảng trắng đơn.
- **Tính tất định:** Chạy quét độc lập $K = 3$ lần trên toàn bộ 40 tài liệu. Phương sai kết quả giữa 3 lần chạy bắt buộc phải bằng $0$ ($\sigma^2 = 0$).

### 5.5. Đánh giá Chất lượng Gán nhãn & IAA (Quality Gate E5)
Để kiểm soát sai số nội tại của quy trình thực nghiệm:
- **Kiểm chứng Bộ lọc Câu (Sentence Filter Validation):** 2 thành viên trong nhóm gán nhãn độc lập trên mẫu ngẫu nhiên **150 câu** (Yêu cầu hợp lệ vs. Nhiễu văn bản). Yêu cầu chỉ số đồng thuận đạt **Cohen's $\kappa \ge 0,80$**. Các trường hợp bất đồng do thành viên thứ ba phân xử.
- **Thẩm định Tỷ lệ Nhiễu Thực tế (Pilot Precision Vetting):** 2 thành viên kiểm tra độc lập một mẫu phân tầng gồm **120 câu bị gắn cờ** (60 câu từ ISO, 60 câu từ Berry) để ước lượng sơ bộ tỷ lệ False Positive thực tế theo thang đo Landis & Koch (1977), yêu cầu độ đồng thuận $\kappa \ge 0,70$.

---

## §6. Evaluation Plan (Kế hoạch Phân tích & Đánh giá)

### 6.1. Chuỗi tính toán chỉ số & Công thức
1. **Flagged Prevalence (%) cấp tài liệu:**  
   Với mỗi tài liệu $d_i$ ($i = 1 \dots 40$):
   $$P_{\text{ISO}}(d_i) = \frac{|\text{Sentences flagged by ISO in } d_i|}{|\text{Total valid sentences in } d_i|} \times 100\%$$
   $$P_{\text{Berry}}(d_i) = \frac{|\text{Sentences flagged by Berry in } d_i|}{|\text{Total valid sentences in } d_i|} \times 100\%$$
2. **Chỉ số trùng lặp tập hợp (Jaccard Similarity Coefficient):**  
   Đo mức độ trùng khớp giữa tập câu bị gắn cờ $S_{\text{ISO}}$ và $S_{\text{Berry}}$:
   $$J(S_{\text{ISO}}, S_{\text{Berry}}) = \frac{|S_{\text{ISO}} \cap S_{\text{Berry}}|}{|S_{\text{ISO}} \cup S_{\text{Berry}}|}$$
3. **Chỉ số đồng thuận phân loại nhị phân (Cohen's Kappa $\kappa$ liên từ điển):**  
   Đo mức độ đồng thuận thực chất giữa 2 từ điển trên toàn bộ $N$ câu, loại trừ yếu tố ngẫu nhiên:
   $$\kappa = \frac{p_o - p_e}{1 - p_e}$$
   *(Trong đó $p_o$ là tỷ lệ quan sát thống nhất gắn cờ/không gắn cờ; $p_e$ là tỷ lệ kỳ vọng ngẫu nhiên).*
4. **Phân tích sai lệch danh mục (Category Discrepancy Analysis):**  
   Thống kê số lượng câu thuộc tập hiệu $S_{\text{ISO}} \setminus S_{\text{Berry}}$ và $S_{\text{Berry}} \setminus S_{\text{ISO}}$ để làm rõ nhóm từ vựng nào tạo ra sự bất đồng lớn nhất.

### 6.2. Thủ tục Kiểm định Giả thuyết
- **Kiểm định Wilcoxon signed-rank:** Chạy hàm `scipy.stats.wilcoxon(P_ISO, P_Berry, alternative='two-sided')`.  
  Nếu $p < 0,05 \rightarrow$ Bác bỏ $H_{0,1}$, kết luận hai bộ từ điển có tỷ lệ gắn cờ khác biệt có ý nghĩa thống kê trên 40 tài liệu PURE. Báo cáo kèm Effect size $r = \frac{Z}{\sqrt{N}}$.
- **Kiểm định McNemar:** Xây dựng ma trận nhầm lẫn $2 \times 2$ trên toàn bộ câu gộp và kiểm định tính bất đối xứng bằng `statsmodels.stats.contingency_tables.mcnemar`.
- **Kịch bản kết quả âm tính (Negative Results):** Nếu $p \ge 0,05$, nhóm giữ nguyên giả thuyết $H_{0,1}$ và kết luận: *"Chưa có đủ bằng chứng thực nghiệm cho thấy sự khác biệt có ý nghĩa thống kê giữa hai bộ từ điển trên tập chuẩn PURE"*. Đây vẫn là một kết quả thực nghiệm hoàn chỉnh, có giá trị học thuật cao.

### 6.3. Tính toán Cỡ mẫu (Power Analysis)
Với cỡ mẫu $N = 40$ cặp tài liệu SRS, phân tích độ mạnh thống kê (Statistical Power Analysis) theo chuẩn kiểm định phi tham số Wilcoxon hai phía ($\alpha = 0,05$, Power $1 - \beta = 0,80$) cho phép phát hiện kích thước ảnh hưởng trung bình (Medium Effect Size $d \ge 0,45$) với mức chênh lệch Prevalence tối thiểu $\ge 5\%$. Cỡ mẫu 40 hoàn toàn thỏa mãn yêu cầu thực nghiệm.

---

## §7. Threats to Validity & Mitigation (Kiểm soát Mối đe dọa)

1. **Internal Validity (Tính hợp lệ nội tại):**
   - *Nguy cơ:* Bộ tách câu spaCy có thể nhận diện nhầm các dòng mục lục, tiêu đề hoặc bảng biểu thành câu yêu cầu, làm sai lệch mẫu số tính Prevalence.
   - *Biện pháp giảm thiểu:* Xây dựng bộ lọc heuristic đa tầng (độ dài $\ge 4$ từ, bắt buộc có động từ chính/modal verb); tổ chức thẩm định độc lập 150 câu với chỉ số đồng thuận bắt buộc $\kappa \ge 0,80$.
2. **Construct Validity (Tính hợp lệ khái niệm):**
   - *Nguy cơ:* Quét từ vựng đơn thuần dễ dính từ con trong từ ghép (ví dụ từ *may* trong *dismantle* hoặc *format*) hoặc đồng nhất sai lầm giữa "câu bị gắn cờ" với "câu có lỗi thực tế".
   - *Biện pháp giảm thiểu:* Ép buộc dùng biểu thức chính quy với ranh giới từ `\b...\b`; định nghĩa tường minh trong báo cáo: đề tài đo lường **Flagged Prevalence %** (tỷ lệ gắn cờ khách quan của công cụ), không khẳng định đó là lỗi ngữ nghĩa thực tế.
3. **External Validity (Tính tổng quát hóa ngoại tại):**
   - *Nguy cơ:* 40 tài liệu PURE được chọn có thể bị lệch vào một miền ứng dụng duy nhất, làm sai lệch kết quả chung.
   - *Biện pháp giảm thiểu:* Cố định thuật toán chọn ngẫu nhiên có `seed = 42` trên kho dữ liệu 71 tài liệu của PURE, đảm bảo độ bao phủ tối thiểu trên 5 nhóm lĩnh vực khác nhau (y tế, viễn thông, hàng không, quản lý công, an ninh).
4. **Conclusion Validity (Tính hợp lệ của kết luận thống kê):**
   - *Nguy cơ:* Dữ liệu tỷ lệ % Prevalence trên các tài liệu SRS thường vi phạm nghiêm trọng giả định phân phối chuẩn (non-normal distribution).
   - *Biện pháp giảm thiểu:* Tuyệt đối không dùng Paired t-test; sử dụng kiểm định phi tham số **Wilcoxon signed-rank test** và **McNemar test**, báo cáo kèm trung vị (median), khoảng tứ phân vị (IQR) và Effect Size.

---

## §8. Timeline, Phân công Công việc & Dự toán Chi phí

### 8.1. Kế hoạch Thực hiện (Timeline & Milestones)
- **Tuần 7 (Hiện tại):** Hoàn thiện và nộp bản Proposal v1.0; thiết kế slide thuyết trình; bảo vệ đề cương nghiên cứu trước hội đồng bộ môn.
- **Tuần 8 (Thu thập & Chạy quét thực nghiệm):** Trích xuất văn bản từ kho PURE; chạy Mini-pilot trên 8 tài liệu để chốt bộ lọc câu; đóng băng 40 tài liệu PURE (seed = 42); thực thi quét tự động 3 lần độc lập và lưu trữ log kết quả.
- **Tuần 9 (Thẩm định & Phân tích Thống kê):** Tổ chức gán nhãn chéo IAA (150 câu lọc và 120 câu FP); chạy script `compute_metric.py` tính Jaccard, Cohen's $\kappa$; thực thi kiểm định Wilcoxon signed-rank và McNemar; vẽ biểu đồ phân phối.
- **Tuần 10 (Báo cáo & Đóng gói Hiện vật):** Soạn thảo báo cáo nghiên cứu hoàn chỉnh (Research Report); đóng gói toàn bộ mã nguồn, tài liệu và log lên GitHub; bảo vệ kết quả nghiên cứu cuối kỳ.

### 8.2. Ma trận Phân công Trách nhiệm (RACI Matrix)

| Thành viên | Vai trò chính | Nhiệm vụ cụ thể phụ trách |
| :--- | :--- | :--- |
| **Lê Hồng Đăng Khoa** | Lead Researcher & Data Analyst | Phụ trách chính thiết kế thực nghiệm, viết mã nguồn tính toán Jaccard, Cohen's $\kappa$ và thực hiện kiểm định Wilcoxon signed-rank. |
| **Nguyễn Phú An** | Tool & Pipeline Developer | Xây dựng pipeline tiền xử lý văn bản, tích hợp spaCy và bộ quét Regex chuẩn hóa hai bộ từ điển. |
| **Nguyễn Phước Việt** | Data Engineer & Validator | Phụ trách tải, giải nén và đóng băng 40 tài liệu PURE (seed = 42); tham gia gán nhãn kiểm chứng IAA 150 câu. |
| **Nguyễn Đăng Huy** | Quality Assurance & Auditor | Thực hiện kiểm thử tính tất định ($K = 3$ lần chạy); tham gia gán nhãn mẫu 120 câu pilot FP; quản lý tiến độ. |
| **Phan Huỳnh Quốc Thái** | Reporting & Artifact Packaging | Xây dựng bảng phân tích sai lệch nhóm từ; quản lý kho lưu trữ GitHub/Zenodo; tổng hợp tài liệu báo cáo. |

### 8.3. Dự toán Chi phí (Cost Estimation)
Nghiên cứu sử dụng hoàn toàn phương pháp quy tắc/từ điển tất định (Rule-based / Lexicon-based NLP) chạy trên môi trường mã nguồn mở, không sử dụng dịch vụ API đám mây thương mại hay mô hình LLM trả phí:
- **Chi phí API (OpenAI / Anthropic):** $0,00 (0 token vào, 0 token ra).
- **Chi phí bản quyền phần mềm:** $0,00 (Python, spaCy, PURE dataset đều theo giấy phép mở CC BY 4.0 / MIT).
- **Chi phí hạ tầng điện toán:** $0,00 (Sử dụng máy tính cá nhân và Google Colab miễn phí).
- **Tổng chi phí dự án:** **$0,00 (0 VNĐ)**.

---

## §9. Tài liệu Tham khảo Chính (References)

1. **ISO/IEC/IEEE 29148:2018(E)**, *Systems and software engineering — Life cycle processes — Requirements engineering*, IEEE, 2018.
2. **Ferrari, A., Spagnolo, G. O., & Gnesi, S. (2017)**, "PURE: A Dataset of Public Requirements Documents", *Proc. 25th IEEE International Requirements Engineering Conference (RE'17)*, pp. 502–505.
3. **Ferrari, A., Gori, G., Rosadini, B., Trotta, I., Bacherini, S., Fantechi, A., & Gnesi, S. (2018)**, "Detecting requirements defects with NLP patterns: an industrial experience in the railway domain", *Empirical Software Engineering*, 23(6), pp. 3684–3733.
4. **Ribeiro, C., & Berry, D. M. (2020)**, "The prevalence and severity of persistent ambiguity in software requirements specifications: Is a special effort needed to find them?", *Science of Computer Programming*, 195, 102472.
5. **Rosadini, B., Ferrari, A., Gori, G., Fantechi, A., Gnesi, S., Trotta, I., & Bacherini, S. (2017)**, "Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain", *Proc. REFSQ 2017*, LNCS 10153, pp. 344–360.
6. **Šenkýř, D., & Kroha, P. (2023)**, "Quality Measurement of Functional Requirements", *Proc. 18th International Conference on Software Technologies (ICSOFT 2023)*, pp. 736–743.
7. **Pereira, F. R., Costa, H. A. X., & Parreira Júnior, P. A. (2026)**, "Extending the Comparative Study of Anomaly Detection Tools in Software Requirements with ChatGPT", *Journal of Software Engineering Research and Development*, 14:5.
8. **Ezzini, S., Abualhaija, S., Arora, C., Sabetzadeh, M., & Briand, L. C. (2021)**, "Using Domain-Specific Corpora for Improved Handling of Ambiguity in Requirements", *Proc. 43rd IEEE/ACM ICSE 2021*, pp. 1485–1497.
9. **Unterbusch, M., & Vogelsang, A. (2026)**, "Context-Adaptive Requirements Defect Prediction through Human-LLM Collaboration", *Proc. IEEE/ACM ICSE-NIER 2026*, pp. 221–225.
10. **Kato, T., & Tsuda, K. (2022)**, "A Method of Ambiguity Detection in Requirement Specifications by Using a Knowledge Dictionary", *Procedia Computer Science*, 207, pp. 1482–1489.
11. **Landis, J. R., & Koch, G. G. (1977)**, "The measurement of observer agreement for categorical data", *Biometrics*, 33(1), pp. 159–174.
12. **Wilcoxon, F. (1945)**, "Individual comparisons by ranking methods", *Biometrics Bulletin*, 1(6), pp. 80–83.
