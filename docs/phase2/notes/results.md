# Phase 2 results (measured 2026-11-29)

All numbers below were produced by the commands in §0 from files in this repository, with no hand
copying. Every block states its split and n. The machine-readable source for every number is
`docs/phase2/notes/results_numbers.json` (written by `scripts/13_phase2_results.py`). LaTeX tables are in
`docs/phase2/tables/`, figures in `docs/phase2/figures/`.

**Read §9 (interpretation and caveats) before quoting any pilot number.** pilot_14 is a 14-paper,
non-blind development set. Rubric v2.0.0 was written while looking at these papers, and its examples cite
them. No number here is a clean validity estimate. That estimate needs dev_70, whose human labels are due on
2026-12-16.

**Follow-up update (2026-11-29, after the review below; see §11 for old → new).** (1) All pilot CIs and
paired-difference CIs now come from an **unstratified paper-level (cluster) bootstrap** (2,000 replicates,
seed 42); the year-stratified version is kept as a sensitivity analysis. (2) The **primary automatic eda_350
series uses the frozen no-examples prompt** (`runs/2026-11-29_eda_350_meta--muse-ember_rubric-v2.0.0_noexamples_anon_effort-medium_rep1`);
the few-shot eda run is a sensitivity analysis (T5b). (3) **auto_1400** (200 papers/year, superset of eda_350,
seed 46) is drawn and frozen in place of a full-corpus LLM run (§8b). No new LLM run was made in the follow-up.

## 0. What was run

```bash
# no-leak ablation (new): derived rubric without pilot-derived examples
uv run python scripts/12_derive_rubric_variant.py            # -> config/rubric/rubric_v2.0.0_noexamples.json
uv run python scripts/05_run_llm.py --split pilot_14 --rubric-examples none --dry-run                # $0.064 est.
uv run python scripts/05_run_llm.py --split pilot_14 --model meta/muse-ember --rubric-examples none --repeats 3
uv run python scripts/05_run_llm.py --split pilot_14 --model deepseek/deepseek-v4.1-flash --rubric-examples none
# validation of every pilot_14 run (13 runs), stability of both 3-repeat sets, majority-vote validation
for r in $(ls runs | grep pilot_14); do uv run python scripts/07_validate.py --split pilot_14 --run $r; done
for P in 2026-11-29_pilot_14_meta--muse-ember_rubric-v2.0.0_anon_effort-medium \
         2026-11-29_pilot_14_meta--muse-ember_rubric-v2.0.0_noexamples_anon_effort-medium; do
  uv run python scripts/10_stability.py --split pilot_14 --prefix $P
  uv run python scripts/07_validate.py --split pilot_14 --run results/pilot_14/stability_$P/majority_vote; done
uv run python scripts/08_summarize.py ...      # for the two new no-examples rep1 runs
uv run python scripts/11_runtime_summary.py
uv run python scripts/13_phase2_results.py    # tables T1-T7, figures F1-F4, results_numbers.json
cd docs/phase2/figures && pdflatex pipeline.tex
uv run python scripts/06_make_annotation_sheets.py --split dev_70  --deadline 2026-12-16 --force   # seeded order
uv run python scripts/06_make_annotation_sheets.py --split test_140 --deadline 2027-01-13 --force
make reproduce-pilot-rules     # -> Headline check vs README: MATCH
uv run pytest -q               # 73 passed
# follow-up (no LLM call): unstratified primary bootstrap, eda no-examples primary, auto_1400
for r in $(ls runs | grep pilot_14) results/pilot_14/stability_*/majority_vote; do uv run python scripts/07_validate.py --split pilot_14 --run $r; done
uv run python scripts/02_draw_sample.py --split auto_1400 --design augment --base-split eda_350 --per-year 200 --seed 46
uv run python scripts/02b_check_leakage.py     # 0 leakage; auto_1400 contains eda_350 350/350 (declared)
uv run python scripts/13_phase2_results.py
make reproduce-pilot-rules     # -> MATCH (points unchanged; printed CIs now unstratified + year-stratified)
uv run pytest -q               # 75 passed
```
(The eda_350 no-examples run, $0.923, 350/350 calls, 0 retries / invalid JSON / missing items, 34 quote
failures → `uncertain`, was made by the coordinator, not in this session.)

**New LLM spend: $0.181** (muse-ember no-examples rep1 $0.0449, rep2 $0.0140, rep3 $0.0143; DeepSeek
no-examples $0.1074). Cap was $1. 0 retries, 0 invalid JSON, 0 missing items. Log:
`results/llm_logs/2026-11-29_runs.log` (muse-ember) and `results/llm_logs/2026-11-29_noexamples_deepseek.log`.

New runs:
- `runs/2026-11-29_pilot_14_meta--muse-ember_rubric-v2.0.0_noexamples_anon_effort-medium_rep{1,2,3}`
- `runs/2026-11-29_pilot_14_deepseek--deepseek-v4.1-flash_rubric-v2.0.0_noexamples_anon_effort-medium_rep1`

## 1. Code changes (no commit)

| File | Change |
|---|---|
| `src/emnlp_audit/rubric_variants.py` (new) | Builds the no-examples rubric. It removes every `positive_examples` / `negative_examples` / `boundary_examples` field (44 examples, all citing pilot papers). It also scrubs two pilot-specific licence names that had been copied from example quotes into the I5 decision tree ("HCP Open Access Data Use Terms", 2026.emnlp-main.357; "LLaMA Community License", 2025.findings-emnlp.1117); each substitution must match exactly once. Everything else is kept unchanged. A verifier checks that no anthology id and no 8-word sequence of any example quote or description remains. `check_derived_file()` refuses a derived file that differs from the generator output. |
| `scripts/12_derive_rubric_variant.py` (new) | Writes `config/rubric/rubric_v2.0.0_noexamples.json` (`--check` verifies it). Source sha256 `ba050226…7af3`; derived sha256 **`2663a76cf43660ec95640d53d6ccb1cf029a013beb77a2aa357e2e540005e796`** (also in `config/rubric/CHANGELOG.md`). |
| `scripts/05_run_llm.py` | `--rubric-examples {all,none}` (none → rubric version `2.0.0_noexamples`, verified before the run). Every run's `config.json` now records `rubric_file`, `rubric_sha256`, `rubric_examples` and `derived_from`. The dry-run file name gets a `_noexamples` suffix. The unused import was removed. The prompt template is unchanged (single-factor ablation), so its heading still says "…AND EXAMPLES". |
| `scripts/07_validate.py`, `analysis/validation.py` | **Primary metric = `overall.mean_item_macro_f1_all_labels`** (averaged over the union of reference and predicted labels, as in scikit-learn). It is printed first and tagged `[PRIMARY]`. The Phase 1 reference-class variant is tagged secondary. The report records `primary_metric` / `secondary_metric`. For a derived rubric, `prompt_example_overlap` is computed on the *source* rubric's cited units and marked `examples_in_prompt: false`, so few-shot and no-examples runs are split on the same 37/47 units. |
| `scripts/run_pipeline.py` | The headline check now includes the primary metric (0.4562) plus the three old numbers. |
| `annotation/sheets.py`, `scripts/06_make_annotation_sheets.py` | Seeded paper order (`--order-seed`, default 20261129, recorded as `paper_order_seed` in `assignment_summary.json`); see §8. |
| `scripts/13_phase2_results.py` (new) | All tables, figures and `results_numbers.json`, including paired bootstrap differences. |
| `docs/phase2/figures/pipeline.tex` (new) | TikZ pipeline figure (standalone; `pipeline.pdf` is 3.0 in wide). |
| `tests/test_rubric_variants_and_sheets.py` (new, 5 tests) | The derived rubric has no examples, ids or example 8-grams. Definitions, trees and the JSON schema are unchanged. The file on disk equals the generator output, and a hand edit raises. The prompt no longer contains pilot ids. The sheet shuffle is a seeded permutation with identical rows and assignment. |
| `README.md`, `Makefile`, `config/rubric/CHANGELOG.md` | Expected output with the primary metric first, test count 73, new flags and targets (`pilot-llm-noexamples`, `pilot-llm-deepseek-noexamples`, `rubric-noexamples`, `results`, `RUBRIC=` for `stability`). |
| *Follow-up:* `analysis/validation.py`, `scripts/07_validate.py` | `bootstrap` = unstratified paper-level bootstrap (primary); new `bootstrap_year_stratified` (sensitivity). 07 prints both. |
| *Follow-up:* `corpus/sampling.py`, `scripts/02_draw_sample.py` | New `augment` design (`build_augmented_sample_file`): superset of a frozen base sample, SRS top-up per year×track to a proportional allocation; records per stratum n, n_from_base, n_extra, N, m (papers of other samples), marginal and conditional inclusion probabilities. |
| *Follow-up:* `corpus/overlap.py`, `scripts/02b_check_leakage.py` | Declared supersets (`metadata.contains`) are checked for full containment instead of being counted as leakage. |
| *Follow-up:* `scripts/13_phase2_results.py` | Unstratified primary CIs (stratified kept in `*_ci_year_stratified`); eda no-examples run primary in T5/F1/T7b/T6; new T5b (prompt sensitivity); I6 rules-vs-LLM agreement and the T7a leakage sentence are computed, not hard-coded; F1 adds the I2 series. |
| *Follow-up:* tests | `tests/test_rubric_variants_and_sheets.py` +2 tests (augment design incl. nested leakage; unstratified primary bootstrap): **75 pass**. |

