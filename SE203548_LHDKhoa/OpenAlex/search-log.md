# Search & Screening Log (`search-log.md`)

- **Course:** SWT302 — Class BL3W
- **Topic ID:** `SP27-W3-03`
- **Topic Title:** *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Group:** `RT-SWT302-005-G5`
- **Student:** Lê Hồng Đăng Khoa — **MSSV:** `SE203548`
- **Assigned Database:** OpenAlex (`https://openalex.org/`)
- **Retrieved At:** `2026-12-07`
- **Final Excel Deliverable:** `LHDKhoa_SE203548_Final.xlsx`

---

## 1. Research Question & Official Search Strategy (Main Funnel)

* **Main RQ:** *When scanning 40 frozen requirements documents from PURE, does an ISO/IEC/IEEE 29148 weak-word list flag a different prevalence (%) of ambiguous requirement sentences than a Berry-style vague-word list?*
* **Official Search Query (Version 1):**
```text
("requirements specification" OR "requirements document" OR PURE OR "software requirements") AND ("weak words" OR ambiguity OR "requirements smell" OR "vague terms" OR "rule-based") AND (prevalence OR frequency OR percentage OR occurrence)
```

---

## 2. Main Search Funnel Summary (`source = OpenAlex`)

| Stage | Description | Count | Notes / Breakdown |
| :--- | :--- | :---: | :--- |
| **Initial Valid Records (`XX`)** | Valid records from OpenAlex (having Abstract or DOI) | **536** | Working baseline retrieved on `2026-12-07` |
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
Evaluated across the 4 Round 2 `Include` papers from the main funnel (values synchronized with `LHDKhoa_SE203548_Final.xlsx`):

| Candidate (`Include` V2) | Year (Age to 2026) | `Near_RQ` (P/I/C/O) | Total Refs | Citations (`Final.xlsx` / S2) | Cit./Year (`2026 - Year + 1`) | Result |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Ezzini et al. (2021)** (`https://doi.org/10.1109/icse43902.2021.00133`) | 2021 (6 yrs) | **4/4** (`P,I,C,O`) | **87** | **66** | **11.00** | **SELECTED AS SEED** (Passes all 4 conditions; highest `Near_RQ` [`4/4`], matches both `I` and `O`, longest reference list, highest citations/year in 10–200 range) |
| **Ribeiro & Berry (2020)** (`https://doi.org/10.1016/j.scico.2020.102472`) | 2020 (7 yrs) | 3/4 (`P,I,O`) | 58 | 25 | 3.57 | Runner-up (Passes all 4 conditions, loses on `Near_RQ` count [`3/4 < 4/4`] and citations/year [`3.57 < 11.00`]) |
| **Intana et al. (2024)** (`https://doi.org/10.1109/jcsse61278.2024.10613719`) | 2024 (3 yrs) | 3/4 (`P,I,O`) | 23 | 2 | 0.67 | Excluded at Condition 4 (`Citations = 2 < 10`) |
| **Kato & Tsuda (2022)** (`https://doi.org/10.1016/j.procs.2022.09.205`) | 2022 (5 yrs) | 2/4 (`P,I`) | 27 | 17 | 3.40 | Excluded at Condition 2 (`Near_RQ = 2/4 < 3/4`) |

* **Reason Recorded:** `Seed = Ezzini et al. (2021) [DOI: 10.1109/icse43902.2021.00133]: sole Round 2 Include candidate matching 4/4 PICO elements (Near_RQ = P,I,C,O; matches both I and O; 87 references ideal for backward snowballing; 66 citations on Semantic Scholar within 10–200 range, 11.00 citations/year). Also outperforms Ribeiro & Berry (2020) on Near_RQ count (4/4 vs. 3/4), citations/year (11.00 vs. 3.57), and publication recency (2021 vs. 2020).`

### 3.2. Snowballing Tracking Table (1 Round Only)

| Seed (DOI) | Vòng | Hướng | Số đã lướt | Số thêm vào 01 | Số include cuối |
| :--- | :---: | :--- | :---: | :---: | :---: |
| `10.1109/icse43902.2021.00133` | 1 | lùi | 81 | 80 | 1 |
| `10.1109/icse43902.2021.00133` | 1 | tiến | 66 | 59 | 2 |

