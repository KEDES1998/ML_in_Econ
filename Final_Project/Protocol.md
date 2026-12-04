# Protocol – Final Project

Laufendes Arbeitsprotokoll von Kev & Claude. Regeln und Kontext: `CLAUDE.md`.

**Abgabe:** 21.12.2026, 23:59 · **Gruppe:** _Name, Matrikelnr. – ergänzen_

## Status

| Teil | Element | Status | Notiz |
|---|---|---|---|
| Intro | Reflexion zum Paper | ☐ | |
| 1 | Q1 a–b | ☐ | |
| 1 | Q2 a–c | ☐ | |
| 1 | Task 1: Code + Antwort | ☐ | |
| 2 | Q3 a–b | ☐ | |
| 2 | Task 2: Code + Antwort | ☐ | |
| 3 | Q4 a–d | ☐ | |
| 3 | Task 3: Code + Antwort | ☐ | |
| 4 | Q5 a–c | ☐ | |
| 4 | Q6 a–c | ☐ | |
| 4 | Q7 a–c | ☐ | |
| 4 | Task 4: Code + Antwort | ☐ | |
| Schluss | Concluding Reflection | ☐ | |
| Abgabe | Namen/IDs oben, Restart & Run All, Zahlenabgleich, Kopie in `03_submission/`, Mail | ☐ | |

☐ offen · ◐ in Arbeit · ☑ fertig

## Entscheidungen

Jede Modellierungs- und Policy-Wahl mit Begründung – das ist die Grundlage für die Erklärtexte.

| Datum | Teil | Entscheidung | Begründung | Gewählt auf |
|---|---|---|---|---|
| | | | | Train / CV |

## Zahlen für den Text

Werte, die in Antworten zitiert werden. Beim Schlusscheck gegen die Outputs abgleichen.

| Teil | Kennzahl | Wert | Quelle (Zelle / Output) |
|---|---|---|---|
| | | | |

## Offene Fragen

- [ ] Allein oder in einer Gruppe? Falls Gruppe: Namen + Matrikelnummern oben eintragen.
- [ ] Task 2: welche Prediction Rule (flexibler Learner, anderes Ziel oder beides)?
- [ ] Task 3: welche Policy-Familie?
- [ ] Task 4: welche Richtung (a–e)?

## Sitzungslog

Neueste Einträge oben.

### 2026-12-04 (2)
- Kev hat Paper (`00_docs/Project paper.pdf`), `peru_data.csv` (`01_data/`) und Notebook (`02_code/Final_Project.ipynb`) abgelegt.
- Unveränderte Vorlage als `00_docs/Final_Project_original.ipynb` gesichert.
- Datenzelle angepasst: sucht `peru_data.csv` zuerst im Notebook-Ordner, dann in `../01_data/`. Getestet, lädt korrekt (45 378 Haushalte nach Bereinigung, Armutsquote Train/Test 0.283 / 0.281).
- `CLAUDE.md` um Notebook-Aufbau (Q1–Q7, Task-Vorgaben, vorgegebene Objekte) und Paket-/Laufzeit-Regeln ergänzt; Status-Tabelle auf Fragen und Tasks umgestellt.
- **Nächste Schritte:** Paper lesen → Intro-Reflexion; Part 1 ausführen → Q1, Q2, Task 1.

### 2026-12-04
- Projektstruktur angelegt (`00_docs/`, `01_data/`, `02_code/`, `03_submission/`), `CLAUDE.md` und `Protocol.md` erstellt, `Instructions.pdf` nach `00_docs/` kopiert.
- `.gitignore` ausgefüllt: Daten in `01_data/` und PDFs in `00_docs/` werden nicht versioniert.
