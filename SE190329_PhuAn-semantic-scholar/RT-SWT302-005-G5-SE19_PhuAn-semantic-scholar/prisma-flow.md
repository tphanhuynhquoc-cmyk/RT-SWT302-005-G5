PHỄU CHÍNH (chốt trước, số không đổi)
[Paper từ Semantic Scholar (N = 187)]
        ↓
[Sau dedup (N = 186)]  ← = số dòng trong 01_all_records.csv
        ↓
[Loại V1 (N = 169): EC-O=14, IC-Y=149, IC-I=5, EC-D=1, IC-T=1]
        ↓
[Full-text đọc (N = 17)]
        ↓
[Loại V2 (N = 16): IC-I=3, EC-O=1, IC-P=2, IC-T=1]
        ↓
[Final phễu chính (N = 1)]  ← = dòng Include, source = search

NHÁNH SNOWBALLING (làm sau V2, từ seed INCLUDE)
[Snowballing (N = 4)]  ← = tổng “Số thêm vào 01”
        ↓
[Loại V1 (N = 0)] → [Full-text đọc (N = 4)] → [Loại V2 (N = 0)]
        ↓
[Included từ snowballing (N = 4)]  ← = dòng Include, source = snowball-*

TỔNG: Final included = 1 + 4 = 5  ← = số dòng Include trong 03

Kiểm: 187 - 1 = 186 · 186 - 169 = 17 · 17 - 16 = 1 | 4 - 0 = 4 · 4 - 0 = 4 | 1 + 4 = 5 ✓
