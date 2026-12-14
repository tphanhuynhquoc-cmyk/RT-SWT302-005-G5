## GAP cá nhân rút ra từ nguồn Semantic Scholar & Snowballing (SE190329 · Nguyễn Phú An)

Qua tổng hợp 4 bài nghiên cứu từ nguồn Semantic Scholar và vòng lặp Snowballing (xoay quanh hạt giống Ezzini et al., 2021), có 3 khoảng trống nghiên cứu (Research Gaps) chính nổi bật lên:

1. **Chưa có đối chiếu trực tiếp và đo lường mức độ chênh lệch giữa hai bộ từ vựng/luật phát hiện mơ hồ chuẩn trên tập 40 tài liệu PURE:**

   * Các nghiên cứu trong bộ bằng chứng hiện khai thác những từ điển và tập luật riêng biệt trên các bộ dữ liệu công nghiệp chuyên biệt — ví dụ Ribeiro & Berry (2020) dùng từ điển từ gợi ý (*cue-word lexicons*) cho 5 nhóm *persistent ambiguity* trên `3` tài liệu SRS công nghiệp (`12,054` yêu cầu, `277` trang, mật độ TB `1` PA / `15.38` trang); Rosadini et al. (2017) áp dụng luật GATE với `446` thuật ngữ mơ hồ từ QuARS trên `1,866` (+ `241`) yêu cầu miền đường sắt; và Veizaga et al. (2024) dùng *Paska* (Tregex, mẫu cấu trúc và từ điển `18` động từ) trên `13` hệ thống tài chính (`2,725` yêu cầu).

   * Trong khi đó, Ezzini et al. (2021) chỉ tập trung vào hai dạng mơ hồ cấu trúc (`CA` và `PAA`) trên `20` tài liệu công nghiệp (`5,156` yêu cầu) mà chưa đặt trực diện danh sách từ yếu theo chuẩn **ISO/IEC/IEEE 29148** và danh sách từ mơ hồ theo hướng **Berry** lên cùng bộ **40 tài liệu PURE** để đo lường sự khác biệt về tỷ lệ câu bị gắn cờ.

2. **Khoảng cách giữa tỷ lệ phát hiện bằng luật từ vựng với nguy cơ báo động giả (False Positives) và mức độ ảnh hưởng thực tế:**

   * Các phương pháp dựa trên từ điển và luật NLP tuy đạt độ chính xác/tỷ lệ phát hiện đáng kể (như Rosadini et al., 2017 đạt `Precision = 85.6%` với tỷ lệ *passive voice* `33%`, hay Veizaga et al., 2024 đạt `Precision = 89%`, `Recall = 89%` với *passive voice* `40.9%`), nhưng vẫn tồn tại sai khác đáng kể giữa phân tích tự động bằng NLP và rà soát thủ công của chuyên gia (Rosadini et al., 2017).

   * Bên cạnh đó, Ribeiro & Berry (2020) chỉ ra rằng nhiều *persistent ambiguities* bị gắn cờ từ điển thực tế không gây ra lỗi nghiêm trọng ở giai đoạn sau do các bên liên quan tự diễn giải thống nhất, cho thấy cần phân tích kỹ độ chồng lấn và tỷ lệ gắn cờ giữa hai bộ từ vựng để nhận diện các trường hợp dễ gây nhiễu hoặc báo động giả.

3. **Sự phụ thuộc vào tài nguyên đặc thù miền và hạn chế về tính thống nhất, khả năng tái lập khi đánh giá:**

   * Các hướng tiếp cận nâng cao như *MAANA* (Ezzini et al., 2021 — cải thiện `+33%` accuracy phát hiện so với kho ngữ liệu tổng quát, đạt `Precision = 80%`, `Recall = 89%`) đòi hỏi xây dựng kho ngữ liệu đặc thù miền từ Wikipedia, còn *Paska* (Veizaga et al., 2024) phụ thuộc vào bộ mẫu ngôn ngữ có kiểm soát CNL Rimay chuyên biệt cho miền tài chính.

   * Ngoài ra, việc mỗi nghiên cứu dùng bộ dữ liệu, thang đo và mức độ công khai mã nguồn/dữ liệu khác nhau gây khó khăn khi so sánh ngang hàng; do đó cần một thực nghiệm chuẩn hóa, minh bạch trên cố định **40 tài liệu PURE** để đối chứng trực tiếp hai danh sách từ vựng.

**Định hướng đóng góp cho đề tài nhóm:** Thực hiện thực nghiệm định lượng so sánh trực tiếp tỷ lệ phần trăm câu yêu cầu bị gắn cờ mơ hồ khi quét trên **40 tài liệu yêu cầu cố định thuộc tập PURE** giữa danh sách từ yếu theo chuẩn **ISO/IEC/IEEE 29148** và danh sách từ mơ hồ theo hướng **Berry**, qua đó làm rõ mức độ phổ biến thực tế, độ chồng lấn cũng như nguy cơ báo động giả/bỏ sót của từng bộ từ vựng trong rà soát đặc tả yêu cầu.

## Đề xuất 4 GAP chung cho nhóm (`PROPOSAL`)

1. **GAP 1:** Thiếu so sánh trực tiếp giữa hai bộ từ vựng/luật gắn cờ độ mơ hồ (**ISO/IEC/IEEE 29148 weak-word list** vs. **Berry-style vague-word list**) trên cùng một bộ tài liệu yêu cầu.

2. **GAP 2:** Thiếu đo lường chuẩn hóa về *prevalence* (% câu yêu cầu bị gắn cờ) trên quy mô **40 tài liệu PURE**.

3. **GAP 3:** Chưa làm rõ mức độ chồng lấn, nguy cơ *false positive* / bỏ sót và ý nghĩa thực tiễn so với rà soát thủ công khi áp dụng từng bộ từ vựng.

4. **GAP 4:** Hạn chế về tính đồng nhất của tập kiểm chứng, miền dữ liệu và khả năng tái lập/đối chứng giữa các nghiên cứu hiện có.