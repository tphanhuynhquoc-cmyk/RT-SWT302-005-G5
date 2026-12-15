# Research Question & Protocol Check (`rq-check.md`)

- **Topic ID:** SP27-W3-03
- **Group:** RT-SWT302-005-G5
- **Topic Title:** Prevalence of Flagged Ambiguous Requirement Sentences in PURE: Two Lexicons

---

## 1. Research Questions (RQ)

- **Main RQ:** How does the prevalence of flagged ambiguous requirement sentences in the PURE dataset differ when evaluated using two distinct ambiguity/weak-word lexicons?
- **Sub-RQ1:** What proportion of requirement sentences across the PURE dataset is flagged as ambiguous by Lexicon A compared to Lexicon B?
- **Sub-RQ2:** What is the degree of agreement and overlap (e.g., Jaccard similarity, Cohen's kappa, or category-level discrepancy) between the two lexicons when flagging ambiguous requirements?

---

## 2. PICO Decomposition

| Component | Definition for SP27-W3-03 |
| :--- | :--- |
| **P (Population)** | Natural language software requirement sentences in the public **PURE** (*PUblic REquirements*) dataset. |
| **I (Intervention)** | Automated detection/flagging using **Lexicon 1** (e.g., standard requirements ambiguity / weak-word lexicon such as Berry et al. / IEEE 830 / QuARS). |
| **C (Comparison)** | Automated detection/flagging using **Lexicon 2** (a distinct requirements smell / lexical ambiguity dictionary, e.g., Femmer et al. requirements smells). |
| **O (Outcome)** | Prevalence rate (% of flagged requirement sentences), overlap/disagreement rates, and distribution of ambiguity/smell types across documents. |

---

## 3. Inclusion & Exclusion Criteria (`IC` / `EC`)

### Inclusion Criteria (`IC` - Must meet all)
- **`IC-Y` (Publication Year):** Published between **2017 and 2026** (since the PURE dataset was introduced in 2017; foundational lexicon papers prior to 2017 are retained only via snowballing/reference baseline).
- **`IC-L` (Language):** Written in **English**.
- **`IC-T` (Publication Type):** Peer-reviewed primary research papers (journal articles or conference/workshop full papers).
- **`IC-I` (Topic & Intervention):** Investigates lexical ambiguity, weak words, or requirements smells detection in natural language software requirements (using lexicons, rule-based NLP, or evaluating on the PURE dataset).
- **`IC-E` (Empirical Evidence):** Reports empirical evaluation, quantitative prevalence/detection metrics, or explicit lexicon definitions applicable to requirements sentences.

### Exclusion Criteria (`EC` - Exclude if any applies)
- **`EC-O` (Off-topic):** Focuses on general NLP ambiguity outside software requirements engineering (e.g., general machine translation, biomedical text, legal contracts unrelated to SRS).
- **`EC-P` (Non-peer-reviewed / Short format):** Posters, presentation slides, editorials, tutorials, books, theses, or short abstracts (< 4 pages) lacking full methodology.
- **`EC-S` (Secondary Study):** Secondary studies such as Systematic Literature Reviews (SLR), Systematic Mapping Studies (SMS), or surveys (excluded from primary synthesis; kept separately for snowballing).
- **`EC-N` (No Empirical Data):** Purely conceptual/opinion papers without experimental results, dataset evaluation, or concrete lexicon rules.
- **`EC-D` (Duplicate):** Duplicate records retrieved across multiple databases (handled during deduplication).
- **`EC-A` (Inaccessible Full-Text):** Full-text PDF cannot be retrieved after checking publisher links, open-access repositories, and library access.

---

## 4. Screening Order Rules
1. **Round 1 (Title & Abstract):** Evaluate sequentially in order: `IC-Y` -> `IC-L` -> `IC-T` -> `EC-O` -> `EC-P` -> `IC-I`. Mark `Unsure` if abstract lacks sufficient detail.
2. **Round 2 (Full-Text):** Re-verify Round 1 criteria, then evaluate: `IC-E` -> `EC-S` -> `EC-N` (and `EC-A` only if full-text retrieval fails).