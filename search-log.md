# Search & Screening Log (`search-log.md`)

- **Course:** SWT302 — Class BL3W
- **Topic ID:** `SP27-W3-03`
- **Topic Title:** *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Group:** `RT-SWT302-005-G5`
- **Student:** Lê Hoàng Đăng Khoa — **MSSV:** `SE203548`
- **Assigned Database:** OpenAlex (`https://openalex.org/`)
- **Retrieved At:** `2026-12-07`

---

## 1. Research Question & Official Search Strategy (Main Funnel)

* **Main RQ:** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*
* **Official Search Query (Version 1):**
```text
("requirements specification" OR "requirements document" OR PURE OR "software requirements") AND ("weak words" OR ambiguity OR "requirements smell" OR "vague terms" OR "rule-based") AND (prevalence OR frequency OR percentage OR occurrence)
```

---

## 2. Main Search Funnel Summary (`source = search`, OpenAlex)

| Stage | Description | Count | Notes / Breakdown |
| :--- | :--- | :---: | :--- |
| **Initial Valid Records (`XX`)** | Valid records exported from OpenAlex (having Abstract or DOI) | **536** | Working baseline retrieved on `2026-12-07` |
| **Deduplication & Incomplete Removal** | Removed before Round 1 screening | **-63** | `-6` duplicates (`EC-D` by DOI/normalized Title); `-57` records lacking Abstract even after publisher/OpenAIRE/Semantic Scholar enrichment |
| **Round 1 Screened (`YY`)** | Clean records with 100% Title & Abstract | **473** | Screened sequentially via `rq-check.md` (`IC-Y -> IC-L -> IC-T -> EC-O -> EC-P -> IC-I`) |
| **Round 1 Excluded (`ZZ`)** | Excluded at Title & Abstract stage | **-458** | Initially 454 Exclude + 4 Unsure; all 4 Unsure re-checked and moved to Exclude (`EC-O`: 227, `IC-Y`: 212, `IC-I`: 8, `EC-S`: 4, `IC-T`: 3, `EC-P`: 2, `IC-L`: 2; `Unsure = 0`) |
| **Round 2 Full-Text Assessed (`WW`)** | Candidates entering Round 2 | **15** | `473 - 458 = 15` |
| **Round 2 Excluded (`VV`)** | Excluded at Full-Text stage | **-11** | `6` failed `IC-I` (ML/BERT/interviews/manual template/conceptual framework); `3` failed `EC-N` (toy example/synthetic simulation); `2` failed `EC-A` (inaccessible PDF) |
| **Final Main Funnel Included (`UU`)** | Primary studies included from OpenAlex search | **4** | `15 - 11 = 4` |

### Main Funnel `EC-A` Log (Inaccessible Full-Text PDFs — 2 papers)
1. **Moharil & Sharma (2023)** — *TABASCO* (`DOI: 10.1016/j.scico.2023.102994`, *Science of Computer Programming*, Elsevier).
2. **Fathima et al. (2026)** (`DOI: 10.1007/978-3-032-29501-9_12`, Springer LNIS).
* **Retrieval attempts:** Checked publisher DOI links (Elsevier ScienceDirect, SpringerLink), OpenAlex open-access links, Semantic Scholar, Google Scholar, and Sci-Hub; full-text PDFs remain paywalled without institutional library credentials $\rightarrow$ excluded as **`EC-A`**.

---

## 3. Round 3 — Snowballing Log (`Bước 7 & Bước 8`)

* **Execution Date:** `2026-12-10`
* **Citation Database Used:** Semantic Scholar (`https://www.semanticscholar.org/`), cross-checked with Google Scholar `"Cited by"` for recent 2025–2026 papers.
* **Note on AI Tool Usage:** No generative AI tool was used to discover or fabricate candidate papers; all snowballing records were manually skimmed directly from Semantic Scholar's `Citations` and `References` tabs. NotebookLM was used solely as a verification assistant on already-downloaded local PDFs against `rq-check.md`.

### 3.1. Seed Selection Rationale (4-Condition Filter & Tie-Breaking)
Strict PICO matching (`Near_RQ`: `P` = uses PURE dataset, `I` = lexicon/rule-based/ISO 29148, `C` = compares 2 lexicons or rule configurations on same SRS data, `O` = reports prevalence/occurrence metrics):

