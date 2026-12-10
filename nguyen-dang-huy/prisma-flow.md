# PRISMA flow (SP27-W3-03, nhóm RT-SWT302-005-G5)

| Giai đoạn | Số lượng | Cách tính |
|---|---:|---|
| **1. Identification via databases (ACM Digital Library)** | | |
| Records exported từ ACM Digital Library | 84 | Số bản ghi nguồn ACM trong `02_all_records_round2.csv` (`ACM_001`–`ACM_084`) |
| Duplicates removed | 0 | Đếm DOI trùng |
| Records screened (Round 1: Title/Abstract) | 84 | |
| Excluded at Round 1 | 69 | |
| Reports assessed for eligibility (Round 2: Full-text) | 15 | Round 1 Include (`6`) + Unsure (`9`) |
| Excluded at Round 2 | 8 | `IC-I` (5), `EC-N` (4), `EC-O` (2), `IC-E` (2), `IC-L` (1) *(một bài có thể có 2 tiêu chí)* |
| **Studies included from database search** | **7** | `ACM_002`, `ACM_009`, `ACM_030`, `ACM_050`, `ACM_055`, `ACM_057`, `ACM_065` |
| **2. Identification via other methods (Snowballing)** | | |
| Records identified from Snowballing (Seed: `ACM_009`) | 2 | Forward snowballing (Cited by trên IEEE Xplore): `SB_F01`, `SB_F02` *(0 trùng với ACM)* |
| Excluded at Round 1 (Title/Abstract) | 1 | `SB_F01` (`IC-I / EC-O`: sinh requirements từ code, ngoài phạm vi) |
| Reports assessed for eligibility (Round 2: Full-text) | 1 | `SB_F02` (Round 1 Unsure) |
| Excluded at Round 2 | 1 | `SB_F02` (`EC-A / IC-E`: không truy cập được full-text IEEE Xplore; bài workshop 4 trang) |
| **Studies included from Snowballing** | **0** | |
| **3. Total Included Studies** | | |
| **Total studies included in synthesis** | **7** | Khớp với 7 dòng trong `03_included_studies.csv` và `evidence-table.md` |
