
# Phân tích Khoảng trống Nghiên cứu Cá nhân (`gap-analysis.md`)

- **Đề tài:** `SP27-W3-03` — *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Sinh viên thực hiện:** Lê Hồng Đăng Khoa — **MSSV:** `SE203548` 
- **Nhóm:** `RT-SWT302-005-G5` | **Nhánh CSDL cá nhân:** OpenAlex (+ Snowballing Semantic Scholar)
- **Nguồn tổng hợp:** `LHDKhoa_SE203548_Evidence_Table.xlsx` (**7 bài Final Included**: 4 bài phễu chính + 3 bài Snowballing)
- **Mục tiêu đối chiếu:** Main RQ, Sub-RQ1, Sub-RQ2 theo giao thức `rq-check.md`

---

## 1. Tổng hợp Hiện trạng Bằng chứng từ 7 Bài Báo (OpenAlex Branch)

| Bài báo | Công cụ / Lexicon | Dữ liệu (`Dataset`) | Đối chứng (`C`) | Chỉ số (`Metric`) & Kết quả chính | `Gần RQ` | `Tin cậy` |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **Ezzini et al. (2021)** | MAANA (29 mẫu CA, 10 mẫu PAA + 10 heuristics; không ML) | 20 SRS công nghiệp (5.156 reqs, 7 miền — không phải PURE) | Wikipedia (`V1–V8`) vs. BNC (`B1–B8`); Stanford Parser | Cấp segment: CA `P=79,8%`, `R=87,9%`; PAA `P=80,3%`, `R=90,1%`; 57% segments mơ hồ | `P, I, C, O` (4/4) | Cao (4/4) |
| **Intana et al. (2024)** | SRAD (NLP luật theo chuẩn ISO/IEC/IEEE 29148:2011 & NASA) | 250 câu SRS **tiếng Thái** từ 7 hệ thống (không phải PURE) | Đối chiếu 5 chuyên gia (không so với lexicon khác) | `P=85,61%`, `R=63,48%`, `Acc=66,4%`; prevalence `10,09%` (287 lượt) | `P, I, O` (3/4) | Cao (3/4) |
| **Ribeiro & Berry (2020)** | Tìm kiếm kiểu grep với 5 cue-word lexicons (kiểu Berry) | 3 SRS công nghiệp NDA (12.054 reqs, 277 trang — không phải PURE) | Không đối chứng (`không so`) | Trung bình `1 PA / 15,38 trang` (R1: `1/3,33`; R3: `1/31,25`; R2: `1/56`) | `P, I, O` (3/4) | Cao (3/4) |
| **Kato & Tsuda (2022)** | Knowledge Dictionary 23 từ + pattern matching | 30 dự án CNTT MHLW **tiếng Nhật** (2.429 ý kiến — không phải PURE) | Không đối chứng (`không so`) | `R=100%`, `P<10%`, `F-max=0,19` | `P, I` (2/4) | Vừa (2/4) |
| **Veizaga et al. (2024)** | Paska (Tregex + structural patterns + 16-verb glossary, 9 smells) | 13 SRS tài chính (2.725 reqs — không phải PURE) | Ground truth 3 annotators (`κ=0,89`; không so lexicon khác) | Overall `P=89%`, `R=89%`; Passive voice 721 câu (`26,5%` của 2.725 câu) | `I, O` (2/4) | Cao (4/4) |
| **Šenkýř & Kroha (2023)** | TEMOS (POS tagging + linguistic patterns + UML) | 51 tài liệu gồm **18 tài liệu PURE (P01–P18)** + 33 tài liệu khác | Không đối chứng (`không so`) | Chỉ số gộp `Q-Req` (`2–140`, TB `59,06` trên PURE), `IPS`, `IPA`, `AN` | `P, I` (2/4) | Vừa (2/4) |
| **Rosadini et al. (2017)** | GATE (12 luật JAPE + Gazetteer 446 vague terms từ QuARS) | 241 + 1.866 reqs đường sắt Alstom (không phải PURE) | Verification Engineers (`VE1–VE3`) & random 5% | `p^R=85,6%` (tái thẩm định); gắn cờ `65,2%` (1.217/1.866); Passive `33%`, Vague `16,4%` (`p^D=58,46%→78,37%`) | `I, O` (2/4) | Cao (4/4) |

---

## 2. Các Khoảng trống Nghiên cứu Cá nhân (Rút ra từ `Evidence_Table`)

