# Protocol – Final Project

Laufendes Arbeitsprotokoll von Kev & Claude. Regeln und Kontext: `CLAUDE.md`.

**Abgabe:** 21.12.2026, 23:59 · **Gruppe:** _Name, Matrikelnr. – ergänzen_

## Status

| Teil | Element | Status | Notiz |
|---|---|---|---|
| Intro | Reflexion zum Paper | ☑ | Entwurf Claude – Kev liest gegen |
| 1 | Q1 a–b | ☑ | Entwurf Claude – Kev liest gegen |
| 1 | Q2 a–c | ☑ | Entwurf Claude – Kev liest gegen |
| 1 | Task 1: Code + Antwort | ☑ | Code inkl. Robustheits-Check; Antwort: Entwurf Claude |
| 2 | Q3 a–b | ☑ | Entwurf Claude – Kev liest gegen |
| 2 | Task 2: Code + Antwort | ☑ | Boosted Trees; Antwort: Entwurf Claude |
| 3 | Q4 a–d | ☑ | Entwurf Claude – Kev liest gegen |
| 3 | Task 3: Code + Antwort | ☑ | Sliding Scale; Antwort: Entwurf Claude |
| 4 | Q5 a–c | ☑ | Entwurf Claude – Kev liest gegen |
| 4 | Q6 a–c | ☑ | Entwurf Claude – Kev liest gegen |
| 4 | Q7 a–c | ☑ | Entwurf Claude – Kev liest gegen |
| 4 | Task 4: Code + Antwort | ☑ | Option b (Personengewichte); Antwort: Entwurf Claude |
| Schluss | Concluding Reflection | ☑ | Entwurf Claude – Kev liest gegen |
| Abgabe | Namen/IDs oben, Restart & Run All, Zahlenabgleich, Kopie in `03_submission/`, Mail | ☐ | |

☐ offen · ◐ in Arbeit · ☑ fertig

## Entscheidungen

Jede Modellierungs- und Policy-Wahl mit Begründung – das ist die Grundlage für die Erklärtexte.

| Datum | Teil | Entscheidung | Begründung | Gewählt auf |
|---|---|---|---|---|
| 04.12. | Task 1 | UBI (100 %, inkl. δ) bleibt Kandidat beim Optimum | Gleiche Logik wie in Part 1, sonst nicht vergleichbar | – |
| 04.12. | Task 1 | Auswertung auf der Testhälfte mit OLS-Score | Vorgabe der Aufgabe: Robustheitscheck der Replikation, keine Policy-Wahl | Test (laut Aufgabe) |
| 04.12. | Task 1 | Zusatzspalten: Bereich innerhalb 5 % des max. Gewinns ggü. UBI; Optimum ohne die 2 ärmsten Testhaushalte | Zeigt, wie flach die Kurve ist und dass ein einzelner Haushalt das Optimum beim halben Budget bestimmt | Test (nur Evaluation) |
| 04.12. | Task 1 / Q2c | Coverage der Armen nach Konsumniveau am 18-%-Optimum ausgeben | Belegt mit Zahlen, dass die Ärmsten gut erreicht werden und die Ausgeschlossenen eher mässig arm sind | Test (nur Evaluation) |
| 04.12. | Task 2 | Gradient-Boosted Trees (`HistGradientBoostingRegressor`) für log Konsum | Erfasst Interaktionen/Nichtlinearitäten der Dummies; nur sklearn; schnell | – |
| 04.12. | Task 2 | Tuning per 5-fold CV-MSE; Grid: learning_rate {0.03, 0.1} × Blätter {7, 15, 31} × Bäume {200, 500} → 0.03 / 31 / 500 | MSE stabiler als Welfare (die von wenigen Haushalten abhängt) | Train (CV) |
| 04.12. | Task 2 | Diagnose: Welfare beider Regeln bei gleichem Anteil + Rang des ärmsten Trainingshaushalts | Trennt bessere Rangfolge von besserer Cutoff-Wahl | Train + Test (nur Evaluation) |
| 04.12. | Task 3 | Sliding Scale: Nutzen ∝ (c − Score)^γ unter dem Cutoff, auf OLS-Score; γ = 0 = einfacher Threshold | Ärmere bekommen mehr; keine Klippe am Cutoff (Gleichbehandlung, weniger Anreiz zum Verstecken von Assets) | – |
| 04.12. | Task 3 | Grid: Cutoff 10.–40. Perzentil (Schritt 2) × γ ∈ {0, 0.25, 0.5, 1, 1.5, 2, 3}; gewählt 30 % / γ = 1 | Max. Trainings-Welfare (in-sample OLS-Scores wie Threshold und Two-Tier) | Train |
| 04.12. | Task 3 | Budget: Gewichte auf der jeweiligen Stichprobe auf m·N skaliert | Ausgaben exakt m pro Haushalt auch auf Test | – |
| 05.12. | Task 4 | Option b: Personen- statt Haushaltsgewichte; Q-Learning + Bellman auf Train, beide exakten Schedules auf Test unter beiden Kriterien | Folgt direkt aus Q7 (Haushaltsgewichte bevorzugen kleine Haushalte); zeigt Gewicht der normativen Wahl | Train (Lernen), Test (nur Evaluation) |
| 05.12. | Task 4 | Empfehlung: personengewichteter Schedule bzw. Pro-Kopf-Transfer | Gleichbehandlung von Personen, kein Anreiz zur Haushaltsteilung; Gewinn unter Personenkriterium gross, aber nur knapp signifikant | – |

