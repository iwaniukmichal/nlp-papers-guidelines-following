# Final review of the Phase 2 report (2026-11-29)

Reviewer role: strict independent grader and methodological reviewer. Inputs: `docs/phase2/phase2-report.tex` with
`rebuttal.tex`, `appendix_*.tex`, `tables/`, `figures/` and both bib files; the compiled PDF (all 31 pages read
visually); `docs/course_rules/Assessment criteria.pdf`; `docs/proposal/feedback.md` and `QA-questions.md`. Ground
truth: `notes/results.md` (with its Review), `results_numbers.json`, `engineering_report.md`, `model_choice.md` (with
its Review), `sota_verification.md`, `README.md`, `config/`, `data/`, `runs/` and `results/`.
No LLM API was called and nothing was committed.

## 0. Commands run

| Command | Result |
|---|---|
| `uv run pytest -q` (working tree) | **75 passed** in 0.25 s |
| `make reproduce-pilot-rules` (working tree, PDFs cached) | MF1 0.4562 [0.4064, 0.6406], raw agr. 0.7262, κ 0.578, MF1_ref 0.4781, **`Headline check vs README: MATCH`**. Equal to README, App. D and Table 4. |
| README quick start in a fresh copy of every tracked + untracked, non-ignored file (no `data/raw`, no `.venv`): `uv sync && uv run pytest -q && make reproduce-pilot-rules` | 14/14 PDFs downloaded, checksums match, re-run identical on 98 records, **75 passed, MATCH, 33 s total**. |
| `git show HEAD:README.md`, `git ls-files` | The **committed** repository (HEAD `73d5499`) has none of these: `Makefile`, `scripts/run_pipeline.py`, scripts 09–13, `config/llm.toml`, `anonymize.py`, `openrouter.py`, the dev/test/eda/auto samples, `pdf_checksums/`, the 2026-11-29 runs, or `docs/phase2/`. A stranger who clones GitHub today **cannot** run the README. |
| File hashes in App. D (prompt, rubric, no-examples rubric, `llm.toml`, `requirements.csv`, manifest) | All six match. `uv 0.12.17` and `config_version 1.2.0` match too. |
| Register counts | 32 documents (17 EMNLP / 11 ARR / 4 ACL), 30 with a Wayback capture, 362 inventory rows (all `verified`; Chodań 132, Guzik 83, Borycki 79, Iwaniuk 68), 34 requirements, 49 item × year cells. All match. |
| Providers in `runs/*/usage.json` | Muse Ember: Google in every call (14 × 8 pilot runs, 350 × 2 eda runs). DeepSeek: Parasail, Makora, InferenceNet, Nebius, Cohere. Matches the data statement. |
| Rebuild: `pdflatex` + `bibtex` + 2 × `pdflatex` | 0 errors, 0 undefined references or citations, 0 overfull boxes, 0 BibTeX warnings, 31 pages, 49 references. |

Side effect: `make reproduce-pilot-rules` re-timed the pilot stages in `results/runtime/runtime_memory.json`
(untracked). No table changed, because the tables were not regenerated.

## 1. Scores (criteria 2.1–2.9)