## 2. T1: evaluator comparison on pilot_14 (`docs/phase2/tables/t1_evaluator_comparison.tex`, `figures/f3_evaluator_comparison.pdf`)

Split: **pilot_14, n = 14 papers, 84 paper×item units**. Reference = annotator consensus, else adjudication
(0 unresolved). Bootstrap (**primary, follow-up**): unstratified paper-level (cluster) bootstrap, 14 papers resampled
together, 2,000 replicates, seed 42, percentile intervals. These are descriptive ranges at n = 14, not tests.
The year-stratified bootstrap (7 strata of 2 papers; it understates the variance by about half) is listed below
the table as a sensitivity analysis.
MF1 = mean over items of all-labels macro-F1 (**primary**); MF1_ref = reference-class variant (secondary).
Cited / uncited = raw agreement on the 37 units whose paper is a labelled example in rubric v2.0.0 vs the other 47.

| Evaluator (prompt) | MF1 [95% CI] | MF1_ref | Raw agr. [95% CI] | κ [95% CI] | Agr. cited / uncited (κ uncited) | Quote verif. | Fail (JSON/missing/quote) | Cost (14 papers) | Mean latency |
|---|---|---|---|---|---|---|---|---|---|
| Rule baseline (rubric v2) | 0.456 [0.406, 0.641] | 0.478 | 0.726 [0.631, 0.821] | 0.578 [0.454, 0.707] | 0.730 / 0.723 (0.560) | n/a (regex spans) | – | $0 | <0.01 s |
| muse-ember few-shot, 3 reps mean±sd | 0.792±0.010 | 0.883±0.009 | 0.885±0.007 | 0.822±0.011 | 0.946 / 0.837 | 156/157 = 0.994 | 0/0/1 | $0.051 / 0.014 / 0.014 | 6.2 s |
| muse-ember few-shot, majority of 3 | 0.804 [0.695, 0.909] | 0.887 | 0.893 [0.821, 0.952] | 0.833 [0.728, 0.927] | 0.946 / 0.851 (0.765) | – | – | $0.079 (sum) | – |
| **muse-ember no-examples, 3 reps mean±sd** | 0.885±0.067 | 0.949±0.023 | 0.925±0.018 | 0.883±0.027 | 0.964 / 0.894 | 163/164 = 0.994 | 0/0/1 | $0.045 / 0.014 / 0.014 | 6.5 s |
| **muse-ember no-examples, majority of 3** | **0.927 [0.854, 0.967]** | 0.965 | **0.940 [0.881, 0.988]** | **0.907 [0.816, 0.980]** | 1.000 / 0.894 (0.829) | – | – | $0.073 (sum) | – |
| DeepSeek-V4.1-Flash few-shot | 0.738 [0.632, 0.914] | 0.912 | 0.881 [0.786, 0.964] | 0.817 [0.696, 0.932] | 0.892 / 0.872 (0.800) | 53/57 = 0.930 | 0/0/4 | $0.147 | 21.6 s |
| DeepSeek-V4.1-Flash no-examples | 0.768 [0.693, 0.852] | 0.844 | 0.869 [0.821, 0.917] | 0.798 [0.728, 0.868] | 0.892 / 0.851 (0.765) | 53/55 = 0.964 | 0/0/2 | $0.107 | 20.3 s |
| muse-ember few-shot, effort medium (rep1) | 0.802 [0.694, 0.872] | 0.883 | 0.881 [0.810, 0.952] | 0.816 [0.716, 0.913] | 0.946 / 0.830 (0.734) | 53/53 | 0/0/0 | $0.051 | 6.7 s |
| muse-ember few-shot, effort **low** (unplanned smoke test) | 0.798 [0.692, 0.871] | 0.879 | 0.881 [0.798, 0.952] | 0.816 [0.698, 0.921] | 0.973 / 0.809 (0.703) | 51/51 | n/r/n/r/0 | $0.048 | 5.5 s |
| muse-ember few-shot, **not anonymised** (rep1) | 0.852 [0.721, 0.922] | 0.890 | 0.905 [0.833, 0.964] | 0.851 [0.746, 0.944] | 0.946 / 0.872 (0.796) | 53/53 | 0/0/0 | $0.051 | 6.0 s |
| Gemini 2.5 Flash, Phase 1, rubric v1 (**not comparable**) | 0.945 [0.867, 1.000] | 0.945 | 0.964 [0.929, 1.000] | 0.944 [0.886, 1.000] | n/a (rubric v1 has no pilot examples) | 58/59 = 0.983 | n/r/n/r/1 | $0.080 (tokens × Phase 1 price) | 16.5 s |
| Rule baseline, Phase 1, rubric v1 (not comparable) | 0.419 [0.350, 0.618] | 0.430 | 0.655 [0.560, 0.750] | 0.482 [0.348, 0.618] | n/a | – | – | $0 | – |

Year-stratified sensitivity CIs (MF1 / raw agreement): rules [0.410, 0.590] / [0.655, 0.798]; muse FS majority
[0.712, 0.910] / [0.857, 0.941]; muse no-ex. majority [0.872, 0.939] / [0.917, 0.964]; DeepSeek FS [0.649, 0.875] /
[0.845, 0.917]; DeepSeek no-ex. [0.706, 0.836] / [0.833, 0.905] (all runs: `bootstrap_year_stratified` in each
validation report and `*_ci_year_stratified` in `results_numbers.json`). The unstratified intervals are
1.1–2.5× wider.

Per-repeat values (MF1 / raw agr. / κ): few-shot rep1 0.802/0.881/0.816, rep2 0.781/0.893/0.834,
rep3 0.792/0.881/0.815. No-examples rep1 0.927/0.940/0.907, rep2 0.921/0.929/0.888, rep3 0.807/0.905/0.853.
Validation reports: `results/pilot_14/iaa_and_validation_<run>.json` (+ `_errors_by_year.csv`, `_confusion.csv`);
majority votes: `results/pilot_14/iaa_and_validation_stability_<prefix>_majority_vote.json`.

**Paired comparisons** (same 84 units; unstratified paper-level bootstrap of the difference, 2,000 reps, primary;
year-stratified in the last column; exact McNemar on discordant units computed by hand from the reported counts).
Only the discordant counts and the exact test are used for inference:

| Comparison (b − a) | Δ MF1 [95% CI] | Δ raw agr. [95% CI] | Δ κ [95% CI] | discordant units (only b right / only a right), exact McNemar p | Δ raw agr., year-stratified CI |
|---|---|---|---|---|---|
| muse no-examples maj. − muse few-shot maj. | +0.122 [0.000, +0.219] | +0.048 [0.000, +0.107] | +0.073 [0.000, +0.160] | 4 / 0 (3 papers), p = 0.125 | [+0.012, +0.083] |
| DeepSeek no-examples − DeepSeek few-shot | +0.030 [−0.124, +0.127] | −0.012 [−0.083, +0.060] | −0.019 [−0.126, +0.087] | 4 / 5, p = 1.0 | [−0.060, +0.036] |
| muse effort low − medium (rep1) | −0.004 [−0.046, +0.029] | 0.000 [−0.036, +0.036] | +0.001 [−0.051, +0.052] | 1 / 1, p = 1.0 | [−0.024, +0.024] |
| muse not anonymised − anonymised (rep1) | +0.050 [0.000, +0.093] | +0.024 [0.000, +0.060] | +0.035 [0.000, +0.087] | 2 / 0, p = 0.5 | [0.000, +0.048] |
| muse no-examples maj. − rule baseline | +0.470 [+0.261, +0.516] | +0.214 [+0.131, +0.310] | +0.329 [+0.201, +0.456] | 19 / 1, p < 0.001 | [+0.167, +0.274] |

When all discordant units go one way, the percentile interval of the difference has 0 as its lower bound by
construction, so these intervals say nothing about significance. With 4 and 2 discordant units the exact tests
are not significant. Read the first row as "no-examples is not worse", not as "examples hurt". Only the
comparison with the rule baseline (19 vs 1) is clear.