## Zahlen für den Text

Werte, die in Antworten zitiert werden. Stand: Cloud-Lauf vom 04.12. (numpy 2.5.3, pandas 3.0.5) – nach eigenem *Restart & Run All* bestätigen.

| Teil | Kennzahl | Wert | Quelle |
|---|---|---|---|
| Daten | Haushalte nach Bereinigung (Train / Test) | 45 378 (22 674 / 22 704) | Datenzelle |
| Q1a | Höchster Konsum eines armen Haushalts | 347 Soles p. P./Monat | Datenzelle |
| Q1a | Tiefster Konsum eines nicht-armen Haushalts | 191 Soles p. P./Monat | Datenzelle |
| Part 1 | OLS $R^2$ Train / Test | 0.656 / 0.660 | Fit-Tabelle |
| Part 1 | OLS MSE Train / Test | 0.192 / 0.191 | Fit-Tabelle |
| Q1b | Fehler beim Beispiel-Cutoff (Test): Exclusion / Inclusion | 2 139 / 2 139 | Counts-Tabelle |
| Q1b | Korrekt inkludiert / korrekt exkludiert | 4 239 / 14 187 | Counts-Tabelle |
| Q2 | AUC OLS (Test) | 0.869 | ROC-Plot |
| Q2a | Optimum: % getargetet, IE, EE | 18 %, 0.064, 0.524 (= Hanna & Olken) | Vergleichstabelle |
| Q2a | Transfer pro berechtigtem Haushalt am Optimum | 60.35 Soles/Monat | Vergleichstabelle |
| Q2 | Welfare: kein Programm / UBI / bester Threshold | −0.2926 / −0.2655 / −0.2364 | Print unter Plots |
| Q2c | UBI-Betrag pro Haushalt (m + δ) | 11.05 Soles/Monat | Kurven-Tabelle |
| Task 1 | ρ = 1: Optimum, IE, EE, Transfer | 28 %, 0.130, 0.337, 38.80 | Task-1-Tabelle |
| Task 1 | ρ = 3: Optimum, IE, EE, Transfer | 18 %, 0.064, 0.524, 60.35 | Task-1-Tabelle |
| Task 1 | ρ = 5: Optimum, IE, EE, Transfer | 18 %, 0.064, 0.524, 60.35 | Task-1-Tabelle |
| Task 1 | ρ = 3, halbes Budget | 18 %, 0.064, 0.524, 30.18 | Task-1-Tabelle |
| Task 1 | ρ = 3, doppeltes Budget | 22 %, 0.089, 0.443, 98.76 | Task-1-Tabelle |
| Task 1 | Bereich innerhalb 5 % des max. Gewinns: ρ = 1 / 3 / 5 / halb / doppelt | 21–36 / 16–23 / 18–22 / 16–20 / 18–30 % | Task-1-Tabelle |
| Task 1 | Optimum ohne 2 ärmste Haushalte (halbes Budget; Rest unverändert) | 10 % | Task-1-Tabelle |
| Task 1 | Zwei ärmste Testhaushalte: Konsum, Grösse, Score-Perzentil | 9.98 / 4 / 9.9 % und 11.25 / 1 / 15.8 % | Print unter Tabelle |
| Q2c | Coverage am Optimum: Arme < 50 / < 100 / < 150 Soles / alle Armen | 0.806 / 0.749 / 0.671 / 0.476 | Print unter Tabelle |
| Q2c | Medianer Konsum abgedeckte / ausgeschlossene Arme | 128 / 178 Soles | Print unter Tabelle |
| Q1b | Score-Spannweite Test (Plot) / tatsächlich (Datenzusammenfassung) | ca. 4.5–7.7 / 2.11–9.66 | Plot / Datenzelle |
| Q3a | OLS vs. nur Wohnung: MSE, AUC, Welfare | 0.1910 / 0.3009; 0.8693 / 0.8050; −0.2375 / −0.2381 | `rule_table` |
| Q3a | Paired Diff OLS − nur Wohnung (SE, KI) | 0.00059 (0.00177; −0.00289 bis 0.00406) | Worked comparison |
| Task 2 | CV-MSE Boosted (gewählt) / OLS | 0.1865 / 0.1927 | Grid-Tabelle |
| Task 2 | Boosted vs. OLS: MSE, AUC, % Train, Welfare | 0.1858 / 0.1910; 0.8719 / 0.8693; 16 / 23; −0.2346 / −0.2375 | `rule_table` |
| Task 2 | IE, EE, Transfer Boosted vs. OLS | 0.053 / 0.096; 0.560 / 0.426; 67.30 / 47.25 | `rule_table` |
| Task 2 | Paired Diff Boosted − OLS (SE, KI) | 0.00292 (0.00095; 0.00105 bis 0.00479) | Task-2-Output |
| Task 2 | Paired Diff bei gleichem Anteil 23 % (SE, KI) | 0.00216 (0.00077; 0.00066 bis 0.00367) | Task-2-Output |
| Task 2 | Ärmster Trainingshaushalt (8.25 Soles, Grösse 2): Perzentil OLS / Boosted | 22.2 / 10.8 | Task-2-Output |
| Q4a | Threshold Train-gewählt / Oracle: %, Test-Welfare | 21 / 18; −0.23697 / −0.23639 (Verlust 2.0 % des Oracle-Gewinns ggü. UBI) | Part-3-Tabelle, Results |
| Q4b | Abgedeckter Anteil im Test bei 21-%-Cutoff | 20.96 % | Part-3-Tabelle |
| Q4c | Ärmster Trainingshaushalt: Perzentil in-sample OLS | 20.4 | Task-3-Output |
| Q4d | Kosten ⅓-Coverage (SE, KI) / Gewinn ggü. UBI | 0.00433 (0.00122; 0.00194 bis 0.00672) / 0.02855 → 15 % | Part-3-Tabelle |
| Task 3 | Test-Welfare Sliding / Threshold / Two-Tier | −0.2345 / −0.2370 / −0.2350 | Task-3-Tabelle |
| Task 3 | Paired Diff vs. Threshold (SE, KI) | 0.00251 (0.00061; 0.00132 bis 0.00370) | Task-3-Output |
| Task 3 | Paired Diff vs. Two-Tier (SE, KI) | 0.00054 (0.00042; −0.00028 bis 0.00135) | Task-3-Output |
| Task 3 | Gewinn ggü. Threshold: Training / Test | 0.00130 / 0.00251 | Task-3-Output |
| Q5a | Grid 11^40 / Two-Tier-Schedules | ≈ 4.5 × 10^41 / 1 275 | Rechnung / Two-Tier-Output |
| Q6a | Startwerte: exakt / Q-Schätzung / exakter Wert Q-Schedule | 0.275 / 0.289 / 0.265 | Bellman-Zelle |
| Q6b | Test: Q-Learning / exakt: Welfare, Coverage, IE, EE | −0.2308 / −0.2286; 0.149 / 0.217; 0.055 / 0.122; 0.611 / 0.5425 | Bellman-Zelle |
| Q6b | Paired Diff vs. Threshold: Q-Learning / exakt (SE) | 0.00622 (0.00099) / 0.00837 (0.00120) | Bellman-Zelle |
| Q7a | Exakt, Haushaltsgewichte, ärmstes Bin: pro Haushalt / pro Person (1–2 … 7+) | 135, 109, 86, 72 / 82, 29, 16, 9 | Bellman-Zelle / Task-4-Output |
| Task 4 | Personengewichte: Startwerte exakt / Q-Schätzung / Q-Schedule | 0.970 / 0.999 / 0.950 | Task-4-Output |
| Task 4 | Exakt, Personengewichte, ärmstes Bin: pro Haushalt / pro Person | 45, 82, 114, 181 / 27, 22, 21, 22 | Task-4-Output |
| Task 4 | Test, Haushaltskriterium: Haushalts- / Personen-Schedule / Threshold | −0.2286 / −0.2413 / −0.2370 | Task-4-Tabelle |
| Task 4 | Test, Personenkriterium: Haushalts- / Personen-Schedule / Threshold / Q-Personen | −1.1318 / −1.0990 / −1.1203 / −1.0955 | Task-4-Tabelle |
| Task 4 | Paired Diff Personen − Haushalts-Schedule: Haushaltskriterium / Personenkriterium (SE) | −0.01269 (0.00416) / 0.03281 (0.01683) | Task-4-Output |
| Task 4 | Exclusion Error (arme Personen): Haushalts- / Personen-Schedule / Threshold | 0.603 / 0.599 / 0.425 | Task-4-Tabelle |