| # | Pts | Score now | Score after the blockers are fixed | Justification and gaps |
|---|---|---|---|---|
| 2.1 PoC | 4 | **4** (2 if graded from the GitHub HEAD) | 4 | The pipeline runs end to end on real data and gives a number (MATCH reproduced in a fresh copy). The code behind the headline numbers (`run_pipeline.py`, OpenRouter client, anonymiser, scripts 09–13) is uncommitted, and "a number with no code" scores half. |
| 2.2 EDA | 3 | **3** | 3 | Covered: label distributions (Tab. 3, 21), length (pages and words per year, Tab. 20), duplicates (0 identifiers, 1 title pair), leakage between all splits plus the pilot→rubric path, a comparison with Thaepprasit et al. per year with Wilson CIs, and a reason for not using ACL OCL. Nothing missing. |
| 2.3 Plan and settings | 3 | **3** | 3 | Two method classes (rules; prompted LLMs, two developers). Hyperparameters are in Tab. 13 and App. C.4, splits in Tab. 12 with seeds, and metrics are fixed in advance (Sec. 5.3). |
| 2.4 Rebuttal | 3 | **3** (small risk of half) | 3 | 75 rows, each with a decision and a place; every review section and all 18 Q&A questions are covered. Before my fixes, five rows had wrong numbers or references (§3). Remaining risks: there is no row for the unscored "What deserves praise" / expert-note praise; R1.2-d promises time logging that appears nowhere in the report or the sheets. |
| 2.5 Revised SOTA | 2 | **2** | 2 | Phase 1 had no table. There are now 25 tabulated works plus 2 described, with a "this work" column in Tab. 1 that names split, n and method. The reviewer's five suggestions were added. |
| 2.6 README | 2 | **0–1** (GitHub HEAD) | 2 | The README works literally from the working tree (verified). It fails from the repository that a stranger can clone (no `Makefile`). The README also says "73 tests" (actual 75), "~10 min" for `make eda` (the report says ~15 min; a fresh download is ~18 min), and its runtime table disagrees with Tab. 19. |
| 2.7 Runtime | 1 | **1** | 1 | Measured wall time, CPU time, peak memory, hardware, tokens and cost. No training stage, and this is stated. |
| 2.8 Contribution table | 1 (required) | **0.5** | 1 | The table is present with hours. Consistency with the history is weak: Iwaniuk has 2 commits (init, fix) plus 2 PR merges; Guzik has none; all Nov 28–29 work (148 changed or untracked paths) is uncommitted. The table also omits the inventory verification that App. C.1 credits to Guzik (83 rows), Borycki (79) and Iwaniuk (68). |
| 2.9 Text and references | 1 | **1** (risk of half) | 1 | Published versions are cited and 1/49 references is a preprint. Abbreviations are defined in the main text. Minor gaps: RSS, p95 and OCL are not expanded; the main text has no Conclusions paragraph; Appendix B leaves a nearly blank page. |

**Total: about 17.5–18/20 if graded on the working tree; about 15/20 if graded on the current GitHub HEAD;
20/20 is reachable after the blockers in §6.**

## 2. Fixes made (old → new)

All fixes are in `docs/phase2/`. The report was rebuilt with 0 errors, 0 undefined references and 0 overfull boxes.

