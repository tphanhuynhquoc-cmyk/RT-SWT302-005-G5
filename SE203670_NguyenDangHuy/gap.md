# gap.md — Xác định khoảng trống nghiên cứu (RBL-1)

**Đề tài:** Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons
**Nguồn bằng chứng duy nhất:** `evidence-table.md` (7 nghiên cứu: `ACM_002`, `ACM_009`, `ACM_030`, `ACM_050`, `ACM_055`, `ACM_057`, `ACM_065`)
**Ngày lập:** 2026-12-15

> **Quy ước.** Mọi số liệu và nhận định về 7 paper đều lấy từ `evidence-table.md` (cột `Hạn chế`, `Gần RQ`, `Dataset`, `Kết quả` và bảng `Sub-RQ1 / Sub-RQ2`). Các **ước lượng giờ** ở mục 2 và 3.2 là ước lượng kế hoạch của người lập, **không** có trong `evidence-table.md`. Các nguy cơ ở mục 3.1 là giả thuyết cần kiểm chứng, không phải số liệu.
> Ký hiệu: ✔ = paper nêu / thể hiện hạn chế đó; ◐ = giải quyết một phần hoặc nêu gián tiếp; — = không liên quan.

---

## 1. Tổng hợp và sàng lọc hạn chế từ 7 nghiên cứu

### 1.1 Hạn chế trích từ `evidence-table.md`

| Record ID | Tin cậy | Hạn chế (cột `Hạn chế`) | Bổ sung từ bảng Sub-RQ1 / Sub-RQ2 |
|---|---|---|---|
| ACM_002 | Vừa | Dữ liệu nhỏ, SRS Malay; stemming thủ công; từ Berry dịch sang Malay theo nghĩa đen; không dùng PURE | Không dùng PURE; không báo cáo prevalence; so hai lexicon (Haron vs Berry) bằng InfoGain/accuracy, chưa có Jaccard hay kappa |
| ACM_009 | Vừa | Dữ liệu ô tô độc quyền; cân bằng nhân tạo nên không phản ánh prevalence; không có inter-annotator agreement; một LLM duy nhất; track emerging results | Không dùng PURE (dùng QuRE); không prevalence (phân bố gốc không rõ); chỉ một danh mục 23 từ, không so hai lexicon |
| ACM_030 | Vừa | Không chỉ ra từ gây mơ hồ; dữ liệu nhỏ; một chuyên gia gán nhãn; không dùng lexicon hay PURE | Không dùng PURE; tập gán nhãn gần cân bằng (241/242), không prevalence; không đo tỷ lệ gắn cờ, không overlap |
| ACM_050 | Thấp | Không có lexicon tự động; mẫu nhỏ; bối cảnh giáo dục; bài 4 trang | Không dùng PURE (5 câu bơm insulin); không prevalence; không đo tỷ lệ gắn cờ, không overlap |
| ACM_055 | Thấp | Số liệu thực nghiệm chỉ là phân tích sơ bộ, cần kiểm chứng trên tập lớn; chưa đo precision; không dùng PURE | Không dùng PURE; có **một** điểm prevalence sơ bộ 116/1.866 ≈ 6,2% (vague, QuARS); nhiều false positive; không đo overlap |
| ACM_057 | Thấp | Tiếng Malay; 13 chuyên gia, đánh giá chủ quan; không đo prevalence; không dùng PURE | Không dùng PURE; không prevalence; dùng luật POS thay vì lexicon |
| ACM_065 | Thấp | Dữ liệu nhân tạo; từ điển không công bố; p-value cho thấy metric khác chuẩn nhưng tác giả vẫn kết luận validated | Không dùng PURE (30 use case gieo lỗi); tỷ lệ câu gắn cờ chỉ trên dữ liệu gieo lỗi; không đo overlap, nhưng adverb ≈ vagueness và modal verb ≈ weakness dùng chung từ điển |

### 1.2 Ma trận hạn chế × paper (để đếm số paper cùng nêu)

