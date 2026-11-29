# SOTA verification log (Phase 2)

Verified on 29 November 2026 against the full text of every paper (PDF downloaded from the
ACL Anthology, publisher, JMLR, AAAI OJS or arXiv), plus Anthology BibTeX and Crossref
metadata. This log audits the 23-study draft in `docs/proposal/sota-comparison.md`, which
was LLM-assisted and had not been checked.

Page references use the proceedings page numbers printed on the paper (PDF page in brackets
where helpful). "derived" means that we computed the percentage from counts printed in the paper.

## Summary

| | Count |
|---|---|
| Draft studies checked | 23 |
| Studies that exist with the stated authors, title, venue and year | 23 (none dropped) |
| Studies whose draft numbers were all found in the paper | 10: Gundersen, Dror, Dodge, Shmueli, Benotti, Hershcovich, Magnusson, Rohatgi, Xiao, Karamolegkou. Wording or framing was still fixed for some, e.g. the checklist name (Magnusson) and the data source (Xiao). |
| Studies with at least one number or claim corrected or removed | 13: Wieling, Howcroft, Belz, Rogers, Marie, Arvan, Ducel, Yang, Thaepprasit, Jinnath, Mohapatra, Kunilovskaya, Pattnayak |
| Studies added | 4 (Pineau et al. 2021; Ashurst et al. 2022; Birhane et al. 2022; Gilardi et al. 2023) |
| Works in the final SOTA | 27: 25 in Tables 1–2, plus Rogers et al. 2021 (position paper without corpus figures) and Rohatgi et al. 2023 (corpus resource), which are described in the prose only |

**Numbers the draft invented or attributed wrongly (all removed or corrected):**

- Ducel et al.: "human κ = 0.979" and "classifier F1 = 0.976" are not in the paper. The paper reports observed agreement of 80/83/63% and macro-F of 0.770 (LREC) and 0.701 (ACL).
- Thaepprasit et al.: the pre-mandate rate "<1%" is wrong. The paper says "less than 10%"; the Figure 2 labels range from 2.4% to 9.1%.
- Wieling et al.: approximate reproduction was 6/10, not 5/10.
- Belz et al.: "62 core NLP studies" is wrong. The review covers 35 Anthology papers, 25 non-ACL NLP/ML papers and 7 papers from other fields.
- Yang et al.: "29.0% full compliance" and the per-section fill rates (58/46/34/15/8%) are not in the paper.
- Marie et al.: "<10% human evaluation" is not stated in the text (it appears at most in a figure); removed.
- Arvan et al.: "code sharing >50–70% in checklist venues" is not stated numerically; removed.
- Kunilovskaya et al.: "raw agreement 64.8–98.6% / 68.8–96.9%" mixes per-category rows from an appendix table. The overall figures are 79.2% (human–human) and 79.9% (LLM–gold). The draft's claim that compensation is systematically omitted is also wrong: 56% of tasks report it.
- Pattnayak & Bhatia: "40% omit prompt templates" is wrong. 40% is the share of papers whose *dominant* obstacle is a missing generation-prompt template.
- Mohapatra & Pruthi: "omit *required* accountability declaration" is wrong. The declaration is *expected* by 71% of survey participants, not required by policy.
- Jinnath & Zhao: "6.0% of checklists contain contradictions" is the abstract figure. The body (Sec. 5.4) reports 281/1,809 Main-track papers (15.5%). Both are now quoted and the inconsistency is flagged.
- Rogers et al.: the draft said this paper is the origin of checklist item C1 (compute). That is wrong. ARR states that the checklist draws on Rogers et al. for the data items and on Dodge et al. for the reproducibility items.
- Howcroft et al.: "duo α ≤ 0.64, solo α = 0.12" was garbled; replaced by the range 0.08–0.73 from Table 2.

## Bibliography changes (`phase2-report.bib`)

- **Key rename: `thaeprasit2026limits` → `thaepprasit2026limits`.** Every `\cite` in text reused from Phase 1 must be updated (Phase 1 Section 2 used it twice).
  - The Anthology and Crossref author is "Thaepprasit, Tawan". The PDF itself prints "Thaeprasit", the spelling the reviewer attributed to arXiv. The bib follows the Anthology/Crossref spelling, as the reviewer requested.
- **DOIs of EMNLP 2026 papers corrected.** The Phase 1 bib used `10.18653/v1/2026.findings-emnlp.2386`, which returns HTTP 404. The registered DOIs have no `v1`:
  - `10.18653/2026.findings-emnlp.2386` (Thaepprasit)
  - `10.18653/2026.findings-emnlp.2282` (Mohapatra)
  - `10.18653/2026.emnlp-main.396` (Kunilovskaya)

  All three were checked with doi.org (HTTP 302 to the Anthology). ACL 2026 keeps `v1` (`10.18653/v1/2026.acl-short.22`, which resolves).
