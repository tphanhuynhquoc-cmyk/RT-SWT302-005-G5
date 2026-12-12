# PRISMA Flow Diagram — Google Scholar (SE203446 · Nguyễn Phước Việt)

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 35, 'rankSpacing': 45, 'curve': 'linear'}}}%%
flowchart TD
    subgraph MAIN ["PHỄU CHÍNH (chốt trước, số không đổi)"]
        direction TB
        A["<b>Paper từ Google Scholar: N = 362</b><br/><i>search-log.md: số kết quả, chưa bỏ trùng</i>"]
        B["<b>Sau bỏ trùng: N = 362</b><br/><i>= số dòng search trong 01_all_records.csv</i>"]
        C["<b>Đọc full-text: N = 46</b><br/><i>= INCLUDE + Unsure ở 02</i>"]
        D["<b>Final phễu chính: N = 12</b><br/><i>= dòng Include, source = search</i>"]

        R1["<b>Loại ở vòng 1: N = 316</b><br/><i>EXCLUDE trong 02 (v1_reason)</i>"]
        R2["<b>Loại ở vòng 2: N = 34</b><br/><i>EXCLUDE trong 03 (v2_reason)</i>"]

        A -->|"bỏ 0 bản trùng"| B
        B -->|"Vòng 1: title + abstract"| C
        B --- R1
        C -->|"Vòng 2: full-text"| D
        C --- R2
    end

    subgraph SB ["NHÁNH SNOWBALLING RIÊNG (từ seed INCLUDE: 10.1007/s00521-024-09730-x)"]
        direction LR
        S1["<b>Snowballing: N = 8</b><br/><i>thêm vào 01 (6 Back + 2 Fwd)</i>"]
        S2["<b>Đọc full-text: N = 8</b><br/><i>V1 loại: 0</i>"]
        S3["<b>Included snowball: N = 2</b><br/><i>V2 loại: 6 | source = snowball-*</i>"]

        S1 --> S2 --> S3
    end

    F["<b>Final included tổng: 12 + 2 = 14</b><br/><i>= số dòng Include trong 03_final_included.csv</i>"]

    D --> F
    S3 --> F

    style MAIN fill:#0f172a,stroke:#334155,color:#94a3b8
    style SB fill:#1c1917,stroke:#ea580c,color:#fdba74
    style A fill:#1e293b,stroke:#38bdf8,color:#f8fafc
    style B fill:#1e293b,stroke:#38bdf8,color:#f8fafc
    style C fill:#1e293b,stroke:#38bdf8,color:#f8fafc
    style D fill:#1e293b,stroke:#38bdf8,color:#f8fafc
    style R1 fill:#451a1a,stroke:#f87171,color:#fecaca
    style R2 fill:#451a1a,stroke:#f87171,color:#fecaca
    style S1 fill:#431407,stroke:#fb923c,color:#fed7aa
    style S2 fill:#431407,stroke:#fb923c,color:#fed7aa
    style S3 fill:#431407,stroke:#fb923c,color:#fed7aa
    style F fill:#064e3b,stroke:#34d399,color:#ecfdf5
