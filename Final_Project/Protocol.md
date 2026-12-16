# Protocol – Final Project

Laufendes Arbeitsprotokoll von Kev, Janine & Claude. Regeln und Kontext: `CLAUDE.md`.

**Abgabe:** 21.12.2026, 23:59 · **Gruppe:** Janine El Mais (Matrikelnr. _…_) · Kevin _…_ (Matrikelnr. _…_) – fehlende Angaben ergänzen, auch oben im Notebook

## Status

| Teil | Element | Status | Notiz |
|---|---|---|---|
| Intro | Reflexion zum Paper | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 1 | Q1 a–b | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 1 | Q2 a–c | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 1 | Task 1: Code + Antwort | ☑ | Code + Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 2 | Q3 a–b | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 2 | Task 2: Code + Antwort | ☑ | Code + Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 3 | Q4 a–d | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 3 | Task 3: Code + Antwort | ☑ | Code + Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 4 | Q5 a–c | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 4 | Q6 a–c | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 4 | Q7 a–c | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| 4 | Task 4: Code + Antwort | ☑ | Code + Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| Schluss | Concluding Reflection | ☑ | Antwort (Entwurf Claude) + Detailed + Vergleich Kevin – gegenlesen |
| Abgabe | Namen/IDs oben, Restart & Run All, Zahlenabgleich, Kopie in `03_submission/`, Mail | ☐ | |

☐ offen · ◐ in Arbeit · ☑ fertig

## Entscheidungen

Jede Modellierungs- und Policy-Wahl mit Begründung – das ist die Grundlage für die Erklärtexte.

| Datum | Teil | Entscheidung | Begründung | Gewählt auf |
|---|---|---|---|---|
| 2026-12-16 | 2 | Task 2: `HistGradientBoostingRegressor`; Raster lr {0.05, 0.1} × Bäume {100, 200, 300} × Blätter {15, 31}, L2 = 1; gewählt 0.05 / 200 / 31 | Interaktionen der 0/1-Indikatoren; CV-MSE stabiler als Welfare-CV; `early_stopping=False` für Reproduzierbarkeit; breiteres Raster vorher getestet (schlechter, langsam) | 5-fold CV auf Train |
| 2026-12-16 | 3 | Task 3: gleitende Skala mit Sockel, $w_i = 1\{s_i<c\}[(1-\theta)+\theta(c-s_i)/\sigma]$; Raster c 10–60 % × θ ∈ {0,…,1}; gewählt 22 % / θ = 0.7 | Ärmere bekommen mehr, kleinere Klippe am Cutoff; θ = 0 = Single Threshold; Budget durch Normierung exakt m | Train (in-sample OLS wie Part 3) |
| 2026-12-16 | 4 | Task 4: Variante b, Personengewichte | folgt aus Q7 | Train; Test nur Evaluation |
| 2026-12-16 | 1 | Task 1: Zelle mit genau einer Tabelle (Vorgabe) + separate Robustheitszelle (Plot, Einsteiger bei 16 %/18 %) | Optimum durch einzelne Haushalte fixiert | Test (Aufgabe verlangt Test, deskriptiv) |
| 2026-12-16 | alle | Hilfszellen unter Q1, Q3, Q4, Q5, Q7 mit `record`; Reihenfolge je Frage: (Code) → Antwort → Detailed → Vergleich Kevin | abgeleitete Zahlen reproduzierbar; Entscheid Janine | – |

## Zahlen für den Text

Werte, die in Antworten zitiert werden. Beim Schlusscheck gegen die Outputs abgleichen.

