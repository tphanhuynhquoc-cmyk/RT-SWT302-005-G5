# PRISMA Flow Diagram — Google Scholar (SE203446 · Nguyễn Phước Việt)

```mermaid
flowchart TD
    A["<b>Paper từ Google Scholar: N = 362</b><br/>search-log.md: số kết quả, chưa bỏ trùng"] -->|"bỏ 0 bản trùng"| B["<b>Sau bỏ trùng: N = 362</b><br/>= số dòng search trong 01_all_records.csv"]
    B -->|"Vòng 1: title + abstract"| C["<b>Đọc full-text: N = 46</b><br/>= INCLUDE + Unsure ở 02"]
    B --> R1["<b>Loại ở vòng 1: N = 316</b><br/>EXCLUDE trong 02 (v1_reason)"]
    C -->|"Vòng 2: full-text"| D["<b>Final phễu chính: N = 12</b><br/>= dòng Include, source = search"]
    C --> R2["<b>Loại ở vòng 2: N = 34</b><br/>EXCLUDE trong 03 (v2_reason)"]

    subgraph SB ["Nhánh snowballing riêng (làm sau vòng 2, từ seed INCLUDE; cùng IC/EC, cùng 2 vòng)"]
        direction LR
        S1["<b>Snowballing: N = 8</b><br/>thêm vào 01 (6 Backward + 2 Forward)"] -->|"V1 loại 0"| S2["<b>Đọc full-text: N = 8</b><br/>chỉ dòng snowball"]
        S2 -->|"V2 loại 6"| S3["<b>Included snowball: 2</b><br/>source = snowball-*"]
    end

    D --> F["<b>Final included tổng: 12 + 2 = 14</b><br/>= số dòng Include trong 03 (cả hai nhánh)"]
    S3 --> F

    style A fill:#1e293b,stroke:#38bdf8,color:#fff
    style B fill:#1e293b,stroke:#38bdf8,color:#fff
    style C fill:#1e293b,stroke:#38bdf8,color:#fff
    style D fill:#1e293b,stroke:#38bdf8,color:#fff
    style R1 fill:#3f1d24,stroke:#f87171,color:#fecaca
    style R2 fill:#3f1d24,stroke:#f87171,color:#fecaca
    style S1 fill:#3b2618,stroke:#fb923c,color:#fed7aa
    style S2 fill:#3b2618,stroke:#fb923c,color:#fed7aa
    style S3 fill:#3b2618,stroke:#fb923c,color:#fed7aa
    style F fill:#14332a,stroke:#34d399,color:#a7f3d0
    style SB fill:#1c1917,stroke:#fb923c,color:#fdba74