### Gap 1 — Chưa có đối chứng trực tiếp hai bộ từ điển từ yếu (*ISO/IEC/IEEE 29148* vs. *Berry-style*) trên tập dữ liệu chuẩn công khai PURE *(Trực tiếp trả lời Main RQ & Sub-RQ1)*
- **Hiện trạng trong Evidence Table:**
  - **6/7 bài không đánh giá trên bộ PURE** (`Ezzini 2021`, `Intana 2024`, `Ribeiro & Berry 2020`, `Kato & Tsuda 2022`, `Veizaga 2024`, `Rosadini 2017`), chủ yếu dùng dữ liệu nội bộ/NDA hoặc ngôn ngữ ngoài tiếng Anh (tiếng Thái, tiếng Nhật).
  - **Chỉ 1/7 bài chạy trên PURE** (`Šenkýř & Kroha, 2023` trên 18/79 tài liệu `P01–P18`), nhưng chỉ tính điểm chất lượng gộp `Q-Req` mà không tách riêng tỷ lệ `% câu bị gắn cờ mơ hồ` và hoàn toàn không so sánh đối chứng (`không so`).
  - **6/7 bài không có đối chứng giữa hai phương pháp/từ điển** (`C = 0`): ba bài (`Ribeiro & Berry 2020`, `Kato & Tsuda 2022`, `Šenkýř & Kroha 2023`) không có baseline; ba bài (`Intana 2024`, `Veizaga 2024`, `Rosadini 2017`) chỉ đối chiếu với nhãn chuyên gia/VE. Duy nhất `Ezzini et al. (2021)` đạt yếu tố `C`, nhưng chỉ so sánh ngữ liệu miền *Wikipedia vs. BNC* cho mơ hồ cú pháp (CA/PAA), không so sánh hai bộ danh sách từ yếu/từ mơ hồ.
- **Khoảng trống:** Văn học hiện tại chưa có bằng chứng thực nghiệm đối chứng trực tiếp hai bộ từ điển kinh điển — danh sách từ yếu chuẩn **ISO/IEC/IEEE 29148** (đại diện như nhánh luật của `Intana et al., 2024`) và danh sách từ mơ hồ kiểu **Berry / QuARS** (`Ribeiro & Berry, 2020`; `Rosadini et al., 2017`) — trên cùng một tập **PURE** chuẩn hóa.