| Mã | Hạn chế | 002 | 009 | 030 | 050 | 055 | 057 | 065 | Số paper |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| H1 | Không dùng PURE | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | **7/7** |
| H2 | Không có prevalence tin cậy trên dữ liệu thực, công khai | ✔ | ✔ | ✔ | ✔ | ◐ | ✔ | ◐ | **5 ✔ + 2 ◐** |
| H3 | Không đo overlap/agreement giữa hai lexicon (Jaccard, kappa) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | **7/7** |
| H4 | Không so sánh trực tiếp Lexicon A vs B | ◐ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | **6 ✔ + 1 ◐** |
| H5 | Thiếu cơ chế gắn cờ từ khoá mơ hồ tự động, minh bạch và công khai | ◐ | — | ✔ | ✔ | — | — | ✔ | **3 ✔ + 1 ◐** |
| H6 | Dữ liệu nhỏ / nhân tạo / độc quyền | ✔ | ✔ | ✔ | ✔ | ◐ | ◐ | ✔ | 5 ✔ + 2 ◐ |
| H7 | Chưa đo precision / false positive của lexicon | — | ◐ | — | — | ✔ | — | — | 1 ✔ + 1 ◐ |
| H8 | Hạn chế đặc thù ngôn ngữ, giáo dục, số LLM, số annotator | ✔ | ✔ | ✔ | ✔ | — | ✔ | ✔ | (ngoài phạm vi) |

Chú giải cho các ô ◐ và ✔ cần lưu ý:
- **H2, ACM_055:** có 116/1.866 ≈ 6,2%, nhưng chỉ là điểm sơ bộ, một lexicon (QuARS), miền đường sắt, và tác giả nói cần kiểm chứng trên tập lớn.
- **H2, ACM_065:** tỷ lệ câu gắn cờ tính trên dữ liệu gieo lỗi, không phản ánh phân bố thực.
- **H4, ACM_002:** là paper duy nhất đối chiếu hai danh sách (Haron vs Berry: 70,44% vs 59,06%, gộp 76,56%), nhưng trên SRS tiếng Malay, Berry dịch nghĩa đen, đo bằng accuracy/InfoGain.
- **H5, ACM_002:** stemming thủ công và dịch từ thủ công làm giảm khả năng tái lập (◐).
- **H5, cách tính 3 paper ✔:** ACM_030 là mô hình ULMFiT không dùng lexicon nên được tính vì không chỉ ra từ gây mơ hồ (không có cơ chế gắn cờ từ khoá); ACM_050 vì review thủ công theo checklist, không tự động; ACM_065 vì từ điển không công bố, không minh bạch.

### 1.3 Áp dụng quy tắc loại trừ

**Quy tắc:** (a) gạch bỏ hạn chế đã được một paper khác trong nhóm giải quyết; (b) bỏ hạn chế ngoài phạm vi đề tài; (c) giữ hạn chế còn tồn đọng và được **≥ 3 paper** cùng nêu → **Gap mạnh**.

| Mã | Hạn chế | Quyết định | Lý do (dựa trên `evidence-table.md`) |
|---|---|---|---|
| H1 | Không dùng PURE | **Giữ → Gap mạnh (7/7)** | Không paper nào dùng PURE; không paper khác giải quyết |
| H2 | Thiếu prevalence tin cậy | **Giữ → Gap mạnh (7/7 thiếu hoặc chỉ sơ bộ)** | ACM_055 chỉ giải quyết một phần (một điểm sơ bộ, một lexicon, miền đường sắt), chưa đủ để gạch |
| H3 | Thiếu overlap/agreement hai lexicon | **Giữ → Gap mạnh (7/7)** | Không paper nào có Jaccard hay kappa |
| H4 | Thiếu so sánh trực tiếp hai lexicon | **Giữ → Gap mạnh (6/7 + 1 một phần)** | ACM_002 giải quyết một phần nhưng chỉ ở tiếng Malay, bằng accuracy/InfoGain, không có overlap |
| H5 | Thiếu cơ chế gắn cờ từ khoá mơ hồ tự động, minh bạch và công khai | **Giữ → Gap mạnh, đúng ngưỡng (3/7: 030, 050, 065; ACM_002 hỗ trợ một phần)** | Ba paper cùng thiếu cơ chế này theo ba cách khác nhau: ACM_030 (mô hình ULMFiT, không dùng lexicon và không chỉ ra từ gây mơ hồ), ACM_050 (review thủ công), ACM_065 (từ điển không công bố). Vì cách diễn đạt không hoàn toàn đồng nhất nên chỉ dùng làm điều kiện phương pháp (xem 2.2 và 3.1, mục 4) |
| H6 | Dữ liệu nhỏ | ~~Gạch bỏ làm gap độc lập~~ | Quy mô cỡ nghìn câu đã có ở ACM_009 (2.111 yêu cầu) và ACM_055 (1.866 yêu cầu); phần còn lại (độc quyền, nhân tạo, không phải PURE) được gộp vào H1/H2 |
| H7 | Chưa đo precision / false positive | ~~Gạch bỏ làm gap độc lập~~ (dùng làm biến kiểm soát) | Chỉ 1 paper nêu rõ (ACM_055, < 3); ACM_009 và ACM_002 đã đo P/R/F1 trong bối cảnh khác, chỉ dùng làm tham chiếu kiểm soát false positive (mục 3.1) |
| H8 | Malay / stemming / giáo dục / một LLM / một annotator / track emerging | ~~Loại (ngoài phạm vi)~~ | Đề tài dùng PURE và quét lexicon, không huấn luyện mô hình, không xử lý tiếng Malay |