* **Breakdown of Skimmed & Dedup (`EC-D`) before Adding to `01_all_records.csv`:**
  * **Backward (`References` tab):** Semantic Scholar indexed `81/87` references; skimmed all `81`; skipped `1` duplicate already in main funnel (`EC-D`: Gervasi et al. 2019); added **`80`** records (`source = snowball-back`, `seed = https://doi.org/10.1109/icse43902.2021.00133`).
  * **Forward (`Citations` tab, filtered `Year >= 2017`):** Total `66` citations (`< 200`, so all 66 titles were skimmed without needing extra P/I keyword filtering); skipped `7` duplicates/seed-demo records already in `01` (`EC-D`); added **`59`** records (`source = snowball-fwd`, `seed = https://doi.org/10.1109/icse43902.2021.00133`).
  * **Total added from Snowballing (`SS`):** `80 + 59 =` **`139`** records.

* **Forward Check — Last 12 Months (`2025–2026`) & Counter-Evidence Candidates (`RBL-2`):**
  * Recent papers citing the seed in 2025–2026 were found and added to `01` (`Ishii et al., 2026` — *Detecting ambiguous sentences in requirements documents using ambiguous word dictionary*, *Software Quality Journal*; `Amna et al., 2025` — *The AmbiTRUS framework for identifying potential ambiguity in user stories*, *JSS*), both passing Round 1 into Round 2.
  * No paper in the forward citations directly refutes the Main RQ (`RBL-2` counter-evidence = none). *(Note: `Zakeri-Nasrabadi & Parsa, 2024` matches 4/4 PICO comparing `ARTA` vs `Smella` on PURE, but its accessible PDF was `arXiv:2403.17479v1` preprint and was excluded at V2 under `IC-T`/`EC-P`).*

### 3.3. Two-Round Screening of Snowballing Records (`SS = 139`)

* **Round 1 (Title & Abstract):** Out of `139` records (`59` fwd + `80` back), **`127`** were excluded (`S1 = 127`: `52` fwd + `75` back), leaving **`12`** candidates entering Round 2 (`S2 = 12`: `7` fwd + `5` back).
* **Round 2 (Full-Text):** Out of `12` candidates:
  * **`3` Included (`KK = 3`):**
    1. **Veizaga, Shin & Briand (2024)** — *Automated Smell Detection and Recommendation in Natural Language Requirements*, *IEEE Transactions on Software Engineering* (`snowball-fwd`, `https://doi.org/10.1109/tse.2024.3361033`, `Near_RQ = I,O`).
    2. **Šenkýř & Kroha (2023)** — *Quality Measurement of Functional Requirements*, *ICSOFT 2023* (`snowball-fwd`, `https://doi.org/10.5220/0012148700003538`, `Near_RQ = P,I`).
    3. **Rosadini et al. (2017)** — *Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain*, *REFSQ 2017* (`snowball-back`, `https://doi.org/10.1007/978-3-319-54045-0_24`, `Near_RQ = I,O`). *(No duplication with Ferrari et al. 2018 as the 2018 version is not included).*
  * **`9` Excluded (`S3 = 9`):**
    * **`3` excluded after reading Full-Text PDF:**
      1. *Zakeri-Nasrabadi & Parsa (2024)* — **`IC-T` / `EC-P`** (retrieved PDF is `arXiv:2403.17479v1` preprint, `March 27, 2024`).
      2. *Zahrin et al. (2023)* — **`EC-N`** (ACM ASSE 2023; only 10 Malay requirement sentences & 13-expert Likert survey, lacking quantitative detection metrics/lexicon).
      3. *Parrales-Bravo et al. (2024)* — **`IC-I`** (IEEE Access *FRUIT*; manual fuzzy-set NFR authoring method on 44 student projects, not automated lexicon/rule-based detection).
    * **`6` excluded due to inaccessible Full-Text PDF (`EC-A`):**
      * *Ishii et al. (2026)*, *Amna et al. (2025)*, *Ferrari & Esuli (2019)*, *Dalpiaz et al. (2019)*, *Ferrari et al. (2018)*, *Femmer et al. (2017)*.
      * **Retrieval attempts:** Checked Semantic Scholar PDF links, Google Scholar, publisher pages (Springer, Elsevier, ACM/IEEE), and open-access repositories; PDFs were unavailable without institutional subscription $\rightarrow$ excluded as **`EC-A`**.

