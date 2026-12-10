# Search Log — Google Scholar (SE203446 · Nguyễn Phước Việt)

- **Source / Tool:** Google Scholar (retrieved via SerpApi, enriched with OpenAlex, Semantic Scholar, arXiv API, web meta tags, and manual full-abstract/DOI checks)
- **Date Retrieved:** 2026-12-07
- **Search Query:**
  `("PURE dataset" OR "Public Requirements" OR ("PURE" "Ferrari")) ("requirements specification" OR "software requirements") ("ambiguity" OR "weak words" OR "requirements smell")`

## Record Counts & Screening Summary (v1)
- **Records after deduplication & cleaning (`02_after_screening_v1.csv`):** 362
- **Round 1 (`v1_decision`):**
  - `INCLUDE`: 46
  - `EXCLUDE`: 316
  - `Unsure`: 0
- **Missing fields in `02_after_screening_v1.csv`:**
  - `Abstract`: 0 missing (all 46 `INCLUDE` records have full abstracts)
  - `Year`: 11 missing
  - `DOI`: 192 missing

## Notes
- Any manual row deletions made during cleanup were applied consistently across working records so v1 counts match the final exported `02_after_screening_v1.csv`.
- Full-text retrieval (Step 5) completed for the 46 `INCLUDE` records; Round 2 full-text screening (`03_after_screening_v2.csv`) is next.