| # | File / place | Old → new | Reason |
|---|---|---|---|
| 1 | `tables/t1_evaluator_comparison.tex`, row "muse no-ex., majority", Agr. | `0.941` → `0.940` | 79/84 = 0.94048. The script rounds 0.9405 a second time, which makes the table contradict the text (0.940) and results.md. **The generator must be fixed too** (see §6), or regeneration will undo this. |
| 2 | `phase2-report.tex`, abstract | "while 63% of pre-mandate papers already discussed limitations without one" → "while, according to unvalidated LLM labels, 63% …" | The number comes from unvalidated LLM labels and is prompt-sensitive (70% few-shot). |
| 3 | Sec. 5.2, Frozen protocol | "cannot leak pilot labels" → "contains no labelled pilot example (its decision trees still encode pilot adjudications, Section 5.1)" | The old wording overclaimed and contradicted Sec. 5.1 and the results.md review (R4). |
| 4 | Sec. 6, Stability | "with I3 applicability least stable (Table 15)" → "I4 flips most often (4 of 28 units over both rubrics) and the two largest jumps concern I3 applicability (Table 15)" | Table 15 shows the most flips for I4 (1 + 3), not I3 (2 + 1). |
| 5 | Sec. 6, Stability | Added: "in the low-effort run 92.2% of Muse Ember quotations overlapped a human evidence span (rules: 73.8%)" (source: engineering_report.md §3.1) | Rebuttal QA-15 cites these numbers at Sec. 6, but they were not in the report. |
| 6 | Sec. 6, Yearly series | "the mandate mainly changed *where* limitations are written" → "at the mandate, mainly *where* limitations are written changed (an association, not a causal estimate)" | The old sentence was causal, against the report's own non-causal design. |
| 7 | Tab. 2, pilot_14 row | "18 Nov. 2026" → "completed 16 Nov. 2026" | 18 Nov. was the sheet deadline. Labels and adjudication were committed on 16 Nov. (470a8ef). |
| 8 | Tab. 2 caption | Added "W2, W4 = weeks of the plan (Table 6)" | Undefined abbreviation at first use. |
| 9 | Sec. 11 | Added the sentence "Table 7 lists the Phase 2 tasks and hours of each member"; float `[h]` → `[!ht]` | After the edits the table floated away, leaving an empty Sec. 11 heading. |
| 10 | `appendix_details.tex`, C.1 | Merged the stray paragraph "Table 11 is derived from …" into the previous one; added `\allowbreak` in the path | The line had very loose justified spacing in the PDF. |
| 11 | `rebuttal.tex` R1.1-c | Added "set side by side only for orientation (different tasks: multi-label limitation codes vs. our evidence statuses)" | Thaepprasit's F1 0.801 is not comparable with our macro-F1. |
| 12 | R1.2-a | "TO COLLECT for development, test and corpus" → "… and auto_1400 (no full-corpus run, Sec. 7)" | The old text contradicted Sec. 7 (no full-corpus run). |
| 13 | R1.2-c | "rule-baseline distribution per year on eda_350 … App. E" → "automatic label distributions (rules and Muse Ember, pooled over years) on eda_350 … Tab. 21" | Tab. 21 is pooled, not per year. |
| 14 | QA-1 | "(no loss for either model)" → "(no significant change for either model)" | DeepSeek raw agreement fell from 0.881 to 0.869 (4 vs. 5 discordant units). |
| 15 | QA-3 | "DeepSeek 13% vs. 13%" → "12% vs. 13%" | Matches Tabs. 5 and 16 (3/24 shown as .12). |
| 16 | QA-4 | "the rules agree … on 61/84" → "the Phase 1 rules agree … on 55/84 (rules with rubric v2: 61/84)" | The 28 disagreements (slide 10) were Phase 1 rules vs. Gemini; rules v1 raw agreement is 0.655 = 55/84. |
| 17 | QA-4 | "Muse Ember's few errors are all too low" → "four of Muse Ember's five errors are too low … and one is non-ordinal (I3 adequate coded as not applicable)" | Tab. 16: no-ex. majority directions 0/0/1 and 0/4/0. |
| 18 | QA-5 Where | "Tab. 4" → "Tabs. 4, 15" | The flip rates are in Tab. 15. |
| 19 | QA-6 | "so the mandate mainly changed section presence" → "so the change at the mandate lies mainly in section presence" | Causal wording. |
| 20 | QA-15 Where | "Sec. 6; Tab. 6" → "Sec. 6 (stability); Tabs. 4, 6" | Now points to where the numbers are. |
| 21 | QA-17 Where | "Secs. 5.1, 5.1, 9" → "Secs. 5.1, 9" | `sec:parsing` and `sec:rubric` both resolve to 5.1. |
| 22 | `phase2-report.bib` | Protected case in "{A}nalyzing" (Thaepprasit), "{A} Large-Scale" (Jinnath), "`{J}ust … {A} Checklist" (Rogers) | The PDF printed "What limits us? analyzing", "? a large-scale", "'just … ' a checklist". |

A backup of the pre-review state is in the session scratchpad (`phase2_backup/`).

## 3. Rebuttal audit

Legend: OK = a row exists, the decision is explicit, the answer is substantive and the cited place contains the
change. FIXED = it was wrong and I corrected it (§2). OPEN = still needs action (§6).

### 3a. Written review (feedback.md)

