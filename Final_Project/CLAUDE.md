# CLAUDE.md – Final Project: Targeting Cash Transfers

Kontext und Regeln für Claude. Der laufende Stand steht in `Protocol.md`.

## Projekt auf einen Blick

| | |
|---|---|
| Kurs | Machine Learning in Economics, UZH, HS 2026 (Damian Kozbur, TA Paul Stephan) |
| Abgabe | **21.12.2026, 23:59** – per Mail an paul.stephan@econ.uzh.ch, ausgeführtes Notebook im Anhang |
| Deliverable | `02_code/Final_Project.ipynb` – der TA führt es neu aus und vergleicht mit der Results Summary |
| Paper | Hanna & Olken (2018), *Universal Basic Incomes versus Targeted Transfers*, JEP 32(4): 201–226 |
| Gruppe | Namen + Matrikelnummern oben im Notebook **und** in der Mail (siehe `Protocol.md`) |

**Frage:** Ein Staat hat ein fixes Budget für Cash Transfers – kleiner Betrag für alle (UBI) oder grösserer Betrag nur für Haushalte, die er für arm hält? ML kommt zweimal vor: bei der Vorhersage, wer arm ist, und beim Lernen einer Allokationsregel.

## Ordnerstruktur

```
Final_Project/
├── CLAUDE.md                          Kontext & Regeln (dieses File)
├── Protocol.md                        Status, Entscheidungen, Zahlen, Sitzungslog
├── requirements.txt                   gepinnte Pakete
├── venv/                              Projekt-Umgebung (nicht versioniert)
├── 00_docs/                           nur lesen
│   ├── Instructions.pdf
│   ├── Project paper.pdf              Hanna & Olken (2018)
│   └── Final_Project_original.ipynb   unveränderte Vorlage von OLAT
├── 01_data/peru_data.csv              Rohdaten, nie überschreiben
├── 02_code/Final_Project.ipynb        Arbeits-Notebook
└── 03_submission/                     finales Notebook nach Restart & Run All
```

**Datenpfad:** Die Datenzelle sucht `peru_data.csv` zuerst im Notebook-Ordner (so beim TA und in Colab), dann in `../01_data/`. Das ist die einzige Änderung am vorgegebenen Code.

## Das Notebook

Jeder Teil: vorgegebener Code → Fragen zum Output → **Task** mit eigenem Code in der leeren Zelle darunter. Basis: Notes 1, 3, 5 und 6 (Folien 38–48).

| Teil | Fragen | Task | Vorgaben für den Task |
|---|---|---|---|
| Intro | Reflexion zum Paper (1 Absatz) | – | – |
| 1 OLS-PMT (Replikation) | Q1 a–b, Q2 a–c | **Task 1:** Robustheit des optimalen Targetings | Eine Tabelle, 5 Zeilen: ρ = 1, 3, 5 beim Basisbudget, ρ = 3 mit halbem und doppeltem Budget; Testhälfte, OLS-Score; die 5 optimalen Shares mit `record` speichern |
| 2 Eigene Prediction Rule | Q3 a–b | **Task 2:** eine Regel jenseits von OLS | Flexibler Learner und/oder anderes Ziel (Klassifikator für `poor`, Gewichte, Quantil-Loss); Tuning per CV nur im Training, Suchraster und Wahl berichten; `cross_fit_predict` → `evaluate_rule` → Zeile in `rule_table`; `paired_welfare_difference` gegen `benefit_ols` mit `label` |
| 3 Policy Design | Q4 a–d | **Task 3:** eigene Policy-Familie | Ökonomisch motivieren; Parameter auf Train suchen (Plot oder Tabelle); Ausgaben exakt $m$ pro Haushalt im Evaluationssample; **einmal** auf Test; Vergleich via `policy_summary`, `paired_welfare_difference` gegen `benefit_threshold` mit `label` |
| 4 Reinforcement Learning | Q5 a–c, Q6 a–c, Q7 a–c | **Task 4:** Erweiterung nach Wahl | Optionen: a Lernparameter (≥ 3 Settings × ≥ 3 Seeds), b Personen- statt Haushaltsgewichte, c Score aus Task 2 als State, d Policy-Constraint, e reichere States |
| Schluss | Reflexion | – | – |

