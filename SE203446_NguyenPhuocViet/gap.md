---

## GAP cá nhân rút ra từ nguồn Google Scholar (SE203446 · Nguyễn Phước Việt)

Qua tổng hợp 14 bài nghiên cứu từ nguồn Google Scholar, có 3 khoảng trống nghiên cứu (Research Gaps) chính nổi bật lên:

1. **Chưa có đối chiếu trực tiếp và đo lường mức độ đồng thuận giữa các bộ từ điển/luật phát hiện mơ hồ trên toàn bộ tập PURE:**
   * Các nghiên cứu sử dụng tập dữ liệu **PURE** mới chỉ khai thác một phần nhỏ tài liệu một cách rời rạc — ví dụ Zakeri-Nasrabadi & Parsa (2024) chỉ trích `985` yêu cầu từ `6/18` dự án XML, Pereira & Costa (2026) chỉ đánh giá trên `3` tài liệu (`DR01`–`DR03`), và Šenkýr & Kroha (2023) chạy trên `18` tài liệu PURE nhưng không đối chiếu với công cụ phát hiện độ mơ hồ nào khác.
   * Các nghiên cứu dùng bộ từ điển chuẩn như **QuARS**, **SREE** hay **ConQAT** (Fantechi et al., 2023; Ferrari et al., 2017, 2018; Beer et al., 2017) lại tập trung chủ yếu vào dữ liệu chuyên biệt ngành đường sắt (`CENELEC`, `ERA ERTMS`) hoặc 6 tài liệu SRS riêng lẻ, chưa đánh giá chéo sự khác biệt và tỷ lệ gắn cờ trùng lặp giữa các bộ từ điển trên toàn bộ tập PURE đa miền.

2. **Tỷ lệ báo động giả (False Positives) của các phương pháp dựa trên từ điển và luật vẫn cao khi thiếu ngữ cảnh:**
   * Các phương pháp từ điển thuần túy thường đạt Recall khá nhưng Precision thấp do không phân biệt được từ khóa mơ hồ vô hại với mơ hồ thực sự trong ngữ cảnh (ví dụ ARTA đạt `Precision = 0.4209` dù `Recall = 0.7022` trong Zakeri-Nasrabadi & Parsa, 2024; RETA đạt `Precision = 14.29%` trong Pereira & Costa, 2026; Knowledge Dictionary chỉ đạt `F1 = 0.19` trong Toshiharu & Tsuda, 2022; hay QuARS gặp nhiều false positives với các từ phổ biến như *"general"* trong Ferrari et al., 2017).

3. **Các mô hình ML và LLM hiện đại chưa giải quyết triệt để bài toán và khó khái quát hóa đa miền:**
   * Mô hình học máy truyền thống (SVM trong Beqiri et al., 2024) giảm mạnh hiệu năng khi chuyển từ miền đường sắt (`F1 = 0.87`) sang tập đa miền (`F1 = 0.60`–`0.61`).
   * Trong khi đó, LLM cấu hình mặc định (ChatGPT trong Pereira & Costa, 2026) cho `Recall` rất thấp (`28.13%`), còn các hướng tiếp cận LLM nâng cao (`AirReq`, `SmartSE`, `Context-aware LLM` trong Wang et al., 2025; Alotaibi, 2026; Poulsen et al., 2026) đòi hỏi chi phí tính toán/fine-tuning cao, vẫn tiềm ẩn rủi ro hallucination và chủ yếu mới thử nghiệm trên tập dữ liệu hẹp hoặc lỗi tiêm nhân tạo.

**Định hướng đóng góp cho đề tài nhóm:** Thực hiện thực nghiệm định lượng so sánh trực tiếp tỷ lệ phát hiện và mức độ đồng thuận/khác biệt giữa hai bộ từ điển phát hiện từ ngữ mơ hồ chuẩn trên toàn bộ tập dữ liệu **PURE**, qua đó làm rõ ưu/nhược điểm và độ tin cậy của từng bộ từ điển khi áp dụng vào các tài liệu SRS thực tế đa miền.