| Feedback point | Row | Decision | Place verified | Status |
|---|---|---|---|---|
| 1.1 ≥15 works with what/data/result | R1.1-a | Fixed | Sec. 2 (27 works), Tabs. 9–10 (25 rows) | OK |
| 1.1 table of published numbers with dataset/split | R1.1-b | Fixed | Tab. 1, App. B | OK |
| 1.1 Magnusson / Thaepprasit not compared with numbers | R1.1-c | Fixed | Tab. 1, Fig. 1, Sec. 2 | FIXED (comparability caveat added) |
| 1.2 READY/TO COLLECT labels (incl. register, evaluator outputs) | R1.2-a | Fixed | Tab. 2 | FIXED ("corpus") |
| 1.2 corpus size per year × track | R1.2-b | Fixed | App. C.1, Tab. 20 | OK |
| 1.2 class balance / Thaepprasit prevalence | R1.2-c | Fixed | Tab. 3, Sec. 3.1, Tab. 21 | FIXED (pooled, not per year) |
| 1.2 named annotators, dates, workload | R1.2-d | Fixed | Tab. 2, Sec. 8, Tab. 6 | OPEN: "Annotators record their time per batch" is not in Sec. 8, Tab. 6 or the sheets (no time column) |
| 1.2 register count, licence, status | R1.2-e | Fixed | Sec. 3, App. C.1, Tabs. 2, 11 | OK (counts verified) |
| 1.2 praise / "Docling parser" | R1.2-f | Correction | Sec. 5.1; Phase 1 §4.1 does say PyMuPDF | OK |
| 1.3 pipeline figure | R1.3-a | Fixed | Fig. 2 | OK |
| 1.3 weekly plan with owners | R1.3-b | Fixed | Tab. 6 | OK |
| 1.3 deliverables | R1.3-c | Fixed | Sec. 1.3 | OK |
| 1.3 primary metric per RQ | R1.3-d | Fixed | Sec. 1.2, 5.3, C.5 | OK |
| 1.3 praise: metrics fixed in advance | R1.3-e | Kept | Secs. 5.3, C.5 | OK |
| 1.4 abbreviations AI/API/GPU/F1/CC BY/PDF | R1.4-a | Fixed | abstract, Secs. 2, 3, 3.1, 5.2, 5.3 | OK (all defined at first use) |
| 1.4 C1/B2, EthiCon | R1.4-b | Fixed | Secs. 5.1, 2 | OK |
| 1.4 "Thaepprasit" | R1.4-c | Fixed | references | OK |
| 1.4 nda/ndb | R1.4-d | Fixed | references (2024, 2025a/b, 2026) | OK |
| 1.4 three compressed sentences | R1.4-e/f/g | Fixed | Sec. 1.2 H1; App. C.1; App. C.5 | OK (each rewritten) |
| 1.4 references sound, 1/15 preprint | R1.4-h | Kept | 49 refs, 1 preprint | OK |
| 1.5 policy licence | R1.5-a | Fixed | Sec. 10, Tab. 2 | OPEN: `data/policy_sources/` (60 HTML/TXT snapshots) **is committed to git**, which contradicts "we release only URLs…" |
| 1.5 personal data explicit | R1.5-b | Fixed | Sec. 10 | OK |
| 1.5 "where feasible" | R1.5-c | Fixed | Sec. 5.1, App. C.1 (432/434, 431 footers) | OK (verified in engineering_report) |
| 1.5 re-identification | R1.5-d | Fixed | Sec. 10 | OPEN: per-paper eda_350 LLM outputs in `runs/` will be public once committed, but the text says automatic results are released "only in aggregate" |
| 1.5 third-party API | R1.5-e | Fixed | Sec. 10 | OK (providers verified) |
| 1.5 praise | R1.5-f | Kept | Sec. 10 | OK |
| Required revisions 1–8 | RR-1…RR-8 | Fixed / Partial (RR-3) | as cited | OK; RR-3 is honest (supervisor confirmation deferred to 9 Dec.) |
| Further actions 1–3 | FA-1…FA-3 | Fixed | Tabs. 1, 2, 6; Fig. 2 | OK |
| Alignment bullets (RQ, deliverables, labels, scope, seed papers, over-subscription, venue-only split, A/B roles, sharing) | AL-1…AL-8 | Kept / Fixed / Partial / Rejected (partly) | Secs. 1.1–1.3, 5.1, C.5, 9; Tabs. 2, 5, 11 | OK. The "split is by venue only" bullet is merged into AL-6/AL-7, which is acceptable. |
| Questions 1–2 | Q-1, Q-2 | Fixed / Partial | Q-1 counts 4/22/15/43 match Tab. 3 | OK |
| Validity check (portable codebook) | VC-1 | Partial | Secs. 5.1, 5.3, Tab. 3 | OK |
| Expert note: coordinate with other teams | EN-1 | Partial | Sec. 1.1 | OK |
| **Praise** ("separation of mandatory/optional/applicability; avoids causal claims") and expert-note praise ("principled classification…; no overclaiming") | — | — | — | **OPEN: no row.** Add one "Kept" row (Secs. 5.1, 9); then update "75 rows" in RR-8 and in the Coverage line. |
| Formal note: name the platform-assistant model | F-1 | Fixed | Sec. 12 | OK |
| Literature 1–5 | L-1…L-5 | Fixed / Partial (L-5) | Sec. 2, Tabs. 1, 9, App. C.2, Sec. 4 | OK. L-2 says "2/8 reproduced"; the paper says two "ran without issues" (minor). |
| Formal completeness, scoring note, assessment summary | — | — | — | Nothing to act on (covered by RR-1/RR-2) |

### 3b. Q&A questions (18/18 have rows)