## Offene Fragen

- [ ] Allein oder in einer Gruppe? Falls Gruppe: Namen + Matrikelnummern oben eintragen.

## Sitzungslog

Neueste Einträge oben.

### 2026-12-05 – Part 4 und Schluss
- Task 4, Option b: Personengewichte. Der exakte Schedule wird fast ein Pro-Kopf-Transfer (pro Person 27/22/21/22 Soles im ärmsten Bin statt 82 vs. 9).
- **Befund:** Jeder exakte Schedule ist unter dem jeweils anderen Kriterium schlechter als der einfache Threshold. Der Wechsel der Gewichte verändert die Welfare stärker (0.013 bzw. 0.033) als RL ggü. Threshold gewinnt (0.008).
- Antworten Q5–Q7, Task 4 und Concluding Reflection geschrieben; alle Zahlen gegen Outputs geprüft. Alle Antwort- und Task-Zellen sind jetzt ausgefüllt.
- Kompletter Durchlauf ohne Fehler, ca. 2 Min. in der Cloud (2 Kerne).
- **Nächste Schritte (Kev):** Namen/Matrikelnummern in Zelle 1; *Restart & Run All* im venv; Zahlen stichprobenartig mit Results Summary abgleichen; Antworten gegenlesen und in eigene Worte bringen; Kopie nach `03_submission/`; Mail an Paul Stephan bis 21.12., 23:59.

