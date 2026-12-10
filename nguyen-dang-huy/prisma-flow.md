[prisma_flow.drawio](https://github.com/user-attachments/files/36152365/prisma_flow.drawio)
<mxfile host="Electron">
  <diagram id="prisma" name="PRISMA Flow">
    <mxGraphModel dx="1024" dy="626" grid="0" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="920" pageHeight="800" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="B1" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Records từ ACM Digital Library: N = 84&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;02_all_records_round2.csv (ACM_001 – ACM_084)&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="380" x="120" y="20" as="geometry" />
        </mxCell>
        <mxCell id="B2" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Sau bỏ trùng: N = 84&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;= Records screened (Round 1: Title/Abstract)&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="380" x="120" y="130" as="geometry" />
        </mxCell>
        <mxCell id="B3" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Đọc full-text: N = 15&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;= Round 1 Include (6) + Unsure (9)&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="380" x="120" y="260" as="geometry" />
        </mxCell>
        <mxCell id="B4" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Included từ database search: N = 7&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;ACM_002, 009, 030, 050, 055, 057, 065&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="380" x="120" y="390" as="geometry" />
        </mxCell>
        <mxCell id="E1" edge="1" parent="1" source="B1" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="B2">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="E2" edge="1" parent="1" source="B2" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="B3">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="E3" edge="1" parent="1" source="B3" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="B4">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="L1" parent="1" style="text;html=1;align=right;verticalAlign=middle;fontFamily=Times New Roman;fontSize=15;fontStyle=1;labelBackgroundColor=none;" value="bỏ trùng DOI: 0 bản trùng" vertex="1">
          <mxGeometry height="26" width="172" x="130" y="92" as="geometry" />
        </mxCell>
        <mxCell id="L2" parent="1" style="text;html=1;align=right;verticalAlign=middle;fontFamily=Times New Roman;fontSize=15;fontStyle=1;labelBackgroundColor=none;" value="Vòng 1 · title + abstract" vertex="1">
          <mxGeometry height="26" width="172" x="130" y="210" as="geometry" />
        </mxCell>
        <mxCell id="L3" parent="1" style="text;html=1;align=right;verticalAlign=middle;fontFamily=Times New Roman;fontSize=15;fontStyle=1;labelBackgroundColor=none;" value="Vòng 2 · full-text" vertex="1">
          <mxGeometry height="26" width="172" x="130" y="342" as="geometry" />
        </mxCell>
        <mxCell id="X1" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Loại ở vòng 1: N = 69&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;Excluded at Round 1 (Title/Abstract)&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="320" x="560" y="195" as="geometry" />
        </mxCell>
        <mxCell id="X2" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Loại ở vòng 2: N = 8&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;IC-I (5), EC-N (4), EC-O (2), IC-E (2), IC-L (1)&lt;br&gt;&lt;br&gt;&lt;/font&gt;" vertex="1">
          <mxGeometry height="70" width="320" x="560" y="320" as="geometry" />
        </mxCell>
        <mxCell id="EX1" edge="1" parent="1" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;exitX=0;exitY=0;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="X1">
          <mxGeometry relative="1" as="geometry">
            <mxPoint x="310" y="225" as="sourcePoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="EX2" edge="1" parent="1" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="X2">
          <mxGeometry relative="1" as="geometry">
            <mxPoint x="310" y="355" as="sourcePoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="ST" parent="1" style="text;html=1;align=left;verticalAlign=middle;fontFamily=Times New Roman;fontSize=15;fontStyle=1;whiteSpace=wrap;labelBackgroundColor=none;" value="Nhánh snowballing riêng (Forward snowballing – Cited by trên IEEE Xplore; seed: ACM_009; cùng IC/EC, cùng 2 vòng)" vertex="1">
          <mxGeometry height="30" width="800" x="80" y="475" as="geometry" />
        </mxCell>
        <mxCell id="S1" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Snowballing: N = 2&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;SB_F01, SB_F02&lt;br&gt;(0 trùng với ACM)&lt;/font&gt;" vertex="1">
          <mxGeometry height="70" width="220" x="80" y="520" as="geometry" />
        </mxCell>
        <mxCell id="S2" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Đọc full-text: N = 1&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;SB_F02 (Round 1 Unsure)&lt;/font&gt;" vertex="1">
          <mxGeometry height="70" width="200" x="390" y="520" as="geometry" />
        </mxCell>
        <mxCell id="S3" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=1.5;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Included snowball: 0&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 13px;&quot;&gt;SB_F02 loại ở Round 2&lt;br&gt;(EC-A / IC-E: không truy cập được full-text, bài workshop 4 trang)&lt;/font&gt;" vertex="1">
          <mxGeometry height="90" width="200" x="680" y="510" as="geometry" />
        </mxCell>
        <mxCell id="ES1" edge="1" parent="1" source="S1" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="S2">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="ES2" edge="1" parent="1" source="S2" style="edgeStyle=none;html=1;endArrow=classic;strokeWidth=1.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="S3">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="LS1" parent="1" style="text;html=1;align=center;verticalAlign=bottom;fontFamily=Times New Roman;fontSize=15;whiteSpace=wrap;labelBackgroundColor=none;" value="V1 loại 1&lt;br&gt;(SB_F01: IC-I / EC-O)" vertex="1">
          <mxGeometry height="50" width="94" x="298" y="500" as="geometry" />
        </mxCell>
        <mxCell id="LS2" parent="1" style="text;html=1;align=center;verticalAlign=bottom;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="V2 loại 1" vertex="1">
          <mxGeometry height="30" width="94" x="588" y="520" as="geometry" />
        </mxCell>
        <mxCell id="F" parent="1" style="rounded=1;whiteSpace=wrap;html=1;strokeWidth=2;fontFamily=Times New Roman;fontSize=15;labelBackgroundColor=none;" value="&lt;b&gt;Final included tổng: 7 + 0 = 7&lt;/b&gt;&lt;br&gt;&lt;font style=&quot;font-size: 12px;&quot;&gt;= 7 dòng trong 03_included_studies.csv và evidence-table.md&lt;/font&gt;" vertex="1">
          <mxGeometry height="60" width="400" x="270" y="660" as="geometry" />
        </mxCell>
        <mxCell id="EF1" edge="1" parent="1" source="B4" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=classic;strokeWidth=1.5;exitX=0;exitY=0.5;entryX=0;entryY=0.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="F">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="40" y="420" />
              <mxPoint x="40" y="690" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="EF2" edge="1" parent="1" source="S3" style="edgeStyle=orthogonalEdgeStyle;html=1;endArrow=classic;strokeWidth=1.5;exitX=0.5;exitY=1;entryX=1;entryY=0.5;labelBackgroundColor=none;fontColor=default;fontFamily=Times New Roman;fontSize=15;" target="F">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="780" y="690" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="CK" parent="1" style="text;html=1;align=center;verticalAlign=middle;fontFamily=Times New Roman;fontSize=15;fontStyle=1;labelBackgroundColor=none;" value="Kiểm: 84 − 0 = 84 · 84 − 69 = 15 · 15 − 8 = 7 | 2 − 1 = 1 · 1 − 1 = 0 | 7 + 0 = 7 ✓" vertex="1">
          <mxGeometry height="30" width="800" x="80" y="745" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