| Q | Decision | Substance | Place check | Status |
|---|---|---|---|---|
| QA-1 second LLM on held-out set | Partial | DeepSeek (other developer, open weights), no-ex. ablation; held-out run deferred with owner and week | Sec. 5.2, Tab. 4, Tab. 6 | FIXED ("no loss") |
| QA-2 parse-failure causes | Fixed | 6/434 suspect with causes; no age pattern | Sec. 4, App. C.2 | OK |
| QA-3 per-year evaluation | Partial | per-period error with Wilson CIs; test-set per-year deferred | Tab. 5, Secs. 5.3, C.5 | FIXED (12% vs 13%) |
| QA-4 error rate across years / one-way disagreements | Fixed | vs. human labels, direction by period | Tabs. 4, 5 | FIXED (55/84; "four of five") |
| QA-5 flip rate | Fixed | 3 repeats, flips, Fleiss κ, cache caveat | Sec. 6, Tab. 15 | FIXED (Tab. 15 added) |
| QA-6 causality | Partial (Rejected causal) | pre-trend, comparison series, limits | Sec. C.5, Fig. 1, App. E | FIXED (causal wording) |
| QA-7 annotators saw outputs | Fixed (dev/test) | honest; consequences; blind sheets; test guard (verified in `04_run_rules.py:33`, `05_run_llm.py:405`) | Secs. 5.3, 6, 8; Tab. 4 | OK |
| QA-8 silent parse failure | Fixed | diagnostics and thresholds | Sec. 4, App. D | OK |
| QA-9 partial licence disclosure | Partial | primary-artifact rule; v2.1 note deferred (W1, Chodań) | Sec. 5.1, Tabs. 3, 6 | OK |
| QA-10 non-use vs. undisclosed use | Rejected | justified (not identifiable; out of scope) | Sec. 5.1, Tab. 11 | OK |
| QA-11 annotator agreement and disagreement | Fixed | κ, adjudication outside the pair (verified: pilot 3/5 inside the pair; dev rule P1,P3,P5→Chodań etc. is outside every pair) | Secs. 5.3, 8, Tab. 3 | OK |
| QA-12 parametric memory | Fixed | anonymisation, raw-input ablation, residual risk | Sec. 5.1, Tabs. 4, 5 | OK |
| QA-13 why track non-mandatory items | Fixed | comparison series, norm diffusion | Secs. 5.1, C.5, Tab. 11 | OK |
| QA-14 Main/Findings balance | Fixed | proportional allocation, weights, 13/7–10/10 | Tab. 12, Sec. C.5 | OK ("track-specific rates are reported" is future tense: say "will be") |
| QA-15 quote supports label | Partial | verbatim and overlap proxy; human audit deferred | Sec. 6, Tabs. 4, 6 | FIXED (numbers added to Sec. 6) |
| QA-16 N/A vs. missing | Fixed | separate statuses; I4 N/A for position paper | Sec. 3.1, Tab. 3 | OK |
| QA-17 appendices | Fixed | parsed with markers; I1 vs I2–I6 rule | Secs. 5.1, 9 | FIXED (duplicate ref) |
| QA-18 submission vs. publication dates | Partial | pre-deadline versions; ARR-route sensitivity deferred (Guzik) | Sec. 5.1, App. C.1, C.5, Sec. 9 | OK |

## 4. Number consistency (abstract, Secs. 2–7, Tab. 1, dataset cards, data statement)

Checked against results.md, results_numbers.json, engineering_report.md and the raw config/data files. All of
the following match:
- 16,618 papers (9,254 / 7,364) and the counts per year × track.
- Register: 32 / 30 / 34 / 362 / 49, and the cell distribution 10/8/12/9/9/1 (recounted from Tab. 11).
- Human κ 0.63–1.00 and raw agreement 79/84.
- Every T1, T2, T3 and T4 number quoted in the text.
- McNemar 19/1, 4/0 (p = 0.125, permutation 0.25), 2/0, 1/1, and Fisher p = 0.06.
- eda_350 heading rates and Wilson CIs: 2.0 / 6.1 / 100 / 98.0, 4.0 → 98.8.
- LLM I1 5.1% (5/99) → 99.6% (234/235); 63% [53, 72]; I2 71% [61, 79] → 99%; code link 61% vs. 62%; I6 0/0/0/0/6/12/32; 10 of 39 shared papers, κ = 0.36.
- Suspect parses 0/14, 2/70, 4/350 (1.1% [0.5, 2.9]).
- Anonymisation 432/434 and 431 footers.
- Runtime: 879 s, 27.3 / 25.9 s, 166 MiB, 2.7 s, 61 MiB, 523 s, 5.9 s, 22.2k tokens, US$0.0026, 70–85 MiB, DeepSeek 20.3 s / US$0.0077, US$3.7, US$46.7, 6.9 h, 340/350 cached.
- Dataset cards: 840 and 1,680 item rows; 35 / 70 papers per annotator; pair sizes 12/11/12/12/11/12 (`assignment_summary.json`); test deadline 2027-01-05 (sheet summary).
- Pilot annotation and adjudication split 8/8/6/6 and 1/1/2/1 (`by_annotator/`, `adjudication.csv`).

