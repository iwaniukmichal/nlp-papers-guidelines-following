# Phase 3 Model Selection Update (2026-12-15)

## Decision

Before running validation on `dev_70` and freezing the evaluator (scheduled for 2026-12-17..23), the evaluator models in `config/llm.toml` (`config_version = "1.3.0"`) are updated to newer checkpoints released after the Phase 2 report:

- **Primary model:** `meta/muse-ember-1.1:free` (`muse-ember-1.1-20261208`, released 2026-12-08)
- **Secondary robustness-check model:** `deepseek/deepseek-v4.1-flash-1214` (`DeepSeek-V4.1-Flash-1214`, released 2026-12-14)

## Rationale

1. **Newer model versions:** Both checkpoints (`muse-ember-1.1` and `deepseek-v4.1-flash-1214`) supersede the November/September 2026 checkpoints used during Phase 2 (`meta/muse-ember` and `deepseek/deepseek-v4.1-flash`).
2. **Zero inference cost for primary model:** `meta/muse-ember-1.1:free` has `$0` prompt/completion pricing on OpenRouter, allowing full 3-repeat runs on `dev_70` and `test_140`, re-running `eda_350` for a single-model yearly baseline, and running `auto_1400` without exhausting the project's \$5–10 LLM budget.
3. **Clean protocol timing:** Because `dev_70` human annotations are still in progress and `test_140` remains strictly held out (no LLM runs on `dev_70` or `test_140` have been executed), updating the model before `dev_70` validation and freeze does not compromise test-set integrity.

## Licensing, Privacy, and OpenRouter Endpoint Verification (2026-12-15)

- **Paper licenses:** Eligible EMNLP papers (2020–2026) from ACL Anthology are licensed under **CC BY 4.0**.
- **Personal data & anonymisation:** Author names, affiliations, anthology IDs, and proceedings footers are stripped before sending text to the LLM (`anonymize = true` in `config/llm.toml`, email addresses redacted during parsing).
- **Zero Data Retention (ZDR) & no-training routing:** `config/llm.toml` enforces `require_parameters = true`, `data_collection = "deny"`, and `zdr = true` on all requests. Verified against OpenRouter's live `/api/v1/models/*/endpoints` and `/api/v1/endpoints/zdr` on 2026-12-15:
  - `meta/muse-ember-1.1:free` routes to **Google Vertex** (`google-vertex/global`), which is listed on OpenRouter's ZDR endpoints (`zdr = true`), supports `seed`, `reasoning_effort`, and `structured_outputs` (`json_schema`), and has `$0` prompt/completion pricing. (The non-ZDR Meta endpoint without `seed` is excluded by routing constraints.)
  - `deepseek/deepseek-v4.1-flash-1214` with `quantizations = ["fp8", "bf16"]`, `data_collection = "deny"`, `zdr = true`, and `require_parameters = true` has multiple eligible ZDR `fp8` endpoints supporting `seed` and `structured_outputs` (e.g. Pareto Inference, InferenceNet, DeepInfra).
