# Research Proposal: Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons

**Nhóm:** RT-SWT302-005-G5  
**Thành viên:** 
Lê Hồng Đăng Khoa (SE203548)
Nguyễn Phú An (SE190329)
Nguyễn Phước Việt (SE203446)
Nguyễn Đăng Huy (SE203670)
Phan Huỳnh Quốc Thái (SE205325)  
**Giảng viên hướng dẫn:** Lê Thị Quỳnh Chi

**Topic code:** SP27-W3-03 | **Ngày nộp:** 2026-12-16 | **Version:** 1.0  
**Xung đột lợi ích và hỗ trợ:** Không có (nghiên cứu độc lập sử dụng mã nguồn mở và bộ dữ liệu công khai PURE).

## §1. Giới thiệu sơ lược nghiên cứu
Tài liệu đặc tả yêu cầu phần mềm (SRS) viết bằng ngôn ngữ tự nhiên thường chứa nhiều từ ngữ mơ hồ và từ yếu gây hiểu lầm nghiêm trọng trong phát triển phần mềm. Hiện chưa rõ mức độ khác biệt và độ trùng lặp giữa hai trường phái kiểm soát từ ngữ phổ biến (chuẩn công nghiệp ISO/IEC/IEEE 29148 và trường phái Berry) trên cùng một tập dữ liệu mở đa miền. Nghiên cứu này nhằm trả lời: Khi quét 40 tài liệu SRS đóng băng từ bộ dữ liệu PURE, danh sách từ yếu ISO/IEC/IEEE 29148 có gắn cờ tỷ lệ phần trăm câu yêu cầu mơ hồ khác biệt so với danh sách từ mơ hồ kiểu Berry hay không? Nhóm thực hiện quét tự động song song hai bộ từ điển trên 40 tài liệu PURE (tiếng Anh) bằng Python/spaCy tất định (lặp 3 lần), đo tỷ lệ câu bị gắn cờ (flagged prevalence %), hệ số Jaccard, Cohen's kappa và kiểm định ghép cặp Wilcoxon signed-rank (α = 0,05) kết hợp kiểm định McNemar cấp câu. Kết quả cung cấp bằng chứng thực nghiệm định lượng giúp kỹ sư yêu cầu chọn lựa hoặc kết hợp bộ từ điển tối ưu; toàn bộ 40 tài liệu, danh mục từ và mã nguồn được công khai minh bạch.
*Từ khóa:* Requirements Engineering, Lexical Ambiguity, Weak Words, ISO/IEC/IEEE 29148, Berry Lexicon, PURE Dataset.

## §2. Problem Statement
Trong 28 nghiên cứu tổng hợp từ 5 CSDL, các kỹ thuật quét từ vựng và luật NLP đã được áp dụng rộng rãi. Ribeiro & Berry (2020) quét 5 bộ từ điển từ khóa chỉ báo mơ hồ dai dẳng trên 3 SRS công nghiệp (12.054 câu) nhưng bị ràng buộc bởi thỏa thuận bảo mật (NDA). Intana et al. (2024) áp dụng chuẩn ISO/IEC/IEEE 29148:2011 để phát hiện 4 loại mơ hồ nhưng chỉ thử nghiệm trên 250 câu SRS tiếng Thái và không có đối chứng liên từ điển. Ferrari et al. (2018) đối chứng QuARS và SREE (kiểu Berry) trên 1.866 yêu cầu đường sắt Alstom, ghi nhận SREE gắn cờ 5,45% câu nhưng dữ liệu đóng và không dùng chuẩn ISO 29148. Šenkýř & Kroha (2023) chạy công cụ TEMOS trên 18 tài liệu PURE (P01–P18) nhưng chỉ tính điểm gộp Q-Req và không so sánh các từ điển từ yếu.

Khoảng trống nghiên cứu chốt: Trong 28 paper đã xem xét, chỉ 3/28 paper thử nghiệm trên tập con nhỏ của PURE và 0/28 paper thực hiện đối chứng định lượng trực tiếp giữa danh sách từ yếu chuẩn ISO/IEC/IEEE 29148 và danh sách từ mơ hồ kiểu Berry trên cùng một tập mẫu 40 tài liệu PURE đa miền; đồng thời 0/28 paper đo lường độ chồng lấp Jaccard hay Cohen's κ giữa hai từ điển cấp câu.

