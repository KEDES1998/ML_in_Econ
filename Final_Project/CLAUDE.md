# CLAUDE.md – Final Project: Targeting Cash Transfers

Kontext und Regeln für Claude. Der laufende Stand steht in `Protocol.md`.

## Projekt auf einen Blick

| | |
|---|---|
| Kurs | Machine Learning in Economics, UZH, HS 2026 (Damian Kozbur, TA Paul Stephan) |
| Abgabe | **21.12.2026, 23:59** – per Mail an paul.stephan@econ.uzh.ch, ausgeführtes Notebook im Anhang |
| Deliverable | **Ein** Jupyter-Notebook (Vorlage von OLAT) mit Daten `peru_data.csv` |
| Paper | Hanna & Olken (2018), *Universal Basic Incomes versus Targeted Transfers*, JEP 32(4): 201–226 |
| Gruppe | Namen + Matrikelnummern oben im Notebook **und** in der Mail (siehe `Protocol.md`) |

**Frage:** Ein Staat hat ein fixes Budget für Cash Transfers – kleiner Betrag für alle (UBI) oder grösserer Betrag nur für Haushalte, die er für arm hält? ML kommt zweimal vor: bei der Vorhersage, wer arm ist, und beim Lernen einer Allokationsregel.

| Teil | Inhalt | Passende Notes |
|---|---|---|
| Intro | 1 Absatz zum Paper: Was machen die Autoren? Ethisch? Welche Kursmethoden helfen? | Paper |
| 1 Replication | OLS sagt Konsum aus beobachtbaren Assets voraus; Welfare-Funktion bestimmt, wie viele Haushalte getargetet werden | Notes 5 (Targeting) |
| 2 Prediction & Welfare | Eigene Prediction Rule; bringt bessere Prediction auch mehr Welfare? | Notes 1 (Loss, Validation, Lasso, Trees) |
| 3 Policy Design | Eligibility-Threshold als Policy-Wahl; eigene Benefit Rule | Notes 3 (Classification, ROC, Threshold via ökonomisches Kriterium) |
| 4 Reinforcement Learning | Q-Learning verteilt das Budget auf Haushaltsgruppen; Vergleich mit der exakten Lösung | Notes 6, Folien 38–48 |
| Schluss | Concluding Reflection | – |

Jeder Teil: vorgegebener Code → Fragen zum Output → **Task** mit eigenem Code (inkl. Extensions).

## Ordnerstruktur

```
Final_Project/
├── CLAUDE.md        Kontext & Regeln (dieses File)
├── Protocol.md      Status, Entscheidungen, Zahlen, Sitzungslog
├── 00_docs/         Instructions.pdf, Paper, Original-Notebook von OLAT (nie bearbeiten)
├── 01_data/         peru_data.csv (Rohdaten, nie überschreiben)
├── 02_code/         Arbeits-Notebook
└── 03_submission/   finales Notebook nach Restart & Run All
```

Datenpfad im Notebook (funktioniert lokal, in Colab und beim TA):

```python
from pathlib import Path
DATA = Path("../01_data/peru_data.csv")
if not DATA.exists():          # Fallback: CSV im selben Ordner wie das Notebook
    DATA = Path("peru_data.csv")
```

## Harte Regeln (aus der Aufgabenstellung)

1. **Train/Test-Trennung.** Jede Modell- und Policy-Entscheidung (Features, Hyperparameter, Threshold, Benefit Rule, RL-Parameter) nur auf der Trainingshälfte oder mit CV-Folds darin. Die Testhälfte dient nur der Evaluation bereits fixierter Entscheidungen. Claude prüft das bei jedem Code aktiv und meldet Leakage sofort.
2. **Eigene Worte.** Antworttexte (Fragen, Reflexionen, Interpretationen) schreibt Kev selbst. Claude erklärt Konzepte, liefert die relevanten Zahlen und gibt Feedback auf Kevs Entwürfe, schreibt aber keine fertigen Antwortabsätze ins Notebook.
3. **Zahlen zitieren.** Jede Antwort stützt sich auf konkrete Outputs. Vor der Abgabe: *Restart & Run All*, dann prüfen, dass Zahlen im Text = Outputs = Results Summary am Ende.
4. **Alles vollständig.** Intro-Reflexion, jede Frage, alle 4 Tasks inkl. Extensions, Concluding Reflection.

**Bewertung** pro Frage und Task: (1) technische Qualität – korrekter Code, Entscheidungen nur auf Train, robuste Resultate; (2) Erklärung – Entscheidungen motivieren, Schritte nachvollziehbar machen, kurz erklären, wie das Modell funktioniert, Resultate technisch **und** ökonomisch interpretieren. Spezifisch schlägt lang; ehrliche Bewertung schlägt Allgemeinplätze; ein negatives Resultat ist ok, wenn es gut erklärt ist.

## Konventionen

- **Nur das `.ipynb` wird abgegeben** → aller Code gehört ins Notebook, keine Imports aus eigenen `.py`-Dateien.
- Vorgegebenen Code nicht ändern (ausser Datenpfad). Eigener Code in die Task-Zellen bzw. neue Zellen direkt darunter.
- Eigene Zufallsprozesse mit fixem Seed (`random_state=42`), damit *Restart & Run All* dieselben Zahlen liefert.
- Python-Umgebung: `venv` im Repo-Root `ML_in_Econ/`. Laptop-CPU reicht.
- Notebook-Sprache: Englisch (wie Vorlage). Chat mit Kev: Deutsch.
- Formeln in Markdown-Zellen als LaTeX (`$...$`), nie als Code-Notation.

## Zusammenarbeit

- **Start jeder Session:** `Protocol.md` lesen (Status + letzter Sitzungseintrag).
- **Ende jeder Session:** Sitzungslog ergänzen, Status-Tabelle nachführen, neue Entscheidungen und zitierbare Zahlen in die jeweiligen Tabellen eintragen.
- Bei Modellierungsentscheidungen: Optionen mit Trade-offs nennen, Kev entscheidet.
- Vor grösseren Änderungen am Notebook kurz sagen, was sich ändert.
- In `00_docs/` und `01_data/` nichts löschen oder überschreiben.