---

## 4. Final Included Primary Studies (`LHDKhoa_SE203548_Final.xlsx` — Total = 7)

| # | Title | Authors (Year) | Venue | Source | Retrieved At | DOI | Citations | `Near_RQ` |
| :-: | :--- | :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **1** | A Method of Ambiguity Detection in Requirement Specifications by Using a Knowledge Dictionary | Toshiharu KATO \| Kazuhiko TSUDA (2022) | *Procedia Computer Science* | `OpenAlex` | `12/7/2026` | `https://doi.org/10.1016/j.procs.2022.09.205` | 17 | `P,I` |
| **2** | The prevalence and severity of persistent ambiguity in software requirements specifications: Is a special effort needed to find them? | Cristina Ribeiro \| Daniel M. Berry (2020) | *Science of Computer Programming* | `OpenAlex` | `12/7/2026` | `https://doi.org/10.1016/j.scico.2020.102472` | 25 | `P,I,O` |
| **3** | An NLP-Based Approach for Detecting Ambiguity of Thai Software Requirements Specification | Adisak Intana et al. (2024) | *International Joint Conference on Computer Science and Software Engineering* | `OpenAlex` | `12/7/2026` | `https://doi.org/10.1109/jcsse61278.2024.10613719` | 2 | `P,I,O` |
| **4** | Using Domain-Specific Corpora for Improved Handling of Ambiguity in Requirements *(Seed)* | Saad Ezzini et al. (2021) | *ACM/IEEE International Conference on Software Engineering (ICSE 2021)* | `OpenAlex` | `12/7/2026` | `https://doi.org/10.1109/icse43902.2021.00133` | 66 | `P,I,C,O` |
| **5** | Automated Smell Detection and Recommendation in Natural Language Requirements | Alvaro Veizaga \| Seung Yeob Shin \| Lionel C. Briand (2024) | *IEEE Transactions on Software Engineering* | `snowball-fwd` | `12/10/2026` | `https://doi.org/10.1109/tse.2024.3361033` | 34 | `I,O` |
| **6** | Quality Measurement of Functional Requirements | David Šenkýř \| Petr Kroha (2023) | *Proceedings of the 18th International Conference on Software Technologies (ICSOFT 2023)* | `snowball-fwd` | `12/10/2026` | `https://doi.org/10.5220/0012148700003538` | 1 | `P,I` |
| **7** | Using NLP to Detect Requirements Defects: An Industrial Experience in the Railway Domain | Benedetta Rosadini et al. (2017) | *Requirements Engineering: Foundation for Software Quality (REFSQ 2017)* | `snowball-back` | `12/10/2026` | `https://doi.org/10.1007/978-3-319-54045-0_24` | 65 | `I,O` |

> **Note on `Near_RQ` Annotation Consistency:** For the 4 main-funnel studies (#1–#4), `P` was annotated at Round 2 under the broader real-world SRS interpretation (and `Ezzini et al., 2021` additionally matched `C` via its domain-specific vs. generic corpus baseline comparison in Table IV). For the 3 snowballing studies (#5–#7), `P` was evaluated strictly against direct usage of the **PURE** dataset (`Šenkýř & Kroha, 2023` uses 18 PURE documents $\rightarrow$ `P,I`; `Veizaga et al., 2024` and `Rosadini et al., 2017` evaluate on industrial financial/railway SRS $\rightarrow$ `I,O`).

---

## 5. Foundational Reference Baseline (Pre-2017, Outside SLR Synthesis)

Retained separately for background/theory and lexicon construction (`IC-Y` excluded from primary synthesis):
1. **Berry, Kamsties & Krieger (2003)** — *From Contract Drafting to Software Specification: Linguistic Sources of Ambiguity* (source for Berry-style vague/cue-word list).
2. **Tjong & Berry (2013)** — *The Design of SREE - A Prototype Potential Ambiguity Finder for Requirements Specifications and Lessons Learned*, *REFSQ 2013*.
3. **Fabbrini et al. (2001)** — *The linguistic approach to the natural language requirements quality: benefit of the use of an automatic tool*, *IEEE SEW 2001* (`QuARS`).