Lợi ích nếu lấp gap: Nhóm muốn biết tỷ lệ câu bị gắn cờ giữa ISO 29148 và Berry khác biệt bao nhiêu % trên 40 tài liệu PURE, để giúp các kỹ sư yêu cầu và chuyên viên đảm bảo chất lượng (QA) quyết định chọn bộ từ điển nào khi thiết lập quy trình kiểm tra tự động sớm; điều hiện nay họ chưa có căn cứ vì các nghiên cứu trước chỉ thử đơn lẻ từng từ điển hoặc trên dữ liệu đóng. Nếu kết quả cho thấy một từ điển bao phủ vượt trội, họ sẽ ưu tiên áp dụng từ điển đó; nếu không có sự khác biệt có ý nghĩa thống kê (p >= 0,05), họ có thể linh hoạt chọn từ điển gọn nhẹ hơn để giảm thiểu thời gian rà soát.

Đóng góp dự kiến:
1. Cung cấp bằng chứng thực nghiệm định lượng đầu tiên về tỷ lệ câu bị gắn cờ (flagged prevalence %), độ chồng lấp Jaccard và Cohen's κ giữa chuẩn ISO 29148 và Berry trên 40 tài liệu PURE (kể cả khi không bác bỏ H0).
2. Bộ dữ liệu 40 tài liệu PURE đóng băng (kèm mã hash/seed) và script kiểm thử Python mã nguồn mở giúp cộng đồng có thể chạy lại và kiểm chứng 100%.
3. Bảng phân tích sai lệch chi tiết theo từng nhóm từ loại (vague vs. referential vs. plural) để chỉ ra nguyên nhân gây bất đồng giữa hai trường phái.

## §3. Related Work
Hiện tượng nghiên cứu: Requirements Ambiguity Detection, Requirements Weak Words, Requirements Smells.
Tổng quan: Nhóm chuẩn ISO/IEEE (Intana 2024, Asadabadi 2020); Nhóm Berry/QuARS (Ribeiro 2020, Rosadini 2017, Ferrari 2018); Nhóm đo trên PURE (Šenkýř 2023, Zakeri 2024, Pereira 2026).

