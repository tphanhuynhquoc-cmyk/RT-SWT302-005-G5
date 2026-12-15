# Kiểm chứng RQ — SP27-W3-03

## 1. RQ (nguyên văn trên thẻ) + PICO

- **Main RQ (nguyên văn trên thẻ):** When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?
- **Sub-RQ1:** What proportion of requirement sentences across the PURE dataset is flagged as ambiguous by Lexicon A compared to Lexicon B?
- **Sub-RQ2:** What is the degree of agreement and overlap (e.g., Jaccard similarity, Cohen's kappa, or category-level discrepancy) between the two lexicons when flagging ambiguous requirements?

### PICO:
- **P (Population):** 40 trong 79 tài liệu yêu cầu ngôn ngữ tự nhiên được đóng băng từ bộ dữ liệu PURE, chọn ngẫu nhiên bằng seed 42.
- **I (Intervention):** Quét tự động bằng danh sách từ yếu theo chuẩn ISO/IEC/IEEE 29148:2011 (công cụ rule-based NLP, không dùng AI).
- **C (Comparison):** Quét tự động bằng danh sách từ mơ hồ kiểu Berry (dựa trên Berry et al. 2003, SREE, Ribeiro & Berry 2020; không dùng AI), chạy trên cùng tập câu.
- **O (Outcome):** Tỷ lệ câu yêu cầu bị gắn cờ mơ hồ trên mỗi tài liệu (prevalence %), hệ số tương đồng Jaccard, hệ số đồng thuận Cohen's kappa.

---

## 2. Bằng chứng làm nền (tóm tắt rq-evidence-map.md, N = 28 paper)

Nhóm đã tổng hợp bảng bằng chứng gộp từ 5 cơ sở dữ liệu (OpenAlex, Semantic Scholar, Google Scholar, ACM, IEEE) với N = 28 paper độc nhất sau khi lọc trùng. Tóm tắt 5 cổng kiểm tra:

- **P1:** Có 28 paper included (vượt mức tối thiểu > 12 paper khi k >= 3).
- **P2:** 28/28 paper (100%) có ghi rõ công cụ hoặc kỹ thuật NLP được dùng.
- **P3:** 26/28 paper (92,8%) có số liệu kết quả định lượng rõ ràng.
- **P4:** 28/28 paper (100%) có trích xuất mục hạn chế từ bài báo.
- **P5:** Nêu rõ các metric đo lường: prevalence %, Jaccard, Cohen's kappa, precision, recall.

---

## 3. Phản chứng tổng hợp mọi nguồn

Nhãn tính mới của nhóm: new (nhãn trên thẻ: new), lý do: Đề tài khác paper gần nhất ở 3 yếu tố P, I và O (dữ liệu PURE mở thay vì dữ liệu đóng 1 miền; từ điển ISO 29148 thay vì QuARS; đo độ trùng Jaccard/kappa thay vì chỉ đo riêng lẻ). Chưa có bài nào so sánh trực tiếp 2 từ điển này trên cùng tập dữ liệu PURE.

Paper gần nhất: Ferrari et al. (2018) (giống RQ chốt 1/4 yếu tố: giống C, khác P, I, O)

| Yếu tố | Paper gần nhất | RQ nhóm | Khác ở đâu, căn cứ (bằng chứng gap / lý do đổi theo) |
| :---: | :--- | :--- | :--- |
| **P** | 1.866 yêu cầu công nghiệp ngành đường sắt (dữ liệu đóng, bảo mật NDA) | 40 tài liệu SRS đóng băng từ bộ dữ liệu công khai PURE | Khác P (GAP-D): Paper gần nhất chỉ chạy trên 1 miền hẹp đường sắt và dữ liệu đóng. PURE là dữ liệu mở, đa dạng miền (y tế, viễn thông, vũ trụ...). |
| **I** | Các mẫu luật NLP dựa trên danh mục từ của công cụ QuARS | Quét tự động bằng danh mục từ yếu chuẩn ISO/IEC/IEEE 29148 | Khác I (GAP-T): Paper gần nhất dùng QuARS. Nhóm dùng chuẩn quốc tế ISO/IEC/IEEE 29148 vì đây là chuẩn kỹ nghệ phổ biến chưa được đối chứng với Berry. |
| **C** | 10 danh sách từ điển của công cụ SREE (kiểu Berry) | = | Giống C: Cùng dùng danh mục từ mơ hồ kiểu Berry làm mốc đối chứng. |
| **O** | Đo Precision, Recall và tỷ lệ gắn cờ đơn lẻ của từng công cụ | Đo prevalence (%), Jaccard similarity, Cohen's kappa | Khác O (GAP-M): Paper gần nhất không đo độ trùng lặp Jaccard hay độ đồng thuận kappa giữa 2 từ điển trên cùng tập câu. |

---

## 4. Khả thi của từng gap đang cân nhắc (Bước 3)

### Phần A: RQ kiểm định được không (ghi nguyên văn, không chỉ Đạt)

| Tiêu chí | Gap A | Chấm | Gap B (nếu có) | Chấm |
| :--- | :--- | :---: | :--- | :---: |
| **Metric (O): tên, công thức, công cụ tính** | Tên: Tỷ lệ câu bị gắn cờ (prevalence %). Công thức: P(d_i) = (Số câu bị gắn cờ / Tổng số câu) * 100%. Công cụ: Script Python dùng thư viện spaCy và regex. | Đạt | Tên: Hệ số Jaccard và Cohen's kappa. Công thức: J = \|A ∩ B\| / \|A ∪ B\|; kappa tính theo ma trận 2x2. Công cụ: Thư viện scikit-learn trong Python. | Đạt |
| **Đối tượng so sánh (C), ghép cặp hay không** | So sánh Lexicon ISO 29148 với Lexicon Berry. Dữ liệu ghép cặp: 40 cặp giá trị prevalence trên cùng 40 tài liệu PURE. | Đạt | So sánh kết quả gán nhãn của 2 từ điển. Dữ liệu ghép cặp: Cặp nhãn (0 hoặc 1) của 2 từ điển trên từng câu yêu cầu. | Đạt |
| **H0 / H1 (đại lượng, một hay hai phía), kiểm định** | Đại lượng: Trung vị hiệu số prevalence giữa 2 từ điển. H0: Median(D) = 0; H1: Median(D) != 0 (hai phía). Kiểm định Wilcoxon signed-rank. | Đạt | Đại lượng: Tỷ lệ câu bất đồng giữa 2 từ điển. H0: p01 = p10; H1: p01 != p10 (hai phía). Kiểm định McNemar trên ma trận 2x2. | Đạt |
| **Ngưỡng / chênh lệch đáng quan tâm: Case 1/2/3, nguồn** | Case 1: Mức ý nghĩa alpha = 0,05 theo chuẩn kỹ nghệ phần mềm (Wohlin et al., 2012). Chênh lệch đáng quan tâm delta >= 5% dựa theo phương sai của bài Ezzini et al. (2021). | Đạt | Case 1: Thang đánh giá Landis & Koch (1977). Mức ý nghĩa alpha = 0,05. Ngưỡng Jaccard < 0,40 thể hiện 2 từ điển bắt chéo các lỗi khác nhau. | Đạt |
| **N có / N cần (dz hoặc p0 → p1), số mục pilot đã tách** | N có: 40 tài liệu PURE. N cần: Tra bảng Wilcoxon hai phía (alpha = 0,05, power = 0,8, effect size = 0,5) cần tối thiểu N >= 35. N có (40) > N cần (35). Đã tách riêng 8 tài liệu pilot. | Đạt | N có: Khoảng 25.000 câu từ 40 tài liệu PURE. N cần: Kiểm định McNemar chỉ cần số câu bất đồng >= 100. Khoảng 25.000 câu là dư mẫu. Đã tách 8 tài liệu pilot. | Đạt |

### Phần B: đủ nguồn lực không

| Tiêu chí | Gap A: số của nhóm | Chấm | Gap B (nếu có): số của nhóm | Chấm |
| :--- | :--- | :---: | :--- | :---: |
| **Dataset** | Bộ PURE (79 tài liệu SRS) có sẵn miễn phí, đã tải về máy. Đã chọn sẵn 40 tài liệu chính thức bằng seed 42. | Đạt | Dùng chung tập câu từ 40 tài liệu PURE của Gap A, không cần tìm thêm dữ liệu. | Đạt |
| **API / Tool** | Dùng Python, spaCy, scipy, pandas. Toàn bộ là mã nguồn mở miễn phí, chi phí 0 đồng. | Đạt | Dùng scikit-learn có sẵn trong Python để tính Jaccard và kappa. Chi phí 0 đồng. | Đạt |
| **Tính toán** | Chạy trên máy tính cá nhân hoặc Google Colab miễn phí. Quét 40 tài liệu mất khoảng 2 đến 3 phút. | Đạt | Tính toán ma trận 2x2 và kiểm định mất chưa tới 10 giây trên máy tính thường. | Đạt |
| **Ground truth / IAA** | Không cần nhãn tay toàn bộ vì đo prevalence tự động. Chỉ pilot kiểm tra bộ tách câu: 150 câu mẫu, 2 người làm độc lập (kappa >= 0,80). | Đạt | Thẩm định mẫu ngẫu nhiên 120 câu bị gắn cờ (40 câu cả hai bắt, 40 câu chỉ ISO bắt, 40 câu chỉ Berry bắt) do 2 người làm (kappa >= 0,70). Tốn khoảng 3 giờ/người. | Đạt |
| **Đối chứng** | Chạy đối chứng song song 2 từ điển bằng code trên cùng tập dữ liệu, không cần tìm đối tượng ngoài. | Đạt | Bảng đối chứng sinh tự động từ kết quả quét của Gap A. | Đạt |
| **Code base** | Đã viết sẵn khung code quét từ điển và test thử chạy tốt trên file dữ liệu mẫu. | Đạt | Đã viết sẵn đoạn code tính Jaccard và chạy kiểm định McNemar. | Đạt |
| **Kỹ năng** | 5 người trong nhóm đều biết Python, xử lý bảng dữ liệu và NLP cơ bản; đã test thử trên Colab. | Đạt | Đã hiểu rõ công thức kiểm định và biết dùng thư viện scipy để chạy lệnh. | Đạt |
| **Thời gian** | Dự kiến chạy thực nghiệm trong 1 tuần (Tuần 8-9), còn dư 1 tuần dự phòng trước hạn nộp Tuần 10. | Đạt | Chạy phân tích song song ngay sau khi Gap A có kết quả quét. | Đạt |

Đếm: A = Phần A 0 loi / 0 canh bao, Phần B 0 loi / 0 canh bao; B = Phần A 0 loi / 0 canh bao, Phần B 0 loi / 0 canh bao -> An toàn  
Gap chọn: Cả Gap A và Gap B, vì hai gap này bổ trợ cho nhau trên cùng một đợt chạy thực nghiệm và cùng tập 40 tài liệu PURE mà không tốn thêm tài nguyên hay thời gian.  
Việc xử lý từng canh bao của gap chọn (cả hai phần): Không có cảnh báo nào.

---

## 5. Gap mà RQ lấp (kết quả Bước 2)

Gap RQ ban đầu (1 câu, ghi TRƯỚC khi đếm, không sửa lại): "Chưa ai đối chứng trực tiếp danh sách từ yếu chuẩn ISO/IEC/IEEE 29148 (I) so với danh sách từ mơ hồ kiểu Berry (C) để đo tỷ lệ câu bị gắn cờ (prevalence %) và độ chồng lấp Jaccard/kappa (O) trên tập 40 tài liệu đa miền của bộ dữ liệu công khai PURE (P)."  
Loại: GAP-C

| Hạn chế | Paper nêu | Paper đã giải quyết | Còn lại | Mạnh/yếu | Loại |
| :--- | :--- | :--- | :---: | :---: | :---: |
| Chưa đối chứng trực tiếp giữa từ điển chuẩn ISO 29148 và từ điển Berry trên cùng tập dữ liệu. | #2 Intana (2024), #3 Ribeiro (2020), #4 Kato (2022), #7 Rosadini (2017), #12 Ferrari (2017) | Không có (#8 chỉ so QuARS vs SREE; #16 dùng ML so từ điển tiếng Malay) | 5 paper | Mạnh | GAP-C |
| Thiếu đo lường mức độ chồng lấp (Jaccard) và đồng thuận (kappa) giữa các bộ từ điển trên từng câu. | #1 Ezzini (2021), #3 Ribeiro (2020), #6 Šenkýř (2023), #7 Rosadini (2017), #8 Ferrari (2018), #11 Fantechi (2023) | Không có (chưa bài nào đo Jaccard hay kappa giữa 2 từ điển) | 6 paper | Mạnh | GAP-M |
| Đánh giá trên dữ liệu đóng, dữ liệu 1 miền hoặc chỉ dùng tập con rất nhỏ của PURE. | #3 Ribeiro (2020), #5 Veizaga (2024), #6 Šenkýř (2023), #7 Rosadini (2017), #9 Zakeri (2024), #10 Pereira (2026) | Không có (#6 chỉ dùng 18 tài liệu; #9 dùng 6 dự án; #10 dùng 3 tài liệu) | 6 paper | Mạnh | GAP-D |
| Từ điển mở sinh nhiều cảnh báo giả (Precision thấp), câu bị gắn cờ chưa chắc là câu mơ hồ thật. | #4 Kato (2022), #7 Rosadini (2017), #8 Ferrari (2018), #9 Zakeri (2024), #10 Pereira (2026) | Không có (các công cụ đều chấp nhận cảnh báo giả để giữ Recall cao) | 5 paper | Mạnh | GAP-T |
| Dữ liệu thử nghiệm nhỏ dưới 200 câu yêu cầu. | #2 Intana (2024), #16 Osman (2018), #23 Zahrin (2024) | Đã giải quyết bởi #1 (5.156 câu), #3 (12.054 câu), #5 (2.725 câu), #7 (1.866 câu), #27 (14.242 câu) | 0 paper | Đã giải quyết, gạch | GAP-D |

Gap RQ ban đầu rơi vào: khớp gap mạnh

Phát biểu gap:
- Gap A (loại GAP-C): Trong 28 paper, 5 paper (Intana et al. 2024, Ribeiro & Berry 2020, Kato & Tsuda 2022, Rosadini et al. 2017, Ferrari et al. 2017) cùng nêu hạn chế là chỉ thử nghiệm đơn lẻ một từ điển mà chưa đối chứng trực tiếp giữa từ điển chuẩn ISO/IEC/IEEE 29148 và từ điển kiểu Berry; không paper nào trong bảng giải quyết.  
  RQ lấp gap A (P/I/C/O, O đo được bằng số): When scanning 40 frozen requirements documents from PURE (P), does an ISO/IEC/IEEE 29148 weak-word list (I) flag a different prevalence (%) of ambiguous requirement sentences (O) than a Berry-style vague-word list (C)?  
  Khác RQ ban đầu ở: Giữ nguyên, không thay đổi.
- Gap B (loại GAP-M): Trong 28 paper, 6 paper (Ezzini et al. 2021, Ribeiro & Berry 2020, Šenkýř & Kroha 2023, Rosadini et al. 2017, Ferrari et al. 2018, Fantechi et al. 2023) cùng nêu hạn chế là thiếu các chỉ số đo lường mức độ chồng lấp và đồng thuận giữa các bộ từ điển; không paper nào trong bảng giải quyết.  
  RQ nháp: What is the degree of agreement and overlap between the ISO 29148 lexicon and the Berry lexicon when flagging ambiguous requirements in PURE?

Lợi ích nếu lấp gap:
- Nhóm muốn biết tỷ lệ câu bị gắn cờ giữa ISO 29148 và Berry khác biệt bao nhiêu % trên 40 tài liệu PURE, để giúp kỹ sư yêu cầu và quản lý chất lượng quyết định nên chọn bộ từ điển nào khi quét lỗi tự động; nếu kết quả cho thấy một từ điển có độ bao phủ cao hơn hẳn thì họ ưu tiên dùng từ điển đó; nếu chưa thấy khác biệt thì họ có thể dùng bộ từ điển gọn hơn để tiết kiệm thời gian soát lỗi.
- Nhóm muốn biết mức độ trùng lặp Jaccard và Cohen's kappa giữa hai từ điển là bao nhiêu, để giúp người phát triển công cụ hiểu rõ hai từ điển bắt cùng một tập câu hay bắt chéo các lỗi khác nhau; nếu trùng lặp thấp thì nhóm kỹ sư sẽ kết hợp cả hai từ điển để tăng độ bao phủ; nếu trùng lặp rất cao thì chỉ cần chọn một từ điển đại diện.

Vì sao gap còn trống:
- Với Gap A: Vì chuẩn ISO 29148 do các tổ chức công nghiệp xây dựng để nghiệm thu tài liệu, còn từ điển Berry xuất phát từ nghiên cứu hàn lâm của các trường đại học, hai hướng này phát triển độc lập và chưa có ai ghép thử cả hai lên cùng một bộ dữ liệu chuẩn như PURE.
- Với Gap B: Các nghiên cứu trước chỉ tập trung so sánh công cụ tự động với nhãn của con người để tính Precision/Recall, chưa chú ý đo mức độ tương đồng trực tiếp giữa hai bộ từ điển với nhau.

---

## 6. Quyết định: giữ RQ / đổi I hoặc C (đã báo giảng viên ngày 15/12/2026)

- **Quyết định:** Giữ nguyên RQ ban đầu.
- **Lý do:**
  1. RQ ban đầu khớp chính xác với 2 gap mạnh được nhiều bài báo ghi nhận (GAP-C và GAP-M).
  2. Bảng A đạt An toàn, bài toán có kiểm định thống kê rõ ràng (Wilcoxon signed-rank và McNemar), cỡ mẫu N = 40 tài liệu PURE đủ công suất thống kê.
  3. Bảng B đạt An toàn, dữ liệu PURE đã có sẵn, công cụ Python hoàn toàn miễn phí, nhóm tự chủ được kỹ năng và thời gian thực hiện.
