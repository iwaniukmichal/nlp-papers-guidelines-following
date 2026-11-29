# Phase 2 model choice: sourced facts and justification

All sources were retrieved on **2026-11-29**. Numbers marked **[V]** are vendor-reported (the model's developer). Numbers marked **[I]** are independent (third-party leaderboards or evaluators). Numbers marked **[OR]** come from OpenRouter's live API (`/api/v1/models`, `/api/v1/models/{id}/endpoints`, `/api/v1/endpoints/zdr`). Live leaderboard values change over time, so quote them with the retrieval date.

Project context (from this repo): `config/llm.toml` sets temperature 0, seed 42, `reasoning_effort = "low"`, strict `json_schema` and `require_parameters = true`. The Phase 1 pilot (`runs/2026-11-15_pilot_14_gemini-2.5-flash_rubric-v1.0.0/usage.json`, n = 14) averaged 22,109 prompt tokens, 945 answer tokens and 3,023 thinking tokens per paper. The largest prompt was 39,393 tokens.

---

## 1. Summary table

| | **meta/muse-ember** (primary) | **deepseek/deepseek-v4.1-flash** (robustness) | **google/gemini-2.5-flash** (pilot link) |
|---|---|---|---|
| Developer | Meta (Meta Superintelligence Labs, "Muse" family) | DeepSeek-AI | Google (DeepMind) |
| Release | 2026-11-09 (API id `muse-ember-1.0`) | 2026-09-10 (checkpoint `DeepSeek-V4.1-Flash`). A newer `-1017` checkpoint came out 2026-10-17 and has its own OpenRouter slug | GA 2025-06-17 (preview 2025-05-20) |
| Weights / licence | Closed / proprietary (AA: "proprietary"; OpenRouter `hugging_face_id: null`) | Open weights, **MIT** (repo and weights) | Closed / proprietary |
| Architecture / size | Not disclosed | MoE with a causal encoder–decoder: 552B backbone, 8B active at prefill and 16B at decode, 384 routed experts | Not disclosed (sparse MoE per tech report) |
| Context (OpenRouter) | 1,048,576 tokens. Max output 943,718 (Meta endpoint) or 524,288 (Vertex) | 1,048,576 (most providers; Featherless 262,144) | 1,048,576. Max output 65,535 |
| OpenRouter price, USD per 1M in/out | 0.10 / 0.50 (both providers). Meta's direct list price is $0.30/$1.50 for prompts over 200K tokens [V] | 0.051 / 0.567 is the *cheapest listed* endpoint (Wafer, **mxfp4**). Across 38 endpoints the price ranges up to 0.45 / 1.80 | 0.30 / 2.50. Thinking tokens are billed at 2.50 |
| Est. cost per pilot-sized paper* | ≈ $0.0042 | ≈ $0.0034 (Wafer price) | ≈ $0.0166 |
| OpenRouter providers | Meta; Google Vertex | 38 endpoints from 29 providers (Baidu, Wafer, DeepInfra, Together, Fireworks, Google Vertex, …) with fp4/mxfp4/fp8 quantisations | Google AI Studio only |
| `seed` supported (per endpoint) | Vertex: yes. **Meta endpoint: no** | Most endpoints yes. Baidu, Relace, StreamLake, Fireworks, Together, BaseTen, Modal, SiliconFlow, Venice, DigitalOcean: no | yes |
| `structured_outputs` | yes (both) | Most yes. StreamLake, Alibaba, Featherless, SiliconFlow: no | yes |
| ZDR endpoint on OpenRouter | **Vertex only** (Meta endpoint not ZDR) | Many (e.g., DeepInfra fp8, Together, Nebius fp8, Google Vertex, Parasail, Cloudflare, Wafer) | **None** |
| AA Intelligence Index v5.0.2 [I] | **36.1** (Max), 34.2 (Xhigh) | N/A (Sep checkpoint marked deprecated). The 1017 checkpoint scores 32.4 (Max) | N/A (deprecated, not scored on v5) |
| AA Progress Index v1 (version-independent) [I] | **325.1** (Max) | 318.2 (Max); 1017: 321.2 | **226.2** (Reasoning) |
| AA cost per Intelligence-Index task [I] | $0.14 (Max) | n/a; 1017: $0.60 (DeepSeek API price) | n/a |
| Long-context, independent [I] | MLCR-AA pass rate 18.3% (Max). AA-LCR: not run (eval deprecated before release) | AA-LCR **84.0%** (Max). MLCR-AA 23.9% | AA-LCR **65.3%** (Reasoning) |
| Long-context, vendor [V] | none published | LongBench-V2 45.2 (base model, 1-shot) | MRCR-v2 8-needle 54.3% (≤128K), 21.0% (1M). LOFT 82.1% (≤128K) |
| Instruction following [I] | not available | not available | IFBench 50.3% (Reasoning) |
| Planned-shutdown risk | — | — | **Gemini API shutdown 2026-12-01. Requests then auto-route to `gemini-3.5-flash-lite`**. Vertex retired it 2026-10-20 |

> [Reviewer 2026-11-29]: DeepSeek endpoint count corrected from 34 to **38** (29 distinct providers) per `/api/v1/models/deepseek/deepseek-v4.1-flash/endpoints` today. Context: most are 1,048,576, but InferenceNet (1,040,000), StreamLake (1,024,000), Alibaba and Venice (1,000,000) and Featherless (262,144) are lower. All differences are irrelevant at ≤ 150K-token prompts. In the AA rows, AA does not call AA-LCR "deprecated": its page labels the eval **"Legacy"** (see §2.1 note).

\*Assumes the pilot's mean token counts (22,109 in; 945 + 3,023 out) and list prices. Real counts differ by tokenizer and reasoning length. Actual cost should be read from OpenRouter's `usage.cost`.

Comparator models named by the project lead (verified as real):

| | Claude Haiku 5.5 (Anthropic) | GPT-6 Luna (OpenAI) — likely what "Luna 6" refers to |
|---|---|---|
| Release | 2026-10-07 | 2026-09-22 |
| Price, USD per 1M in/out | 0.10 / 0.50 (≤100K prompt). 0.50 / 2.50 above 100K | 0.10 / 0.50 |
| AA Intelligence Index v5.0.2 (Max) [I] | 36.5 | 27.9 |
| AA Progress Index (Max) [I] | 326.1 | 315.9 |
| AA cost per index task (Max) [I] | $0.41 | $0.15 |
| AA-LCR (Max) [I] | 82.7% | 83.3% |
| MLCR-AA pass rate (Max) [I] | 35.0% | 26.1% |
| Vals Index v2.2 [I] | 57.04% (#22) | 50.33% (#34) |
| Arena Work Index [I] | 1,106 (High, #33) | 1,103 (Max, #34) |

---

## 2. Per-model facts with citations

### 2.1 meta/muse-ember (primary)

**Identity and availability**
- Meta calls it "our smallest and most efficient model". It targets complex reasoning and repetitive agent work: "tool calls, coding subtasks, routing, extraction, and long document parsing". Released **2026-11-09**. It is available on the Meta Model API and Muse Code as `muse-ember-1.0`, and also on Google Cloud and Oracle Cloud. Context is 1M tokens, output up to 512K tokens. Direct price: $0.10 per 1M input, $0.004 cached, $0.50 output. Prompts over 200K tokens cost $0.30 / $0.012 / $1.50. [V] Source: Meta, "Introducing Our Smallest, Most Efficient Model: Muse Ember", https://research.meta.ai/blog/muse-ember
- OpenRouter lists 1,048,576 context, $0.10/$0.50, `hugging_face_id: null`, input modalities text/image/video/file/audio, and `is_moderated: true`. Supported parameters include `seed`, `temperature`, `reasoning`, `response_format` and `structured_outputs`. Created timestamp is 2026-11-09. [OR] https://openrouter.ai/api/v1/models
- There are two OpenRouter endpoints [OR] (https://openrouter.ai/api/v1/models/meta/muse-ember/endpoints):
  - **Google Vertex** (`google-vertex/global`): max output 524,288, supports `seed` and `structured_outputs`.
  - **Meta** (`meta`): max output 943,718, supports `structured_outputs` but **does not list `seed`**.
  - The OpenRouter model-list entry shows no tiered (>200K) pricing.
- Weights: **closed**. Artificial Analysis classifies it as "proprietary", weights not available, parameter count not disclosed. [I] https://artificialanalysis.ai/models/muse-ember. This is consistent with OpenRouter giving no HF id. Meta's own blog makes no statement about weights.
- **No model card or technical report** with parameter count or training data was found. Meta publishes a 4-page *evaluation methodology* PDF ("Muse Ember Evaluation Report", November 2026), https://research.meta.ai/static/muse-ember-evaluation-report. It describes the harnesses only. Its key points:
  - Ember was run at max reasoning effort via the Meta Model API.
  - Competitors were Claude Haiku 5.5 and GPT-6 Luna at max effort.
  - "Internally generated competitor runs … remain best-effort: prompts, tools, and runtime may not be optimally tuned for proprietary models."
  - Terminal-Bench 4.0 used different harnesses per model (mini-swe-agent, Claude Code, Codex).

**Vendor-reported benchmarks [V]** (Meta blog table, all at max reasoning; AA results from Intelligence Index v5, 2026-11-09):

| Benchmark | Muse Ember | Claude Haiku 5.5 | GPT-6 Luna |
|---|---|---|---|
| AutomationBench-AA (strict pass@1) | 37.8% | 13.9% | 20.2% |
| Agents' Last Exam (Linux subset) | 61.6% | 57.0% | 57.1% |
| Personal Superintelligence Index (internal) | 46.8% | 36.1% | 37.0% |
| Terminal-Bench 4.0 | 40.9% | 39.2% | 16.4% |
| Coding Agent Index-AA | 46 | 37 | 31 |
| FrontierCode 2.0-AA | 27.2 | 34.9 | 25.2 |
| **GDP.pdf-AA** (professional work grounded in supplied PDFs) | **22.8%** | 20.8% | 22.8% |
| OSWorld 2.1 (partial / binary) | 69.5% / 33.8% | 68.9% / 27.8% | 50.5% / 17.0% |
| PerceptionBench (with tools) | 80.6% | 78.6% | 62.8% |
| Artificial Analysis Intelligence Index | 36 | 36 | 28 |

GDP.pdf-AA is the closest of these to our task. In it, the model receives a PDF's extracted text plus page images, answers without tools, and must meet every rubric criterion.

**Independent results [I]**

Artificial Analysis (https://artificialanalysis.ai/models/muse-ember; values from the page's embedded data):
- Intelligence Index v5.0.2: **36.09** at Max (#2 of 43 in its class) and 34.17 at Xhigh.
- **Progress Index v1: 325.1** (Max). AA describes this as an IRT-based scale that "stays consistent over time" and allows comparison across index versions: https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index
- Cost per Intelligence-Index task is $0.14 (Max). Haiku 5.5 Max costs $0.41 and GPT-6 Luna Max $0.15.
- Time per task is 4.1 min. Output speed is 343 tok/s.
- Sub-scores: GDP.pdf all-pass 22.8% (AA's own run, matching Meta's figure); HLE-Diamond 25.1%; Terminal-Bench 4.0 40.9%.
- AA-Omniscience v1.1 index is 7.4, with accuracy 21.1% and **hallucination rate 17.4%**. That rate is the lowest of the models compared here: Haiku 5.5 34.2%, GPT-6 Luna 79.3%, DeepSeek 1017 64.1%. AA defines hallucination rate as incorrect / (incorrect + partial + not attempted), so a low value means the model tends to abstain rather than fabricate: https://artificialanalysis.ai/evaluations/omniscience
- **MLCR-AA pass rate 18.3%** (Max). For comparison: Haiku 5.5 Max 35.0%, GPT-6 Luna Max 26.1%, DeepSeek V4.1 Flash Max 23.9%, DeepSeek 1017 Max 26.7%. MLCR-AA is AA's current long-context evaluation: reasoning over synthetic medical records of ~25K–64K tokens, 60 questions × 3 runs, judged by an LLM panel (https://artificialanalysis.ai/evaluations/mlcr-aa). This is the most task-relevant independent long-document number, and **Ember is the weakest of the group on it**. The sample is small, and Haiku 5.5 at Xhigh scores only 15.0%, so the measure is noisy.
- AA-LCR (10K–100K-token documents) is marked deprecated, and Muse Ember has no score on it. IFBench: no score.
  > [Reviewer 2026-11-29]: The AA-LCR page (https://artificialanalysis.ai/evaluations/artificial-analysis-long-context-reasoning, "AA-LCR v1.1") carries a **"Legacy"** tag. It does not say "deprecated" and gives no date. Write "labelled Legacy by AA" instead. That Ember is missing *because* the eval was retired before its release (summary table, "eval deprecated before release") is an inference and is not stated by AA. Ember's AA record has `lcr: null` and `ifbench: null` (verified).

Other independent sources:
- **Vals Index v2.2** (updated 2026-11-25), https://www.vals.ai/benchmarks/vals_index: Muse Ember 58.07% (#19) at $0.15 per test. Claude Haiku 5.5 57.04% (#22) at $3.17. GPT-6 Luna 50.33% (#34) at $0.45. DeepSeek V4.1 Flash 1017 59.66% (#16) at $0.66.
- Vals model page, https://www.vals.ai/models/meta_muse-ember: Legal Index 75.69% (5/44), Finance Index 60.91%, Tax Agent Bench 38.23%.
- **Arena (formerly LMArena) Work Index** (agentic sessions, updated 2026-11-22), https://arena.ai/leaderboard/agent/work/models/muse-ember-max-uv1c: Muse Ember (Max) 1,097 ± 12 (#38 of 69). DeepSeek V4.1 Flash (Max) 1,109 (#32), Claude Haiku 5.5 (High) 1,106 (#33), GPT-6 Luna (Max) 1,103 (#34). These are within the confidence interval.
  > [Reviewer 2026-11-29]: The Arena DeepSeek entry is **DeepSeek-V4.1-Flash-20261017** (the 1017 checkpoint), not the September checkpoint that `deepseek/deepseek-v4.1-flash` serves. Read it as "DeepSeek V4.1 Flash 1017 (Max) 1,109 (#32)". The other values match the page (updated 2026-11-22; Ember rank spread 26–43).
- Muse Ember is **not** on the Arena text leaderboard (https://arena.ai/leaderboard/text, 427 models).

### 2.2 deepseek/deepseek-v4.1-flash (open-weights robustness model)

- **Developer / release:** DeepSeek-AI, 2026-09-10. API name `deepseek-flash`. DeepSeek claims it beats its own former flagship V4-Pro [V]. Sources: https://api-docs.deepseek.com/news/news260910; HF repo created 2026-09-10 (https://huggingface.co/api/models/deepseek-ai/DeepSeek-V4.1-Flash).
- **Model card**, https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash:
  - Multimodal MoE with 552B backbone parameters and a causal encoder–decoder (20 + 20 layers). Activates 8B parameters per token at prefill and 16B at decode. 1M-token context. Pre-trained on 45T tokens, with context extended to 1M at 34T tokens.
  - Reasoning effort is continuously controllable (1–100).
  - Recommended sampling: **temperature 1.0, top_p 0.95 or 1.0**, max_tokens ≥ 256K. All instruct results were produced at `reasoning_effort=100`, temperature 1.0.
  - "This repository and the model weights are licensed under the MIT License."
- **Technical report:** "DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression", https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/DeepSeek_V41_Tech_Report.pdf
- **Vendor-reported scores [V]** (model card):
  - Base model: LongBench-V2 45.2 (V4-Pro-Base 51.5); MMLU-Pro 74.1; DROP F1 87.9; DocVQA 95.6.
  - Instruct model at max effort: GPQA-Diamond 90.9; HLE 36.8; Terminal-Bench 2.1 90.6; DeepSWE v1.1 74.2.
  - The card reports no instruction-following or JSON benchmark.
- **Independent scores [I]**, Artificial Analysis (https://artificialanalysis.ai/models/deepseek-v4-1-flash, embedded data):
  - Sep checkpoint, Max: **AA-LCR 84.0%**, HLE 39.2%, MLCR-AA 23.9%, GDP.pdf 12.8%. Progress Index 318.2. The page marks this checkpoint deprecated and gives no v5 Intelligence Index score.
  - **1017 checkpoint**, Max (https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017): Intelligence Index 32.4, Progress Index 321.2, AA-LCR 82.7%, MLCR-AA 26.7%, GDP.pdf 17.2%, cost per index task $0.60.
- **Checkpoint note:** OpenRouter `deepseek/deepseek-v4.1-flash` maps to the **September checkpoint** (HF id `deepseek-ai/DeepSeek-V4.1-Flash`). The newer weights are a separate slug, `deepseek/deepseek-v4.1-flash-1017` (HF `deepseek-ai/DeepSeek-V4.1-Flash-1017`, $0.15/$0.60 on OpenRouter) [OR].
  > [Reviewer 2026-11-29]: The 1017 slug's base price is $0.15/$0.60, but its OpenRouter `pricing.overrides` double it to **$0.30/$1.20** on weekdays during 01:00–04:00 and 06:00–10:00 UTC. Quote "from $0.15/$0.60" if this slug is ever used. vLLM recipes describe 1017 as a weights-only update (https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash). Pinning the September slug is fine for reproducibility, but the paper should say which checkpoint was used.
- **OpenRouter providers [OR]:** 38 endpoints (29 providers) with very different quantisation and price:  > [Reviewer 2026-11-29]: Corrected 34 → 38 endpoints (https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash/endpoints, retrieved today).
  - Baidu fp8 $0.0507/$0.2028; Wafer **mxfp4** $0.051/$0.567; OpenInference **fp4** $0.06/$0.60; DeepInfra fp8 $0.14/$0.42; Google Vertex $0.30/$1.20; Together $0.30/$1.20; Fireworks/us $0.45/$1.80; and others.
  - The config's dry-run price ($0.051/$0.567) is the Wafer mxfp4 endpoint.
  - With `require_parameters = true` (seed + structured outputs), Baidu, Relace, StreamLake, Alibaba, Featherless, SiliconFlow, Fireworks, Together, BaseTen, Modal, Venice and DigitalOcean are excluded. Price-weighted default routing will then most likely pick a **4-bit** endpoint (Wafer mxfp4 or OpenInference fp4).
  - Recommendation: set `provider.quantizations = ["fp8","bf16"]` or pin `provider.only`, and log the `provider` field returned per call.
  > [Reviewer 2026-11-29]: The exclusion list is correct; I re-derived it from today's endpoint data. "Price-weighted default routing" is not how OpenRouter now describes routing. Its docs say default routing compares "what a good response would actually cost you at each one" and also weighs throughput, latency, rate limits and reliability, picking at random weighted by those shares (https://openrouter.ai/docs/guides/routing/provider-selection). A 4-bit endpoint is therefore *possible*, not "most likely". The recommendation still holds. Note that `quantizations = ["fp8","bf16"]` also drops every endpoint reported as `unknown`, including Google Vertex, Cloudflare, River, Reka and Ionstream. Pinning `provider.only` to one or two fp8 ZDR providers (e.g. `deepinfra/fp8`, `nebius/fp8`, `parasail/fp8`) is the more predictable choice.

### 2.3 google/gemini-2.5-flash (comparison with the Phase 1 pilot)

- **Developer / release:** Google. Gemini API stable `gemini-2.5-flash` released **2025-06-17**. **Shutdown date 2026-12-01**: "effective December 1, 2026, API requests to `gemini-2.5-flash` will automatically route to `gemini-3.5-flash-lite`", billed at 3.5 Flash-Lite rates. The model is "no longer available to select in Google AI Studio". Source: https://aistudio.google.com/docs/deprecations (formerly ai.google.dev/gemini-api/docs/deprecations).
- On Vertex AI the retirement date was **2026-10-20**: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions. Consistently, OpenRouter now lists only the Google AI Studio endpoint [OR].
- **Technical report:** Comanici et al., "Gemini 2.5: Pushing the Frontier with Advanced Reasoning, Multimodality, Long Context, and Next Generation Agentic Capabilities", arXiv:2507.06261 (v6, 2025-12-19). The official model-card PDF (storage.googleapis.com/model-cards/…) returned HTTP 403 today.
- **Vendor-reported scores [V]** (tech report, Table 3, Gemini 2.5 Flash):
  - Long context: LOFT hard retrieval 82.1% (≤128K) and 58.9% (1M); **MRCR-v2 8-needle 54.3% (≤128K)** and 21.0% (1M).
  - Grounding and reasoning: FACTS Grounding 85.3%; GPQA-Diamond 82.8%; HLE 11.0%; Global MMLU Lite 88.4%.
- **Independent scores [I]**, Artificial Analysis (https://artificialanalysis.ai/models/gemini-2-5-flash, embedded data), Reasoning variant:
  - **AA-LCR 65.3%**, **IFBench 50.3%**, GPQA 79.0%, HLE 12.1%, τ²-bench 31.6%, AIME25 73.3%.
  - **Progress Index 226.2**.
  - The model is marked deprecated and has no Intelligence Index v5 score.
  - Arena text leaderboard: rank 161 of 427 (https://arena.ai/leaderboard/text).
- **OpenRouter [OR]:** $0.30/$2.50, with `internal_reasoning` billed at $2.50/M. Max output 65,535. Supports `seed` and `structured_outputs`. Only the Google AI Studio endpoint is available (standard, flex and priority tiers). There is **no ZDR endpoint**.

### 2.4 "Claude Haiku 5.5" and "Luna 6"

- **Claude Haiku 5.5** exists. Anthropic released it on 2026-10-07 and calls it "the cheapest, fastest, and most capable small model we've ever released". Price is $0.10/$0.50 up to 100K-token prompts and $0.50/$2.50 above that (https://www.anthropic.com/claude-haiku-5-5). System card: https://www.anthropic.com/claude-haiku-5-5-system-card
- **"Luna 6"**: no model has exactly that name. The model meant is almost certainly **OpenAI GPT-6 Luna**, released 2026-09-22 together with GPT-6 Sol (https://openai.com/index/introducing-gpt-6-sol-and-luna/). OpenAI calls Sol and Luna "faster, more affordable models" below the flagship GPT-6 Astra. API id `gpt-6-luna`, $0.10/$0.50. OpenRouter also lists `openai/gpt-6-luna-pro` at the same price. Meta's own evaluation names "GPT-6 Luna" as its comparator, which supports this reading.
- **Sourced comparisons of Ember with these two:**
  - **Vendor [V]** (Meta, above): Ember is strictly better than Haiku 5.5 on 9 of 11 listed rows, tied on the AA index, and worse on FrontierCode 2.0-AA. Ember ≥ GPT-6 Luna on all 11 (tie on GDP.pdf-AA).
  - **Independent [I]:**
    - AA Intelligence Index v5.0.2 (Max): Ember 36.1 vs Haiku 36.5 vs Luna 27.9.
    - AA Progress Index: 325.1 vs 326.1 vs 315.9.
    - AA cost per task: $0.14 vs $0.41 vs $0.15.
    - Vals Index: 58.07 vs 57.04 vs 50.33.
    - Arena Work Index: 1,097 ± 12 vs 1,106 vs 1,103 (statistically tied).
    - MLCR-AA: 18.3% vs 35.0% vs 26.1%. Here Ember is **worse** on long medical-record reasoning.
  - **Conclusion:** "roughly at Haiku 5.5 level, above GPT-6 Luna on aggregate indices, at lower cost per task than Haiku" is supported. "Much stronger than gemini-2.5-flash" is supported on the one common independent scale, the AA Progress Index (325 vs 226). It is also supported indirectly: on AA-LCR, DeepSeek, Haiku and Luna score 83–84% vs Gemini 2.5 Flash's 65%. However, **no benchmark measures both Ember and Gemini 2.5 Flash on long-document extraction directly**.

### 2.5 Issues relevant to annotation use

1. **Determinism.**
   - OpenRouter: `seed` makes sampling deterministic "if specified", but "Determinism is not guaranteed for some models". `temperature` 0 "always gives the same response" (https://openrouter.ai/docs/api/reference/parameters).
   - Providers that do not support a parameter **ignore it** unless `require_parameters: true` is set (https://openrouter.ai/docs/guides/routing/provider-selection).
   - The Meta endpoint for Muse Ember does not list `seed`. With the repo's `require_parameters = true`, Ember requests can therefore only go to **Google Vertex**. This is acceptable (Vertex is ZDR), but it leaves a single provider with no fallback. Consider making it explicit: `provider.only = ["google-vertex"]`.
   - DeepSeek recommends temperature 1.0 and reports all results at 1.0. Temperature 0 is a deviation from the vendor's evaluated setting, which the paper should note.
   - The repo's own repeat runs are the right way to measure residual nondeterminism.
2. **Reasoning effort.**
   - Every public score above was obtained at **Max** (or Xhigh) effort. The repo uses `reasoning_effort = "low"`.
   - AA shows strong effort sensitivity in comparable models. Haiku 5.5 scores 36.5 at Max and 18.6 at Low; GPT-6 Luna 27.9 at Max and 9.7 at Low. AA does not report Ember below Xhigh.
   - The benchmark-based justification therefore does **not** transfer automatically to effort "low". A small effort ablation on the gold set is advisable.
3. **Reasoning-token billing.** "Reasoning tokens are considered output tokens and charged accordingly." When `exclude` is set, "the tokens are still billed" and they count against `max_tokens` (https://openrouter.ai/docs/guides/best-practices/reasoning-tokens). Gemini 2.5 Flash bills `internal_reasoning` at the output rate ($2.50/M).
4. **JSON-schema adherence.**
   - Support is per endpoint. If the endpoint doesn't support it, "The request will fail with an error". Strict-mode "Enforcement varies by provider" and "exact compliance is not guaranteed on every endpoint". The Response Healing plugin reduces the risk of invalid JSON but does not guarantee validity (https://openrouter.ai/docs/guides/features/structured-outputs).
   - Keep the schema validation and retry logic, and report the number of invalid or repaired responses per model.
5. **Quantisation and provider variance (DeepSeek).** See §2.2. Pin the quantisation or provider, and record `provider` per response.
6. **Model deprecation (Gemini 2.5 Flash).** All Gemini 2.5 Flash calls must finish **before 2026-12-01**. After that date the Gemini API silently serves `gemini-3.5-flash-lite` under the old id. Check the `model` field returned by OpenRouter/Google, and record the run date.
   > [Reviewer 2026-11-29]: The date and auto-routing are verified verbatim. "Silently" is the author's word: Google has announced the change, but a request to the old id will not fail. The page also says "Access to the 2.5 models is limited to users who have actively used them in the past". What OpenRouter will do with the `google/gemini-2.5-flash` slug after 2026-12-01 (keep it, re-route it, or remove it) is not stated anywhere. That is two days from today, so finish the runs first.
7. **Long-prompt pricing.** Meta's direct price list charges 3× for prompts over 200K tokens. Anthropic charges more above 100K. The OpenRouter list shows no tier for Ember. Papers in this project are below 200K tokens (the max_paper_chars of 600K is roughly 150K tokens), so this is unlikely to matter, but verify it against `usage.cost`.
8. **Data retention / training.**
   - **OpenRouter:** "OpenRouter does not store your prompts or responses" unless you opt in to logging (opt-in gives a 1% discount and allows OpenRouter to use the data) or the content is flagged as potential CSAM. It "does store metadata (e.g. number of prompt and completion tokens, latency, etc)" (https://openrouter.ai/docs/guides/privacy/data-collection).
     > [Reviewer 2026-11-29]: One exception is missing here. The same page says "Requests to Safety Retention endpoints are the exception": OpenRouter or the provider may keep prompts and responses from such requests "only to prevent abuse, and not for training". They are excluded only with the "ZDR only" privacy setting. The page does not say which endpoints these are. A clarification: there are two separate opt-ins. "Private logging" gives no discount, and OpenRouter says it does not use that data. Only the "use of inputs/outputs" opt-in gives the 1% discount and lets OpenRouter use the data.
   - **OpenRouter controls:** per-request `provider.data_collection: "deny"` and `provider.zdr: true`; the account-level opt-out from training providers (https://openrouter.ai/docs/guides/routing/provider-selection, https://openrouter.ai/docs/guides/privacy/provider-logging).
   - **Muse Ember via Meta (Meta Model API Terms, updated 2026-10-09; https://dev.meta.ai/legal/terms-of-service):**
     - Standard Services: Meta "will not use Content submitted in a request to the Standard Services to train Meta Models" (§5.1).
     - Content is retained "as needed" with no fixed period (§4.4). It may be used for safety, abuse and quality review, including human review (§4.1, §10.3).
     - "Contributor" variants (e.g., OpenRouter `meta/muse-spark-1.3-contributor`) *do* train on content (§6.1). `meta/muse-ember` is not a contributor variant.
       > [Reviewer 2026-11-29]: Confirmed and now sourced. The Meta Model API Model Designation and Geographic Use Policy (last updated 2026-11-09, https://dev.meta.ai/legal/geographic-use-policy) lists **Muse Ember as a Standard Model**. The only Contributor Models are Muse Spark 1.2/1.3 Contributor. Note also that OpenRouter lists the Meta provider's terms as `ai.developer.meta.com/legal/terms-of-service`, which redirects to the `dev.meta.ai` URL cited here.
     - Via a hosted platform such as Vertex, "Meta does not receive or process your Content" (Exhibit C §5).
   - **Muse Ember via Google Vertex:** listed by OpenRouter as a ZDR endpoint (https://openrouter.ai/api/v1/endpoints/zdr). Vertex: Google "won't train or fine-tune AI/ML models on your data without your prior permission" (https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance). That page states ZDR conditions explicitly only for Google and OpenAI models.
   - **DeepSeek V4.1 Flash:** depends on the third-party provider. Many endpoints are ZDR on OpenRouter, e.g., DeepInfra fp8, Together, Nebius fp8, Google Vertex, Parasail, Cloudflare, Wafer and Fireworks [OR]. Baidu (HQ CN) and StreamLake (HQ CN) are not in the ZDR list.
   - **Gemini 2.5 Flash via Google AI Studio:**
     - Paid Services: "Google doesn't use your prompts … or responses to improve our products". Google "logs prompts and responses for a limited period of time, solely for detecting and preventing violations of the Prohibited Use Policy" (Gemini API Additional Terms, effective 2026-03-23, https://aistudio.google.com/docs/terms).
     - Unpaid Services may be used for training and human review.
     - The OpenRouter endpoint is not ZDR. That OpenRouter's AI Studio traffic falls under "Paid Services" is inferred, not verified.

---

## 3. Ready-to-use text

### 3.1 Methods paragraph (model choice)

> We used Meta's Muse Ember (`muse-ember-1.0`, released 9 November 2026; proprietary weights) as the primary annotator, accessed through OpenRouter. Its 1,048,576-token context window and support for JSON-schema structured outputs let each full parsed paper (mean ≈22k prompt tokens in our pilot) be processed in a single request, at a list price of US$0.10 and US$0.50 per million input and output tokens (OpenRouter, 2026). On the independent Artificial Analysis Intelligence Index (v5) Muse Ember scores 36 at maximum reasoning effort, comparable to Claude Haiku 5.5 (37) and above GPT-6 Luna (28), at a lower evaluation cost per task (US$0.14 vs. US$0.41 and US$0.15). On Artificial Analysis's version-independent Progress Index it scores 325, against 226 for Gemini 2.5 Flash, the model used in our Phase 1 pilot (Artificial Analysis, 2026). As robustness checks we repeated the annotation with DeepSeek-V4.1-Flash, an MIT-licensed open-weights mixture-of-experts model with a 1M-token context (DeepSeek-AI, 2026), and with Gemini 2.5 Flash (Comanici et al., 2025) to connect Phase 2 to the pilot. Because these benchmarks were run at maximum reasoning effort and do not measure our task — Muse Ember in fact trails Claude Haiku 5.5 and GPT-6 Luna on Artificial Analysis's long-medical-record reasoning benchmark MLCR-AA — we treat them only as a prior and validate every model against our human-adjudicated gold labels.

(If the runs stay at `reasoning_effort = "low"`, add: "All annotation runs used low reasoning effort, below the settings at which these benchmarks were reported.")

> [Reviewer 2026-11-29]: I re-checked every number in this paragraph against the AA embedded data, the OpenRouter API and Meta's blog. All are correct (36.09 / 36.54 / 27.86; $0.136 / $0.411 / $0.152; Progress 325.1 vs 226.2). One wording change was made. "trails both comparators" was ambiguous, because the paragraph's robustness models are DeepSeek and Gemini, and AA has no MLCR-AA score for Gemini 2.5 Flash. It now names Haiku 5.5 and GPT-6 Luna (18.3% vs 35.0% / 26.1%); Ember also trails DeepSeek V4.1 Flash, at 23.9%. Suggestions, not errors:
> - Write the Intelligence Index with one decimal ("36.1 vs 36.5 vs 27.9"). Meta's own table rounds Haiku to 36, so the integers "36 vs 37" look inconsistent with it.
> - Say "Gemini 2.5 Flash (reasoning variant)" for the 226 figure; the non-reasoning variant scores 200.9.
> - "Lower cost per task" than GPT-6 Luna is $0.136 vs $0.152, i.e. essentially equal.
> - The Progress Index is a general-capability estimate, so keep the "only as a prior" framing.
> - State the run dates, and that Gemini runs finished before 2026-12-01.

### 3.2 Data-handling statement

> Full texts of published EMNLP papers, with title, author and affiliation metadata removed, were sent to third-party model providers through OpenRouter. OpenRouter does not store prompts or completions unless the user opts in, which we did not; it retains only request metadata such as token counts and latency (OpenRouter, 2026). Where available, requests were restricted to zero-data-retention endpoints: Muse Ember via Google Vertex, and DeepSeek-V4.1-Flash via [provider]. Gemini 2.5 Flash is served only by Google AI Studio, whose paid-service terms exclude prompts from model training but permit time-limited logging for abuse detection (Google, 2026). No unpublished or personal data beyond the public papers was transmitted.

> [Reviewer 2026-11-29]: "OpenRouter does not store prompts or completions unless the user opts in" omits two documented exceptions: content flagged as potential CSAM, and requests to "Safety Retention endpoints" (kept "only to prevent abuse, and not for training"). Suggested wording: "...unless the user opts in, which we did not (apart from content flagged for abuse review, which may be retained for that purpose only)". Also, Meta's Standard terms permit retention "as needed" for safety and abuse review (§4.4), and Muse Ember went through Vertex, so Meta did not receive the content (Exhibit C §5). The repo's Muse Ember pilot (`runs/2026-11-29_pilot_14_meta--muse-ember_rubric-v2.0.0_anon_rep1/usage.json`) shows `provider: "Google"` for all 14 calls, which confirms that routing.

Before using this statement: the "zero-data-retention" sentence is only true if the code sets `provider.zdr = true` or pins ZDR providers. Today it sets only `require_parameters`, which for Muse Ember happens to select Vertex. The licence of the papers (ACL Anthology, CC BY 4.0) was not re-checked today and should be confirmed before citing.

---

## 4. Suggested BibTeX

```bibtex
@misc{meta2026museember,
  author       = {{Meta}},
  title        = {Introducing Our Smallest, Most Efficient Model: Muse Ember},
  year         = {2026},
  month        = nov,
  howpublished = {Blog post},
  url          = {https://research.meta.ai/blog/muse-ember},
  urldate      = {2026-11-29}
}

@misc{meta2026museembereval,
  author       = {{Meta}},
  title        = {Muse Ember Evaluation Methodology},
  year         = {2026},
  month        = nov,
  url          = {https://research.meta.ai/static/muse-ember-evaluation-report},
  urldate      = {2026-11-29}
}

@misc{meta2026modelapiterms,
  author       = {{Meta}},
  title        = {Meta Model API Terms of Service},
  year         = {2026},
  note         = {Last updated 9 October 2026},
  url          = {https://dev.meta.ai/legal/terms-of-service},
  urldate      = {2026-11-29}
}

@misc{deepseek2026v41flash,
  author       = {{DeepSeek-AI}},
  title        = {{DeepSeek-V4.1-Flash}: Pushing the Limits of {KV} Cache Compression},
  year         = {2026},
  howpublished = {Model card and technical report, Hugging Face},
  url          = {https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash},
  urldate      = {2026-11-29}
}

@misc{deepseek2026v41flashnews,
  author       = {{DeepSeek-AI}},
  title        = {{DeepSeek-V4.1-Flash}: Smarter, Faster, More Efficient},
  year         = {2026},
  month        = sep,
  url          = {https://api-docs.deepseek.com/news/news260910},
  urldate      = {2026-11-29}
}

@misc{comanici2025gemini25,
  author       = {Comanici, Gheorghe and others},
  title        = {Gemini 2.5: Pushing the Frontier with Advanced Reasoning, Multimodality, Long Context, and Next Generation Agentic Capabilities},
  year         = {2025},
  eprint       = {2507.06261},
  archivePrefix= {arXiv},
  primaryClass = {cs.CL},
  url          = {https://arxiv.org/abs/2507.06261},
  urldate      = {2026-11-29}
}

@misc{google2026geminideprecations,
  author       = {{Google}},
  title        = {Gemini {API}: Model Deprecations},
  year         = {2026},
  url          = {https://aistudio.google.com/docs/deprecations},
  urldate      = {2026-11-29}
}

@misc{google2026vertexmodelversions,
  author       = {{Google Cloud}},
  title        = {Vertex {AI}: Model Versions and Lifecycle},
  year         = {2026},
  url          = {https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions},
  urldate      = {2026-11-29}
}

@misc{google2026geminiterms,
  author       = {{Google}},
  title        = {Gemini {API} Additional Terms of Service},
  year         = {2026},
  note         = {Effective 23 March 2026},
  url          = {https://aistudio.google.com/docs/terms},
  urldate      = {2026-11-29}
}

@misc{google2026vertexdatagov,
  author       = {{Google Cloud}},
  title        = {Generative {AI} on Vertex {AI}: Data Governance},
  year         = {2026},
  url          = {https://docs.cloud.google.com/vertex-ai/generative-ai/docs/data-governance},
  urldate      = {2026-11-29}
}

@misc{anthropic2026haiku55,
  author       = {{Anthropic}},
  title        = {Claude Haiku 5.5},
  year         = {2026},
  url          = {https://www.anthropic.com/claude-haiku-5-5},
  urldate      = {2026-11-29}
}

@misc{openai2026gpt6,
  author       = {{OpenAI}},
  title        = {Introducing {GPT-6} Sol and Luna},
  year         = {2026},
  url          = {https://openai.com/index/introducing-gpt-6-sol-and-luna/},
  urldate      = {2026-11-29}
}

@misc{aa2026museember,
  author       = {{Artificial Analysis}},
  title        = {Muse Ember: Intelligence, Performance and Price Analysis},
  year         = {2026},
  url          = {https://artificialanalysis.ai/models/muse-ember},
  urldate      = {2026-11-29}
}

@misc{aa2026haiku55,
  author       = {{Artificial Analysis}},
  title        = {Claude Haiku 5.5: Intelligence, Performance and Price Analysis},
  year         = {2026},
  url          = {https://artificialanalysis.ai/models/claude-haiku-5-5},
  urldate      = {2026-11-29}
}

@misc{aa2026gpt6luna,
  author       = {{Artificial Analysis}},
  title        = {{GPT-6} Luna: Intelligence, Performance and Price Analysis},
  year         = {2026},
  url          = {https://artificialanalysis.ai/models/gpt-6-luna},
  urldate      = {2026-11-29}
}

@misc{aa2026deepseekv41flash,
  author       = {{Artificial Analysis}},
  title        = {{DeepSeek} {V4.1} Flash: Intelligence, Performance and Price Analysis},
  year         = {2026},
  url          = {https://artificialanalysis.ai/models/deepseek-v4-1-flash},
  urldate      = {2026-11-29}
}

@misc{aa2026gemini25flash,
  author       = {{Artificial Analysis}},
  title        = {Gemini 2.5 Flash: Intelligence, Performance and Price Analysis},
  year         = {2026},
  url          = {https://artificialanalysis.ai/models/gemini-2-5-flash},
  urldate      = {2026-11-29}
}

@misc{aa2026progressindex,
  author       = {{Artificial Analysis}},
  title        = {Artificial Analysis Progress Index},
  year         = {2026},
  url          = {https://artificialanalysis.ai/evaluations/artificial-analysis-progress-index},
  urldate      = {2026-11-29}
}

@misc{aa2026mlcr,
  author       = {{Artificial Analysis}},
  title        = {{MLCR-AA}: Medical Long Context Reasoning Benchmark},
  year         = {2026},
  url          = {https://artificialanalysis.ai/evaluations/mlcr-aa},
  urldate      = {2026-11-29}
}

@misc{aa2026lcr,
  author       = {{Artificial Analysis}},
  title        = {{AA-LCR}: Long Context Reasoning Benchmark},
  year         = {2026},
  url          = {https://artificialanalysis.ai/evaluations/artificial-analysis-long-context-reasoning},
  urldate      = {2026-11-29}
}

@misc{vals2026index,
  author       = {{Vals AI}},
  title        = {Vals Index (v2.2)},
  year         = {2026},
  url          = {https://www.vals.ai/benchmarks/vals_index},
  urldate      = {2026-11-29}
}

@misc{arena2026workindex,
  author       = {{Arena}},
  title        = {Work Index Leaderboard: Muse Ember (Max)},
  year         = {2026},
  url          = {https://arena.ai/leaderboard/agent/work/models/muse-ember-max-uv1c},
  urldate      = {2026-11-29}
}

@misc{openrouter2026models,
  author       = {{OpenRouter}},
  title        = {Models {API} (model list and per-model endpoints)},
  year         = {2026},
  url          = {https://openrouter.ai/api/v1/models},
  urldate      = {2026-11-29}
}

@misc{openrouter2026zdr,
  author       = {{OpenRouter}},
  title        = {Zero Data Retention Endpoints {API}},
  year         = {2026},
  url          = {https://openrouter.ai/api/v1/endpoints/zdr},
  urldate      = {2026-11-29}
}

@misc{openrouter2026datacollection,
  author       = {{OpenRouter}},
  title        = {Data Collection},
  year         = {2026},
  url          = {https://openrouter.ai/docs/guides/privacy/data-collection},
  urldate      = {2026-11-29}
}

@misc{openrouter2026providerlogging,
  author       = {{OpenRouter}},
  title        = {Provider Logging},
  year         = {2026},
  url          = {https://openrouter.ai/docs/guides/privacy/provider-logging},
  urldate      = {2026-11-29}
}

@misc{openrouter2026routing,
  author       = {{OpenRouter}},
  title        = {Provider Selection},
  year         = {2026},
  url          = {https://openrouter.ai/docs/guides/routing/provider-selection},
  urldate      = {2026-11-29}
}

@misc{openrouter2026structured,
  author       = {{OpenRouter}},
  title        = {Structured Outputs},
  year         = {2026},
  url          = {https://openrouter.ai/docs/guides/features/structured-outputs},
  urldate      = {2026-11-29}
}

@misc{openrouter2026reasoning,
  author       = {{OpenRouter}},
  title        = {Reasoning Tokens},
  year         = {2026},
  url          = {https://openrouter.ai/docs/guides/best-practices/reasoning-tokens},
  urldate      = {2026-11-29}
}

@misc{openrouter2026parameters,
  author       = {{OpenRouter}},
  title        = {{API} Parameters},
  year         = {2026},
  url          = {https://openrouter.ai/docs/api/reference/parameters},
  urldate      = {2026-11-29}
}
```

---

## 5. What could not be verified

- **Muse Ember internals:** no official model card, parameter count, training-data description or technical report was found. Meta's "evaluation report" covers methodology only. Closed weights are inferred from AA's "proprietary" label and OpenRouter's missing HF id; Meta's blog says nothing about weights.
- **Muse Ember on long-context or extraction benchmarks:** there is no MRCR, RULER, LongBench, AA-LCR, Fiction.LiveBench, IFBench or JSON-schema benchmark score from any source. The only long-document numbers are MLCR-AA (18.3%, below the comparators) and GDP.pdf-AA (22.8%, tied best).
- **Direct Ember vs Gemini 2.5 Flash comparison:** no shared benchmark exists except AA's Progress Index, which is a general-capability IRT estimate and not task-specific. "Much stronger than gemini-2.5-flash" can be stated only in those terms.
- **"Luna 6":** no model has that exact name. It is assumed to be OpenAI GPT-6 Luna. Confirm with the project lead.
- **Benchmarks at our settings:** no published numbers exist for any of the three models at low reasoning effort with temperature 0.
- **Determinism of Muse Ember via Vertex with `seed`:** advertised but not guaranteed. Not tested.
- **Specific retention periods:** Meta ("as needed"), Google AI Studio paid tier ("limited period") and OpenRouter metadata retention publish no fixed duration. Whether OpenRouter's AI Studio traffic is classed as Google "Paid Services" is not stated anywhere I found.
- **Per-provider retention/training terms for each DeepSeek endpoint** were not read individually. Only OpenRouter's ZDR list was checked.
- **OpenRouter rankings (usage share)** were not consulted.
- **Gemini 2.5 Flash model-card PDF** returned HTTP 403. Its numbers come from the arXiv tech report instead.
- **Muse Ember >200K-token pricing on OpenRouter:** Meta's direct API is tiered. Whether OpenRouter passes the tier through is not visible in the model list.
- **ACL Anthology licence of EMNLP papers (CC BY 4.0):** not re-checked today.

---

## Review

Independent review on 2026-11-29. Every cited source was re-fetched today: OpenRouter `/api/v1/models`, `/models/{id}/endpoints` for all four slugs and `/endpoints/zdr`; AA model pages (embedded JSON) and the AA eval pages; the Meta blog and the evaluation PDF; the Meta Model API terms and geographic-use policy; the DeepSeek HF card and news post; the HF API; the vLLM recipe; the Gemini deprecations page and terms; the Vertex model-versions and data-governance pages; arXiv 2507.06261; Vals; Arena; the Anthropic and OpenAI launch pages; and the OpenRouter docs. Repo numbers were recomputed from `runs/.../usage.json`.

**Claims verified (correct as written)**
- Pilot tokens: mean 22,109 in, 945 answer and 3,023 thinking, max 39,393, n = 14. The cost-per-paper estimates are $0.0042, $0.0034 and $0.0166.
- AA Intelligence Index v5.0.2:
  - Ember 36.09 (Max) and 34.17 (Xhigh), #2 of 43.
  - Haiku 5.5 Max 36.54 (Low 18.62). GPT-6 Luna Max 27.86 (Low 9.67). DeepSeek 1017 Max 32.40.
  - The DeepSeek Sep checkpoint and Gemini 2.5 Flash have no score and are deprecated.
- AA Progress Index v1: Ember 325.1, Haiku 326.1, Luna 315.9, DeepSeek Sep 318.2, DeepSeek 1017 321.2, Gemini 2.5 Flash (Reasoning) 226.2. AA describes it as IRT-based and keeping the same scale over time.
- AA cost per index task: $0.136, $0.411, $0.152 and $0.602 (DeepSeek 1017). Ember takes 4.1 min per task and outputs 343 tok/s.
- MLCR-AA: Ember 18.3%, Haiku 35.0%, Luna 26.1%, DeepSeek Sep 23.9%, DeepSeek 1017 26.7%. The method is as described: 25K–64K tokens, 60 questions × 3 runs, a panel of 3 LLM judges.
- AA-LCR: DeepSeek Sep 84.0%, DeepSeek 1017 82.7%, Haiku 82.7%, Luna 83.3%, Gemini 65.3%. Ember has no score.
- Gemini 2.5 Flash on AA: IFBench 50.3, GPQA 79.0, HLE 12.1, τ² 31.6, AIME25 73.3.
- AA-Omniscience: Ember index 7.4, accuracy 21.1%, hallucination rate 17.4%. Haiku 34.2%, Luna 79.3%, DeepSeek 1017 64.1%. The definition is quoted correctly.
- GDP.pdf: 22.8% (Ember), 12.8% (DeepSeek Sep), 17.2% (DeepSeek 1017). HLE-Diamond 25.1% and TB 4.0 40.9% (Ember).
- Meta blog:
  - Title, date 2026-11-09, `muse-ember-1.0`, 1M context, 512K max output.
  - Prices $0.10 / $0.004 / $0.50, and $0.30 / $0.012 / $1.50 above 200K.
  - All 11 table rows (AA index 36/36/28), and the quoted use cases.
  - No statement on weights.
- Meta evaluation PDF: 4 pages, November 2026. Ember ran at max effort via the Meta Model API against Haiku 5.5 and Luna at max. The "best-effort" quote is accurate. TB 4.0 harnesses: mini-swe-agent (AA) for Ember, Claude Code (self-reported) for Haiku, Codex for Luna. The GDP.pdf protocol is as described.
- OpenRouter Muse Ember:
  - Context 1,048,576, $0.10/$0.50, `hugging_face_id` null, modalities, `is_moderated` true, created 2026-11-09, no >200K tier.
  - Endpoints: Vertex (max output 524,288; `seed` yes) and Meta (max output 943,718; no `seed`). Both support structured outputs. Only Vertex is ZDR.
  - The repo's Ember pilot was in fact served by "Google" for all 14 calls.
- OpenRouter DeepSeek V4.1 Flash:
  - Cheapest endpoint is Wafer mxfp4 at $0.051/$0.567. Maximum is $0.45/$1.80.
  - The lists of endpoints without `seed` or without structured outputs, and the resulting `require_parameters` exclusions, are correct.
  - The ZDR examples are correct. Baidu and StreamLake (CN) are not ZDR. Novita, Alibaba and SiliconFlow are not ZDR either.
- OpenRouter Gemini 2.5 Flash: $0.30/$2.50, `internal_reasoning` $2.50, max output 65,535, AI Studio standard/flex/priority only, no ZDR endpoint.
- DeepSeek:
  - Release 2026-09-10, API name `deepseek-flash`, and the "ahead of V4-Pro" vendor claim.
  - HF card: 552B backbone, 20+20 encoder–decoder, 8B/16B active, 384 routed experts, 45T tokens with 1M context at 34T, effort 1–100, temperature 1.0 / top_p 0.95, MIT licence.
  - Vendor scores, and the absence of IF/JSON benchmarks. Tech report title.
  - The 1017 checkpoint is a weights-only update (vLLM recipe). HF ids and dates are as stated.
- **Gemini 2.5 Flash shutdown:** verified verbatim. "Effective December 1, 2026, all API requests to `gemini-2.5-flash` will automatically route to `gemini-3.5-flash-lite`", billed at 3.5 Flash-Lite rates, and no longer selectable in AI Studio. The old ai.google.dev URL 301-redirects to aistudio.google.com/docs/deprecations. GA was 2025-06-17. Vertex retirement was 2026-10-20.
- Gemini 2.5 tech report: arXiv v6 of 2025-12-19, cs.CL. Table 3 values are correct (LOFT 82.1/58.9, MRCR-v2 54.3/21.0, FACTS 85.3, GPQA 82.8, HLE 11.0, Global MMLU Lite 88.4). It states sparse MoE.
- Haiku 5.5: 2026-10-07, the quoted description, $0.10/$0.50 up to 100K and $0.50/$2.50 above.
- GPT-6 Luna: launched together with Sol and described as "faster, more affordable" below Astra. API id `gpt-6-luna`, $0.10/$0.50. AA and OpenRouter both give the release as 2026-09-22. OpenRouter also lists `openai/gpt-6-luna-pro`.
- Vals Index v2.2 (updated 11/25/2026): 58.07 (#19, $0.15), 57.04 (#22, $3.17), 50.33 (#34, $0.45), DeepSeek 1017 59.66 (#16, $0.66). Vals model page: Legal 75.69% (5/44), Finance 60.91%, Tax 38.23%.
- Arena Work Index: Ember 1,097 ± 12 (#38/69). Ember is absent from the text leaderboard (427 models). Gemini 2.5 Flash is #161 there.
- Data terms:
  - OpenRouter data-collection quotes are accurate. The `require_parameters` and `data_collection`/`zdr` behaviour, seed and temperature quotes, structured-outputs quotes and reasoning-token billing quotes are accurate.
  - Meta terms (updated 2026-10-09): §5.1 no training on Standard, §4.4 "as needed", §4.1/§10.3 safety and human review, §6.1 Contributor training, Exhibit C §5. Muse Ember is a Standard Model per the geographic-use policy.
  - Vertex "won't use your data to train or fine-tune" is verified, and the page spells out ZDR conditions only for Google and OpenAI models.
  - Gemini API Additional Terms (effective 2026-03-23): the paid/unpaid wording is accurate.
- **"Luna 6" = OpenAI GPT-6 Luna:** this is the most plausible reading. No model named "Luna 6" exists, and Meta's own evaluation uses GPT-6 Luna as the comparator. An older `gpt-5.6-luna` also exists ($0.20/$1.20, July 2026), so the project lead should still confirm.
- BibTeX: all 30 entries are `@misc` with `year`, `url` and `urldate`, braces are balanced and keys are unique. Note that `urldate` is honoured only by biblatex or `urldate`-aware styles; plain natbib styles ignore it, so add `note = {Accessed 2026-11-29}` if needed.

**Claims corrected (old → new, source)**
- DeepSeek V4.1 Flash OpenRouter endpoints: "34" → **38 endpoints from 29 providers**. Source: `/api/v1/models/deepseek/deepseek-v4.1-flash/endpoints`.
- DeepSeek context: "1,048,576 (most; Featherless 262,144)". Several others are 1,000,000–1,040,000. Source: same endpoint API.
- AA-LCR "marked deprecated" → **labelled "Legacy"** by AA, with no date. "Eval deprecated before release" is unverified. Source: AA-LCR eval page.
- Arena Work Index "DeepSeek V4.1 Flash (Max) 1,109 (#32)" → that entry is **DeepSeek-V4.1-Flash-20261017** (the 1017 checkpoint). Source: Arena Ember page.
- DeepSeek 1017 OpenRouter price "$0.15/$0.60" → **$0.15/$0.60 base, $0.30/$1.20 in weekday peak UTC windows**. Source: `pricing.overrides` in `/api/v1/models`.
- "Price-weighted default routing will most likely pick a 4-bit endpoint" → OpenRouter's routing is **cost-of-good-response plus throughput, latency and reliability**, so 4-bit is possible, not most likely. Also, `quantizations=["fp8","bf16"]` excludes `unknown`-quantization endpoints. Source: OpenRouter provider-selection docs.
- OpenRouter retention: "does not store … unless opt-in or CSAM" → there is also a **Safety Retention endpoints** exception. The data-handling statement (§3.2) is flagged accordingly. Source: OpenRouter data-collection docs.
- Methods paragraph: "trails both comparators" → "trails Claude Haiku 5.5 and GPT-6 Luna". This was an ambiguity fix; AA has no MLCR-AA score for Gemini 2.5 Flash.

**Claims unverifiable**
- What is inside the Muse Ember model: parameters, training data, and an explicit weights statement from Meta. "Closed" rests on AA's "proprietary" label and the null HF id.
- Whether OpenRouter's AI Studio traffic counts as Google "Paid Services".
- Which OpenRouter endpoints are "Safety Retention" endpoints, and whether `provider.zdr: true` alone excludes them.
- What OpenRouter will do with `google/gemini-2.5-flash` after 2026-12-01.
- Whether `seed` on Vertex gives deterministic output for Muse Ember.
- Per-provider retention terms for each DeepSeek endpoint beyond OpenRouter's ZDR flag.
- Benchmarks at the repo's settings (effort low, temperature 0).
- ACL Anthology CC BY 4.0. This was not re-checked here either.

**Smaller suggestions**
- Use one-decimal AA scores in the Methods paragraph.
- Say "reasoning variant" for Gemini's 226.
- Add BibTeX entries for the AA DeepSeek-1017 page, the Vals Muse Ember page, the Meta geographic-use policy and the Arena text leaderboard, which are cited in §2 but have no entry.

**Verdict: use with changes.** The numbers behind the model choice are accurate and well sourced. Apply the corrections above, in particular the DeepSeek endpoint count, the Arena checkpoint label, the AA-LCR "Legacy" wording and the Safety Retention caveat in the data-handling statement. Finish all Gemini 2.5 Flash runs before 2026-12-01.