Bảng cân hàng với Paper gần nhất (#8 Ferrari et al. 2018):
- P: #8 dùng 1.866 yêu cầu đường sắt Alstom (đóng/NDA) | Nhóm dùng 40 tài liệu PURE đa miền mở (Khác P - GAP-D).
- I: #8 dùng từ điển QuARS 446 từ | Nhóm dùng danh mục từ yếu chuẩn ISO/IEC/IEEE 29148 (Khác I - GAP-T).
- C: #8 dùng từ điển SREE (kiểu Berry) | Nhóm dùng từ điển Berry-style (Giống C).
- O: #8 đo Precision/Recall đơn lẻ | Nhóm đo Flagged Prevalence (%), Jaccard, Cohen's κ, sai biệt nhóm từ (Khác O - GAP-M).
Kết luận: Đề tài là MỚI (New) trong phạm vi tài liệu đã tìm.

## §4. Research Questions
- Main RQ: When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?
- Sub-RQ1: What proportion of requirement sentences across the 40 PURE documents is flagged as ambiguous by Lexicon A (ISO/IEC/IEEE 29148) compared to Lexicon B (Berry-style)?
- Sub-RQ2: What is the degree of agreement and overlap (Jaccard similarity, Cohen's kappa, and category-level discrepancy) between the two lexicons when flagging ambiguous requirements?

Cặp giả thuyết kiểm định:
1. Cấp tài liệu (Main RQ - Wilcoxon signed-rank 2 phía trên 40 cặp):
   H0,1: Median(P_A - P_B) = 0 (Không có sự khác biệt có ý nghĩa thống kê về tỷ lệ câu bị gắn cờ giữa Lexicon A và B trên 40 tài liệu PURE).
   H1,1: Median(P_A - P_B) != 0.
2. Cấp câu (Sub-RQ2 - McNemar test trên bảng 2x2):
   H0,2: p_10 = p_01 (Tỷ lệ câu chỉ gắn bởi A bằng tỷ lệ câu chỉ gắn bởi B).
   H1,2: p_10 != p_01.

Phạm vi: Gồm câu tiếng Anh trong 40 tài liệu PURE; 2 bộ từ điển; luật regex tất định. Không gồm gán nhãn thủ công toàn bộ 34.268 câu của PURE; không đồng nhất gắn cờ là lỗi thật; không dùng ML/LLM sinh mã.

## §5. Experiment Protocol
5.1 Công cụ: Python v3.10.12, spaCy v3.7.2 (en_core_web_sm), regex, scipy.stats, statsmodels, scikit-learn.
5.2 Danh sách từ nguyên văn:
- Lexicon A (ISO 29148):
  + Vague: appropriate, adequate, as applicable, as possible, customary, convenient, effective, efficient, normal, ordinary, reasonable, sufficient, typical.
  + Ambiguous: and/or, etc., etc, including but not limited to, various, several, among others.
  + Incomplete: TBD, TBA, to be determined, to be defined, as a minimum, at least, not limited to.
  + Escape: if possible, as far as possible, where practical, if feasible, to the extent practical.
- Lexicon B (Berry-style):
  + Modifier: only, also, just, even, merely.
  + Referential: it, they, them, their, theirs, its, he, she, him, her, this, that, these, those.
  + Elliptic: than, from.
  + Conditional: if so, if not, otherwise.
  + Plural/Quantifiers: all, each, every, any, both, several, some, many, few.
5.3 Dataset:
- Pilot (8 tài liệu riêng): P01-inventory, P02-telecom, P03-space, P04-hospital, P05-banking, P06-traffic, P07-defense, P08-energy.
- Chính thức (40 tài liệu đóng băng): bốc ngẫu nhiên với seed = 42 từ 71 tài liệu còn lại.
- Lọc câu: spaCy sentencizer; câu hợp lệ có độ dài >= 4 từ và có động từ chính / modal verb (Case 3 pilot).
5.4 Gán nhãn & IAA (Gate E5):
- Bước 1: 2 người gán nhãn độc lập 150 câu kiểm chứng bộ lọc câu (Requirement vs Noise), Cohen's κ >= 0,80. Người thứ 3 phân xử.
- Bước 2: 2 người gán nhãn độc lập 120 câu mẫu bị gắn cờ phân tầng để đo tỷ lệ False Positive thực tế, Cohen's κ >= 0,70 (Landis & Koch 1977).
5.5 Tính tất định: Chạy lặp K = 3 lần độc lập trên 40 tài liệu, phương sai giữa các lần chạy bắt buộc bằng 0.
5.6 Thứ tự chạy: Quét từng batch 10 tài liệu, lưu log chi tiết từng file.
5.7 Đạo đức: Nghiên cứu tự động trên benchmark công khai, không có người tham gia thử nghiệm trực tiếp.
5.8 Đối chứng: Cùng đầu vào câu sạch, cùng cơ chế regex ranh giới từ \b...\b.

## §6. Evaluation Plan
Chuỗi phân tích: Main RQ -> Prevalence P_A(d_i), P_B(d_i) -> Wilcoxon signed-rank -> p < 0,05 -> bác bỏ H0,1.
Sub-RQ2 -> Bảng 2x2 -> McNemar test -> p < 0,05 -> bác bỏ H0,2. Độ tương đồng Jaccard và Cohen's κ liên từ điển.
Diễn giải kết quả âm tính: Nếu p >= 0,05 thì kết luận "Chưa thấy sự khác biệt có ý nghĩa thống kê", đây vẫn là kết quả khoa học hợp lệ.
Cỡ mẫu N = 40 tài liệu PURE (vượt mức N >= 35 theo bảng tra Wilcoxon hai phía, α = 0,05, power = 0,8 với chênh lệch đáng quan tâm >= 5%).

## §7. Threats to Validity
- Internal Validity: Tách câu dính tiêu đề/mục lục -> Mitigation: Bộ lọc câu >= 4 từ + có động từ từ mini-pilot 8 tài liệu; gán nhãn kiểm chứng 150 câu với κ >= 0,80.
- Construct Validity: Nhận nhầm từ đơn vào từ ghép gây False Positive -> Mitigation: Bắt buộc dùng regex ranh giới từ \b...\b; kiểm thử đơn vị trên mock data.
- External Validity: Thiên lệch chọn 40 tài liệu PURE -> Mitigation: Chọn ngẫu nhiên có seed = 42 trên 71 tài liệu, đảm bảo bao phủ tối thiểu 5 lĩnh vực khác nhau.
- Conclusion Validity: Dữ liệu vi phạm phân phối chuẩn -> Mitigation: Sử dụng kiểm định phi tham số ghép cặp Wilcoxon signed-rank và McNemar, kèm báo cáo Effect size.

## §8. Timeline, Phân công & Chi phí
Timeline:
- Tuần 7: Nộp Proposal v1.0, làm slide bảo vệ đề cương.
- Tuần 8: Tiền xử lý PURE, chạy mini-pilot, chạy quét 40 tài liệu chính thức (3 lần).
- Tuần 9: Thực hiện gán nhãn IAA, chạy compute_metric.py, chạy kiểm định Wilcoxon & McNemar.
- Tuần 10: Viết báo cáo thực nghiệm, đóng gói artifact mã nguồn, bảo vệ kết quả.

Dự toán chi phí API:
- Pilot (8 tài liệu): $0,00 (0 token vào, 0 token ra).
- Chính thức (40 tài liệu): $0,00 (0 token vào, 0 token ra).
- Buffer 20%: $0,00.
Tổng chi phí = $0,00 (0 VNĐ do chạy Python/Colab miễn phí).