- **Missing pages and addresses added:** Mohapatra 48880–48903; Kunilovskaya 9085–9120; addresses for the EMNLP 2026 papers (Budapest) and for Pattnayak (San Diego).
- **Kunilovskaya author list:** "Tewodros Achamaleh" corrected to "Tewodros Achamaleh Bizuneh", as in the Anthology.
- **Yang et al. (ICLR 2024):** the Phase 1 note pointed to a non-existent OpenReview id (`SimpleDatasetCards`). It now uses forum `xC8xh2RSs2`, taken from the ICLR 2024 virtual poster page. The proceedings.iclr.cc PDF URL was checked and serves the paper.
- **Gundersen:** the `number` field was dropped because acl.bst warns when both volume and number are given.
- **Undated policy pages.** In Phase 1, acl.bst rendered these as "nda/ndb". Each now has a year, so every label is unambiguous: ACL Rolling Review 2024, 2025a, 2025b; ACL Anthology 2026.
  - `arrresponsible` → `year = 2024`. The page states "Updated for ARR October 2024 cycle by Anna Rogers".
  - `arrchecklist` → `year = 2025`. The page carries no publication date, but mentions guideline updates of January and April 2025.
  - `anthologycopyright` → `year = 2026`. The page carries no date, so the year of access is used; the note says "Undated page, accessed 3 November 2026".
  - `arrchecklist` and `arrpublic2025` both render as "ACL Rolling Review 2025", and acl.bst disambiguates them as 2025a/2025b. This was checked in the compiled test PDF.
- **Note field.** acl.bst ignores the `doi` and `url` fields, so each entry's `note` now carries the doi.org link (or the Anthology/JMLR/OpenReview URL when no DOI exists).
- **Counts: 35 references.**
  - 26 peer-reviewed papers (23 `@inproceedings`, plus `@article` Wieling, Pineau and Gilardi).
  - **1 preprint-only** (Jinnath & Zhao, arXiv 2608.09280).
  - 8 policy/web documents.
  - **Preprint-only share: 1/35 = 2.9%** (limit < 1/3). Preprint-only among research papers: 1/27.
- Every work with a published version is cited in that version. For Gilardi, Birhane and Ashurst, the figures were read in the open-access text:
  - Gilardi: the PNAS abstract, retrieved from Crossref.
  - Birhane: arXiv v2 of June 2022, the FAccT camera-ready.
  - Ashurst: the FAccT camera-ready PDF hosted at governance.ai, which carries the FAccT '22 header and the DOI.

  In every case the bib cites the published version.

## Per-study verification

Status legend:
- **V**: verified as in the draft.
- **C**: corrected (old value → new value).
- **R**: removed, with the reason.
- **A**: added.

