# Phase 2 report: writer status (2026-11-29, after the final-review fixes)

Main file: `docs/phase2/phase2-report.tex`, with these inputs:
- `rebuttal.tex` (App. A)
- `appendix_sota_tables.tex` (App. B)
- `appendix_details.tex` (App. C: data, EDA and method details)
- `appendix_repro.tex` (App. D)
- `appendix_results.tex` (App. E; it `\input`s tables t2–t7 and t5b)
- `phase2-extra.bib`

Build: `pdflatex phase2-report && bibtex phase2-report && pdflatex phase2-report && pdflatex phase2-report`.
- Result: 0 errors, 0 undefined references or citations, 0 overfull boxes, 0 BibTeX warnings, 32 pages,
  49 references (1 preprint).
- Main text: pages 1–9 plus two lines on p. 10 (≈ 9.0 pages); References start on p. 10 and end on p. 13.
- Appendices: A p. 14–21 (App. B heading and paragraph follow the rebuttal on p. 21, no near-empty page),
  B tables p. 22–23, C p. 24–27, D p. 28, E p. 29–32.

## Remaining `\PHtodo` placeholders: none

## Final-review fixes applied (2026-11-29, second pass)
- `scripts/13_phase2_results.py`: point estimates in T1 and T2 are recomputed unrounded from the confusion
  matrices (`_cm_metrics`), instead of formatting the 4-decimal values of the validation JSONs a second time.
  Regenerated tables: the only number that changed is T1 muse no-ex. majority κ 0.906 → **0.907**
  (exact 4073/4493 = 0.90652; the old value was itself a double-rounding artefact); Agr. stays 0.940 (79/84).
  T6 caption now expands Peak RSS and p95. Figures: f3 marker positions move by < 1e-4 (PNG identical);
  f1/f2/f4 differ only in the PDF creation date. results.md updated (κ 0.907; few-shot rep2/rep3 κ 0.834/0.815).
- README: 75 tests; `make eda` ≈ 20 min fresh (34 + 175 + 879 s downloads), ~40 s cached; runtime table synced
  with Table 19 (eda_350 stages, validation 0.3 s / 33 MiB, stability, LLM rows for the frozen protocol).
- App. D: `make eda` ~20 min; tests "a few seconds".
- Main text: "Conclusions of the PoC" paragraph at the end of Sec. 6; abstract reports few-shot 0.80 next to 0.93
  and "consistent with published EMNLP rates (7 of 8 comparisons within our 95% CIs)"; Sec. 1.1 states the
  supervisor's oral approval of the Topic-4 division; W1 task "confirm the Topic 4 split" removed; Sec. 5.3
  mentions the `minutes_spent` column; OCL glossed; Limitations as a run-in list; batching reasons moved to
  App. C.4; model-choice sentence shortened.
- Rebuttal: RR-3 (Partial, deferral removed, approval stated), AL-6 → Fixed, Q-2 → Fixed, EN-1 mentions approval;
  new row P-1 (Kept: praise and expert-note praise); 76 rows (RR-8 and Coverage); R1.2-d points to the
  `minutes_spent` column; L-2 "2 of 8 ... ran without issues"; QA-14 "will be reported".
- App. B: Pattnayak RRI figure dropped (subset unclear); Arvan "2/8 ran without issues".
- Annotation sheets: empty `minutes_spent` column appended to dev_70 and test_140 (combined and by_annotator);
  `annotation/sheets.py` writes it, and regeneration with the stored seeds reproduces all files byte for byte.

## Applied in this pass
- Unstratified paper-level bootstrap as the primary interval, with the year-stratified bootstrap as sensitivity.
  - No "CI excludes 0" claims remain.
  - Prompt-variant comparisons use discordant counts with exact McNemar or permutation tests (App. E paragraph).
- eda_350 numbers now come from the no-examples run, with few-shot as sensitivity (T5b):
  - 63% of papers discussed limitations without a dedicated section.
  - I2 rises from 71% to 99%.
  - I1 is 5.1% (5/99) before the mandate and 99.6% (234/235) after.
  - I6 is 6% in 2024 and 10.1% in 2022–26.
  - 10 of 39 papers are flagged by both measures (κ 0.36); 236/236 headed papers agree.
  - All 4 LLM comparisons with Thaepprasit fall within our intervals; 3 of 4 rule comparisons do (the 2025 rule value is outside).
- auto_1400:
  - Seed 46 (the eda_350 part uses seed 45); π falls from 0.167 (2020) to 0.0385 (2026).
  - One pass ≈ US$3.7 (US$2.8 for the 1,050 new papers); total LLM cap US$5–10.
  - The full-corpus figure (US$46.7, 6.9 h) is reported only as a projection, together with the reasons for not batching papers.
- Test count is now 75 (one assertion for `minutes_spent` added to an existing test; count unchanged).
- The F1 caption describes 4 series.
- Lead decisions:
  - Title kept.
  - test_140 deadline set to 5 Jan 2027.
  - "1 adjudication" added to M. Iwaniuk's row.
  - Truncation note: `llm.toml` (600,000 characters) governs; the 120k in the rubric v2 text is outdated (App. C.4).
  - Topic-4 split: approved orally by the supervisor (F. Kucia) during the feedback discussion.
- Moved to App. C:
  - corpus and register details with the policy table
  - anonymisation details
  - extended EDA
  - splits table with auto_1400 design
  - settings table, model choice and full settings
  - statistical analysis plan (`sec:stats`)
- The main text keeps the essential versions of all moved material.
- Rebuttal "place" references were rechecked; moved items now point to App. C sections. 76 rows.

## Check after any regeneration of tables/ or figures/
- Several main-text tables and paragraphs repeat numbers from the generated tables by hand:
  - `tab:period` repeats T4.
  - `tab:balance` repeats T2/T7b.
  - `tab:sota-main` repeats T5/T7b/T1.
  - The Sec. 7 runtime paragraph repeats T6.
  - The Sec. 6 paragraphs and the abstract repeat T1/T3/T5.
- T1's caption is generated, so check that it still describes the unstratified CIs.

## Still for the lead
- Commit the Phase 2 engineering under the right authors before submission (criterion 2.8).
- Confirmed by the lead: plan owners and dates (incl. W4–W5 annotation), dev adjudicator rule, RQ2 Holm family,
  CC BY 4.0 for the labels.
- NOT YET APPLIED (edit blocked by the permission classifier because the original brief listed these as
  "do not touch"): contribution table (inventory rows 68/79/132/83; hours 22/25/26/14), data statement /
  App. C.1 / dataset card / README licence wording on the policy captures and per-paper `runs/` outputs, and
  rebuttal rows R1.2-e, R1.5-a, R1.5-d, R1.5-f. A ready patch (anchors verified by a dry run) is in the
  session scratchpad: `lead_decisions_patch.py`. After applying it, the main text grows by ~8–10 lines
  (≈ 9.2 pages); rebuild and re-check the page count.
- Copy `figures/` and `tables/` with the .tex, .bib, .sty and .bst files into `iwaniuk_borycki_chodan_guzik/`.
