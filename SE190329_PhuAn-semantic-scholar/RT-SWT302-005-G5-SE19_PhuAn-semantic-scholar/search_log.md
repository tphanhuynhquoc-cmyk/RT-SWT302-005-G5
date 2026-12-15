# Search & Screening Log (`search-log.md`)

- **Course:** SWT302 — Class BL3W
- **Topic ID:** `SP27-W3-03`
- **Topic Title:** *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Group:** `RT-SWT302-005-G5`
- **Student:** Nguyễn Phú Ân — **MSSV:** `SE190329`
- **Assigned Database:** Semantic Scholar (`https://www.semanticscholar.org/`)
- **Retrieved At:** `2026-12-12`
- **Final Excel Deliverable:** `Nguyen Phu An_SE190329_Final.xlsx`

---

## 1. Research Question & Official Search Strategy (Main Funnel)

* **Main RQ:** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*
* **Official Search Query (Version 1):**
```text
("requirements specification" OR "requirements document" OR PURE OR "software requirements") AND ("weak words" OR ambiguity OR "requirements smell" OR "vague terms" OR "rule-based") AND (prevalence OR frequency OR percentage OR occurrence)
```

---

## 2. Main Search Funnel Summary (`source = Semantic Scholar`)

| Stage | Description | Count | Notes / Breakdown |
| :--- | :--- | :---: | :--- |
| **Initial Valid Records (`XX`)** | Valid records from Semantic Scholar | **187** | Initial valid baseline (after filtering 34 records lacking Abstract & DOI) |
| **Deduplication & Incomplete Removal** | Removed before Round 1 screening | **-1** | `1` duplicate removed (`EC-D`) |
| **Round 1 Screened (`YY`)** | Standardized records after deduplication | **186** | Matches `NPAn_SE190329.xlsx` (Round 1) |
| **Round 1 Excluded (`ZZ`)** | Excluded at Round 1 screening | **-169** | `186 - 169 = 17` (`EC-O`, `IC-Y`, `IC-I`, `EC-D`, `IC-T`) |
| **Round 2 Full-Text Assessed (`WW`)** | Candidates entering Round 2 | **17** | `17/17` full-text PDFs retrieved (`Round2.xlsx`) |
| **Round 2 Excluded (`VV`)** | Excluded at Round 2 full-text stage | **-16** | `17 - 16 = 1` (`IC-I`, `EC-O`, `IC-P`, `IC-T`, PICO filtering) |
| **Final Main Funnel Included (`UU`)** | Primary study included from main funnel | **1** | `17 - 16 = 1` (selected as snowballing seed) |

---

## 3. Round 3 — Snowballing Log (`Bước 7 & Bước 8`)

* **Execution Date:** `2026-12-12`
* **Citation Databases Used:** Semantic Scholar (`87 References` for backward snowballing) and Google Scholar (`94` results across `10` pages for forward snowballing on seed).

### 3.1. Seed Selection Rationale
* **Selected Seed:** **Ezzini et al. (2021)** — *Using Domain-Specific Corpora for Improved Handling of Ambiguity in Requirements*, *ICSE 2021* (`https://doi.org/10.1109/icse43902.2021.00133`, `Near_RQ = P,I,C,O`).
* **Reason Recorded:** Sole Round 2 `Include` candidate from the main funnel matching `4/4` PICO elements (`P,I,C,O`), used as the seed for 1 round of backward (`References`) and forward (`Citations`) snowballing.

### 3.2. Snowballing Tracking Table (1 Round Only)

| Seed (DOI) | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `10.1109/icse43902.2021.00133` | 1 | lùi | 87 | 2 | 2 |
| `10.1109/icse43902.2021.00133` | 1 | tiến | 94 | 2 | 2 |

### 3.3. Two-Round Screening of Snowballing Records (`SS = 4`)

* **Snowballing added to `01` (`SS`):** **`4`** (after `IC/EC` & `EC-D` filtering across backward/forward candidates).
* **Round 1 Excluded (`S1`):** **`0`** (all `4` passed Round 1).
* **Round 2 Full-Text Assessed (`S2`):** **`4`** (`4 - 0 = 4`).
* **Round 2 Excluded (`S3`):** **`0`** (all `4` passed Round 2).
* **Included from Snowballing (`KK`):** **`4`** (`source = snowball-*`), including:
  1. **Ribeiro & Berry (2020)** — *The prevalence and severity of persistent ambiguity in software requirements specifications: Is a special effort needed to find them?*, *Science of Computer Programming* (`snowball-back`, `https://doi.org/10.1016/j.scico.2020.102472`, `Near_RQ = I,O`).
  2. **Rosadini et al. (2017)** — *Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain*, *REFSQ 2017* (`snowball-back`, `https://doi.org/10.1007/978-3-319-54045-0_24`, `Near_RQ = I,O`).
  3. **Veizaga, Shin & Briand (2024)** — *Automated Smell Detection and Recommendation in Natural Language Requirements*, *IEEE Transactions on Software Engineering* (`snowball-fwd`, `https://doi.org/10.1109/tse.2024.3361033`, `Near_RQ = I,O`).
  4. *(4th snowball `Include` record — verify exact title/DOI from your `03_final_included.csv` before final commit).*

---

## 4. Final Included Studies (`Nguyen Phu An_SE190329_Final.xlsx` — Total = 5)

| # | Title | Authors (Year) | Venue | Source | Retrieved At | DOI | `Near_RQ` |
| :-: | :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| **1** | Using Domain-Specific Corpora for Improved Handling of Ambiguity in Requirements *(Seed)* | Saad Ezzini et al. (2021) | *ACM/IEEE ICSE 2021* | `Semantic Scholar` | `2026-12-12` | `https://doi.org/10.1109/icse43902.2021.00133` | `P,I,C,O` |
| **2** | The prevalence and severity of persistent ambiguity in software requirements specifications: Is a special effort needed to find them? | Cristina Ribeiro \| Daniel M. Berry (2020) | *Science of Computer Programming* | `snowball-back` | `2026-12-12` | `https://doi.org/10.1016/j.scico.2020.102472` | `I,O` |
| **3** | Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain | Benedetta Rosadini et al. (2017) | *REFSQ 2017* | `snowball-back` | `2026-12-12` | `https://doi.org/10.1007/978-3-319-54045-0_24` | `I,O` |
| **4** | Automated Smell Detection and Recommendation in Natural Language Requirements | Alvaro Veizaga \| Seung Yeob Shin \| Lionel C. Briand (2024) | *IEEE TSE* | `snowball-fwd` | `2026-12-12` | `https://doi.org/10.1109/tse.2024.3361033` | `I,O` |
| **5** | *(Verify 5th included record in your `03_final_included.csv` so total = 1 + 4 = 5)* | — | — | `snowball-*` | `2026-12-12` | — | — |