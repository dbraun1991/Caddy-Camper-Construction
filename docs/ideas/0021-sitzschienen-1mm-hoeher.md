# 0021: Sitzbrettschienen C1/C2 1 mm höher, auf einer Unterlage

Status: Agent Ready · Value: 8 · Stand: 2026-12-13
Quelle: Gespräch 2026-12-13 (Bauherr: unten anliegende Schienen 1 mm nach oben) → [ADR 0028](../adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md), Nachtrag 2026-12-13
Berührt: modell/parameter.json, modell/modell.py, modell/modell.js, modell/zeichnungen.py, docs/zeichnungen/, List_of_Materials.md, Einkaufsliste.md, README.md, AGENTS.md
Konflikte: ADR 0028 (Sitzschiene steht direkt auf B1) — gelöst: Nachtrag 2026-12-13, Entscheidung des Bauherrn
Hängt ab von: Idee 0019 (umgesetzt)

## Idee

Die vier Schienen der Sitzbretter (C1 an S1/M1, C2 an S2/M2) stehen im Plan direkt auf B1. Sie sollen 1 mm höher sitzen,
auf einem harten 1-mm-Streifen, der drin bleibt und die Last weiter auf B1 überträgt. Alles andere bleibt, wo es ist,
vor allem die Schubladen D1/D2 und ihre Schienen.

**Sollwerte** (mm über Oberkante B1, in Klammern über dem Ladeboden):

| | bisher | neu |
|---|---|---|
| Schiene C1/C2 | 0–76 (18–94) | **1–77 (19–95)** |
| Lochlinie C1/C2 | 38 | **39** |
| Sitzbrett C1/C2 | 47,5–65,5 (65,5–83,5) | **48,5–66,5 (66,5–84,5)** |
| Wangen C1/C2 | 23–47,5 (41–65,5) | **24–48,5 (42–66,5)** |
| Beinlänge C1-K/C2-K | 415,5 | **416,5** |
| Schiene D1/D2 | 81–134 (99–152) | unverändert |
| Kasten D1/D2 | 70,5–297 (88,5–315) | unverändert |
| Luft Schiene C ↔ Schiene D, Sitzbrett ↔ Kasten D | 5 / 5 | **4 / 4** |

## Akzeptanzkriterien

1. **Modell:** neuer Parameter in `modell/parameter.json` (z. B. `elemente.unterlage_sitzschiene` = 1, mit
   `_`-Hinweis auf ADR 0028). Er hebt nur die Schienen C1/C2 samt Brett, Wangen, Zapfen und Bein. Mit Wert 0 kommt der
   bisherige Stand heraus.
2. **Falle:** D1/D2 dürfen nicht mitwandern. Heute gilt `y_min = Oberkante Schiene C + abstand_gleiche_seite`, damit
   rutschte die Schubladenschiene auf 82. Die Lage von D1/D2 wird deshalb weiter aus der Höhe **ohne** Unterlage
   gerechnet. Die Unterlage geht von der Luft ab. Neue Prüfung: zwischen C1/C2 und D1/D2 bleiben an Schiene und Kasten
   mindestens 4 mm, sonst Abbruch. `abstand_gleiche_seite` und `spalt_hoehe` bleiben 5 (D3/C3 unverändert).
3. `python3 modell/modell.py` läuft, weiter 0 offene Überschneidungen, auch bei ausgeklappten Beinen. `modell.js` ist neu.
   Alle Sollwerte sind aus dem Modell ausgelesen und unter „Umsetzung“ bestätigt.
4. **Keine Änderung an den gefrästen Teilen:** Kontur und Maße aller DXF sind unverändert (Vergleich wie bei Idee 0019,
   `docs/cnc/` bei reinen Zeitstempel-Unterschieden zurücksetzen). Weicht eine Kontur ab: zurücksetzen und
   „Klärung nötig“.
5. **Zeichnungen:** neu für beide Eckvarianten samt PDF. Die Schienenplan-Blätter zeigen für C1/C2 1 / 39 / 77, den
   1-mm-Abstand zu B1 lesbar bemaßt und den Hinweis „C1/C2 auf 1-mm-Streifen (V21), bleibt drin“. Die Maßkette rechts
   geht auf: 1 + 76 + 4 + 53 + 168 = 302. Sichtprüfung der PNGs, keine überlappenden Beschriftungen, auch auf
   `elemente-c1-c3` und der Vorderansicht.
6. **Unterlage:** kein eigenes Modellteil. In `List_of_Materials.md` als neue Position **V21**: 4 Streifen
   870 × ca. 19 × 1 mm, hart (Alu oder HPL), über die ganze Schienenlänge, keine Pappe und kein Filz. In
   `Einkaufsliste.md` eine Zeile ohne recherchierten Preis (als Schätzung gekennzeichnet). „V1 … V20“ nachziehen.
7. **Doku:** `List_of_Materials.md`: §H1 (Montagetabelle C1/C2 → **1**, Band 1–77, „steht auf B1“ ersetzen; Grund der
   Unterlage in einem Satz; beide Schienen eines Sitzbretts gleich unterlegen), Höhen in §C, Innenhöhe, Beinfreiheit
   (bezogen auf Sitzfläche 84,5, also je 1 mm weniger), Beinlänge. `README.md`, `AGENTS.md` und Hinweise in
   `parameter.json`/`modell.py` (z. B. „bis 94 hoch“, „Sitzschiene auf B1“) nur, wo alte Werte stehen. ADRs und
   umgesetzte Ideen nicht ändern.
8. **Viewer:** lädt ohne Konsolenfehler, Sitzbretter fahren aus und ein, Beine klappen bis zum Boden.

## Offene Fragen

Keine. Der Bauherr montiert C1/C2 nach diesen Werten, auch bevor die Idee umgesetzt ist.

## Umsetzung

(trägt der Runner ein)
