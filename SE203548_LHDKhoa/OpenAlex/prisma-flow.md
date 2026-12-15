
# SƠ ĐỒ PRISMA 2020 — LHDKhoa (SE203548)

- **Nguồn dữ liệu:** OpenAlex (ngày truy vấn: `2026-12-07`)
- **Seed Snowballing:** Ezzini et al. (2021) — DOI: `10.1109/icse43902.2021.00133`

## 1. Sơ đồ PRISMA (Draw.io)

![PRISMA 2020 Flow Diagram](./prisma-flow.png)

## 2. Sơ đồ tóm tắt theo mẫu quy chuẩn

```text
PHỄU CHÍNH (chốt trước, số không đổi)
[Paper từ OpenAlex (N = 536)]
        ↓  (bỏ 63: 6 EC-D + 57 thiếu Abstract)
[Sau dedup (N = 473)]  ← = số dòng trong LHDKhoa_SE203548.xlsx (bộ 01 sạch vào V1)
        ↓
[Loại V1 (N = 458): EC-O=227, IC-Y=212, IC-I=8, EC-S=4, IC-T=3, EC-P=2, IC-L=2]
        ↓
[Full-text đọc (N = 15)]  ← = số dòng trong LHDKhoa_SE203548_Round2.xlsx (tải được 13/15 PDF)
        ↓
[Loại V2 (N = 11): IC-I=6, EC-N=3, EC-A=2]
        ↓
[Final phễu chính (N = 4)]  ← = dòng Include, source = OpenAlex

NHÁNH SNOWBALLING (làm sau V2, từ seed INCLUDE: Ezzini et al., 2021)
[Snowballing (N = 139)]  ← = tổng “Số thêm vào 01” (59 forward + 80 backward; đã bỏ 8 trùng EC-D)
        ↓
[Loại V1 (N = 127)] → [Full-text đọc (N = 12)] → [Loại V2 (N = 9): EC-A=6, IC-T/EC-P=1, EC-N=1, IC-I=1]
        ↓
[Included từ snowballing (N = 3)]  ← = dòng Include, source = snowball-* (2 forward + 1 backward)

TỔNG: Final included = 4 + 3 = 7  ← = số dòng Include trong LHDKhoa_SE203548_Final.xlsx