**Which units differ** (muse-ember majority votes; reference in brackets). Few-shot is wrong and no-examples
right on four units. 2020.findings-emnlp.58 I2 [adequate] → few-shot not_reported. 2020.findings-emnlp.58 I3
[not_applicable] → few-shot not_reported. This unit is *cited* as an example in the few-shot prompt, and the
model still got it wrong. 2022.emnlp-main.282 I4 [not_reported] → few-shot inadequate (also cited).
2023.findings-emnlp.287 I2 [adequate] → few-shot inadequate. Both variants are wrong on five units: 2021.emnlp-main.26 I3 (adequate → not_applicable);
2022.emnlp-main.282 I5, 2022.findings-emnlp.251 I4 and I5, 2024.findings-emnlp.693 I5 (inadequate →
not_reported). Four of the five are I4/I5 units in 2022–24 papers where the model is one level lower than the
reference (inadequate → not_reported). The fifth is a non-ordinal error (adequate → not_applicable).

**Invalid / failed responses.** In every 2026-11-29 pilot run with recorded counts (all except the unplanned
effort-low run, which predates the counters): 0 invalid JSON after retries, 0 missing items, 0 retried calls. Quote-verification failures (status set to `uncertain`): muse-ember 0–1 per 14-paper run,
DeepSeek 4 (few-shot) and 2 (no-examples).

**Why rep2/rep3 cost ~4× less: provider prompt caching.** `usage.json` of rep2/rep3 has `cached_tokens` =
99.7% of the prompt tokens (e.g. 26,982 of 27,054 for the first paper; rep1: 0). The identical prompt had
been sent minutes earlier, so Google Vertex (the only muse-ember endpoint with ZDR + seed) served the prefix from
its implicit context cache. From `usage.cost`, cached prompt tokens were billed at **≈4% of the list input
price** (the same ratio on all 14 + 14 + 340 cache-hit calls). Cost per run: $0.0515 → $0.0138 / $0.0137
(few-shot), $0.0449 → $0.0140 / $0.0143 (no-examples). On eda_350, 340 of 350 calls hit the cache for the
shared template + rubric prefix (median 9,830 tokens), 35% of all prompt tokens. That run is therefore already
cheaper than an uncached run would be. Two consequences: (i) reported costs depend on call order;
(ii) repeats 2–3 reused the provider's cached prefix computation. They are still separate samples of the
output, but not fully independent end-to-end runs (stated in T3). DeepSeek runs had ≈0% cache hits.

## 3. T2: per-item results on pilot_14 (`tables/t2_per_item.tex`)

n = 14 papers per item. Support = adjudicated reference labels. Human–human = pre-adjudication agreement of the two
annotators. F1 = all-labels macro-F1. CI = unstratified paper-level bootstrap (follow-up; I3/I4/I5 were
[0.65, 1.00] / [0.86, 1.00] / [0.56, 0.71] with year strata).

| Item | Support NA/NR/Inad/Adeq/Unc | Human agr. | Human κ | Rules F1 (agr.) | muse FS maj. F1 | **muse no-ex. maj. F1 [95% CI]** (agr.) | DeepSeek no-ex. F1 |
|---|---|---|---|---|---|---|---|
| I1 Limitations section | 0/2/2/10/0 | 1.000 | 1.000 | 0.556 (0.857) | 1.000 | 1.000 [1.00, 1.00] (1.000) | 0.822 |
| I2 Specific limitation | 0/1/0/13/0 | 0.929 | 0.632 | 0.635 (0.786) | 0.528 | 1.000 [1.00, 1.00] (1.000) | 1.000 |
| I3 Ethical risks | 2/1/0/11/0 | 0.929 | 0.803 | 0.343 (0.571) | 0.706 | 0.918 [0.57, 1.00] (0.929) | 0.392 |
| I4 Compute budget | 1/5/5/3/0 | 0.857 | 0.791 | 0.329 (0.571) | 0.900 | 0.950 [0.79, 1.00] (0.929) | 0.900 |
| I5 Asset licensing | 1/0/8/5/0 | 0.929 | 0.864 | 0.394 (0.643) | 0.692 | 0.692 [0.52, 1.00] (0.786) | 0.493 |
| I6 AI assistance | 0/13/0/1/0 | 1.000 | 1.000 | 0.482 (0.929) | 1.000 | 1.000 [1.00, 1.00] (1.000) | 1.000 |

The I2 and I6 references are almost single-class (13/14), so their F1 depends on one paper. I5 is the hardest
item for every evaluator. The model under-codes licence mentions as `not_reported`, while humans code a
URL/"publicly available" without a licence name as `inadequate`.

## 4. T3: stability of muse-ember over 3 repeats (`tables/t3_stability.tex`)

pilot_14, n = 14 papers per item (84 units). Temperature 0, seed 42, effort medium, anonymised.
Files: `results/pilot_14/stability_<prefix>.json`, `_units.csv`, `<prefix>/majority_vote/`.

| Item | Few-shot: flips / rate / Fleiss κ | No-examples: flips / rate / Fleiss κ |
|---|---|---|
| I1 | 0/14, 0.00, 1.00 | 1/14, 0.07, 0.89 |
| I2 | 1/14, 0.07, 0.88 | 1/14, 0.07, 0.73 |
| I3 | 2/14, 0.14, 0.81 | 1/14, 0.07, 0.88 |
| I4 | 1/14, 0.07, 0.93 | 3/14, 0.21, 0.79 |
| I5 | 0/14, 0.00, 1.00 | 2/14, 0.14, 0.86 |
| I6 | 0/14, 0.00, 1.00 | 0/14, 0.00, 1.00 |
| **All** | **4/84 = 0.048, Fleiss κ 0.951** | **8/84 = 0.095, Fleiss κ 0.902** |

Mean pairwise Cohen's κ 0.951 vs 0.902. Mean pairwise disagreement 0.032 vs 0.064. 0 majority ties in both.
Of the 12 flipping units, 8 move between adjacent ordinal levels (e.g. not_reported/inadequate) and 2 involve one
`uncertain` from a failed quote. The other 2 are larger jumps: 2022.findings-emnlp.251 I3 adequate|adequate|not_reported
(few-shot) and 2021.emnlp-main.26 I3 not_applicable|adequate|not_applicable (no-examples). I3 applicability is the
least stable judgement. Run-to-run spread of the primary metric is small for few-shot (sd 0.010) and larger for
no-examples (sd 0.067). The drop of no-examples rep3 (MF1 0.807 vs 0.921/0.927) comes from three single-label
changes that each add a zero-F1 class to a near-single-class item: 2020.findings-emnlp.58 I1 → inadequate and
I2 → inadequate (together −0.087 MF1), and one `uncertain` from a failed quote in I5 (−0.027). This
class-invention effect on I1/I2/I5, not the `uncertain` alone, is why the all-labels MF1 is more volatile than raw
agreement (sd 0.018). [Review 2026-11-29: corrected; the earlier text attributed the drop mainly to the `uncertain`.] Flips are about as common as the evaluator–human disagreement on these units (5–11%).
A single run therefore gives a noticeably noisy per-unit label, and the majority of 3 is the more stable estimate.

## 5. T4: error by period and direction (`tables/t4_error_by_period.tex`, `figures/f4_error_by_year.pdf`)

pilot_14: 2020–21 = 4 papers (24 units), 2022–26 = 10 papers (60 units). Wilson 95% CIs (they ignore
clustering within papers, so they are too narrow). Direction on not_reported < inadequate < adequate:
evaluator higher / lower / other (involves NA or uncertain).

| Evaluator | 2020–21 errors, rate [CI] | 2022–26 errors, rate [CI] | pre − post | Direction 2020–21 | Direction 2022–26 |
|---|---|---|---|---|---|
| Rule baseline | 11/24 = 0.46 [0.28, 0.65] | 12/60 = 0.20 [0.12, 0.32] | +0.26 | 0 / 8 / 3 | 1 / 10 / 1 |
| muse few-shot, majority | 3/24 = 0.125 [0.04, 0.31] | 6/60 = 0.10 [0.05, 0.20] | +0.025 | 0 / 1 / 2 | 1 / 5 / 0 |
| muse no-examples, majority | 1/24 = 0.04 [0.01, 0.20] | 4/60 = 0.07 [0.03, 0.16] | −0.025 | 0 / 0 / 1 | 0 / 4 / 0 |
| DeepSeek few-shot | 4/24 = 0.17 [0.07, 0.36] | 6/60 = 0.10 [0.05, 0.20] | +0.07 | 0 / 0 / 4 | 2 / 3 / 1 |
| DeepSeek no-examples | 3/24 = 0.13 [0.04, 0.31] | 8/60 = 0.13 [0.07, 0.24] | −0.01 | 1 / 0 / 2 | 2 / 4 / 2 |
| Gemini v1 (not comparable) | 1/24 = 0.04 [0.01, 0.20] | 2/60 = 0.03 [0.01, 0.11] | +0.01 | 0 / 0 / 1 | 1 / 1 / 0 |

Per year (errors of 12 units, 2020→2026): rules 5, 6, 4, 2, 2, 1, 3; muse FS maj. 2, 1, 4, 1, 1, 0, 0;
muse no-ex. maj. 0, 1, 3, 0, 1, 0, 0; DeepSeek no-ex. 2, 1, 3, 1, 2, 1, 1.