### 1. Gundersen & Kjensmo (2018) — `gundersen2018state`
- Citation: O. E. Gundersen, S. Kjensmo. State of the Art: Reproducibility in Artificial Intelligence. AAAI-18, 32(1):1644–1651. DOI 10.1609/aaai.v32i1.11503 (Crossref checked). Published.
- 400 papers = 100 random papers from each of IJCAI 2013, AAAI 2014, IJCAI 2016 and AAAI 2016; population 1,726; 325 empirical (Table 1, p. 1648). **V** (the draft's venue years were correct).
- 0/400 fully documented: "The RX (R1, R2 and R3) scores were 0.00 for all papers" (p. 1650). **V**
- "20–30% mean coverage": the abstract says "between 20% and 30%". Exact values R1D 0.24, R2D 0.25, R3D 0.26 (Table 2, p. 1650). **C** (made precise)
- Added: R1D 0.21 (2013/2014, n=156) → 0.27 (2016, n=169), a statistically significant increase; no change for R3D (Table 3, p. 1650).

### 2. Wieling, Rawee & van Noord (2018) — `wieling2018reproducibility`
- Computational Linguistics 44(4):641–649. DOI 10.1162/coli_a_00330. Published.
- 395 full papers (164 ACL 2011, 231 ACL 2016) (abstract p. 641; Table 1, p. 645). **V**
- Code available 33.1% (48/145) → 59.3% (131/221); data 75.8% (116/153) → 86.3% (196/227) (Table 1, p. 645). **V**, with the denominators added. Denominators exclude papers that used no data or code.
- Reproduction: "approximately for six papers… only a single paper… exact same results" (abstract, p. 641). **C**: approximate 5/10 → **6/10**; exact 1/10 **V**.

### 3. Dror et al. (2018) — `dror2018hitchhiker`
- ACL 2018 long, pp. 1383–1392. DOI 10.18653/v1/P18-1128. Published.
- 196 ACL 2017 long papers, 180 experimental; 37 TACL papers, 33 experimental (Table 2, p. 1389). **V**
- Significance reported 63/180 ACL = 35.0% (derived); 18/33 TACL = 54.5% (derived) (Table 2; text p. 1389). **V**
- Wrong test 6 of the 42 papers naming a test, i.e. 85.7% valid (derived). **V**, but not used in the table.
- Multiplicity correction 3/110 ACL, 4/19 TACL (p. 1390). **V**; the table shows counts, not the derived percentages.

### 4. Dodge et al. (2019) — `dodge2019show`
- EMNLP-IJCNLP 2019, pp. 2185–2194. DOI 10.18653/v1/D19-1224. Published.
- 50 random EMNLP 2018 papers with experimental results; none reported all items (Sec. 5, pp. 2191–2192). **V**
- 74% best hyperparameters; ≤10% search bounds / number of trials (p. 2192).
- Full list in Appendix A, Table 1 (arXiv 1909.03004, p. 11; the Anthology appendix is supplementary material): splits 92%, best hyperparameters 74%, code 30%, dev accuracy 24%, computing infrastructure 18%, runtime 14%, search strategy 14%, score distribution 10%, number of trials 10%, search bounds 8%. **V**

### 5. Howcroft et al. (2020) — `howcroft2020twenty`
- INLG 2020, pp. 169–182. DOI 10.18653/v1/2020.inlg-1.23. Published.
- 578 INLG/ENLG papers 2000–2019 → 217 likely → 165 with confirmed human evaluation (Table 1, p. 170). **V**
- 478 individual evaluations (Sec. 4, p. 173). **V**
- Missing definitions 279/478 = 58.37%; missing prompts 311/478 = 65.06%; missing criterion names 98/478 (Sec. 3.2.2, p. 172). **V**
- 204 criterion names → 71 normalised criteria (p. 171). **V**
- Krippendorff's α with Jaccard distance ranges from 0.08 to 0.73 across closed-class attributes and tests (Table 2, p. 172). IAA sets were 10 ACL 2020 papers per test (Sec. 3.4, p. 173).
  - **C**: the draft's "solo α = 0.12 / duo ≤ 0.64" replaced by the range. For the criterion attribute, α = 0.12–0.25 in the second test.

### 6. Belz et al. (2021) — `belz2021systematic`
- EACL 2021, pp. 381–393. DOI 10.18653/v1/2021.eacl-main.29. Published.
- Selection (p. 382):
  - 47 Anthology hits, of which 12 were excluded → 35;
  - 25 non-ACL NLP/ML papers;
  - 7 papers from other fields.
- **C**: "n = 62 core NLP studies" → 35 + 25 + 7 papers.
- 513 comparable score pairs; 77 (14.03%) identical; of the other 436, 178 (40.8%) better and 258 (59.2%) worse (Sec. 4, p. 384). **V**
- "REPROLANG peak 2020": "The renewed high numbers for 2020 are almost entirely due to the LREC REPROLANG shared task" (p. 382). **V**; not used in the table.

### 7. Rogers, Baldwin & Leins (2021) — `rogers2021just`
- Findings of EMNLP 2021, pp. 4821–4833. DOI 10.18653/v1/2021.findings-emnlp.414. Published.
- A position paper with no corpus and no quantitative result, so it is kept in the prose only (not in Tables 1–2).
- ARR provenance verified on https://aclrollingreview.org/responsibleNLPresearch/: the checklist "is largely based on the NeurIPS 2021 paper checklist, the reproducible data checklist from Rogers, Baldwin, Leins's EMNLP 2021 paper …, and the NLP Reproducibility Checklist built from Dodge et al. EMNLP 2019".
- **C**: the draft's claim that it originates item C1 (compute) is removed; the data and licensing items stay.

### 8. Shmueli et al. (2021) — `shmueli2021beyond`
- NAACL-HLT 2021, pp. 3758–3769. DOI 10.18653/v1/2021.naacl-main.295. Published.
- 6,776 accepted papers in 16 ACL/EMNLP/NAACL proceedings, 2015–2020 (Table 1, p. 3759). **V**
- 703 (10%) used crowdsourcing; 122 (17%) mention payment; 14 (2%) mention IRB review or exemption (Table 1 and text, p. 3759). **V**
- "Regex screening": the paper identifies crowdsourcing papers by search; the method is shown as "R + H".

### 9. Marie, Fujita & Rubino (2021) — `marie2021scientific`
- ACL-IJCNLP 2021, pp. 7297–7306. DOI 10.18653/v1/2021.acl-long.566. Published.
- 769 MT papers, 2010–2020, from ACL, NAACL, EACL, EMNLP, CoNLL and AACL (Sec. 2, p. 7298). **V**
- BLEU reported 98.8%; BLEU only 74.3%; 82.1% for 2019–2020 (Sec. 3.1, p. 7299). **V**
- Significance testing "never more than 65.0% of the publications in a year (2011)" (Sec. 3.2, p. 7300). **V**
- Copied scores "nearly 40%" in 2019 and 2020 (Sec. 3.3, p. 7301). **V**; dropped from the table for space.
- "<10% human evaluation": **R** (not stated in the text).

### 10. Benotti & Blackburn (2022) — `benotti2022ethics`
- EMNLP 2022, pp. 4509–4516. DOI 10.18653/v1/2022.emnlp-main.299. Published.
- 572 ACL 2021 long papers, 90 with an ethics consideration section (15.7%) (Sec. 2, p. 4510). **V**
- Within the 90: benefits 67 (74%), harms 47 (52%), vulnerable groups 21 (23%) (Table 1, p. 4511). **V**
  - The draft's 74.4/52.2/23.3% are derived from the counts; the paper prints 74/52/23.
- Added: ACL 2022, 141 of 604 long papers had an ethics section (23.3%) (p. 4510).

### 11. Arvan, Pina & Parde (2022) — `arvan2022reproducibility`
- EMNLP 2022, pp. 2350–2361. DOI 10.18653/v1/2022.emnlp-main.150. Published.
- Venues ACL, EMNLP, LREC, NAACL, COLING; papers from 2016 to early summer 2022, but "Data for the year 2022 was not available" (Sec. 5.1 and Fig. 1, p. 2354).
  - **C**: years 2016–2022 → 2016–2021.
- "Out of over 1300 accepted papers at EMNLP 2021, 723 had URLs to a repository" (Sec. 4, p. 2353). **V**
  - The draft's "~55%" is derived and an upper bound (723/1,300); it is not printed in the paper, so the table gives the counts only.
- 8 random EMNLP 2021 papers with code; reproduced 2/8 (Table 2, p. 2355). **V**
- ">50–70% code sharing in checklist venues": **R** (it can only be read from Figure 1).

### 12. Ducel et al. (2022) — `ducel2022do`
- LREC 2022, pp. 564–573 (no DOI; Anthology 2022.lrec-1.60). Published.
- 13,931 articles: 6,669 LREC 2000–2020 and 7,262 ACL 1979–2020 (Sec. 2.1, Table 1, p. 566). **C**: "≈14,000" made exact.
- Manual annotation of 970 articles (550 LREC, 420 ACL) (Sec. 2.2, p. 566). **V**
- 90% of the LREC sample vs. 55% of the ACL sample apply the #BenderRule; 32% of ACL articles should but do not (p. 566). **C**: ACL "60–70%" → 55% (manual); the abstract says "only around half".
- Observed inter-annotator agreement 80%, 83%, 63% (p. 567).
- Classifier (ClassML) macro-F 0.770 (LREC, n=550), 0.701 (ACL, n=420) (Table 3, p. 569).
- **C/R**: "κ = 0.979" and "F1 = 0.976" do not appear anywhere in the paper and were removed.

### 13. Hershcovich et al. (2022) — `hershcovich2022towards`
- EMNLP 2022, pp. 2480–2494. DOI 10.18653/v1/2022.emnlp-main.159. Published.
- Random sample of 100 EMNLP 2021 papers: public weights 13%, training duration 28%, energy 0%, location 3%, emissions 0% (Table 1 and Sec. 3.2, p. 2483). **V**
- Automatic pattern search on the Anthology: published weights about 1% (2017) → more than 4% (2022) (p. 2483). Added to the verification log; not in the table.

### 14. Magnusson, Smith & Dodge (2023) — `magnusson2023reproducibility`
- Findings of ACL 2023, pp. 12789–12811. DOI 10.18653/v1/2023.findings-acl.809. Published.
- 13,655 submissions to EMNLP 2020, EMNLP 2021, NAACL 2021 and ACL 2021. After 3,250 withdrawn or desk-rejected submissions were excluded, 10,405 remained (Table 2 and Sec. 3, p. 12790). **V**
  - **C**: the draft called the instrument the "ACL Reproducibility Checklist"; the paper's name is the "NLP Reproducibility Checklist".
- Abstract (p. 12789):
  - 46% claim to open-source code; those submissions score 8% higher on reproducibility;
  - 44% gather new data; those are 5% less likely to be accepted and score 2% lower on reproducibility. **V**
- Figure 4 (p. 12793): "Link to Code" Yes 47.0% (EMNLP 2020), 46.7% (EMNLP 2021), 43.8% (NAACL 2021), 44.7% (ACL 2021), 45.9% overall. Added (EMNLP-specific figures).

### 15. Rohatgi et al. (2023) — `rohatgi2023acl`
- EMNLP 2023, pp. 10348–10361. DOI 10.18653/v1/2023.emnlp-main.640. Published.
- 73,285 papers from 1952 to September 2022; 210K figures; GROBID full-text extraction (pp. 10348–10350). **V**
- SPECTER topic classifier: macro-F1 66%, accuracy 69% on 509 test papers (5-fold cross-validation over 2,545 papers from 2020–2022 conferences) (Table 5, p. 10354). Added to the log.
- The row was dropped from Table 2 for space because the paper is a corpus resource, not an audit; it remains in the prose.
- Thaepprasit et al. (Sec. 3.2) used ACL-OCL texts for papers before EMNLP 2022 and cross-checked their Docling pipeline against ACL-OCL on ACL 2022 short papers.

### 16. Xiao et al. (2023) — `xiao2023supporting`
- IUI '23 Companion, pp. 75–78. DOI 10.1145/3581754.3584136 (Crossref checked). Published. Figures were read in the identical arXiv 2304.10548v1 (4 pages).
- 668 French children's questions coded by psychologists (Sec. 2). **V**
- GPT-3 vs. expert Cohen's κ 0.61 (question complexity) and 0.38 (syntactic structure); expert–expert 0.88 and 0.90 (Sec. 4, Fig. 1). **V**
- **C**: "IUI 2023 benchmark" was misleading; the data come from an earlier study, not from an IUI benchmark.

### 17. Yang, Liang & Zou (2024) — `yang2024navigating`
- ICLR 2024 (OpenReview xC8xh2RSs2; arXiv 2401.13822, "Published as a conference paper at ICLR 2024"). Published.
- 24,065 dataset repositories as of 16 March 2023; 7,433 non-empty cards (30.9%) (Sec. 2/3 and App., pp. 2–3, 14). **V**
- 86.0% of the 100 most downloaded vs. 7.9% of zero-download cards complete all suggested sections (abstract; p. 4). **V**
- The Considerations section accounts for 2.1% of card text (abstract). Added.
- **R**: "29.0% full 5-section compliance overall" and the section fill-out rates 58/46/34/15/8% are not in the paper.

### 18. Karamolegkou et al. (2025) — `karamolegkou2025ethical`
- NAACL 2025 long, pp. 11618–11635. DOI 10.18653/v1/2025.naacl-long.580. Published. EthiCon is the paper's corpus name ("ETHIcal CONcern statements").
- 4,691 (2023) + 3,357 (2022) = 8,048 articles retrieved; 480 (ACL 2022) + 1,100 (ACL 2023) = 1,580 statements (Sec. 3, p. 11619). **V**
- Cohen's κ "0.77%", a typo in the paper for 0.77 (Sec. 3, p. 11619–11620). **V**
- BERTScore-F1 0.81–0.83 for four open models (Table 1, p. 11620). **V**
- Figure 3, ACL 2023 statements (n = 1,100), p. 11620: disclaimers 67.18%, concerns 40.36%, actions 36.64%, suggestions 27.00%. **V**
- "Over one-third of the papers do not identify any ethical issues" (p. 11620). **V**; this refers to both years, not only to ACL 2023.

### 19. Thaepprasit et al. (2026) — `thaepprasit2026limits` (main comparison point)
- Findings of EMNLP 2026, pp. 51260–51297. DOI 10.18653/2026.findings-emnlp.2386 (Crossref: first author "Thaepprasit"). Published.
- 16,067 papers with Limitations sections analysed (7,052 ACL, 9,015 EMNLP) (Sec. 4, p. 51264). **V**
- Coding test set: 150 papers (30 triple- and 120 double-annotated) (Sec. 3.4, p. 51263).
- Table 2, p. 51264: best setting F1 0.801; α 0.647 with the LLM treated as an extra annotator; human-only α 0.644. **V**
  - The coder is Gemini 3.1 Pro; segmentation uses Gemini 2.5 Flash.
  - The F1 refers to deductive (multi-label) limitation-code assignment.
- Prevalence (Sec. 4.1, p. 51265):
  - "Prior to the mandates, voluntary inclusion was rare (less than 10%)… compliance surged to 97.8% at EMNLP 2022 and 98.9% at ACL 2023, reaching… 100% by EMNLP 2025".
  - **C**: "<1% pre-mandate → >99% post-mandate" → "<10% → 97.8% (EMNLP 2022) … 100% (EMNLP 2025)".
  - Figure 2 labels show 2.4–9.1% for the pre-mandate venue-years. Which venue-year each label belongs to was not read off the bar chart, so the table gives only the range.
- Table 3 and text, p. 51265:
  - 136 flagged papers = 0.85% of 15,944 post-mandate papers;
  - 41 (0.26%) pipeline failures;
  - 95 (0.60%) genuinely without a dedicated section, of which 50 discuss limitations elsewhere and 45 do not discuss them at all. **V**
- Added: EMNLP 2022 had 1,376 papers, with 20 implicit and 10 truly missing (Table 3).

### 20. Jinnath & Zhao (2026) — `jinnath2026checklist` (preprint)
- arXiv 2608.09280 v1 (10 August 2026). A published version was searched for on the web, on Crossref (bibliographic query) and on the arXiv record (no journal-ref, only v1); none was found. It is kept as the only preprint-only reference.
- 73,922 responses (abstract; Sec. 1, p. 2); 3,214 papers and checklists (Fig. 1 caption); Main track 1,809 and Findings 1,405 (Fig. 7; Sec. 5.5). **V**
- 44.9% of NO justifications brief or empty (abstract; Sec. 5, p. 6; conclusion p. 9). **V**. The draft's wording "bad-faith" follows the abstract.
- 53% of authors dismiss potential risks or social impacts (abstract; conclusion). **V**
- Contradictions: the abstract says "6% of all checklists"; Sec. 5.4 (p. 7) says "281 papers (15.5%) contain at least one case"; Findings track 18.1% (Sec. 5.5, p. 9).
  - **C**: both values are reported and the inconsistency is flagged. Use with caution.

### 21. Mohapatra & Pruthi (2026) — `mohapatra2026expectations`
- Findings of EMNLP 2026, pp. 48880–48903. DOI 10.18653/2026.findings-emnlp.2282. Published.
- 13,867 disclosures = 12,577 ICLR + 1,290 EMNLP, extracted from 19,525 ICLR 2026 *submitted* papers and 3,216 EMNLP 2025 *accepted* Main+Findings papers (abstract; Sec. 6.1–6.2, p. 48886). **V**
- 64% of ICLR and 40% of EMNLP papers contain a disclosure (p. 48886). **V**
- "Only 2% and 23% of EMNLP and ICLR disclosures respectively include such a declaration [of responsibility]" (p. 48887; also p. 48881). **V**
  - **C**: the declaration is "expected" by 71% of survey participants, not "required".
- Gemini 2.5 Flash vs. three annotators on 100 disclosures: micro-F1 96.5 (details) and 90.6 (tasks) (Table 19, p. 48900). Human pairwise 94.3 and 88.8 (Table 20, p. 48900). **V**
- Extraction: 100% F1 on 100 papers (p. 48886).
- Note: EMNLP disclosures come partly from the submission checklist (E1), which matters for our item definition.

### 22. Kunilovskaya et al. (2026) — `kunilovskaya2026who`
- EMNLP 2026 main, pp. 9085–9120. DOI 10.18653/2026.emnlp-main.396. Published.
- Venues: main and Findings proceedings of ACL, EMNLP, NAACL, TACL, EACL and AACL, 2018–2025 (Sec. 4, p. 9088). **C**: the draft listed ACL, EMNLP and NAACL only.
- 1,995 keyword candidates → 1,603 papers, 2,667 tasks; gold set 41 of 61 papers, 72 tasks; 12 annotators (Table 1; Secs. 3–4, pp. 9087–9088). **V**
- Human–human 79.2%, α 0.585; Gemini-3.1-Pro 79.9%, α 0.606 (Sec. 6.1, p. 9090; Table 6 appendix). **V**
  - **C/R**: the draft's raw-agreement ranges (64.8–98.6% and 68.8–96.9%) were per-category appendix values and were removed.
- Recruitment 90.4%, expertise 86.5%, training 18.7%, language proficiency 24.0%, compensation 56% (Sec. 6.2, p. 9091; Fig. 2, p. 9092).
  - **C**: the draft's claim of "systematic omission of pay" is wrong.
- Interrupted time series: "no evidence that the introduction of the ACL checklist in 2022 produced a substantial immediate improvement" (p. 9091). Added.

### 23. Pattnayak & Bhatia (2026) — `pattnayak2026reporting`
- ACL 2026 short, pp. 238–249. DOI 10.18653/v1/2026.acl-short.22 (resolves). Published.
- 55 papers, 2022–2025, from ACL, EMNLP, NAACL, EACL, ICLR, NeurIPS, ICML and arXiv (Sec. 3, p. 239). **V**
- Randomness controls missing 75%, traces 61% (abstract, p. 238). **V**
- Macro Cohen's κ 0.78 (p. 239; Table 9, p. 247). **V**
  - Caveat: Sec. 3 says every paper was double-coded, while Appendix E says the κ is computed on the 20-paper reconstruction subset.
- Mean RRI 3.2/8 and 35% high risk (Table 3, p. 241). **V**
- Reconstruction succeeded in 2/20 (p. 241). Added.
- **C**: "40% omit prompt templates" → 40% is the share of papers whose *dominant* obstacle is a missing generation-prompt template (Table 2, p. 241).

### Added studies

**A1. Pineau et al. (2021) — `pineau2021improving`**
- JMLR 22(164):1–20 (jmlr.org page and bib checked). Published.
- Table 1 (p. 9):
  - NeurIPS 2018: under 50% of accepted papers with code at camera-ready.
  - NeurIPS 2019: 6,743 submissions; code at submission 40%, at camera-ready 74.4%.
  - ICML 2019: 36% at submission, 67% at camera-ready.
- Conclusion: code submission rose "from less than 50% a year ago, to nearly 75%" (p. 12).

**A2. Ashurst et al. (2022) — `ashurst2022ai`**
- FAccT '22, pp. 2047–2056. DOI 10.1145/3531146.3533780 (Crossref checked). Published. Read in the FAccT camera-ready PDF (governance.ai) and arXiv 2111.01705.
- All 1,898 NeurIPS 2020 broader-impact statements (p. 2048, footnote).
- Mean length 169 words; around 10% effectively opt out (Sec. 1 summary, p. 2048; Sec. 3.2).
- Opt-outs were coded manually for the 361 statements of 60 words or fewer (arXiv Sec. 3.2.1).

**A3. Birhane et al. (2022) — `birhane2022values`**
- FAccT '22, pp. 173–184. DOI 10.1145/3531146.3533083 (Crossref checked). Published. Figures read in arXiv 2106.15590v2 (21 June 2022).
- 100 most-cited NeurIPS and ICML papers from 2008, 2009, 2018 and 2019.
- 15% justify the project by a societal need; 1% discuss negative potential (abstract).
- 40% double-annotated; paired agreement 87.0%; fuzzy Fleiss' κ 0.45; κ .60 and .79 for the deductive categories (Sec. 3, p. 4 of the arXiv version).

**A4. Gilardi, Alizadeh & Kubli (2023) — `gilardi2023chatgpt`**
- PNAS 120(30):e2305016120. DOI 10.1073/pnas.2305016120 (Crossref checked). Published.
- Published abstract, retrieved via Crossref:
  - n = 6,183 tweets and news articles in four datasets;
  - ChatGPT's zero-shot accuracy exceeds crowd workers' by about 25 percentage points on average;
  - its intercoder agreement exceeds both crowd workers and trained annotators for all tasks;
  - cost under $0.003 per annotation.
- Per-task values appear only in the arXiv text and are not used.

## Claims that could not be fully verified

- **Thaepprasit Figure 2**: which pre-mandate percentage (2.4/2.9/4.2/4.8/9.1%) belongs to which venue-year could not be read reliably from the bar chart. Only the range and the text statement ("less than 10%") are used.
- **Jinnath & Zhao**: internal inconsistency (6% in the abstract vs. 15.5% in Sec. 5.4). Both values are reported; the paper is not peer-reviewed.
- **Pattnayak & Bhatia**: the κ = 0.78 is described inconsistently (all 55 papers vs. a 20-paper subset).
- **Birhane, Ashurst, Xiao**: the figures were checked in the open-access camera-ready or arXiv version, not the paywalled ACM PDF.
  - Ashurst: the FAccT camera-ready was read directly.
  - Birhane: arXiv v2 dates from the FAccT camera-ready period.
  - Xiao: arXiv v1 is the 4-page IUI companion paper.
- **Dodge et al.**: the full percentage list comes from the appendix in the arXiv version. The Anthology main PDF states only 74% and "10% or fewer" in the text.

## Independent review (2026-11-29)

Second reviewer, working from freshly downloaded PDFs (ACL Anthology for all *CL papers, JMLR, arXiv for the
Dodge appendix, Jinnath, Yang, Birhane, Ashurst, Xiao and Gilardi) and from Crossref/doi.org. Page numbers are the
printed proceedings pages.

### Verified (all numbers in Tables 1–2 and the prose re-checked against the paper)

- **Thaepprasit et al. 2026**: 16,067 papers with a Limitations section (7,052 ACL, 9,015 EMNLP) (p. 51264);
  150-paper test set, 30 triple- and 120 double-annotated (Sec. 3.4, p. 51263); F1 0.801, α 0.647, human-only α 0.644,
  all with Gemini 3.1 Pro (Table 2, p. 51264); 136 flagged (0.85%), 41 (0.26%) pipeline failures, 95 (0.60%) missing,
  50 implicit (Sec. 4.1 and Table 3, p. 51265); 97.8% / 98.9% / 100%; "less than 10%" before the mandate; ACL-OCL
  before EMNLP 2022, Docling afterwards (p. 51262). The 16,067 is consistent with Figure 2 (papers *with* a section).
- **Magnusson et al. 2023**: 13,655 submissions, 3,250 withdrawn or desk-rejected, 10,405 analysed (Table 2 and Sec. 3,
  p. 12790); 46% / 8% / 44% / 5% / 2% (abstract); Figure 4 "Link to code" column: 47.0 (EMNLP 2020), 46.7 (EMNLP 2021),
  43.8 (NAACL 2021), 44.7 (ACL 2021), 45.9 overall; 45.9% (47.5% for accepted) in the text (p. 12793).
- **Benotti & Blackburn 2022**: 90/572 (15.7%), ACL 2022 141/604 (23.3%), 67 (74%) / 47 (52%) / 21 (23%) (pp. 4510–4511).
- **Ducel et al. 2022**: 13,931 = 6,669 + 7,262; 970 = 550 + 420; 90% vs. 55%; 32%; agreement 80/83/63%; ClassML
  macro-F 0.770 / 0.701 (pp. 566–569).
- **Karamolegkou et al. 2025**: 4,691 + 3,357 articles; 480 + 1,100 statements; κ "0.77%"; BERTScore-F1 0.81–0.83
  (Table 1); 67.18 / 40.36 / 36.64 / 27.00% (Figure 3) (pp. 11619–11620, App. A p. 11629).
- **Mohapatra & Pruthi 2026**: 19,525 ICLR / 3,216 EMNLP papers; 12,577 / 1,290 disclosures; 64% / 40%; 2% / 23%;
  71%; extraction 100% F1; micro-F1 96.5 / 90.6 (Table 19); human pairwise 94.3 / 88.8 (Table 20) (pp. 48886–48887, 48900).
- **Hershcovich et al. 2022**: 100 random EMNLP 2021 papers: 13 / 28 / 0 / 3 / 0% (Table 1 and Sec. 3.2); ≈1% → >4% weights.
- **Dodge et al. 2019**: 50 random EMNLP 2018 papers, none report all items, 74%, ≤10% (p. 2191); appendix table
  92/74/30/24/18/14/14/10/10/8% (arXiv 1909.03004, App. A).
- **Arvan et al. 2022**: 723 of "over 1300" EMNLP 2021 papers; eight random papers, two run without issues
  ("25% success rate"); 2022 data unavailable (pp. 2353–2356).
- **Gilardi et al. 2023**: PNAS abstract via Crossref: n = 6,183, ≈25 percentage points, intercoder agreement above
  crowd and trained annotators, < $0.003.
- **Pineau et al. 2021**: Table 1, p. 9: NeurIPS 2018 < 50%; ICML 2019 36% / 67%; NeurIPS 2019 6,743 submissions,
  40% / 74.4%.
- **Others**: Wieling (Table 1, p. 645), Dror (Table 2 and p. 1389–1390), Howcroft (Tables 1–2, pp. 170–173),
  Belz (p. 382, 384), Marie (pp. 7299–7300), Shmueli (Table 1, p. 3759), Gundersen (Tables 2–3, p. 1650),
  Kunilovskaya (abstract; Sec. 6), Pattnayak (abstract; Tables 2–3), Jinnath (abstract; Sec. 5.4–5.5),
  Yang (abstract; p. 2), Birhane (abstract; Sec. 3; Tables 1–2), Ashurst (Sec. 1), Xiao (Sec. 4), Rohatgi (p. 10348).
- **Bibliography**: all 24 DOIs resolve (HTTP 302 at doi.org, including the three EMNLP 2026 DOIs without `v1`).
  Crossref first author, venue, year and pages match every DOI entry. JMLR 22(164):1–20, OpenReview `xC8xh2RSs2`,
  the Ducel Anthology page and all eight policy URLs return HTTP 200. The ARR page confirms the provenance statement
  (NeurIPS 2021 checklist, Rogers et al., Dodge et al.). Jinnath & Zhao is still v1 with no journal reference.
- **Compile**: `pdflatex` + `bibtex` + 2× `pdflatex` on `_sota_test.tex`: 0 errors, 0 undefined citations,
  0 overfull boxes, 0 BibTeX warnings; only underfull-box notices in narrow table columns.

### Corrections made (old → new, source)

1. **Karamolegkou venue** (Table 2, prose, this log §18): "ACL 2022, ACL 2023" / "ACL 2023 statements" →
   "ACL Anthology 2022–2023" / "2023 statements". The URLs come from ACL OCL and "include publications from mostly
   5 conferences: ACL, EMNLP, NAACL, ACL-IJCNLP, and EACL" (App. A, p. 11629). Also added the per-year article
   counts (3,357 / 4,691).
2. **Magnusson +8%** (Table 1, prose): "code-Yes submissions +8% reviewer reproducibility score" → "8% higher
   (relative; NAACL, ACL 2021)". Reviewer reproducibility scores exist only for NAACL 2021 and ACL 2021 (Sec. 3, p. 12790),
   and the abstract states the 8% as relative.
3. **Thaepprasit pre-mandate rates** (Table 2, Table 3, prose; this log, "Claims that could not be fully verified"):
   "2.4–9.1% per venue-year" (venue-years unresolved) → "EMNLP 2020 4.8%, EMNLP 2021 4.2%; ACL 2020–22 2.4–9.1%".
   Resolved by rendering Figure 2 (p. 51265) and reading the label colours: ACL 2020 2.4% (blue), EMNLP 2020 4.8% (orange),
   ACL 2021 2.9%, EMNLP 2021 4.2%, ACL 2022 9.1%. The EMNLP values are the direct comparison point for our 2020–2021 strata.
   Also "parser failures" → "extraction failures" (the paper says "extraction pipeline failures").
4. **Wieling code availability** (Table 1, prose): "Code available 33.1% → 59.3%" → "available (in paper or on request)
   33.1% → 59.3%; in-paper link 18.6% → 36.2%". The 33.1/59.3% include code sent by e-mail on request (Table 1, p. 645);
   the in-paper rate is the one comparable with our code-link indicator.
5. **Gilardi agreement** (Table 2, prose): "intercoder agreement above crowd and trained annotators" → "ChatGPT run-to-run
   agreement above crowd and trained-annotator agreement"; accuracy is measured against trained annotators. The arXiv text
   (p. 3) defines intercoder agreement as agreement between two annotators or two ChatGPT runs.
6. **Pineau code at submission** (Table 1): "40% (NeurIPS 2019)" → "40% (NeurIPS 2019, self-reported)" ("About 40% of
   authors reported…", p. 7).
7. **Ducel agreement** (Table 1): subset named: "(double-annotated subset)" (p. 567).
8. **Hershcovich** (Table 1): subset qualifier "borderline = reported" added ("Borderline cases are counted as 'reported'
   for an optimistic estimate", Sec. 3.2).
9. **This-work table**: removed the human κ placeholder for the code link. `A1_code_link` is an automatic URL-regex
   indicator with no human labels (`config/rubric/item_selection.md`; the pilot sheet has only I1–I6). The prose
   sentence on our code-link item now says "automatic code-link indicator (a repository-URL rule without human labels)".
10. **Overclaims** (prose): "IAA between an LLM and humans is now a standard validation step" → "is increasingly reported
    to validate LLM coders". "None aligns a paper with the obligations that applied to it at the time" → "Thaepprasit
    et al. relate one item to one mandate, but none of these audits codes several items per paper against the obligations
    in force at that paper's venue and year". Thaepprasit Table 3 does mark non-compliance with a mandate, so the old
    sentence was not true.
11. **Abbreviation**: BERTScore-F1 defined in the Table 2 caption. "Of which only 2%" → "only 2% of these disclosures"
    (the denominator is disclosures, not papers).
12. **Layout**: after the corrections, both `table*` floats overflowed ("Float too large" by 10.6 pt and 19.2 pt). The
    new cell text was shortened until the warnings disappeared.

### Remaining doubts

- **Pattnayak & Bhatia**: Table 3 RRI percentages (35/55/10%) are multiples of 5 and cannot come from 55 papers, so they
  probably refer to the 20-paper subset. This adds to the κ caveat above. Consider giving only "randomness controls missing
  75%" and the 2/20 reconstruction.
- **Jinnath & Zhao**: the 6% vs. 15.5% inconsistency remains. The paper is the only preprint (1/35).
- **Dodge et al.**: the percentage list is from the arXiv appendix, not the Anthology main PDF. This is acceptable because
  the bib cites the EMNLP version, which has the same content, but say "appendix" if asked.
- **Arvan et al.**: "2/8 reproduced" is the paper's "25% success rate"; strictly, two papers "ran without issues".
- **Hershcovich Table 1** is on p. 2483, but the 2482 footer precedes it in the text layer; no change made.
- **Placeholders**: Table 3 and the Main comparison paragraph still contain `\PHtodo` placeholders (pilot κ, macro-F1,
  eda_350 rates). Criterion 2.5 ("PoC-stage findings") is met only once these are filled from `results/pilot_14/*.json`.

### Length (≈8-page two-column report)

The section now uses about 1.5 pages of prose (≈1,290 words), two near-full-page `table*` floats and a half-column
Table 3. That is about 3.3 pages, or 40% of the report, which is too much. Suggested cuts, which keep what/data/result
for every work in the text:

- **Reproducibility paragraph** (≈340 → ≈220 words):
  - drop Gundersen's trend clause ("with a small but significant rise…");
  - drop the Dodge infrastructure/code numbers (they are in Table 1);
  - shorten Howcroft and Belz to one clause each;
  - drop the "Related audits cover…" examples' secondary numbers (keep one number each).
- **LLM-assisted coding paragraph**: merge it into the "Main comparison points" paragraph. Keep only Kunilovskaya's and
  Mohapatra's LLM-vs-human figures; Xiao and Gilardi stay in Table 2 with one clause in the text.
- **Gap paragraph**: delete the last three sentences if the method section already says that not-applicable cases are
  separated and that evaluators are validated against double annotation (≈50 words).
- **Tables 1–2**: drop secondary figures to save ≈6–8 lines per table:
  - Gundersen R1D trend;
  - Dror multiple-testing counts;
  - Wieling data rates;
  - Belz "worse in 258";
  - Birhane agreement;
  - Mohapatra human pairwise;
  - Kunilovskaya training 18.7%;
  - Pattnayak RRI;
  - Jinnath Findings 18.1%.
- **Placement**: if the template allows an appendix, move parts (c)–(d) or all of Table 2 there and keep Table 1 plus
  the "This work" table in the body.

### Verdict

After the corrections above, every number in `sota_table.tex` and `sota_prose.tex` matches the cited paper and names
its subset. Criterion 1.1/2.5 requires at least 15 works with what/data/result and a table with the dataset and split
for every number. This is met with 27 works, 25 of them tabulated. Reviewer suggestions 1–5 (Rogers, Arvan, Gundersen,
Belz, Rohatgi) are all cited in their published versions. Only 1/35 references is preprint-only. Thaepprasit is spelled
correctly, and there are no n.d.-a/n.d.-b labels. The section is ready once the `\PHtodo` values are filled and the
section is shortened by about one page.
