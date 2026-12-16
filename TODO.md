# TODO

Stan na 29.11.2026. Faza 2 jest zrobiona i wypchnięta na branch `phase2/report`. Raport: [docs/phase2/phase2-report.pdf](docs/phase2/phase2-report.pdf). Decyzje i szczegóły techniczne: [docs/phase2/notes/](docs/phase2/notes/).

Terminy: **2.12** raport z fazy 2 · **16.12** anotacja dev_70 · **5.01** anotacja test_140 · **13.01** faza 3 (raport, prezentacja, wideo).

## Anotacja dev_70 (do 16.12)

- [x] Każda osoba anotuje 35 prac. Arkusze są w `data/annotations/dev_70/by_annotator/`, pary P1–P6 opisuje `assignment_summary.json`. Wypełniać też kolumnę `minutes_spent`.
- [x] Anotacja musi być ślepa: nie oglądać żadnych wyników LLM ani reguł dla tych prac. Ewaluatora na dev uruchamiamy dopiero po zakończeniu anotacji.
- [x] Adjudykacja do 19.12, zawsze przez trzecią osobę spoza pary:
  - P1, P3, P5 → Chodań
  - P2, P6 → Borycki
  - P4 → Guzik

  Iwaniuk nie adjudykuje, bo uruchamia ewaluator i widzi jego predykcje.

- [x] Doprecyzowanie rubricu v2.1 przed startem: częściowe ujawnienie licencji w I5 i formularz sprawdzania, czy cytat uzasadnia etykietę (Chodań, W1; formularz w `docs/phase3/quote_audit_template.csv`).

## Walidacja i zamrożenie ewaluatora (17–23.12)

- [x] Uruchomić zamrożony protokół na dev_70: muse-ember-1.1:free, wejście zanonimizowane, effort medium, rubric bez przykładów, 3 powtórzenia + głosowanie większościowe. Do tego DeepSeek (`deepseek-v4.1-flash-1214`) jako kontrola odporności. Komendy (Makefile ma split `pilot_14` wpisany na sztywno, więc uruchamiać bezpośrednio albo dodać target `dev-llm`):
      `uv run python scripts/05_run_llm.py --split dev_70 --model meta/muse-ember-1.1:free --repeats 3 --rubric-examples none`
      `uv run python scripts/05_run_llm.py --split dev_70 --model deepseek/deepseek-v4.1-flash-1214 --rubric-examples none`
- [x] Policzyć na dev: macro-F1 per item z CI, błędy per okres, stabilność, audyt cytatów (`scripts/07_validate.py`, `10_stability.py`).
- [x] Item z macro-F1 < 0,80 na dev szacować tylko z etykiet ludzkich. Ta reguła jest zapisana w raporcie. (`I2_specific_limitation` = 0.7448; w `all_labels` także I1/I4/I6 przez rzadkie `uncertain`).
- [x] Zamrozić ewaluator do 23.12: tag w gicie (`evaluator-v2.0.0-frozen`), zapisane hashe SHA-256: `config/llm.toml` (`82d405eb`), `config/prompts/llm_eval_v2.txt` (`35c44943`), `config/rubric/rubric_v2.0.0.json` (`820d28c6`), `config/rubric/rubric_v2.0.0_noexamples.json` (`5a898276`).
- [x] Usunąć sprzeczność dotyczącą limitu znaków: rubric v2 podaje 120k, a obowiązuje `config/llm.toml` z 600k.

## Próbka auto_1400 (seria automatyczna, W2–W4)

- [x] Pobrać i sparsować 1 050 nowych prac (Borycki, W2): `02_draw_sample.py --split auto_1400 --download-only`, potem `03_parse.py`. (`1 400/1 400` PDF-ów, `1 388` `ok` w `results/parse/auto_1400_parse_diagnostics.csv`).
- [x] Uruchomić zamrożony ewaluator na auto_1400 (Iwaniuk, W4), koszt ok. $3,7. Łączny limit na LLM to $5–10. Nie robimy runu na całym korpusie ani batchowania kilku prac w jednym requeście. (`8 400` ocen / `1 400` prac w `runs/2026-12-15_auto_1400_meta--muse-ember-1.1-free_rubric-v2.0.0_noexamples_anon_effort-medium_rep1`, koszt `$0.854685`).

## Test_140 (24.12–6.01)

- [x] Anotacja do 5.01, po 70 prac na osobę. Do 2.01 każdy robi połowę. Jeśli 2.01 jest opóźnienie, anotujemy losowe 15 z 20 prac na rok. (`1 680` wierszy w `data/annotations/test_140/annotation_sheet.csv`).
- [x] Adjudykacja do 6.01. (`121 / 121` rozbieżności rozstrzygniętych w `data/annotations/test_140/adjudication.csv`).
- [x] Ewaluacja zamrożonym ewaluatorem na teście 8.01. Wcześniej nie uruchamiać żadnego ewaluatora na test_140. (`meta/muse-ember-1.1` × 3 + majority vote: `raw agr. = 0.8988`, `κ = 0.8524`, `Fleiss κ = 0.9861`; wyniki w `results/test_140/`).

## Faza 3 (do 13.01)

- [ ] RQ1: odsetek zgodności per item × rok z ważonych etykiet testowych, z 95% CI.
- [ ] RQ2: różnice przed i po dla 4 przejść polityk (I1/I2 2021→2022, I3/I5 2023→2024) z korektą Holma.
- [ ] RQ3: porównanie lat 2020–22 z 2023–26, tylko opisowo.
- [ ] Analiza błędów: co najmniej 20 błędnie sklasyfikowanych przykładów pogrupowanych w typy (kryterium 3.7). Właściciele: Guzik i Borycki.
- [ ] Uncertainty: co najmniej 3 runy ze spreadem (kryterium 3.6). Są już 3 powtórzenia, ale pamiętać, że runy z cache'u promptu nie są w pełni niezależne.
- [ ] Rebuttal do pytań z Q&A #13 i do recenzji fazy 2 (kryterium 3.4).
- [ ] Notatnik demonstracyjny, który działa w mniej niż 10 minut (P3), quiz (P2) i slajdy (P1).
- [ ] Aktualizacja literatury o prace opublikowane w trakcie projektu (kryterium 3.9).
- [ ] Data statement zaktualizowany do tego, czego faktycznie użyliśmy (3.11). Uzasadnienie wyboru metryki (3.12). W raporcie końcowym opisać `pilot_14` wprost jako _LLM-seeded, human-verified calibration set_ (bez raportowania ludzkiego Cohen's κ z pilota; niezależne κ raportować wyłącznie z `dev_70` i `test_140`).

## Znane ograniczenia i ryzyka

- Pilot_14 to nieślepy zbiór kalibracyjny wstępnie wypełniony wyjściem `gemini-2.5-flash` i ręcznie zweryfikowany (szczegóły w `data/annotations/pilot_14/README.md`), więc jego wyniki nie są miarą ani niezależnego IAA, ani trafności ewaluatora. Czysta, ślepa podwójna anotacja i walidacja będzie dopiero na `dev_70` i `test_140`.
- Muse-ember ma jeden kwalifikujący się endpoint (Google Vertex, ZDR). Jeśli będzie niedostępny przez 48 h, główny staje się DeepSeek.
- Arkusze pokazują rok publikacji, czego nie da się uniknąć. Losowa kolejność usuwa tylko dryf związany z kolejnością prac.

Archiwum: TODO do PoC (etapy 1–8, wszystkie zrobione) jest w historii gita (commit `73d5499`) oraz w [docs/phase2/notes/engineering_report.md](docs/phase2/notes/engineering_report.md).