The rule baseline makes far more errors before the mandate, and most of them under-credit papers (8 of 11 "lower").
It would therefore **inflate** a measured 2022 jump. The LLM evaluators show no pre/post difference
(differences of −0.03 to +0.07, CIs overlapping heavily). Their errors are mostly "lower" in 2022–26 (I4/I5,
see §2). This answers the Q&A questions on evaluator error by year only at pilot scale: 4 pre-mandate papers
cannot show that the error rates are *equal*, only that no large difference is visible. dev_70 (20
pre-mandate papers) is needed.

## 6. T5: eda_350 yearly series (`tables/t5_eda_yearly.tex`, `tables/t5b_eda_prompt_sensitivity.tex`, `figures/f1_limitations_by_year.pdf`)

Split: **eda_350**, a random sample (seed 45) of 50 papers per year, proportional by track. It is disjoint from
pilot/dev/test (0 shared ids or titles), so the pilot in-sample issue does not apply to it. **Its LLM labels are
unvalidated automatic outputs.** Primary LLM series (follow-up): muse-ember with the frozen **no-examples** rubric,
anonymised, medium effort, 1 run (`runs/2026-11-29_eda_350_meta--muse-ember_rubric-v2.0.0_noexamples_anon_effort-medium_rep1`).
Sensitivity: the same model with the few-shot rubric (`runs/2026-11-29_eda_350_meta--muse-ember_rubric-v2.0.0_anon_effort-medium_rep1`).
Rules: `runs/2026-11-29_eda_350_rule-baseline-v1.1_rubric-v2.0.0`. Denominators: heading = 50 minus suspect
parses; LLM = 50 minus `uncertain`. Rates in %, Wilson 95% CI. Thaepprasit = share of EMNLP papers with a
Limitations section in Thaepprasit et al. (2026, Findings of EMNLP 2026, Sec. 4.1 / Fig. 2, p. 51265); they
give no EMNLP figure for 2023–24.

| Year | Limitations heading (rules) | I1 adequate (LLM) | I1 adeq.+inad. (LLM; any limitations discussion) | I2 adequate (LLM) | Thaepprasit EMNLP | A1 code link (rules) | I6 AI disclosure (LLM) |
|---|---|---|---|---|---|---|---|
| 2020 | 1/50 = 2 [0, 10] | 2/49 = 4 [1, 14] | 31/49 = 63 [49, 75] | 34/49 = 69 [55, 80] | 4.8 | 35/50 = 70 [56, 81] | 0/50 = 0 [0, 7] |
| 2021 | 3/49 = 6 [2, 17] | 3/50 = 6 [2, 16] | 31/50 = 62 [48, 74] | 36/50 = 72 [58, 83] | 4.2 | 26/50 = 52 [39, 65] | 0/49 = 0 [0, 7] |
| 2022 | 48/48 = 100 [93, 100] | 45/45 = 100 [92, 100] | 100 [92, 100] | 48/48 = 100 [93, 100] | 97.8 | 35/48 = 73 [59, 83] | 0/48 = 0 [0, 7] |
| 2023 | 48/50 = 96 [87, 99] | 47/48 = 98 [89, 100] | 98 [89, 100] | 48/50 = 96 [87, 99] | – | 34/50 = 68 [54, 79] | 0/50 = 0 [0, 7] |
| 2024 | 50/50 = 100 [93, 100] | 47/47 = 100 [92, 100] | 100 [92, 100] | 50/50 = 100 [93, 100] | – | 30/50 = 60 [46, 72] | 3/50 = 6 [2, 16] |
| 2025 | 49/50 = 98 [90, 100] | 47/47 = 100 [92, 100] | 100 [92, 100] | 50/50 = 100 [93, 100] | 100 | 28/50 = 56 [42, 69] | 6/50 = 12 [6, 24] |
| 2026 | 49/49 = 100 [93, 100] | 48/48 = 100 [93, 100] | 100 [93, 100] | 50/50 = 100 [93, 100] | – | 27/49 = 55 [41, 68] | 16/50 = 32 [21, 46] |
| 2020–21 | 4/99 = 4.0 [1.6, 9.9] | 5/99 = 5.1 [2.2, 11.3] | 62/99 = 63 [53, 72] | 70/99 = 71 [61, 79] | 4.2–4.8 | 61/100 = 61 [51, 70] | 0/99 = 0 [0, 4] |
| 2022–26 | 244/247 = 98.8 [96.5, 99.6] | 234/235 = 99.6 [97.6, 99.9] | 99.6 [97.6, 99.9] | 246/248 = 99.2 [97.1, 99.8] | 97.8–100 | 154/247 = 62 [56, 68] | 25/248 = 10.1 [6.9, 14.5] |

`uncertain` LLM labels for I1 (no-examples): 1, 0, 5, 2, 3, 3, 2 (2020→2026). 14 of these 16 are failed quote
verifications (the quoted heading line was not found verbatim) and 2 are the image-only 2022 papers (suspect
parse). Rule heading vs LLM I1 on the 332 papers with a non-suspect parse and a non-uncertain label: heading present →
LLM adequate in 236/236. No heading → LLM adequate 2, inadequate 56, not reported 38. The two automatic I1
measures agree on every headed paper. The LLM also accepts 2 compound headings that the line-based detector misses
("Discussion and Limitations", "Ethical Considerations & Limitations").

**Prompt sensitivity (T5b; eda_350, n = 350 per item, no-examples vs few-shot, one run each).** Five-level
status agreement: I1 0.943 (κ 0.88), I2 0.940 (κ 0.71), I3 0.931 (κ 0.89), I4 0.920 (κ 0.89), I5 0.926 (κ 0.84),
I6 0.997 (κ 0.98). Agreement is lower before the mandate (I1 0.88, I2 0.89, I4 0.88 in 2020–21 vs 0.94–0.97 in
2022–26; I5 is the exception, 0.95 vs 0.92). Rate differences (no-examples − few-shot, pp): I1 adequate 0 in every year. I1 adeq.+inad. −5 (2020)
and −10 (2021), 0 afterwards: with no examples the model codes some pre-mandate inline limitation discussions as
not_reported instead of inadequate. I2 adequate +2, +1, +4, +4, +8, +2, 0 (pre +1, post +4). I6 0 except +2 in
2024. The headline series (heading, I1 adequate, I6) are insensitive to the prompt. The "limitations discussed
without a section" level (I1 adeq.+inad., pre-mandate 63% vs 70% few-shot) and I2 post-mandate (99% vs 96%) shift
by 4–7 pp.

**Comparison with Thaepprasit et al.:** our automatic measures agree with their EMNLP figures. All 4 LLM I1
comparisons fall inside our Wilson 95% CIs: 4% [1, 14] and 6% [2, 16] vs 4.8% and 4.2% (2020, 2021); 100% [92, 100]
vs 97.8% (2022); 100% [92, 100] vs 100% (2025). 3 of the 4 rule-heading comparisons also fall inside. The
exception is 2025 (49/50, CI [89.5, 99.6]) vs their 100%. The new information is in the columns they do not
measure.
- Before the mandate, **63%** [53, 72] of papers already discussed limitations without a dedicated section
  (few-shot sensitivity: 70%). **71%** [61, 79] made at least one specific limitation statement (I2 adequate;
  few-shot: 69%).
- Section presence rose from 4% to 99% (+95 pp). LLM-coded specific limitation statements, which most papers
  already contained before the mandate, rose from 71% to 99% (+28 pp; few-shot 69% → 96%). In relative terms both
  close almost all of their remaining gap (section 99%, I2 97%). So in pp the mandate mainly changed *where*
  limitations are written. The unvalidated I2 labels cannot yet show whether their substance changed (the pilot I2
  reference is 13/14 adequate, with 4 pre-mandate papers).
- The code-link indicator is flat (61% in 2020–21 vs 62% in 2022–26; yearly 52–73% with no monotone trend;
  rules, unvalidated).
- AI-assistance disclosure rises after 2023 in both automatic measures, which disagree on onset and papers: LLM
  0, 0, 0, 0, 6, 12, 32% vs rules 0, 0, 0, 6, 10, 10, 22% (2020→2026). Only 10 of the 39 papers flagged by either
  measure are flagged by both (κ = 0.36, n = 347; few-shot LLM: 10 of 38, κ = 0.37). The LLM column must not be
  read as "disclosure starts in 2024".

## 7. T6: runtime, memory, LLM cost (`tables/t6_runtime.tex`)

Hardware: Apple M4 (10 cores), 16 GB RAM, macOS 26.6.2, Python 3.14.7; no GPU; no training stage. LLM
inference is remote (OpenRouter). Source: `results/runtime/runtime_memory.{json,csv}`, runs' `runtime.json` and `usage.json`.

