# TODO

Stan na 29.11.2026. Faza 2 jest zrobiona i wypchnięta na branch `phase2/report`. Raport: [docs/phase2/phase2-report.pdf](docs/phase2/phase2-report.pdf). Decyzje i szczegóły techniczne: [docs/phase2/notes/](docs/phase2/notes/).

Terminy: **2.12** raport z fazy 2 · **16.12** anotacja dev_70 · **5.01** anotacja test_140 · **13.01** faza 3 (raport, prezentacja, wideo).

## Faza 2: przed wysłaniem (do 2.12)

- [ ] Otworzyć PR `phase2/report` → `main` (link: https://github.com/iwaniukmichal/nlp-papers-guidelines-following/pull/new/phase2/report) i zmergować. Od tego zależą kryteria 2.1, 2.6 i 2.8: osoba z zewnątrz musi odtworzyć wynik z GitHuba.
- [ ] Po merge'u sprawdzić na czystym klonie z `main`: `uv sync && uv run pytest -q && make reproduce-pilot-rules`. Oczekiwany wynik: 75 testów i `MATCH`.
- [ ] Commit od M. Guzika, np. jego część anotacji dev_70. Teraz nie ma żadnego commita, więc tabela wkładu słabo zgadza się z historią repo (kryterium 2.8).
- [ ] Przejrzeć raport w zespole. Szczególnie sprawdzić tabelę wkładu (22/25/26/14 h), plan tygodniowy (Tabela `tab:plan`) i rebuttal (Appendix A).
- [ ] Folder do oddania `iwaniuk_borycki_chodan_guzik/`. Skopiować z `docs/phase2/`:
  - `phase2-report.tex` i `phase2-report.pdf`
  - `rebuttal.tex` i `appendix_*.tex`
  - `phase2-report.bib` i `phase2-extra.bib`
  - `acl2015.sty` i `acl.bst`
  - katalogi `figures/` i `tables/`

  Nie kopiować `notes/`, `_sota_test.*`, `sota_prose.tex` ani `sota_table.tex` (w dwóch ostatnich zostały stare `\PHtodo`).

## Anotacja dev_70 (do 16.12)

- [ ] Każda osoba anotuje 35 prac. Arkusze są w `data/annotations/dev_70/by_annotator/`, pary P1–P6 opisuje `assignment_summary.json`. Wypełniać też kolumnę `minutes_spent`.
- [ ] Anotacja musi być ślepa: nie oglądać żadnych wyników LLM ani reguł dla tych prac. Ewaluatora na dev uruchamiamy dopiero po zakończeniu anotacji.
- [ ] Adjudykacja do 19.12, zawsze przez trzecią osobę spoza pary:
  - P1, P3, P5 → Chodań
  - P2, P6 → Borycki
  - P4 → Guzik

  Iwaniuk nie adjudykuje, bo uruchamia ewaluator i widzi jego predykcje.

- [ ] Doprecyzowanie rubricu v2.1 przed startem: częściowe ujawnienie licencji w I5 i formularz sprawdzania, czy cytat uzasadnia etykietę (Chodań, W1).

## Walidacja i zamrożenie ewaluatora (17–23.12)

- [ ] Uruchomić zamrożony protokół na dev_70: muse-ember, wejście zanonimizowane, effort medium, rubric bez przykładów, 3 powtórzenia + głosowanie większościowe. Do tego DeepSeek jako kontrola odporności. Komendy (Makefile ma split `pilot_14` wpisany na sztywno, więc uruchamiać bezpośrednio albo dodać target `dev-llm`):
      `uv run python scripts/05_run_llm.py --split dev_70 --model meta/muse-ember --repeats 3 --rubric-examples none`
      `uv run python scripts/05_run_llm.py --split dev_70 --model deepseek/deepseek-v4.1-flash --rubric-examples none`
- [ ] Policzyć na dev: macro-F1 per item z CI, błędy per okres, stabilność, audyt cytatów (`scripts/07_validate.py`, `10_stability.py`).
- [ ] Item z macro-F1 < 0,80 na dev szacować tylko z etykiet ludzkich. Ta reguła jest zapisana w raporcie.
- [ ] Zamrozić ewaluator do 23.12: tag w gicie, zapisane hashe promptu i rubricu.
- [ ] Usunąć sprzeczność dotyczącą limitu znaków: rubric v2 podaje 120k, a obowiązuje `config/llm.toml` z 600k.

## Próbka auto_1400 (seria automatyczna, W2–W4)

- [ ] Pobrać i sparsować 1 050 nowych prac (Borycki, W2): `02_draw_sample.py --split auto_1400 --download-only`, potem `03_parse.py`.
- [ ] Uruchomić zamrożony ewaluator na auto_1400 (Iwaniuk, W4), koszt ok. $3,7. Łączny limit na LLM to $5–10. Nie robimy runu na całym korpusie ani batchowania kilku prac w jednym requeście.

## Test_140 (24.12–6.01)

- [ ] Anotacja do 5.01, po 70 prac na osobę. Do 2.01 każdy robi połowę. Jeśli 2.01 jest opóźnienie, anotujemy losowe 15 z 20 prac na rok.
- [ ] Adjudykacja do 6.01.
- [ ] Ewaluacja zamrożonym ewaluatorem na teście 8.01. Wcześniej nie uruchamiać żadnego ewaluatora na test_140.

## Faza 3 (do 13.01)

- [ ] RQ1: odsetek zgodności per item × rok z ważonych etykiet testowych, z 95% CI.
- [ ] RQ2: różnice przed i po dla 4 przejść polityk (I1/I2 2021→2022, I3/I5 2023→2024) z korektą Holma.
- [ ] RQ3: porównanie lat 2020–22 z 2023–26, tylko opisowo.
- [ ] Analiza błędów: co najmniej 20 błędnie sklasyfikowanych przykładów pogrupowanych w typy (kryterium 3.7). Właściciele: Guzik i Borycki.
- [ ] Uncertainty: co najmniej 3 runy ze spreadem (kryterium 3.6). Są już 3 powtórzenia, ale pamiętać, że runy z cache'u promptu nie są w pełni niezależne.
- [ ] Rebuttal do pytań z Q&A #13 i do recenzji fazy 2 (kryterium 3.4).
- [ ] Notatnik demonstracyjny, który działa w mniej niż 10 minut (P3), quiz (P2) i slajdy (P1).
- [ ] Aktualizacja literatury o prace opublikowane w trakcie projektu (kryterium 3.9).
- [ ] Data statement zaktualizowany do tego, czego faktycznie użyliśmy (3.11). Uzasadnienie wyboru metryki (3.12).

## Znane ograniczenia i ryzyka

- Pilot_14 to nieślepy zbiór rozwojowy, więc jego wyniki nie są miarą trafności ewaluatora. Czysta walidacja będzie dopiero na dev_70 i test_140.
- Muse-ember ma jeden kwalifikujący się endpoint (Google Vertex, ZDR). Jeśli będzie niedostępny przez 48 h, główny staje się DeepSeek.
- Arkusze pokazują rok publikacji, czego nie da się uniknąć. Losowa kolejność usuwa tylko dryf związany z kolejnością prac.

Archiwum: TODO do PoC (etapy 1–8, wszystkie zrobione) jest w historii gita (commit `73d5499`) oraz w [docs/phase2/notes/engineering_report.md](docs/phase2/notes/engineering_report.md).