| Candidate (`Include` V2) | Year (Age to 2026) | `Near_RQ` (P/I/C/O) | Total Refs | Semantic Scholar Citations | Cit./Year | Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Ezzini et al. (2021)** (`10.1109/ICSE43902.2021.00133`) | 2021 (6 yrs) | **3/4** (`I, C, O`) | **87** | **66** | **11.00** | **SELECTED AS SEED** (Passes all 4 criteria; sole candidate with `>= 3/4` PICO match, highest `Near_RQ`, longest reference list, citations in 10–200) |
| **Ribeiro & Berry (2020)** (`10.1016/j.scico.2020.102472`) | 2020 (7 yrs) | 2/4 (`I, O`) | 58 | — | — | Excluded at Condition 2 (`Near_RQ < 3/4` under strict `P = PURE`) |
| **Intana et al. (2024)** (`10.1109/JCSSE61278.2024.10613719`) | 2024 (3 yrs) | 2/4 (`I, O`) | 23 | < 10 | — | Excluded at Condition 2 (`Near_RQ < 3/4`) & Condition 4 (`< 10` citations) |
| **Kato & Tsuda (2022)** (`10.1016/j.procs.2022.09.205`) | 2022 (5 yrs) | 1/4 (`I`) | 27 | — | — | Excluded at Condition 2 (`Near_RQ < 3/4`) |

* **Reason Recorded:** `Seed = Ezzini et al. (2021) [DOI: 10.1109/ICSE43902.2021.00133]: sole Round 2 Include paper achieving Near_RQ = 3/4 (I, C, O), matching both I and O, with 87 references (strong for backward snowballing) and 66 citations on Semantic Scholar (within 10–200 range, 11.0 citations/year).`

### 3.2. Snowballing Tracking Table (1 Round Only)

| Seed (DOI) | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `10.1109/ICSE43902.2021.00133` | 1 | lùi | 81 | 80 | 1 |
| `10.1109/ICSE43902.2021.00133` | 1 | tiến | 66 | 59 | 2 |

* **Breakdown of Skimmed & Dedup (`EC-D`) before Adding to `01_all_records.csv`:**
  * **Backward (`References` tab):** Semantic Scholar indexed `81/87` references; skimmed all `81`; skipped `1` duplicate already in main funnel (`EC-D`: Gervasi et al. 2019); added **`80`** records (`source = snowball-back`, `seed = 10.1109/ICSE43902.2021.00133`).
  * **Forward (`Citations` tab, filtered `Year >= 2017`):** Total `66` citations (`< 200`, so all 66 titles were skimmed without needing extra P/I keyword filtering); skipped `7` duplicates/seed-demo records already in `01` (`EC-D`); added **`59`** records (`source = snowball-fwd`, `seed = 10.1109/ICSE43902.2021.00133`).
  * **Total added from Snowballing (`SS`):** `80 + 59 =` **`139`** records.

* **Forward Check — Last 12 Months (`2025–2026`) & Counter-Evidence Candidates (`RBL-2`):**
  * Recent papers citing the seed in 2025–2026 were found and added to `01` (`Ishii et al., 2026` — *Detecting ambiguous sentences in requirements documents using ambiguous word dictionary*, *Software Quality Journal*; `Amna et al., 2025` — *The AmbiTRUS framework for identifying potential ambiguity in user stories*, *JSS*), both passing Round 1 into Round 2.
  * No paper in the forward citations directly refutes the Main RQ (`RBL-2` counter-evidence = none). *(Note: `Zakeri-Nasrabadi & Parsa, 2024` matches 4/4 PICO in `Near_RQ` comparing `ARTA` vs `Smella` on PURE, but its accessible PDF was `arXiv:2403.17479v1` preprint and was excluded at V2 under `IC-T`/`EC-P`).*

### 3.3. Two-Round Screening of Snowballing Records (`SS = 139`)