| Stage | Split | Items | Wall | CPU | Peak RSS (MiB) |
|---|---|---|---|---|---|
| Download (1 s pause/request) | eda_350 | 350 PDFs | 878.7 s | 3.5 s | 101 |
| Parse (PyMuPDF + diagnostics) | eda_350 | 350 (5,757 pages) | 27.3 s | 25.9 s | 166 |
| Rule baseline | eda_350 | 350 | 2.7 s | 2.6 s | 61 |
| Validation (2,000 bootstrap reps) | pilot_14 | 84 units | 0.2 s | 0.2 s | 32 |
| Stability (3 repeats) | pilot_14 | 84 units | <0.1 s | <0.1 s | 27 |
| EDA tables + figures | eda_350 + manifest | 16,618 rows | 1.0 s | 1.0 s | 125 |

| LLM run (concurrency 4) | Wall | Latency mean / p95 | Prompt tok./paper | Output tok./paper (reasoning) | Cached | Cost/paper |
|---|---|---|---|---|---|---|
| **muse no-examples, eda_350 (350)** | 523 s | 5.9 / 7.8 s | 22.2k | 1,781 (1,094) | 22% | $0.00264 |
| muse few-shot, eda_350 (350) | 568 s | 6.4 / 8.8 s | 26.9k | 1,790 (1,102) | 35% | $0.00267 |
| muse few-shot, pilot rep1 | 26 s | 6.7 / 10.7 s | 27.8k | 1,790 (1,113) | 0% | $0.00368 |
| muse few-shot, pilot rep2 | 24 s | 6.0 / 7.6 s | 27.8k | 1,734 (1,049) | 99.7% | $0.00099 |
| muse no-examples, pilot rep1 | 27 s | 6.7 / 8.3 s | 23.1k | 1,789 (1,105) | 0% | $0.00321 |
| DeepSeek few-shot, pilot | 77 s | 21.6 / 52.1 s | 28.5k | 5,040 (4,260) | 0% | $0.01047 |
| DeepSeek no-examples, pilot | 78 s | 20.3 / 33.7 s | 23.7k | 4,823 (4,093) | 0% | $0.00767 |

Local peak RSS of an LLM run: 70–85 MiB. The no-examples rubric shortens the prompt by 4.7k tokens (−17%).

**Projected cost of one pass over all 16,618 papers.** Basis: measured eda_350 cost per paper per year
× corpus papers per year; this includes the provider's prefix caching as it occurred.
- muse-ember **no-examples (frozen prompt): $46.7** (2020 $0.00224 → 2026 $0.00323 per paper), measured on
  the eda_350 no-examples run. Wall time ≈ 6.9 h at concurrency 4. The earlier pilot-scaled estimate ($41.4,
  × 0.873) was too low: on eda_350 the shared rubric prefix is already ~96% discounted by cross-paper caching,
  so removing the examples saves only 1.4%.
- muse-ember few-shot: **$47.4** (2020 $0.00227 → 2026 $0.00327).
- **auto_1400** (budget decision, §8b): one no-examples pass ≈ **$3.69**; the 1,050 papers not yet labelled ≈ **$2.77**.
- DeepSeek few-shot ≈ **$168**, no-examples ≈ **$123**. Basis: pilot cost per paper × corpus × 0.967, the
  eda/pilot prompt-length ratio. DeepSeek is ~3× dearer because of 4–5k reasoning tokens per paper at the
  fp8/bf16 endpoints' prices.
- Earlier estimates: dry run $86 (conservative output assumption); effort-low pilot $56.8.

## 8. T7: EDA summary (`tables/t7a_eda_corpus.tex`, `tables/t7b_label_distributions.tex`, `figures/f2_length_by_year.pdf`)

Corpus (ACL Anthology snapshot, EMNLP Main + Findings): **16,618 papers**, Main 9,254 / Findings 7,364;
by year 1,198 / 1,271 / 1,376 / 2,106 / 2,271 / 3,214 / 5,182 (2020→2026). Median Anthology pages Main/Findings: 12/11 (2020) → 21/20 (2026).
eda_350 parsed length: median words per paper 7,199 / 7,177 / 8,240 / 9,286 / 10,758 / 9,568 / 11,934
(F2 excludes suspect parses: 7.2k → 12.2k, +69%). Overall median 8,846 words [IQR 7,128–11,100].
Parse flags (eda_350): 346 ok, 2 suspect_low_text, 2 suspect_partial → 4/350 = 1.1% [0.5, 2.9] suspect
(2020 0, 2021 1, 2022 2, 2023–25 0, 2026 1). Duplicates/leakage: 0 duplicate ids; 1 duplicate-title group
(2021 Main + Findings, in no sample); 0 shared ids or normalised titles between any two splits (re-checked with
auto_1400 included: `results/leakage/overlap_report.json`; auto_1400 ⊇ eda_350 by design, 350/350 contained).

Label distributions, NA/NR/Inad/Adeq/Unc (pilot human reference n = 14; eda_350 automatic n = 350, unvalidated):

| Item | pilot human | eda rules | **eda muse-ember no-examples (primary)** | eda muse-ember few-shot (sensitivity) |
|---|---|---|---|---|
| I1 | 0/2/2/10/0 | 0/63/55/229/3 | 0/38/57/239/16 | 0/31/65/243/11 |
| I2 | 0/1/0/13/0 | 0/63/55/229/3 | 0/24/7/316/3 | 0/23/18/304/5 |
| I3 | 2/1/0/11/0 | 0/256/1/89/4 | 143/51/11/142/3 | 147/51/9/140/3 |
| I4 | 1/5/5/3/0 | 0/257/75/14/4 | 4/101/96/129/20 | 6/102/96/125/21 |
| I5 | 1/0/8/5/0 | 0/114/191/43/2 | 1/54/246/47/2 | 1/46/253/46/4 |
| I6 | 0/13/0/1/0 | 0/323/0/24/3 | 0/322/0/25/3 | 0/323/0/24/3 |

(The rule baseline never outputs NA, and its I2 equals its I1 by construction. The LLM marks 143/350 papers
(few-shot: 147) as I3 not applicable.)

**Annotation sheet order (task 5).** dev_70 and test_140 sheets were regenerated with
`--order-seed 20261129` (recorded in `data/annotations/<split>/assignment_summary.json` as `paper_order_seed`).
Comparison with the previous files (backed up before regeneration):
- `assignment.csv` is byte-identical.
- Every sheet (combined + 4 per annotator, both splits) has the same header and the same multiset of rows;
  only the row order differs.
- `assignment_summary.json` differs only by the two new keys `paper_order_seed` and `paper_order`.
- The correlation between sheet position and publication year fell from 0.99 to −0.06 (dev, combined;
  per annotator −0.17 to 0.05) and 0.15 (test; per annotator 0.05 to 0.24).
- Within a paper, rows stay annotator_1 then annotator_2, so the A/B order used by the IAA code is unchanged.
- No sheet contains an evaluator prediction, and none had labels yet (0 filled rows).

## 8b. auto_1400: stratified probability sample in place of a full-corpus LLM run (follow-up)

Budget decision (coordinator, 2026-11-29): no full-corpus LLM pass (≈ $47). Instead, the automatic yearly series
will be estimated on **auto_1400 = 200 papers per year**, drawn and frozen now. PDFs are not downloaded and
nothing has been run on it.
- File: `data/samples/auto_1400.{json,csv}` (sha256 of the json `056a6d3f0540d197563d03fee2aaaea734059e294e145006d2342bd2ce15f88a`).
- Command: `uv run python scripts/02_draw_sample.py --split auto_1400 --design augment --base-split eda_350 --per-year 200 --seed 46`.
- Seed **46** (eda part: seed 45), drawn 2026-11-29, manifest sha256 `5661c088…54a3`, disjoint from pilot_14 (14),
  dev_70 (70) and test_140 (140).
- Design: within each year, 200 papers are allocated to Main/Findings proportionally (largest remainder). In each
  year×track stratum h, auto_1400 contains the b_h eda_350 papers plus x_h = n_h − b_h new papers. The new papers
  are a simple random sample from the stratum papers that are in no other frozen sample. An SRS followed by an SRS
  from the remainder is an SRS of the combined size, so auto_1400 is an SRS of n_h per stratum.
- Composition: **350 from eda_350 + 1,050 new = 1,400**. Field `component` = `eda_350` / `auto_1400_extra`.

| Year | Main n (eda + new) / N | Findings n (eda + new) / N | π Main | π Findings |
|---|---|---|---|---|
| 2020 | 125 (31 + 94) / 751 | 75 (19 + 56) / 447 | 0.1664 | 0.1678 |
| 2021 | 133 (33 + 100) / 847 | 67 (17 + 50) / 424 | 0.1570 | 0.1580 |
| 2022 | 120 (30 + 90) / 828 | 80 (20 + 60) / 548 | 0.1449 | 0.1460 |
| 2023 | 99 (25 + 74) / 1,047 | 101 (25 + 76) / 1,059 | 0.0946 | 0.0954 |
| 2024 | 112 (28 + 84) / 1,268 | 88 (22 + 66) / 1,003 | 0.0883 | 0.0877 |
| 2025 | 113 (28 + 85) / 1,809 | 87 (22 + 65) / 1,405 | 0.0625 | 0.0619 |
| 2026 | 104 (26 + 78) / 2,704 | 96 (24 + 72) / 2,478 | 0.0385 | 0.0387 |

