# PRISMA Flow Diagram — Google Scholar (SE203446 · Nguyễn Phước Việt)

![PRISMA Flow Diagram](prisma-flow.svg)

```text
PHỄU CHÍNH (chốt trước, số không đổi)
[Paper từ Google Scholar (N = 362)]
        ↓
[Sau dedup (N = 362)]  ← = số dòng trong 01_all_records.csv (search)
        ↓
[Loại V1 (N = 316)]
        ↓
[Full-text đọc (N = 46)]
        ↓
[Loại V2 (N = 34)]
        ↓
[Final phễu chính (N = 12)]  ← = dòng Include, source = search

NHÁNH SNOWBALLING (làm sau V2, từ seed INCLUDE: 10.1007/s00521-024-09730-x)
[Snowballing (N = 8)]  ← = tổng “Số thêm vào 01”
        ↓
[Loại V1 (N = 0)] → [Full-text đọc (N = 8)] → [Loại V2 (N = 6)]
        ↓
[Included từ snowballing (N = 2)]  ← = dòng Include, source = snowball-*

TỔNG: Final included = 12 + 2 = 14  ← = số dòng Include trong 03_final_included.csv
