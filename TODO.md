# TODO — do pełnego PoC

Stan (15.11): źródła polityk zebrane (`data/policy_sources/`), inwentarz wymogów zrobiony przez LLM i poprawiony po self-audycie (`config/policy_register/inventory.csv`, 362 wiersze, wszystkie `pending`). Proces: [docs/methodology/rubric-development.md](docs/methodology/rubric-development.md). Decyzje do podjęcia: [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md).

Terminy: 18.11 nagranie na półmetek (SOTA + PoC) i termin pilotażowej anotacji; 2.12 raport z fazy 2 i zamrożenie rubricu.

## 1. Inwentarz wymogów (etap 2)
- [x] Weryfikacja przez ludzi: w `inventory.csv` wpisać `verified_by` i `verification` (`verified` albo `disputed` + powód w `notes`). Minimum to wiersze przełomów:
  - Limitations 2021–2022;
  - etyka 2020;
  - status checklisty ARR 2022–2024;
  - AI 2023–2026;
  - `COMPUTE_*` 2020–2024;
  - `ARTIFACT_LICENSE`.
- [x] (Opcjonalnie) niezależna kontrola innym modelem, np. Gemini: [prompt](docs/methodology/inventory-verification-prompt.md).
- [x] Po każdej zmianie: `uv run python scripts/00_validate_inventory.py` (0 błędów).

## 2. Wybór itemów (etap 3)
- [x] `config/rubric/item_selection.md`: wszystkie 34 wymogi z oceną według 6 kryteriów i decyzją. Punkt wyjścia: I1–I6, I3 jako „ryzyka i etyka”, I4 jako „czas + sprzęt” oraz link do kodu jako wskaźnik automatyczny (zob. OPEN_QUESTIONS).

## 3. Rubric v2 (etap 4)
- [x] `config/rubric/rubric_v2.0.0.json` (v1 zostaje): definicja, reguła stosowalności, drzewo decyzyjne, dozwolone miejsca w pracy, statusy dowodu z `uncertain` i co najmniej 3 przykłady pozytywne oraz 3 negatywne z prac pilota.
- [x] Wpis w `config/rubric/CHANGELOG.md`.

## 4. Status item × rok (etap 5)
- [x] `config/policy_register/requirements.csv` wyliczony z `inventory_by_year.csv`.
- [x] `src/emnlp_audit/evaluators/compliance.py`: liczyć `policy_applies` z `requirements.csv` zamiast z `policy_mandate_years`, uwzględniając ścieżkę zgłoszenia w 2022–23.

## 5. Pilot i ewaluatory
- [x] Anotacja pilota (14 prac, rubric v1) do 18.11, potem `scripts/07_validate.py` (kappa).
- [x] Rozstrzyganie rozbieżności między anotatorami: teraz etykieta referencyjna to po prostu anotator A (TODO w `analysis/validation.py`).
- [x] Prompt LLM v2 (`config/prompts/`) i reguły baseline'u dla nowych itemów, potem nowe runy w `runs/`.
- [x] Arkusze anotacji osobno dla każdego anotatora.
- [x] Losowanie próbek dev (70) i test (140) z proporcjonalnym podziałem na tracki (`corpus/sampling.py`, TODO).

## 6. Znane problemy w kodzie
- [x] Weryfikacja cytatów LLM sprawdza tylko początek cytatu (`evaluators/llm.py`).
- [x] Obcinanie tekstu do 120 tys. znaków: logować i oznaczać `Uncertain`.
- [x] Parser: proposal mówi Docling, a kod używa PyMuPDF. Ujednolicić kod albo proposal.

## 7. Raport z fazy 2 (2.12)
- [ ] Deklaracja LLM: zebranie źródeł, szkic inwentarza i self-audyt (Claude), refactor kodu i inżynieria fazy 2 (Claude), ewaluatory (pilot v1: Gemini 2.5 Flash przez Gemini API; faza 2: meta/muse-ember i deepseek/deepseek-v4.1-flash przez OpenRouter).
- [ ] Tabela wkładu z godzinami.
- [ ] Tabela 2 w proposalu: zaktualizować, jeśli zmienią się itemy.

## 8. Inżynieria fazy 2 (29.11) — szczegóły: [docs/phase2/notes/engineering_report.md](docs/phase2/notes/engineering_report.md)
- [x] Gemini API usunięte; klient OpenRouter (`evaluators/openrouter.py`), ustawienia w `config/llm.toml` (model, temperatura 0, seed, reasoning effort per model, routing ZDR / data_collection=deny, JSON schema), klucz w `.env` (`.env.example`).
- [x] Anonimizacja wejścia LLM (tytuł, autorzy, afiliacje, id, stopka) domyślnie włączona; `--no-anonymize` do ablacji pamięci.
- [x] Powtórzenia (`--repeats N`) + analiza stabilności (`scripts/10_stability.py`: flip rate, Fleiss kappa, głosowanie większościowe).
- [x] Walidacja: bootstrap CI (warstwy rok×track), błędy per rok/okres, kierunek rozbieżności, kontrola cytatów, macierze pomyłek; nazwy metryk neutralne (`evaluator_vs_reference_*`).
- [x] Diagnostyka parsowania + `parse_flag`; podejrzane parsowania -> `uncertain` (reguły i LLM).
- [x] Próbki dev_70 (seed 43), test_140 (seed 44), eda_350 (seed 45) zamrożone, rozłączne; raport wycieków `results/leakage/`.
- [x] Arkusze anotacji dev_70 (termin 16.12) i test_140 (termin roboczy 13.01, do potwierdzenia): 6 par, równe obciążenie, pary skrzyżowane z trackami i latami (OPEN_QUESTIONS pkt 5).
- [x] EDA (`scripts/09_eda.py` -> `results/eda/`), pomiar czasu i pamięci (`results/runtime/`), `scripts/run_pipeline.py` + `Makefile`, README.
- [ ] Runy LLM (eksperymentator): pilot ×3 muse-ember, deepseek, ablacja bez anonimizacji, eda_350. (Gemini usunięte z fazy 2; run pilota v1 z 15.11 zostaje w archiwum.)
- [ ] Anotacja dev_70 do 16.12; potem walidacja na dev i zamrożenie ewaluatora przed testem.