### 2026-12-04 (6) – Part 3
- Task 3: Sliding Scale auf dem OLS-Score, gewählt auf Training (30 %, γ = 1). Test: +0.00251 ggü. Threshold (KI schliesst 0 aus), +0.00054 ggü. Two-Tier (nicht signifikant).
- **Befund:** Der Train-gewählte Threshold (21 %) sitzt genau dort, wo der ärmste Trainingshaushalt (Perzentil 20.4) berechtigt wird – deshalb verspricht das Training nur 0.00130 Gewinn, der Test zeigt 0.00251.
- Antworten Q4 a–d und Task 3 geschrieben; alle Zahlen gegen Outputs geprüft. Part-4-Werte unverändert.
- **Nächste Schritte:** Part 4 (Q5–Q7, Task 4: RL-Erweiterung).

### 2026-12-04 (5) – Part 2
- Task 2: Gradient-Boosted Trees, getunt per 5-fold CV-MSE im Training. Ergebnis: bessere Welfare als OLS (+0.00292, KI schliesst 0 aus), auch bei gleichem Anteil (+0.00216 bei 23 %).
- **Befund:** Die Trainingskurve von OLS springt zwischen 22 % und 23 % wegen des ärmsten Trainingshaushalts (8.25 Soles) – deshalb wählt OLS 23 % statt etwa 18 %. Boosted Trees ranken diesen Haushalt bei Perzentil 10.8.
- Antworten Q3 a–b und Task 2 geschrieben; alle Zahlen gegen Outputs geprüft. Restliche Results-Summary-Werte unverändert.
- Laufzeit des Notebooks jetzt ca. 2 Min. (Grid Search), in der Cloud mit 2 Kernen.
- **Nächste Schritte:** Part 3 (Q4, Task 3: eigene Policy-Familie).

