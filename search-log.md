# Search Log — OpenAlex

- **Member:** Le Hong Dang Khoa (`SE203548`)
- **Group:** `RT-SWT302-005-G5`
- **Topic ID:** `SP27-W3-03` — *Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons*
- **Database:** OpenAlex (`https://openalex.org/`)
- **Retrieved At:** `2026-12-07`
- **Active Working Dataset (Post-Preliminary Filter):** `536` records *(after excluding 34 raw hits missing both Abstract and DOI)*
- **Clean Screening Dataset:** `LHDKhoa_SE203548.xlsx` (`473` records with 100% Title & Abstract)
- **Round 1 Screened Output:** `LHDKhoa_SE203548_screened_round1.xlsx` (`473` records screened)

---

## 1. Official Search Query (Version 1 — Retained for Transparent PRISMA Screening)

```text
("requirements specification" OR "requirements document" OR PURE OR "software requirements") AND ("weak words" OR ambiguity OR "requirements smell" OR "vague terms" OR "rule-based") AND (prevalence OR frequency OR percentage OR occurrence)
```

---

## 2. Phase 1 — Data Cleaning & Multi-Source Abstract Enrichment Log

Because many raw OpenAlex records initially lacked abstracts due to publisher paywalls, a two-wave multi-source enrichment and PRISMA cleaning pipeline was executed while retaining `Source = OpenAlex` and recording abstract provenance in `Abstract Source`:

1. **Working Baseline (`536` records):** Retained OpenAlex records containing at least an Abstract or a traceable DOI (after excluding 34 untraceable raw hits lacking both Abstract and DOI).
2. **Multi-Source Abstract Enrichment (Wave 1 & Wave 2):**
   - **Wave 1 (DOI-based APIs):** Crossref (`+40`), Semantic Scholar (`+31`).
   - **Wave 2 (Academic Graph & Publisher APIs + Manual DOI):** OpenAIRE Graph API & Europe PMC (`+99`), NASA ADS / SciX (`+10`), Springer Nature Meta API (`+7`), PubMed & Crossref query (`+2` abstracts, `+1` DOI), and manual retrieval via official publisher landing pages (`Publisher (DOI)`) for core Software Engineering seed papers.
   - **Result:** `478 / 536` (`89.2%`) records enriched with complete abstracts (`Abstract Source` recorded transparently).
3. **Deduplication (Normalized Title & DOI):** Removed **`-6`** duplicate records (`EC-D`) $\rightarrow$ **`530`** records.
4. **Incomplete Records Removed (Missing Abstract):** Removed **`-57`** non-abstracted records (book reviews, letters, off-topic notes) $\rightarrow$ **`473`** clean records (`100%` Title & Abstract coverage) saved in `LHDKhoa_SE203548.xlsx`.

---

## 3. Phase 2 — Round 1 Screening Log (Title & Abstract Screening)

Screening followed the sequential protocol in `rq-check.md` (`IC-Y` $\rightarrow$ `IC-L` $\rightarrow$ `IC-T` $\rightarrow$ `EC-O` $\rightarrow$ `EC-P` $\rightarrow$ `IC-I`). Three columns (`Screening Decision`, `IC/EC Code`, `Reason`) were appended, with every row (`Include`, `Exclude`, and `Unsure`) justified using exact keywords from its Title and Abstract.

| Stage / Screening Outcome | Description | Count |
| :--- | :--- | :---: |
| **Working Dataset (Eligible for Enrichment)** | OpenAlex records with Abstract or DOI | **536** |
| **Deduplication** | Duplicate records removed (`EC-D`) | **-6** |
| **Incomplete records removed** | Records still lacking Abstract after multi-source enrichment | **-57** |
| **Records Screened (Title & Abstract)** | Clean dataset evaluated in Round 1 (`LHDKhoa_SE203548.xlsx`) | **473** |
| $\hookrightarrow$ **Include (Round 1)** | Meets `IC-Y`, `IC-L`, `IC-T`, `IC-I`; no `EC` violated (`PASS`) | **14** |
| $\hookrightarrow$ **Unsure (Deferred to Round 2)** | Pending full-text verification (`IC-T`: 3; `IC-I`: 1) | **4** |
| $\quad$ • Pending `IC-T` check | Book chapter (`Springer eBooks`, Berry et al. 2025) & 2 `Zenodo` companion artifacts | **3** |
| $\quad$ • Pending `IC-I` check | LLM ambiguity resolution paper (Tahir et al. 2026) needing detection/lexicon check | **1** |
| $\hookrightarrow$ **Exclude (Round 1)** | Total excluded at Title & Abstract stage | **455** |
| $\quad$ • `IC-Y` (Out of Year Range) | Published before 2017 (pre-PURE baseline; 8 RE papers noted for snowballing) | **212** |
| $\quad$ • `IC-L` (Non-English) | Non-English title/publication (Chinese titles) | **2** |
| $\quad$ • `EC-O` (Off-topic) | Outside Software Requirements Engineering (biomedical, acoustics, radar/GNSS, physics, etc.) | **228** |
| $\quad$ • `EC-S` (Secondary Study) | Mapping studies / systematic or scoping reviews (incl. 1 SE mapping study) | **4** |
| $\quad$ • `EC-P` (Non-peer-reviewed) | Preprints (`arXiv`, `Zenodo`) in SE/CS lacking peer review | **2** |
| $\quad$ • `IC-I` (Not Matching Intervention) | SE/RE papers (2017–2026) not addressing ambiguity/weak-word/smell detection | **7** |
| **Advancing to Round 2 (Full-Text)** | `Include` (`14`) + `Unsure` (`4`) | **18** |

---

## 4. Next Steps (Round 2 — Full-Text Screening)
1. Retrieve full-text PDFs for the **18** advancing records (`14 Include` + `4 Unsure`, including locating companion full papers for the 2 Zenodo artifacts).
2. Re-verify Round 1 criteria and evaluate Round 2 criteria (`IC-E` $\rightarrow$ `EC-S` $\rightarrow$ `EC-N` $\rightarrow$ `EC-A`).
3. Review the **8** pre-2017 RE/ambiguity records flagged under `IC-Y` as backward snowballing / foundational lexicon baseline references.