Mismatches found (all fixed in §2 unless marked):

| Location | Stated | Ground truth |
|---|---|---|
| Tab. 4, muse no-ex. majority, Agr. | 0.941 | 0.940 (79/84) — fixed. **Generator bug: double rounding** |
| Rebuttal QA-4 | rules 61/84 | the Phase 1 comparison used rules v1, 55/84 — fixed |
| Rebuttal QA-4 | Muse errors "all too low" | 4 of 5 — fixed |
| Rebuttal QA-3 | DeepSeek 13% vs 13% | 12.5% shown as .12 in Tabs. 5/16 — fixed |
| Sec. 6 stability | "I3 least stable" | I4 has the most flips — fixed |
| Tab. 2 pilot_14 | 18 Nov. | labels committed 16 Nov. — fixed |
| Rebuttal QA-15 | 92.2% / 73.8% at Sec. 6 | not in the report — fixed (added) |
| Rebuttal R1.2-c | per-year rule distribution | pooled only — fixed |
| README | "73 tests" | 75 — **open** |
| README runtime table | validation 0.2 s / 30 MB; LLM pilot 21.7 s, 5.5 s | Tab. 19: 0.3 s / 33 MiB; the README row is the unplanned effort-low run — **open** |
| README `make eda` | "~10 min" | report says ~15 min; a fresh download is 879 + 174 + 34 s ≈ 18 min — **open** |
| results.md §7 vs Tab. 19 | validation 0.2 s / 32 MiB | Tab. 19 shows 0.3 s / 33 MiB (re-timed). Harmless. |

## 5. Methodological honesty and clarity

Already fixed: the frozen-protocol "cannot leak", causal phrasing (Sec. 6, QA-6), the abstract's unvalidated 63%,
the QA-1 "no loss", and the R1.1-c comparability caveat.

Remaining recommendations (judgement, not edited):

1. **Headline selection.** The abstract's 0.93 is the better of two prompt variants, chosen after both were run on
   the same 14 papers. Few-shot gives 0.80. Suggested wording: "0.93 (frozen no-examples prompt; 0.80 with the
   few-shot prompt)".
2. **"matching published EMNLP rates"** (abstract) → "consistent with published EMNLP rates (7 of 8 year comparisons
   inside our 95% CIs)". The rule value for 2025 lies outside.
3. **Sec. 1.1 "The teams agreed …"** must be backed by an actual written agreement with both teams (e-mail or
   chat). Otherwise write "We proposed … to both teams".
4. **No conclusions in the main text.** The Phase 2 instructions require essential conclusions in the main report.
   Add 3–4 sentences before Sec. 7 or after Sec. 9 on what can and cannot be concluded (results.md §9.8):
   - the pipeline is reproducible;
   - LLMs ≫ rules on the development set;
   - the 2022 jump replicates published rates;
   - no validated accuracy, no equal-error evidence and no causal effect yet.
5. **Data statement vs. repository.**
   - (a) Policy snapshots in `data/policy_sources/` are committed, against "we release only URLs, timestamps,
     checksums and quotations" and R1.5-a "kept locally". Either untrack them (`git rm --cached`, add to
     `.gitignore`, and say "available on request for audit"), or reword the statement.
   - (b) Per-paper eda_350 LLM outputs (with Anthology identifiers and quotations) in `runs/` contradict
     "automatic-sample results are released only in aggregate". Reword, e.g. "per-paper automatic outputs are
     kept in the repository only for reproducibility".
   - (c) README "Policy-source snapshots … keep their publishers' terms" should be aligned with whichever you choose.