**Vorgegebene Objekte, auf denen die Tasks aufbauen:**
- Daten: `train`, `test` (Dicts mit `X`, `logc`, `cons`, `size`, `poor`), `FEATURES` (61 Indikatoren), `M`, `RHO`, `SEED`
- Welfare: `threshold_benefits`, `welfare_terms`, `policy_summary`, `targeting_curve`, `choose_cutoff`
- Regeln vergleichen: `cross_fit_predict`, `evaluate_rule`, `paired_welfare_difference`, `rule_table`
- Policies: `benefit_ols`, `benefit_threshold`, `benefit_two_tier`, `benefit_q`, `benefit_dp`, `tiered_benefits`
- RL: `BudgetAllocationEnv`, `q_learning`, `greedy_schedule`, `solve_bellman`, `schedule_benefits`, `schedule_table`
- Zahlen: `record(key, value)` → `RESULTS` → Results Summary am Ende

## Harte Regeln (aus der Aufgabenstellung)

1. **Train/Test-Trennung.** Jede Modell- und Policy-Entscheidung (Features, Hyperparameter, Threshold, Benefit Rule, RL-Parameter) nur auf der Trainingshälfte oder mit CV-Folds darin. Die Testhälfte dient nur der Evaluation bereits fixierter Entscheidungen. Claude prüft das bei jedem Code aktiv und meldet Leakage sofort.
2. **Eigene Worte.** Die Aufgabenstellung verlangt Erklärungen in eigenen Worten. Auf Kevs Wunsch schreibt Claude die Antworttexte als Entwürfe direkt in die Antwortzellen (Englisch, jede Zahl aus einem Output). Kev liest sie vor der Abgabe gegen und passt sie in seine Worte an.
3. **Zahlen zitieren.** Jede Antwort stützt sich auf konkrete Outputs. Vor der Abgabe: *Restart & Run All*, dann prüfen, dass Zahlen im Text = Outputs = Results Summary am Ende.
4. **Alles vollständig.** Intro-Reflexion, Q1–Q7, alle 4 Tasks, Concluding Reflection.

**Bewertung** pro Frage und Task: (1) technische Qualität – korrekter Code, Entscheidungen nur auf Train, robuste Resultate; (2) Erklärung – Entscheidungen motivieren, Schritte nachvollziehbar machen, kurz erklären, wie das Modell funktioniert, Resultate technisch **und** ökonomisch interpretieren. Spezifisch schlägt lang; ehrliche Bewertung schlägt Allgemeinplätze; ein negatives Resultat ist ok, wenn es gut erklärt ist.

## Konventionen

- **Nur das `.ipynb` wird abgegeben und neu ausgeführt** → aller Code gehört ins Notebook, keine Imports aus eigenen `.py`-Dateien.
- Nur die Pakete aus `requirements.txt` (= Install-Zeile im Notebook): numpy, pandas, matplotlib, scikit-learn. Andere Pakete im venv (seaborn, torch, tensorflow …) nicht verwenden. scikit-learn reicht für Lasso, Random Forest, Gradient Boosting, Quantilregression und MLP.
- Laufzeit im Rahmen halten: Der vorgegebene Code braucht ein paar Minuten. Grosse Grid Searches vorher abschätzen.
- Vorgegebenen Code nicht ändern (Ausnahme: Datenpfad). Eigener Code in die leere Zelle unter dem Task, bei Bedarf in neue Zellen direkt darunter.
- Eigene Zufallsprozesse mit `SEED` (= 42), damit *Restart & Run All* dieselben Zahlen liefert.
- Zahlen, die im Text vorkommen, mit `record` speichern; Vergleiche mit `label`.
- Python-Umgebung: eigenes `venv/` im Projektordner (Python 3.15), installiert aus `requirements.txt`. Laptop-CPU reicht.
- Notebook-Sprache: Englisch (wie Vorlage). Chat mit Kev: Deutsch.
- Formeln in Markdown-Zellen als LaTeX (`$...$`), nie als Code-Notation.

## Zusammenarbeit

- **Start jeder Session:** `Protocol.md` lesen (Status + letzter Sitzungseintrag).
- **Ende jeder Session:** Sitzungslog ergänzen, Status-Tabelle nachführen, neue Entscheidungen und zitierbare Zahlen in die jeweiligen Tabellen eintragen.
- Kev hat wenig Zeit: Claude trifft Modellierungsentscheidungen selbst, begründet sie im Entscheidungslog und nennt sie kurz im Chat; Kev kann übersteuern.
- Pro Teil liefert Claude Code und Antwortentwürfe zusammen, getestet mit einem kompletten Durchlauf des Notebooks.
- Kev pusht Claudes Änderungen auf einen separaten Branch.
- In `00_docs/` und `01_data/` nichts löschen oder überschreiben.