- Inclusion probability π_h = n_h / N_h. This is the marginal probability over the whole sequential design
  (pilot, dev, test, eda and the top-up are successive disjoint SRS draws with fixed stratum sizes). Conditional on
  the realised other samples it is n_h / (N_h − m_h), recorded per stratum; it is at most 2.8% (relative) larger.
- Design weight: N_h / n_h. The proportional allocation makes the sample nearly self-weighting within a year.
- Across years π differs by a factor of 4.3 (2020 vs 2026), so any pooled (all-years) estimate must be weighted.
- Expected precision: a yearly rate near 50% gets a Wilson half-width of ≈ ±7 pp (vs ≈ ±14 pp with 50/year).
- Cost of one no-examples pass: ≈ $3.7, or $2.8 for the 1,050 new papers (§7).

## 9. Interpretation and caveats

1. **pilot_14 is a development set, not a validity estimate.** n = 14 papers (84 units). CIs are unstratified
   paper-level bootstrap ranges (follow-up); the year-stratified ones (7 strata of 2 papers) were too narrow. The rubric v2 decision trees were written while reading these papers. The team saw Gemini v1
   outputs before finishing the annotation, so the reference is not blind to that evaluator. Removing the
   examples removes the *labelled* leak, not the *design* leak: the no-examples numbers are still in-sample with
   respect to rubric development. The bootstrap CIs are wide, skewed, and in places degenerate (I1/I2/I6 at
   [1.00, 1.00]). They describe resampling of these 14 papers only.
2. **The few-shot examples did not inflate muse-ember's pilot scores.** Removing them left the scores the same
   or slightly higher (majority-vote raw agreement 0.893 → 0.940; 4 discordant units, all in favour of
   no-examples, McNemar p = 0.125). For DeepSeek the change was zero (0.881 → 0.869; 4 vs 5 discordant).
   The cited/uncited gap seen in the few-shot runs (0.95 vs 0.84) is just as large *without* the examples
   (1.00 vs 0.89; Fisher p = 0.06 for 37/37 vs 42/47). The gap is therefore not caused by the examples in the
   prompt. Possible reasons, none tested: the cited papers may be the clearer cases chosen as examples, or the
   decision trees were written around these papers (design leak). [Review: was "simply the clearer cases ... does
   not measure leakage".] The no-examples advantage sits almost entirely on the 5 adjudicated units, where the two
   annotators disagreed and whose resolution was written into rubric v2. Both no-examples runs get 5/5 of them
   right and both few-shot runs 2/5. On the other 79 units muse-ember is 73 vs 74 correct (few-shot vs
   no-examples) and DeepSeek 72 vs 68. Practical consequence: the prompt to freeze for dev_70 should be the **no-examples
   rubric**. It is not worse, it is 17% cheaper, and it cannot leak pilot labels. If it is chosen, the choice
   must be recorded *before* dev_70 labels arrive. The pilot difference is too small to be a result in itself.
3. **Primary metric.** Macro-F1 over all labels is now the headline. It penalises invented classes (e.g. one
   `uncertain`), which makes it more volatile across repeats than raw agreement or κ (no-examples sd 0.067 vs
   0.018). Always report it next to raw agreement and κ.
4. **Ablations on pilot_14 are null at this n.** Effort low = medium (raw agreement 0.881 both; 1 vs 1
   discordant). Not anonymising raised agreement by +0.024 (2 discordant units, p = 0.5). That is not evidence
   of parametric memory, but it cannot exclude a small effect either. Each arm is a single run, while run-to-run
   variation is ±0.007–0.018 in raw agreement.
5. **Stability**: 5% (few-shot) and 10% (no-examples) of units flip across three temperature-0 repeats. Fleiss κ
   is 0.95 and 0.90. Majority-of-3 is the recommended production label. Repeats 2–3 were served from the
   provider's prompt cache (99.7% of prompt tokens), so they are not fully independent.
6. **Evaluator error by period**: the rule baseline errs much more often before 2022 (0.46 vs 0.20, mostly
   under-crediting) and would exaggerate the mandate effect. The LLM evaluators show no visible period
   difference, but 4 pre-mandate papers cannot establish equality.
7. **eda_350 yearly series** are automatic and unvalidated. The rule heading detector and the LLM's I1 agree on
   all 236 headed papers (no-examples run; few-shot: 239/239), and both are consistent with Thaepprasit et al.'s EMNLP rates (7/8 year comparisons
   inside our CIs). This is convergent evidence
   for I1 only. I2/I6/A1 trends are descriptive until dev_70/test_140 validate them per item and per period.
   The primary eda LLM series now uses the frozen no-examples rubric (follow-up). The few-shot run agrees on
   92–100% of the labels on each item, and its headline rates (I1 adequate, I6) are identical within ±2 pp (T5b).
8. **What can be concluded now**: the pipeline runs end to end and reproducibly (MATCH). Prompted LLMs agree
   with adjudicated human labels far better than the rule baseline on the development set (+0.21 raw agreement,
   19 vs 1 discordant units). The Limitations-section mandate coincides with a jump from ~4% to ~99% section
   presence in an independent random sample, consistent with prior work. **What cannot be concluded yet**:
   any validated per-item accuracy of the LLM evaluator, whether its error is equal across years, any causal
   effect of the mandate (no comparison series or pre-trend model yet), and anything about items other
   than I1 beyond description.

## 10. Files

- Tables: `docs/phase2/tables/t1_evaluator_comparison.tex`, `t2_per_item.tex`, `t3_stability.tex`,
  `t4_error_by_period.tex`, `t5_eda_yearly.tex`, `t5b_eda_prompt_sensitivity.tex` (follow-up), `t6_runtime.tex`, `t7a_eda_corpus.tex`,
  `t7b_label_distributions.tex`. Need `booktabs`; T5 uses `\citet{thaepprasit2026limits}`. Compiled cleanly
  (no overfull boxes) in the acl2015 two-column layout.
- Figures (3.1 in wide, PDF + PNG, Okabe–Ito colours, ≥7 pt): `docs/phase2/figures/f1_limitations_by_year.pdf`,
  `f2_length_by_year.pdf`, `f3_evaluator_comparison.pdf`, `f4_error_by_year.pdf`; pipeline
  `docs/phase2/figures/pipeline.{tex,pdf}` (3.0 in × 3.0 in).
- Numbers: `docs/phase2/notes/results_numbers.json`.
- Validation: `results/pilot_14/iaa_and_validation_*.json` (13 runs + 2 majority votes), `validation_*_{errors_by_year,confusion}.csv`,
  `stability_*.json`, `stability_*_units.csv`, `summary_report_*.json`, `llm_dry_run_*_anon_noexamples.json`.
- Derived rubric: `config/rubric/rubric_v2.0.0_noexamples.json` (sha256 `2663a76c…5796`).
- Sample: `data/samples/auto_1400.{json,csv}`; leakage report `results/leakage/overlap_report.json` (now with
  `nested`).

## 11. Follow-up changes (2026-11-29, after the review): old → new

No LLM call was made, and no point estimate on pilot_14 changed. Every pilot CI changed because the primary
bootstrap is now unstratified. The year-stratified CIs are the "old" values.