6. **Model-quality claims** (Sec. 5.2) are sourced to Artificial Analysis and phrased as index scores, which is
   acceptable. They "only motivated the choice" (App. C.4). No claim of task quality beyond the pilot was found.
7. **Captions.** All are self-contained and name the split and n. Undefined in appendix tables: "RSS" (resident set
   size), "p95" (95th percentile) in Tab. 19, and "OCL" (Sec. 2/4, a corpus name; one gloss would help).
8. **SOTA doubts carried over from sota_verification.md.**
   - Pattnayak "35% high risk" is probably computed on the 20-paper subset, not 55. Name the subset or drop it.
   - Arvan "2/8 reproduced" → "2/8 ran without issues" (Tab. 9, L-2).
9. **Layout.** Appendix B starts with a nearly empty page (p. 20), because Tabs. 9–10 are `[p]` floats. Cosmetic.

## 6. Prioritised remaining issues and actions for the team lead

**Blockers (decide/do before submission)**

1. **Commit and push all Phase 2 work under the right authors** (criteria 2.1, 2.6, 2.8). This covers 148
   modified/untracked paths: Makefile, scripts 02b/09–13 and `run_pipeline.py`, `src/` modules, `config/llm.toml`,
   the no-examples rubric, the samples and `pdf_checksums/`, dev/test sheets, runs/results and `docs/phase2/`.
   Authorship:
   - Commit the OpenRouter migration, LLM runs and report under Iwaniuk.
   - Make sure Guzik's work is visible: annotation sheet, 83 verified inventory rows, proofreading (e.g. a commit of
     his own report edits).
   - Do not commit `.env`.

   Then repeat my test from a clean clone:

   ```
   git clone … && uv sync && uv run pytest -q && make reproduce-pilot-rules
   ```

   It must print `MATCH` in ~30 s.
2. **Contribution table (Tab. 7).**
   - Add the inventory verification to every row: Chodań 132, Guzik 83, Borycki 79, Iwaniuk 68 rows (App. C.1).
   - Re-check the hours against reality. Guzik's 8 h covers 6 annotated papers, 1 adjudication, proofreading and
     83 verified rows, which looks low.
   - The table must match the commit history after step 1.
3. **Data-statement consistency** (§5.5): policy snapshots in git; per-paper automatic outputs.
4. **README** (criterion 2.6):
   - "73 tests" → 75.
   - `make eda` time → about 20 min on a fresh machine.
   - Sync the runtime table with Tab. 19 (or point to it).

**Important**

5. **Fix the double rounding in `scripts/13_phase2_results.py`.** Format from the unrounded value, not from
   `round(x, 4)`. Otherwise regenerating T1 brings back 0.941. After any regeneration, re-check the hand-copied
   numbers listed in `writer_todo.md`.
6. Add a **Conclusions** paragraph to the main text (§5.4).
7. Rebuttal:
   - Add a "Kept" row for the praise / expert-note praise points and update "75 rows" in two places.
   - Resolve R1.2-d: either add a time column to the dev/test sheets and a clause in Sec. 8, or delete the sentence.
8. Abstract: report the few-shot value next to 0.93, and "consistent with" instead of "matching" (§5.1–5.2).
9. Confirm the written Topic 4 agreement with both teams (§5.3), and confirm the CC BY 4.0 licence for the labels.

**Minor**

10. Expand RSS, p95 and OCL; fix the Pattnayak subset and Arvan wording; QA-14 "are reported" → "will be reported".
11. Submission folder `iwaniuk_borycki_chodan_guzik/`:
    - Copy the .tex, .bib, .sty, .bst, `tables/` and `figures/`.
    - Do **not** include the drafts `_sota_test.*`, `sota_prose.tex` and `sota_table.tex` (they still contain
      `\PHtodo` placeholders), `notes/` or build artefacts.

**Formal checks passed:**
- Template (ACL 2015 course template, same `.sty`/`.bst` as Phase 1, template credit line).
- Title "Project Report (Phase 2) for NLP Course, Winter 2026/27".
- Author block and order identical to Phase 1: Iwaniuk, Borycki, Chodań, Guzik; supervisor Kucia.
- LLM declaration present, naming Claude Opus 5.5, the evaluated models and Gemini; consistent with
  `model_choice.md` and the notes.
- 49 references, 1 preprint-only (2%); every other reference is the published version.
- Main text about 8.7 pages; abstract 196 words.