### Gap 2 — Thiếu đo lường mức độ chồng lấp / đồng thuận liên từ điển (*Jaccard*, *Cohen's $\kappa$*) và thiếu chuẩn hóa đơn vị đo `Prevalence` cấp độ câu *(Trực tiếp trả lời Sub-RQ2)*
- **Hiện trạng trong Evidence Table:**
  - **Đơn vị đo `prevalence` không đồng nhất (cột `Metric` & `Kết quả`):** `Ribeiro & Berry (2020)` đo mật độ theo **số trang** (`1 PA / 15,38 trang`); `Šenkýř & Kroha (2023)` đo bằng chỉ số tổng hợp `Q-Req` và mật độ `IPA/IPS`; `Ezzini et al. (2021)` đo theo **segment** (`21% CA`, `26% PAA`, `57%` đoạn mơ hồ); trong khi chỉ `Intana et al. (2024)` (`10,09%`), `Veizaga et al. (2024)` (`26,5%` passive voice) và `Rosadini et al. (2017)` (`65,2%` câu bị gắn cờ) báo cáo tỷ lệ theo câu/yêu cầu nhưng trên tập dữ liệu riêng không thể so chéo.
  - **0/7 bài** đo lường mức độ chồng lấp và đồng thuận giữa **hai bộ từ điển** khi quét cùng một tập câu yêu cầu (các chỉ số $\kappa$ trong `Ezzini 2021` `κ=0,37/0,78`, `Veizaga 2024` `κ=0,89`, `Rosadini 2017` `k=0,8225` đều đo độ đồng thuận giữa *con người gán nhãn*, chưa bài nào tính **Jaccard similarity** hay **Cohen's $\kappa$** giữa *hai lexicon*).
- **Khoảng trống:** Chưa rõ khi chạy hai bộ từ điển khác nhau trên cùng tập câu PURE, hai bộ từ điển gắn cờ trùng khớp nhau ở mức độ nào (Jaccard, $\kappa$) và sai biệt tập trung ở những nhóm loại từ mơ hồ nào.

### Gap 3 — Độ nhiễu False Positives cao của từ điển từ yếu, thiên lệch miền đơn lẻ và thiếu khả năng tái lập công khai *(Cơ sở thiết kế phương pháp nghiên cứu)*
- **Hiện trạng trong Evidence Table:**
  - **Nhiễu gắn cờ (False Positives) & ranh giới *flagged vs. truly ambiguous*:** `Kato & Tsuda (2022)` đạt `Recall = 100%` nhưng `Precision < 10%` (`F-max = 0,19`); `Rosadini et al. (2017)` dùng 446 vague terms của QuARS chỉ đạt `p^D = 58,46%` (206 FP do đa nghĩa hoặc cụm chuẩn, phải bổ sung stop-phrase mới tăng lên `78,37%`), đồng thời từ điển mở vẫn bỏ sót từ (`"some"`). Điều này khẳng định câu bị từ điển gắn cờ chưa chắc là mơ hồ thật, cần phân tích chính xác **tỷ lệ bị gắn cờ (`flagged prevalence`)**.
  - **Thiên lệch 1 miền/1 tổ chức & biến thiên theo tài liệu:** **5/7 bài** chỉ thử nghiệm trên 1 tổ chức/miền hoặc ngôn ngữ ngoài tiếng Anh (`Rosadini 2017`: đường sắt; `Veizaga 2024`: tài chính; `Ribeiro & Berry 2020`: 1 công ty NDA; `Intana 2024`: tiếng Thái; `Kato & Tsuda 2022`: tiếng Nhật). Đồng thời `Ribeiro & Berry (2020)` cho thấy mật độ dao động rất mạnh giữa các tài liệu (`1/3,33` trang ở R1 vs. `1/56` trang ở R2).
  - **Hạn chế tái lập (cột `Code` & `Tin cậy`):** **5/7 bài có `Code = N/A`**; **2/7 bài** chỉ đạt độ tin cậy **`Vừa (2/4)`** (`Kato & Tsuda 2022` thiếu công thức F-value và thiếu bảng số liệu ở Mục 4.2.3; `Šenkýř & Kroha 2023` không có ground truth hay kiểm chứng P/R).
- **Khoảng trống:** Cần một nghiên cứu định lượng hoàn toàn tái lập được trên tập con **40 tài liệu PURE đóng băng (có random seed)**, sử dụng kiểm định ghép cặp theo từng tài liệu (**Wilcoxon signed-rank test**) để kiểm soát sự khác biệt phong cách viết giữa các SRS đa miền.

---

## 3. Ma trận Truy vết Bằng chứng (`Evidence-to-Gap Traceability`)

| GAP Cá nhân | Bài chứng minh trực tiếp trong `Evidence_Table` | Con số / Dữ liệu trích xuất | Liên kết RQ |
| :--- | :--- | :--- | :--- |
| **Gap 1:** Thiếu đối chứng 2 bộ từ điển (ISO 29148 vs. Berry) trên PURE | `Šenkýř & Kroha (2023)`; `Intana (2024)`; `Ribeiro & Berry (2020)`; `Rosadini (2017)`; `Ezzini (2021)` | 6/7 bài ngoài PURE; 6/7 bài `Đối chứng` không so lexicon (`C=0`); 1/7 bài dùng PURE (`Šenkýř`) chỉ tính `Q-Req` và `không so`. | Main RQ, Sub-RQ1 |
| **Gap 2:** Thiếu đo chồng lấp (Jaccard, $\kappa$) & thiếu chuẩn đơn vị đo cấp câu | `Ribeiro & Berry (2020)`; `Šenkýř & Kroha (2023)`; `Ezzini (2021)`; `Rosadini (2017)` | Đo theo trang (`1/15,38 tr.`), `Q-Req`, segment (`57%`), hoặc % câu trên tập đóng; **0/7 bài** tính Jaccard / $\kappa$ giữa 2 lexicon. | Sub-RQ2 |
| **Gap 3:** Nhiễu FP cao, thiên lệch 1 miền/NDA & thiếu tái lập theo tài liệu | `Kato & Tsuda (2022)`; `Rosadini (2017)`; `Veizaga (2024)`; `Ribeiro & Berry (2020)`; `Intana (2024)` | `P<10%` (`Kato`); `p^D=58,46%` (`Rosadini`); 5/7 bài `Code=N/A`; 5/7 bài 1 miền/ngôn ngữ khác; biến thiên `1/3,33` vs. `1/56` tr. | Study Design (40 PURE, Wilcoxon) |

---

## 4. Định hướng Gợi ý khi Hợp nhất GAP Toàn nhóm (`RT-SWT302-005-G5`)

Sau khi gộp thành `Evidence_Table_merged` (loại trùng giữa các CSDL), nhánh OpenAlex đề xuất chọn **Gap 1 + Gap 2** làm trục chính cho 1 GAP duy nhất của Proposal:
> Chưa có thực nghiệm chuẩn hóa, tái lập được trên bộ dữ liệu công khai **PURE** (đa miền, tiếng Anh) nhằm so sánh trực tiếp **tỷ lệ câu bị gắn cờ (`prevalence %`)**, **kiểm định sai biệt ghép cặp theo tài liệu (Wilcoxon)** và **mức độ đồng thuận/chồng lấp (`Jaccard`, `Cohen's κ`)** giữa danh sách từ yếu **ISO/IEC/IEEE 29148** và danh sách từ mơ hồ kiểu **Berry**.