| Quantity | Old | New |
|---|---|---|
| Rules MF1 / agr. / κ CI | [0.410, 0.590] / [0.655, 0.798] / [0.483, 0.674] | [0.406, 0.641] / [0.631, 0.821] / [0.454, 0.707] |
| muse FS majority MF1 / agr. / κ CI | [0.712, 0.910] / [0.857, 0.941] / [0.777, 0.900] | [0.695, 0.909] / [0.821, 0.952] / [0.728, 0.927] |
| muse no-ex. majority MF1 / agr. / κ CI | [0.872, 0.939] / [0.917, 0.964] / [0.867, 0.945] | [0.854, 0.967] / [0.881, 0.988] / [0.816, 0.980] |
| DeepSeek FS MF1 / agr. CI | [0.649, 0.875] / [0.845, 0.917] | [0.632, 0.914] / [0.786, 0.964] |
| DeepSeek no-ex. MF1 / agr. CI | [0.706, 0.836] / [0.833, 0.905] | [0.693, 0.852] / [0.821, 0.917] |
| Δ agr. no-ex. − FS (muse maj.) | +0.048 [+0.012, +0.083] | +0.048 [0.000, +0.107] |
| Δ MF1 no-ex. − FS (muse maj.) | +0.122 [+0.008, +0.203] | +0.122 [0.000, +0.219] |
| Δ agr. no-ex. maj. − rules | +0.214 [+0.167, +0.274] | +0.214 [+0.131, +0.310] |
| T2 muse no-ex. I3 / I4 / I5 F1 CI | [0.65, 1.00] / [0.86, 1.00] / [0.56, 0.71] | [0.57, 1.00] / [0.79, 1.00] / [0.52, 1.00] |
| README rules CIs (printed) | 0.4103–0.5902 / 0.6548–0.7976 / 0.4826–0.6736 | 0.4064–0.6406 / 0.631–0.8214 / 0.4536–0.7072 (+ year-stratified printed alongside) |
| eda LLM series prompt | few-shot | **no-examples** (few-shot = sensitivity, T5b) |
| Pre-mandate "discuss limitations without a section" (I1 adeq.+inad.) | 70% [60, 78] | **63% [53, 72]** (62/99) |
| Pre-mandate I2 adequate | 69% [60, 78] (68/98) | **71% [61, 79]** (70/99) |
| Post-mandate I2 adequate | 95.5% [92.2, 97.5] | **99.2% [97.1, 99.8]** (246/248) |
| LLM I1 adequate 2020–21 / 2022–26 | 5.0% / 99.6% (238/239) | 5.1% (5/99) / 99.6% (234/235) |
| LLM I1 adequate 2023 | 98% (49/50) | 98% (47/48) |
| LLM I6 disclosure 2024 / 2022–26 | 4% / 9.7% (24/248) | 6% (3/50) / 10.1% (25/248) |
| I6 rules vs LLM overlap | 10 of 38, κ = 0.37 | 10 of 39, κ = 0.36 |
| Heading × LLM I1 | 239/239 headed adequate; no heading 3 / 64 / 31 (n = 337) | 236/236; 2 / 56 / 38 (n = 332) |
| I1 `uncertain` (eda) | 11 (9 quote, 2 parse) | 16 (14 quote, 2 parse) |
| Thaepprasit comparisons inside our CIs | 7 of 8 | 7 of 8 (all 4 LLM; rules 2025 outside) |
| Full-corpus cost, muse no-examples | ≈ $41.4 (pilot-scaled) | **$46.7** (measured on eda_350); wall ≈ 6.9 h |
| auto_1400 | – | drawn: 350 + 1,050, seed 46; one pass ≈ $3.7 |
| Tests | 73 | 75 |

## Review (2026-11-29)

Independent reviewer (statistics / NLP evaluation). I recomputed the numbers below with my own csv/json code,
without the package's functions. The scripts are in the session scratchpad (`recompute.py`, `boot.py`, `cf.py`,
`t7.py`, `review/*.py`). No LLM API was called and nothing was committed.

### R1. Verified numbers (all match unless noted)

- **Reference**: 84 units; 5 annotator disagreements, all covered by `adjudication.csv`.
- **T1** (pilot_14, n = 14 papers / 84 units; MF1 = mean over items of all-labels macro-F1 / raw agreement /
  pooled κ):
  - Rules v2: 0.4562 / 0.7262 / 0.578.
  - muse few-shot (FS), reps 1–3: 0.802/0.881/0.816, 0.781/0.893/0.834, 0.792/0.881/0.815. Majority:
    0.804/0.893/0.833.
  - muse no-examples, reps 1–3: 0.927/0.940/0.907, 0.921/0.929/0.888, 0.807/0.905/0.853. Majority:
    0.927/0.940/0.907. The majority vote is label-for-label identical to rep1.
  - DeepSeek FS: 0.738/0.881/0.817. DeepSeek no-examples: 0.768/0.869/0.798.
  - Effort low: 0.798/0.881/0.816. Not anonymised: 0.852/0.905/0.851.
  - Gemini v1: 0.945/0.964/0.944. Rules v1: 0.419/0.655/0.482.
  - Cited/uncited (37/47 units): all five rows match.
  - Majority ties: 0 and 0.
- **Paired / McNemar**:
  - Discordant counts 4/0, 4/5, 1/1, 2/0 and 19/1.
  - Exact two-sided McNemar p = 0.125, 1.0, 1.0, 0.5 and 4.0e-5. The p = 0.125 claim is correct.
  - My own year-stratified paper bootstrap reproduces the stratified CIs: no-examples majority MF1
    [0.872, 0.939]; Δ MF1 [+0.008, +0.205]; Δ agreement [+0.012, +0.083].
- **T2** per-item F1 values match (rounding differs by ≤0.001).
- **T3**:
  - Flips 4/84 (Fleiss κ 0.951) and 8/84 (0.901).
  - Per-item flips and Fleiss κ match.
  - Mean pairwise κ 0.951 / 0.902.
  - The breakdown of the 12 flipping units matches: 8 adjacent, 2 `uncertain`, 2 larger jumps.
- **T4**:
  - All error counts, Wilson CIs, directions and per-year series match.
  - Rounding: 3/24 = 0.125 and pre − post = ±0.025 print as .12 and ±.02 in the table (round-half-even) but
    were given as 0.13 and ±0.03 in §5. Fixed in §5.
- **T5** (eda_350):
  - Every yearly and period k/n and Wilson CI matches: heading, I1 adequate, I1 adequate + inadequate, I2, A1, I6.
  - Heading × LLM I1 cross-tab matches: 239/239; 3/64/31; n = 337.
- **Cost**:
  - eda_350 mean cost per paper by year matches ($0.00227 → $0.00327).
  - Projections match: $47.39 (muse FS), $41.37 (× 0.873), DeepSeek $168.2 / $123.3.
  - Run costs match: 0.0515/0.0138/0.0137 (FS) and 0.0449/0.0140/0.0143 (no-examples).
  - eda cache: 340/350 calls hit, 35.4% of prompt tokens.
  - The "≈4% of list price" for cached tokens was not checked (it needs the price sheet).
- **T7**:
  - Label distributions match.
  - Word medians/IQR in T7a include suspect parses; F2 excludes them.
- **Rubric derivation**:
  - 44 examples removed (7/7/7/8/8/7).
  - All non-example item fields are identical except the I5 decision tree, where exactly the two named terms
    were removed.
  - Top-level fields differ only in `rubric_version` and `description`, plus the new `derived_from`. Only
    `items` is sent to the model.
  - No pilot anthology id, no anthology-like id and no 4-gram of any pilot title appears in the file.
  - "HCP"/"LLaMA Community" occur only in `derived_from` (not in the prompt).
- **Annotation sheets** (dev_70, test_140):
  - `assignment.csv` is byte-identical.
  - All 5 sheets per split have the same header and the same row multiset; only the order changed.
  - 0 filled human fields. No evaluator name or prediction is present.
  - Papers are contiguous, with annotator_1's rows before annotator_2's.
  - 12 rows and 2 annotators per paper; the paper set equals the sample.
  - The summary only adds `paper_order_seed` and `paper_order`.
  - Position–year correlation is 0.99 → −0.06 (dev) and 0.15 (test); per annotator −0.17 to 0.24.
- `uv run pytest -q`: **73 passed**. `make reproduce-pilot-rules`: **MATCH** (0.4562 / 0.7262 / 0.578 / 0.4781).
  The make run re-timed the pilot rules/validation stages in `results/runtime/runtime_memory.json`; no other
  outputs changed.
- **LaTeX**: all eight tables and five figures compile in an acl2015 two-column wrapper with no errors, no
  overfull boxes and no "Float too large".

### R2. Corrections made (old → new)

1. results.md §4, rep3 volatility: "One `uncertain` … is the main reason the all-labels MF1 is more volatile" →
   most of rep3's drop (−0.087 of −0.114) comes from two flips of 2020.findings-emnlp.58 (I1, I2 → inadequate)
   that add zero-F1 classes; the `uncertain` accounts for −0.027.
2. results.md §5 / T4 row text: 0.13 / +0.03 / −0.03 → 0.125 / +0.025 / −0.025 (now consistent with the table).
3. results.md §6: "both of our automatic measures match their EMNLP figures within the CIs" → 7 of 8 inside. The
   rules 2025 value (49/50, CI [89.5, 99.6]) excludes their 100%. §9.7 changed accordingly.
4. results.md §6: "code-link … if anything it falls (70% → 55%)" → flat (61% vs 62% by period). The old
   wording was an endpoint comparison.
5. results.md §6: "AI-assistance disclosure appears only from 2024" → both automatic measures rise, but they
   disagree on onset and papers (rules 6% in 2023; 10 of 38 flagged papers shared; κ = 0.37).
6. results.md §6: added the ceiling caveat for "structure vs substance" (relative gap closure 99% vs ~85%; I2
   unvalidated).
7. results.md §9.2: "cited units are simply the clearer cases … does not measure leakage" → the gap is not
   caused by the examples, and its cause is untested. Added the adjudicated-unit finding (R3.1).
8. `scripts/13_phase2_results.py`, then regenerated. All other outputs are byte-identical apart from runtime
   timings.
   - T1 caption: added that the year-stratified bootstrap with 2 papers per stratum understates variance, so
     unstratified intervals are ≈1.2–1.8× wider. Added that Quote ver. is pooled and Fail summed for the
     mean±sd rows.
   - T2 caption: "one changed label moves F1 by up to ≈0.1–0.3" → "0.1–0.5 (e.g. I2 1.00 → 0.65 in one
     no-examples repeat); … degenerate at [1.00, 1.00]".
   - T5 caption: added the I6 rules-vs-LLM disagreement (10/38, κ = 0.37).
   - T6: column "Items" (14 / 3 / 16618) → "Input" (84 units / 84 units × 3 / 16,618 + 350 / 350 PDFs).
     Cached share for pilot rep2 "100%" → "99.7%".
   - F4: DeepSeek no-ex. marker square → triangle. It had the same shape as muse no-ex. in orange vs
     vermillion, which protan viewers confuse.