Hai ghi chú nhất quán với `evidence-table.md`: cột `Code` là N/A ở cả 7 paper, nên không có mã nguồn để tái dùng hay tái lập đối chứng; và 4/7 paper có độ tin cậy Thấp (ACM_050, ACM_055, ACM_057, ACM_065), 3/7 Vừa, không paper nào Cao.

---

## 2. Phân loại 4 nhóm Gap

| Loại | Gap (phát biểu) | Bằng chứng theo Record ID | Số paper | Mức Gap | Rẻ / Đắt | Giờ xác minh (ước lượng) và cách xác minh |
|---|---|---|:-:|---|---|---|
| **GAP-T** (công nghệ / phương pháp chưa thử) | Chưa có quy trình **lexicon matching tự động, minh bạch, có thể tái lập** để gắn cờ câu yêu cầu mơ hồ trên PURE: một số paper không chỉ ra từ gây mơ hồ hoặc không có lexicon tự động, từ điển không công bố, trong khi cách tiếp cận ML/LLM đo bằng accuracy/F1 | ACM_030 (không chỉ ra từ gây mơ hồ), ACM_050 (không có lexicon tự động), ACM_065 (từ điển không công bố), ACM_002 (◐ stemming và dịch từ thủ công) | 3 (+1 ◐) | **Mạnh, đúng ngưỡng** (3/7) | **Rẻ:** khớp lexicon theo luật bằng script, không huấn luyện. *Đắt (không chọn):* fine-tune hoặc dùng LLM trên PURE kèm gán nhãn thủ công, như ACM_009 và ACM_030 | **≈ 1–2 h.** Với từng paper, đọc lại mục phương pháp và xác nhận (i) lexicon có công khai không, (ii) kết quả có chỉ ra từ/câu bị gắn cờ không; kiểm tra thêm khả năng tải/trích dẫn của lexicon ứng viên |
| **GAP-M** (khía cạnh chưa đo) | Chưa có paper nào đo **prevalence thực tế** của câu bị gắn cờ trên dữ liệu thực, công khai, **và** **overlap/agreement** (Jaccard, Cohen's kappa) giữa hai lexicon. Chỉ có một điểm sơ bộ 116/1.866 ≈ 6,2% (ACM_055); mọi paper khác dùng accuracy/F1/Likert/p-value | **Prevalence:** ACM_002, ACM_009, ACM_030, ACM_050, ACM_057 (không đo); ACM_055 (sơ bộ), ACM_065 (trên dữ liệu gieo lỗi). **Overlap:** 7/7 không đo; ACM_065 chỉ gợi ý trùng lặp cấu trúc (adverb ≈ vagueness, modal verb ≈ weakness) | 7 | **Mạnh** (7/7) | **Rẻ:** Sub-RQ1 = số câu gắn cờ / tổng số câu cho từng lexicon; Sub-RQ2 = Jaccard + Cohen's kappa trên tập câu gắn cờ. *Đắt:* gán nhãn ground truth thủ công để tính precision/recall | **≈ 2–3 h.** Quét cột `Metric` và `Kết quả` của 7 record xác nhận không có Jaccard/kappa và không có prevalence trên dữ liệu thực; tìm lại từ khoá "Jaccard", "kappa", "lexicon overlap" trên toàn bộ tập bản ghi sàng lọc ban đầu của nhóm |
| **GAP-D** (dữ liệu / quy mô còn thiếu) | **Không paper nào dùng PURE.** Dữ liệu các paper là SRS Malay (ACM_002, ACM_057), yêu cầu ô tô độc quyền (ACM_009), 16 SRS (ACM_030), 5 câu bơm insulin (ACM_050), yêu cầu đường sắt (ACM_055), use case gieo lỗi (ACM_065) | 7/7: ACM_002, ACM_009, ACM_030, ACM_050, ACM_055, ACM_057, ACM_065 (cột `Dataset` và bảng `Dùng PURE?` đều là "Không") | 7 | **Mạnh** (7/7) | **Rẻ:** PURE là dataset công khai, dùng trực tiếp. *Đắt:* thu thập hay gán nhãn SRS riêng như ACM_002, ACM_030, ACM_009 | **≈ 1–2 h.** Đối chiếu cột `Dataset` (đã thể hiện 0/7 PURE) và chạy lại truy vấn "PURE" trên toàn bộ record ban đầu và một nguồn ngoài ACM (ví dụ Google Scholar) để loại trừ bỏ sót |
| **GAP-C** (đối chứng chưa được so) | Chưa có so sánh trực tiếp **Lexicon A vs Lexicon B** trên cùng một kho yêu cầu công khai bằng prevalence và overlap. ACM_002 là so sánh duy nhất (Haron vs Berry), nhưng trên SRS Malay, Berry dịch nghĩa đen, đo bằng accuracy/InfoGain | **Không so lexicon:** ACM_009 (1 danh mục 23 từ), ACM_030, ACM_050, ACM_055 (chỉ QuARS), ACM_057, ACM_065 (1 dictionary). **So một phần:** ACM_002 (chỉ Haron 70,44%, chỉ Berry 59,06%, gộp 76,56%) | 6 (+1 ◐) | **Mạnh** (6/7 + 1 một phần) | **Rẻ:** chạy hai lexicon công khai sẵn có trên cùng PURE, cùng quy tắc tách câu. *Đắt:* dựng hai bộ nhãn độc lập để so | **≈ 1–2 h.** Đọc toàn văn ACM_002 để xác nhận chỉ báo cáo accuracy/InfoGain, không có overlap; xác nhận 6 paper còn lại chỉ dùng ≤ 1 lexicon |

### 2.1 Bảng đối chiếu chéo theo Record ID (để kiểm chứng với `evidence-table.md`)

| Record ID | Tin cậy | GAP-D: dữ liệu | GAP-M: prevalence | GAP-M: overlap | GAP-C: so hai lexicon | GAP-T |
|---|---|---|---|---|---|---|
| ACM_002 | Vừa | Không PURE (SRS Malay, 180 yêu cầu) | Không (O: accuracy/InfoGain) | Chưa Jaccard/kappa | ◐ Haron vs Berry (Malay; Berry dịch nghĩa đen) | ◐ stemming thủ công |
| ACM_009 | Vừa | Không PURE (QuRE, 2.111 yêu cầu) | Không (undersample 633/633) | Không | Không (1 danh mục 23 từ; so BERT vs LLM) | — |
| ACM_030 | Vừa | Không PURE (16 SRS, 1.460 yêu cầu) | Không (241/242) | Không | Không (không lexicon) | ✔ không chỉ ra từ gây mơ hồ |
| ACM_050 | Thấp | Không PURE (5 câu) | Không | Không | Không (checklist thủ công) | ✔ không có lexicon tự động |
| ACM_055 | Thấp | Không PURE (1.866 yêu cầu đường sắt) | ◐ 116/1.866 ≈ 6,2% (sơ bộ) | Không | Không (chỉ QuARS) | — |
| ACM_057 | Thấp | Không PURE (10 yêu cầu Malay) | Không | Không | Không (luật POS) | — |
| ACM_065 | Thấp | Không PURE (30 use case gieo lỗi) | ◐ tỷ lệ câu gắn cờ trên dữ liệu gieo lỗi | Không đo (gợi ý trùng từ điển) | Không (1 dictionary, 6 loại smell) | ✔ từ điển không công bố |

### 2.2 Gap được chọn cho đề tài

Hướng chọn là **dạng rẻ** của GAP-D + GAP-M + GAP-C: chạy hai lexicon công khai trên PURE, báo cáo prevalence (Sub-RQ1) và overlap/agreement (Sub-RQ2). GAP-T được dùng như điều kiện phương pháp (pipeline minh bạch, mở mã), không phải đóng góp chính, vì chỉ đạt đúng ngưỡng 3 paper và hạn chế không hoàn toàn đồng nhất.

---

## 3. Kiểm tra phản chứng (Counter-evidence) và đánh giá tính khả thi

### 3.1 Luận điểm phản biện tiềm ẩn và cách kiểm soát

| # | Luận điểm phản biện | Cơ sở trong `evidence-table.md` | Cách kiểm soát |
|---|---|---|---|
| 1 | **Chuẩn hoá tách câu / đơn vị phân tích trên PURE.** Prevalence phụ thuộc mẫu số (câu hay yêu cầu); kết quả có thể là hệ quả của cách tách câu, không phải của lexicon | Các paper dùng đơn vị khác nhau: ACM_055 tính trên yêu cầu (116/1.866), ACM_065 tính trên câu, nên chưa có chuẩn chung. Rủi ro riêng với PURE chưa được paper nào kiểm chứng (giả thuyết cần kiểm tra) | Cố định **một** quy tắc tách câu cho cả hai lexicon; ghi rõ quy tắc và mẫu số; báo cáo thêm một biến thể tách câu (độ nhạy); kiểm tra thủ công một mẫu nhỏ câu tách sai; công bố script |
| 2 | **Độ phủ từ vựng vs chồng lấn thực sự.** Overlap thấp có thể chỉ do hai lexicon khác kích thước hay khác loại từ, không phải khác về khái niệm mơ hồ | ACM_002: gộp 76,56% so với 70,44% (Haron) và 59,06% (Berry) gợi ý hai danh sách không trùng hoàn toàn, nhưng đo bằng accuracy chứ không bằng overlap. ACM_065: adverb ≈ vagueness và modal verb ≈ weakness cùng từ điển, tức trùng lặp có thể do cấu trúc | Báo cáo kích thước từng lexicon; chuẩn hoá (lowercase, lemmatization/stemming) trước khi so; tính overlap theo mức từ khoá **và** mức câu; phân tầng theo loại từ (vague, weak, modal...); dùng thêm độ đo không nhạy kích thước (ví dụ overlap coefficient) bên cạnh Jaccard và kappa |
| 3 | **False positive của lexicon.** Câu "bị gắn cờ" chưa chắc mơ hồ, nên prevalence chỉ là cận trên | ACM_055: "nhiều false positive", phải nhờ chuyên gia loại; ACM_009: cần phân biệt weak word thực sự là defect với trường hợp vô hại | Diễn đạt kết quả là **prevalence của câu bị gắn cờ**, không phải "câu mơ hồ"; kiểm tra thủ công một mẫu ngẫu nhiên có phân tầng để ước lượng tỷ lệ false positive, báo cáo cùng khoảng tin cậy; không so trực tiếp số liệu với 6,2% của ACM_055 vì khác miền và khác lexicon |
| 4 | **Gap có thể chỉ phản ánh 7 paper đã chọn** (absence of evidence), nhất là GAP-T đúng ngưỡng 3 và 4/7 paper độ tin cậy Thấp | Cả 7 record đều N/A ở cột `Code`; không có Tin cậy Cao | Chạy lại tìm kiếm "PURE + lexicon" trên toàn bộ record ban đầu và một nguồn ngoài ACM trước khi chốt; phát biểu gap ở mức "chưa thấy trong tổng quan", không khẳng định tuyệt đối |
| 5 | **Lexicon A/B có thể không công khai hay không dùng được** | ACM_065: từ điển không công bố. `evidence-table.md` cũng không cho biết lexicon QuARS (ACM_055) hay hai danh sách Haron/Berry (ACM_002) có tải được không | Chỉ chọn lexicon có nguồn công khai và trích dẫn được; ghi phiên bản lexicon và cách tải; nếu một lexicon không công khai, chọn lexicon thay thế và ghi rõ trong phương pháp; trước khi viết RBL-3, chốt đích danh tên hai lexicon (ứng viên đã xuất hiện trong bảng: Haron et al. và Berry et al. ở ACM_002, từ điển QuARS ở ACM_055) |

### 3.2 Đánh giá tính khả thi

| Tiêu chí | Đánh giá | Căn cứ / rủi ro |
|---|---|---|
| **Dữ liệu** | **Cao** | PURE là dataset công khai (theo yêu cầu đề tài); không cần thu thập hay gán nhãn mới. Rủi ro: quy tắc tách câu (3.1, mục 1) |
| **Công cụ** | **Cao** | Khớp lexicon theo luật bằng script; không huấn luyện mô hình, không cần GPU. Tính Jaccard và kappa là phép tính tiêu chuẩn. Rủi ro: lexicon A/B phải công khai (3.1, mục 5) |
| **Thời gian** (ước lượng kế hoạch) | **Khả thi trong ≈ 18–25 h** | Xác minh 4 gap ≈ 5–9 h (mục 2); chuẩn bị dữ liệu và tách câu ≈ 4–6 h; cài đặt và chạy hai lexicon ≈ 4–6 h; tính prevalence, Jaccard, kappa ≈ 2–3 h; kiểm tra thủ công mẫu false positive ≈ 4–6 h; có thể chạy song song một phần nên tổng thực tế có thể thấp hơn |
| **Khả năng tái lập** | **Trung bình–Cao, cần chủ động** | Cả 7 paper có `Code` = N/A và ACM_065 không công bố từ điển, nên không có mã nguồn đối chứng. Cần công bố: phiên bản lexicon, quy tắc tách câu, script, seed lấy mẫu, danh sách câu bị gắn cờ |
| **Rủi ro chính** | Trung bình | Prevalence là cận trên do false positive; overlap bị ảnh hưởng bởi kích thước lexicon; cần kiểm soát bằng 3.1 |

---

## 4. Đoạn tổng hợp Gap cho Proposal (RBL-3)

**Tiếng Việt**

Trong 7 nghiên cứu được đưa vào tổng quan tài liệu, không nghiên cứu nào sử dụng PURE (0/7) và không nghiên cứu nào báo cáo prevalence của câu yêu cầu bị gắn cờ mơ hồ trên dữ liệu thực, công khai ở mức đủ tin cậy: chỉ có một điểm dữ liệu sơ bộ (116/1.866 yêu cầu, ≈ 6,2% bị gắn cờ vague theo từ điển QuARS; ACM_055) mà chính các tác giả cho rằng cần kiểm chứng trên tập lớn hơn, trong khi các nghiên cứu còn lại dùng tập cân bằng nhân tạo, dữ liệu gieo lỗi hoặc đánh giá bằng accuracy/F1 thay vì prevalence (ACM_009, ACM_030, ACM_065). Về lexicon, chỉ ACM_002 đối chiếu hai danh sách từ mơ hồ (Haron et al. và Berry et al.), song trên SRS tiếng Malay và bằng accuracy/InfoGain chứ không bằng mức chồng lấn (Jaccard, kappa); các nghiên cứu khác chỉ dùng một lexicon hoặc không dùng lexicon. Do đó, vẫn thiếu bằng chứng về việc tỷ lệ câu bị gắn cờ và mức đồng thuận giữa các lexicon thay đổi ra sao khi cùng một kho yêu cầu công khai được quét bằng hai lexicon. Nghiên cứu này lấp khoảng trống đó bằng cách đo prevalence của câu bị gắn cờ (Sub-RQ1) và overlap/agreement giữa hai lexicon (Sub-RQ2) trên PURE, theo hướng chi phí thấp, dựa trên dữ liệu công khai và có thể tái lập.

**English**

Across the seven studies included in the literature review, none uses PURE (0/7), and none reports the prevalence of flagged ambiguous requirement sentences on real, publicly available data with sufficient reliability: the only data point is preliminary (116 of 1,866 requirements, about 6.2% flagged as vague by the QuARS dictionary; ACM_055), which the authors themselves say needs validation on a larger set, while the remaining studies rely on artificially balanced sets, seeded-defect data, or accuracy/F1 rather than prevalence (ACM_009, ACM_030, ACM_065). With respect to lexicons, only ACM_002 contrasts two ambiguity word lists (Haron et al. and Berry et al.), but it does so on Malay-language SRS documents and via accuracy/InfoGain rather than overlap measures (Jaccard, kappa); the other studies use a single lexicon or none. Evidence is therefore still missing on how the proportion of flagged sentences and the agreement between lexicons change when the same public requirements corpus is scanned with two lexicons. This study addresses that gap by measuring the prevalence of flagged sentences (Sub-RQ1) and the overlap/agreement between two lexicons (Sub-RQ2) on PURE, using a low-cost, publicly data-based and reproducible design.

---

> **Việc cần làm trước khi chuyển sang Proposal (RBL-3):** đoạn trên còn dùng cách gọi chung "hai lexicon" / "two lexicons". Khi chốt phương pháp, thay bằng tên đích danh hai lexicon công khai đã chọn (xem 3.1, mục 5) và dùng nhất quán trong toàn bộ Proposal.

*Kiểm chứng chéo: mục 1.1 và 2.1 đi theo đúng thứ tự Record ID trong `evidence-table.md`; mọi số liệu trích (180, 2.111, 1.460, 241/242, 1.866, 116, ≈ 6,2%, 70,44%, 59,06%, 76,56%, 633/633, 23 từ) lấy trực tiếp từ bảng đó.*
