![Sơ đồ PRISMA Flow](prisma-flow.png)


PHỄU CHÍNH (chốt trước, số không đổi)
[Paper từ IEEE (N = 102)]
        ↓
[Sau dedup (N = 102)]        ↓
[Loại V1 (N = ZZ): EC-O=a, EC-S=b, ...]
        ↓
[Full-text đọc (N = 25)]
        ↓
[Loại V2 (N = 24): EC-A=x, IC-E=y, ...]
        ↓
[Final phễu chính (N = 3)]  

NHÁNH SNOWBALLING (làm sau V2, từ seed INCLUDE)
[Snowballing (N = 5)] 
        ↓
[Loại V1 (N = 2)] → [Full-text đọc (N = 3)] → [Loại V2 (N = 2)]
        ↓
[Included từ snowballing (N = 1)]  

TỔNG: Final included = 4  