### R3. Methodological points and recommended wording for the report

1. **"Examples did not inflate scores."** This holds, but the evidence for "no-examples is better" is thin and
   concentrated.
   - The 4 units where no-examples beat few-shot come from **3 papers**. A paper-level sign-flip permutation
     test gives p = 0.25.
   - 3 of the 4 are **adjudicated units**. On the 79 non-adjudicated units, muse-ember scores 73 vs 74 and
     DeepSeek 72 vs 68 (no-examples *worse*).
   - Suggested sentence: "Removing the 44 pilot examples did not lower agreement (Muse Ember majority
     0.893 → 0.940; 4 vs. 0 discordant units from 3 papers, exact McNemar p = 0.125; DeepSeek 0.881 → 0.869).
     The difference lies almost entirely in the five units the annotators initially disagreed on, whose
     resolution was written into rubric v2. It therefore shows that the examples are not the source of the high
     pilot agreement, not that removing them improves the evaluator."
2. **Cited/uncited gap** (report l. ~301, "so it reflects that clear cases were chosen as examples, not label
   leakage"). Replace with: "The gap persists without the examples (1.00 vs. 0.89, Fisher p = 0.06), so it is not
   caused by examples in the prompt; whether it reflects easier cited cases or decision trees written around
   these papers cannot be separated on this set."
3. **Bootstrap CIs.**
   - Year strata with 2 papers each are too few. The stratified bootstrap variance of a stratum mean is biased by
     (n_h − 1)/n_h = 1/2. My unstratified paper bootstrap gives SDs 1.2–1.8× larger: no-examples majority raw
     agreement [0.881, 0.988] instead of [0.917, 0.964]; Δ agreement no-ex − FS [0.000, 0.107] instead of
     [0.012, 0.083].
   - MF1 percentile intervals are off-centre: the point estimate 0.927 sits near the top of [0.872, 0.939]; the
     bootstrap mean is 0.917. This happens because macro-F1 over the union of labels is non-smooth and biased
     under resampling. They are degenerate for I1/I2/I6.
   - Wording: "intervals are paper-level bootstrap ranges conditional on the year strata and understate
     uncertainty at n = 14; they are descriptive." Do not say the Δ CI "excludes 0" as evidence. For dev_70 (10
     papers per year), stratification is reasonable, but prefer the unstratified cluster bootstrap or BCa for MF1.
4. **Macro-F1 volatility.**
   - Say: "all-labels macro-F1 is dominated by near-single-class items: one wrong label on I1/I2/I6 (13/14 or
     10/14 in one class) adds a class scored 0 and can move the item's F1 by up to 0.5".
   - Keep raw agreement and κ next to it.
   - Consider reporting MF1 over the fixed label set {NA, NR, Inad, Adeq} with zero-support classes excluded, as
     a sensitivity analysis on dev_70.
5. **Stability / prompt cache.**
   - At T = 0 with a seed, repeats measure serving non-determinism, not sampling variance. 2 of 3 repeats ran on a
     cached prefix (99.7%).
   - No cache effect is visible (the outlier repeat is cached rep2 for FS and cached rep3 for no-ex), but the flip
     rates are a **lower bound** on day-to-day / provider / cache-state variability.
   - Wording: "three temperature-0 repeats, two of them served from the provider's prompt cache; flip rates bound
     run-to-run variation under near-identical serving conditions from below."
6. **"Section requirement changed structure far more than substance."**
   - In pp terms this is partly mechanical: I2's baseline is 69%, so it can rise by at most 31 pp. I2 also rose
     clearly (69% [60, 78] → 95.5% [92, 97.5]).
   - The eda labels come from the **few-shot** prompt. Its pilot I2 F1 is 0.53. The pilot I2 reference has
     only 4 pre-mandate papers and 1 non-adequate label, so I2 validity before 2022 is untested.
   - Wording: "Section presence rose from 4% to 99%; LLM-coded specific limitation statements, which most papers
     already contained before the mandate (69%), rose to 96%. The mandate mainly changed where limitations are
     written, but unvalidated I2 labels cannot yet show whether their substance changed."
7. **Thaepprasit comparison.**
   - Same venue: our 2022–25 Main + Findings corpus (8,967) plus ~5% of 2020–21 ≈ 9,080 is close to their 9,015
     EMNLP papers with a section. This suggests they also include Findings, but our notes do not state it.
   - Definitions differ:
     - They count papers *with a Limitations section* (ACL-OCL text before 2022, Docling after).
     - Our rules count a heading line anywhere, including the appendix. This is the comparable measure.
     - LLM I1 *adequate* requires the section before the references, so it is a stricter definition.
     - Their numbers are a census; ours are n = 50 samples, so "within our CI" is the right test.
   - Report l. ~195 "…for 2022 and 2025, all within our intervals" is **wrong for 2025** (rules 49/50, CI upper
     99.6%). Replace with "…all but one within our intervals (2025: 98.0%, CI 89.5–99.6, vs. their 100%)", or
     compare the LLM I1 (48/48).
8. **A1 code link and I6.** Both are descriptive only (see R2.4–5). Do not state a trend direction for A1. For
   I6, say "rises after 2023 in both automatic measures, which disagree on which papers disclose".
9. **Error by period (T4).** The rules finding is solid in direction (11/24 vs 12/60, mostly "lower"). For LLMs
   "no visible difference" is right; avoid "equal". The Wilson CIs ignore clustering: 4 papers pre-mandate.
10. **Figures.**
    - All are 3.1 in, labelled, Okabe–Ito, ≥ 7 pt after scaling.
    - F1 and F3 show CIs. F4 has none (12 units/year from 2 papers): its caption must say so and point to T4.
    - The F3 caption must explain the small tick marks (individual repeats) and the asterisk (Gemini v1, not
      comparable).
    - F1 shows only heading and I1-adequate. If the report makes the structure-vs-substance claim, consider adding
      the I2 series or citing T5.
11. **Pipeline figure.** It matches the code (parse → rules / LLM; policy register + rubric → LLM / annotation;
    validation; longitudinal). Caveats for the caption:
    - "3 repeats" applies only to pilot_14 (eda_350 used 1 run).
    - "blind sheets" applies to dev/test, not pilot (non-blind to Gemini v1).
    - The longitudinal box is planned (only eda_350 descriptive series exist).
    - The no-examples rubric derivation (step 12) is not shown.

### R4. Remaining risks

- **Residual pilot-derived terms in the no-examples rubric.** The I5 decision tree still lists "End User
  License Agreement (EULA)". In the 434 parsed papers, that exact phrase occurs only in the pilot paper
  2021.findings-emnlp.380, from whose example quote it was taken. It also lists "public domain", the basis of
  the adjudicated boundary case 2023.findings-emnlp.287 I5. These are generic licence terms, and the code comment
  keeps EULA on purpose, but they are part of the design leak. The 8-gram verifier cannot catch such short
  phrases. This does not change any number. The report should say that the decision trees still encode pilot
  adjudications.
- **Prompt choice for dev_70.** Freezing the no-examples prompt is reasonable on cost and leak grounds. Record
  the decision before dev_70 labels arrive (2026-12-16), and do not justify it by pilot superiority (R3.1).
- **eda_350 labels** came from the few-shot prompt. If the no-examples prompt is frozen, re-run eda_350 for
  consistency (~$0.85) or state the mismatch.
- **Stated in the sheet.** The annotation sheets show `year` and `policy_applies_auto`, so the year is not
  hidden. Shuffling removes order drift, not year awareness. This is unavoidable, because the PDF shows the
  venue, but it is worth stating.
- **Hard-coded caption numbers.** The caption values added in R2.8 (1.2–1.8×, 10/38, κ = 0.37, I2 1.00 → 0.65)
  are hard-coded strings in `13_phase2_results.py`, not computed. They must be updated by hand if the inputs
  change.

### R5. Verdict

The numbers are reproducible and correct: every number I recomputed matches within rounding, MATCH holds, and
73 tests pass. The tables and figures compile in the ACL layout. Five textual claims in results.md were wrong
or overstated and are fixed (R2.1–7). The main remaining issue is interpretive.
- The pilot no-examples vs few-shot difference rests on 3 papers and the 5 adjudicated units.
- The stratified bootstrap CIs are too narrow.
- The report text at l. ~195 (Thaepprasit "all within") and l. ~301 (cited gap "reflects clear cases, not
  leakage") needs the rewording in R3.2 and R3.7.

With these changes the Phase 2 results are fit to report as development-set evidence.