* **Round 1 (Title & Abstract):** Out of `139` records (`59` fwd + `80` back), **`127`** were excluded (`S1 = 127`: `52` fwd + `75` back), leaving **`12`** candidates entering Round 2 (`S2 = 12`: `7` fwd + `5` back).
* **Round 2 (Full-Text):** Out of `12` candidates:
  * **`3` Included (`KK = 3`):**
    1. **Veizaga, Shin & Briand (2024)** — *Automated Smell Detection and Recommendation in Natural Language Requirements*, *IEEE TSE* (`snowball-fwd`, `DOI: 10.1109/TSE.2024.3361033`).
    2. **Šenkýř & Kroha (2023)** — *Quality Measurement of Functional Requirements*, *ICSOFT 2023* (`snowball-fwd`, `DOI: 10.5220/0012148700003538`).
    3. **Rosadini et al. (2017)** — *Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain*, *REFSQ 2017* (`snowball-back`, `DOI: 10.1007/978-3-319-54045-0_24`). *(No experimental duplication as the 2018 EMSE extension by Ferrari et al. is not included).*
  * **`9` Excluded (`S3 = 9`):**
    * **`3` excluded after reading Full-Text PDF:**
      1. *Zakeri-Nasrabadi & Parsa (2024)* — **`IC-T` / `EC-P`** (retrieved PDF is `arXiv:2403.17479v1` preprint, `March 27, 2024`).
      2. *Zahrin et al. (2023)* — **`EC-N`** (ACM ASSE 2023; only 10 Malay requirement sentences & 13-expert Likert survey, lacking quantitative detection metrics/lexicon).
      3. *Parrales-Bravo et al. (2024)* — **`IC-I`** (IEEE Access *FRUIT*; manual fuzzy-set NFR authoring method on 44 student projects, not automated lexicon/rule-based detection).
    * **`6` excluded due to inaccessible Full-Text PDF (`EC-A`):**
      * *Ishii et al. (2026)*, *Amna et al. (2025)*, *Ferrari & Esuli (2019)*, *Dalpiaz et al. (2019)*, *Ferrari et al. (2018)*, *Femmer et al. (2017)*.
      * **Retrieval attempts:** Checked Semantic Scholar PDF links, Google Scholar, publisher pages (Springer, Elsevier, ACM/IEEE), and open-access repositories; PDFs were unavailable without institutional subscription $\rightarrow$ excluded as **`EC-A`**.

---

## 4. Final Included Primary Studies (`03_final_included.csv` — Total = 7)

| # | Authors (Year) | Title | Venue | Source | DOI | `Near_RQ` |
| :-: | :--- | :--- | :--- | :---: | :--- | :---: |
| **1** | **Ribeiro & Berry (2020)** | The prevalence and severity of persistent ambiguity in software requirements specifications: Is a special effort needed to find them? | *Sci. Comput. Program.* | `OpenAlex` | `10.1016/j.scico.2020.102472` | `I,O` |
| **2** | **Ezzini et al. (2021)** *(Seed)* | Using Domain-Specific Corpora for Improved Handling of Ambiguity in Requirements | *ICSE 2021* | `OpenAlex` | `10.1109/ICSE43902.2021.00133` | `I,C,O` |
| **3** | **Kato & Tsuda (2022)** | A Method of Ambiguity Detection in Requirement Specifications by Using a Knowledge Dictionary | *Procedia Comput. Sci.* | `OpenAlex` | `10.1016/j.procs.2022.09.205` | `I` |
| **4** | **Intana et al. (2024)** | An NLP-Based Approach for Detecting Ambiguity of Thai Software Requirements Specification | *IEEE JCSSE 2024* | `OpenAlex` | `10.1109/JCSSE61278.2024.10613719` | `I,O` |
| **5** | **Veizaga, Shin & Briand (2024)** | Automated Smell Detection and Recommendation in Natural Language Requirements | *IEEE TSE* | `snowball-fwd` | `10.1109/TSE.2024.3361033` | `I,O` |
| **6** | **Šenkýř & Kroha (2023)** | Quality Measurement of Functional Requirements | *ICSOFT 2023* | `snowball-fwd` | `10.5220/0012148700003538` | `P,I` |
| **7** | **Rosadini et al. (2017)** | Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain | *REFSQ 2017* | `snowball-back` | `10.1007/978-3-319-54045-0_24` | `I,O` |

---

## 5. Foundational Reference Baseline (Pre-2017, Outside SLR Synthesis)

Retained separately for background/theory and lexicon construction (`IC-Y` excluded from primary synthesis):
1. **Berry, Kamsties & Krieger (2003)** — *From Contract Drafting to Software Specification: Linguistic Sources of Ambiguity* (source for Berry-style vague/cue-word list).
2. **Tjong & Berry (2013)** — *The Design of SREE - A Prototype Potential Ambiguity Finder for Requirements Specifications and Lessons Learned*, *REFSQ 2013*.
3. **Fabbrini et al. (2001)** — *The linguistic approach to the natural language requirements quality: benefit of the use of an automatic tool*, *IEEE SEW 2001* (`QuARS`).