| Teil | Kennzahl | Wert | Quelle (Zelle / Output) |
|---|---|---|---|
| Daten | Haushalte / Train / Test | 45 378 / 22 674 / 22 704 | Datenzelle |
| Q1 | SD Score / SD log-Konsum; ärmste 5 % im unteren 5 %-Score | 0.607 / 0.749; 0.328 | Hilfszelle Q1 |
| Q2 | Optimum 18 %, IE 0.0643, EE 0.5237, 60.35 Soles; W keine / UBI / best | −0.2926 / −0.2655 / −0.2364 | Part 1 |
| T1 | optimaler Anteil ρ=1, 3, 5, m/2, 2m; Einsteiger 16 % / 18 % | 28, 18, 18, 18, 22 %; 11.25 / 20.46 Soles | Task 1 |
| Q3 | Varianzanteil ärmstes Dezil / Top-10 | 0.995 / 0.818 | Hilfszelle Q3 |
| T2 | Boosting: Test-MSE 0.1859, AUC 0.8720, 18 %, W −0.2337; − OLS (SE) | 0.00378 (0.00087) | Task 2 |
| Q4 | Verlust ggü. Orakel 2.0 %; Sprung bei 21 % = 8.25-Soles-Haushalt (Perz. 20.4); Coverage-Kosten 15.2 % | – | Hilfszelle Q4 |
| T3 | Sliding 22 % / θ 0.7: W −0.2346; − Threshold (SE) 0.00237 (0.00047); Train-Versprechen 0.00151 | – | Task 3 |
| Q6 | Startwerte 0.275 / 0.289 / 0.265; exakt − Threshold 0.00837 (0.00120) | – | Part 4 |
| Q7 | exakt Bin 0–5 %: 134.9 vs 72.5 pro HH; 82.1 vs 8.8 pro Person | – | Hilfszelle Q7 |
| T4 | Person- − HH-gewichtet exakt: −0.01269 (0.00416) / +0.03281 (0.01683) | – | Task 4 |

## Offene Fragen

- [ ] Matrikelnummern und Kevins Nachname ergänzen (Protocol + Notebook).
- [ ] Mit Kevin entscheiden, was aus `branch_kevin` übernommen wird (Empfehlungen in den Zellen „Vergleich Kevin“): Intro-Text, Coverage-Print Q2c, Spalte „ohne 2 Ärmste“ Task 1, Same-Share-Diagnostik Task 2, Sliding vs. Two-Tier Task 3, Train-Tabelle Task 4.
- [ ] Vor Abgabe: Zusatzzellen („Detailed“, „Vergleich Kevin“) behalten oder entfernen; Antworten gemeinsam gegenlesen.

## Sitzungslog

Neueste Einträge oben.

### 2026-12-16 (Janine)
- Branch `janine` auf Stand `main` zurückgesetzt (beide früheren Commits entfernt), danach Notebook neu aufgebaut.
- `02_code/Final_Project.ipynb` (99 Zellen, ausgeführt): Code für Tasks 1–4, Hilfszellen unter Q1/Q3/Q4/Q5/Q7; unter jeder Antwortzelle „Detailed“ und „Vergleich Kevin“ mit Empfehlung für die Abgabe. Vorgegebener Code unverändert.
- Kevins Version: `origin/branch_kevin` (3af79c8), gleiche Richtungen (Boosting, Sliding Scale, Personengewichte), keine gespeicherten Outputs.
- Run All ≈ 2 min (Python 3.13); zwei Läufe → identische Results Summary; alle Zahlen in den Antworten gegen Outputs geprüft.
- Nicht committet – Janine committet selbst.

### 2026-12-04 (2)
- Kev hat Paper (`00_docs/Project paper.pdf`), `peru_data.csv` (`01_data/`) und Notebook (`02_code/Final_Project.ipynb`) abgelegt.
- Unveränderte Vorlage als `00_docs/Final_Project_original.ipynb` gesichert.
- Datenzelle angepasst: sucht `peru_data.csv` zuerst im Notebook-Ordner, dann in `../01_data/`. Getestet, lädt korrekt (45 378 Haushalte nach Bereinigung, Armutsquote Train/Test 0.283 / 0.281).
- `CLAUDE.md` um Notebook-Aufbau (Q1–Q7, Task-Vorgaben, vorgegebene Objekte) und Paket-/Laufzeit-Regeln ergänzt; Status-Tabelle auf Fragen und Tasks umgestellt.
- **Nächste Schritte:** Paper lesen → Intro-Reflexion; Part 1 ausführen → Q1, Q2, Task 1.

### 2026-12-04
- Projektstruktur angelegt (`00_docs/`, `01_data/`, `02_code/`, `03_submission/`), `CLAUDE.md` und `Protocol.md` erstellt, `Instructions.pdf` nach `00_docs/` kopiert.
- `.gitignore` ausgefüllt: Daten in `01_data/` und PDFs in `00_docs/` werden nicht versioniert.