### 2026-12-04 (4) – Antworten Part 1
- Neue Arbeitsweise auf Kevs Wunsch: Claude schreibt auch die Antworttexte (Entwürfe), Kev liest gegen und pusht auf einen separaten Branch. `CLAUDE.md` angepasst.
- Antworten geschrieben: Intro-Reflexion, Q1 a–b, Q2 a–c, Task 1. Jede Zahl im Text gegen die Outputs geprüft.
- Task-1-Code erweitert: Bereich nahe am Optimum, Optimum ohne die 2 ärmsten Testhaushalte, Coverage der Armen nach Konsumniveau (für Q2c).
- Notebook komplett durchgelaufen, Results Summary enthält die 5 Task-1-Werte.
- **Nächste Schritte:** Kev: *Restart & Run All* im venv, Antworten gegenlesen, Namen oben eintragen. Claude: Part 2 (Q3, Task 2).

### 2026-12-04 (3) – Part 1
- Notebook komplett ausgeführt (läuft in ~16 s); Part 1 repliziert Hanna & Olken exakt (18 %, 6.4 %, 52.4 %).
- Task-1-Code in die Task-Zelle eingefügt: eine Tabelle mit 5 Settings, 5 optimale Shares per `record`.
- **Befund für Task 1:** Die Welfare-Kurven springen zwischen 15 % und 16 %, weil dort ein Einpersonenhaushalt mit 11.25 Soles Konsum (Score-Rang 15.8 %) berechtigt wird. Bei ρ = 5 stammen 68 % der Welfare (ohne Programm) von den 10 ärmsten Testhaushalten, 35 % vom ärmsten allein.
  - Ohne die 2 ärmsten Testhaushalte (< 15 Soles) fällt das Optimum beim halben Budget von 18 % auf 10 %; die anderen Settings bleiben gleich.
  - Bereich innerhalb von 5 % des maximalen Gewinns gegenüber UBI: ρ = 1: 21–36 %, ρ = 3: 16–23 %, ρ = 5: 18–22 %, halbes Budget: 16–20 %, doppeltes Budget: 18–30 %.
- **Nächste Schritte:** Kev schreibt Q1, Q2, Task-1-Antwort (Claude gibt Feedback); Paper → Intro-Reflexion.

### 2026-12-04 (2)
- Kev hat Paper (`00_docs/Project paper.pdf`), `peru_data.csv` (`01_data/`) und Notebook (`02_code/Final_Project.ipynb`) abgelegt.
- Unveränderte Vorlage als `00_docs/Final_Project_original.ipynb` gesichert.
- Datenzelle angepasst: sucht `peru_data.csv` zuerst im Notebook-Ordner, dann in `../01_data/`. Getestet, lädt korrekt (45 378 Haushalte nach Bereinigung, Armutsquote Train/Test 0.283 / 0.281).
- `CLAUDE.md` um Notebook-Aufbau (Q1–Q7, Task-Vorgaben, vorgegebene Objekte) und Paket-/Laufzeit-Regeln ergänzt; Status-Tabelle auf Fragen und Tasks umgestellt.
- `requirements.txt` ausgefüllt: numpy, pandas, matplotlib, scikit-learn, ipykernel, gepinnt auf die Versionen im venv.

### 2026-12-04
- Projektstruktur angelegt (`00_docs/`, `01_data/`, `02_code/`, `03_submission/`), `CLAUDE.md` und `Protocol.md` erstellt, `Instructions.pdf` nach `00_docs/` kopiert.
- `.gitignore` ausgefüllt: Daten in `01_data/` und PDFs in `00_docs/` werden nicht versioniert.
