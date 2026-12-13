# 0021: Sitzbrettschienen C1/C2 1 mm höher, auf einer Unterlage

Status: Umgesetzt · Value: 8 · Stand: 2026-12-13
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

2026-12-13, Runner.

**Geändert**
- `modell/parameter.json`: `elemente.unterlage_sitzschiene` = 1 und `elemente.mindestluft_sitz_schublade` = 4, Hinweise nachgezogen.
- `modell/modell.py`: Schienen, Brett, Wangen und Zapfen von C1/C2 rechnen ab B1 + Unterlage, das Bein folgt dem Brett.
  D1/D2 rechnen weiter ab B1 ohne Unterlage. Neue Prüfung: mindestens 4 mm zwischen C und D an Schiene und Kasten.
- `modell/zeichnungen.py`: Hinweis „C1/C2 auf 1-mm-Streifen (V21), bleibt drin“ auf den Schienenplänen; „Oberkante B1 = 0“
  weiter rechts, weil die Pfeile des 1-mm-Maßes durchliefen. Vorderansicht: „Spalt je 5“ wurde zu „Spalt D1 ↔ C1: 4“ und
  „Spalt T1 ↔ D1: 5“. Übersicht: „V1 … V21“ (stand noch auf V17).
- `modell/modell.js` und `docs/zeichnungen/` neu erzeugt.
- `List_of_Materials.md`, `Einkaufsliste.md`, `AGENTS.md`. `README.md` enthielt keine alten Werte und blieb unverändert.
- V21 steht mit ~10 € als grobe Schätzung in der Einkaufsliste, Teilsumme und Gesamtbudget sind um 10 € nachgezogen.

**Geprüft**
1. Mit Unterlage 0 sind alle Modelldaten gleich dem alten Stand (bis auf den Parameterblock selbst).
2. D1/D2: Kasten 88,5–315, Schiene 99–152, unverändert, ebenso D3/C3. Mit Unterlage 2 bricht `modell.py` ab
   („Schiene C1 ↔ D1: nur 3 mm Luft“).
3. `modell.py`: 112 Teile, 0 Überschneidungen, Klappbeine ausgeklappt 0. Aus dem Modell gelesen (über dem Ladeboden):
   Schiene C1/C2 19–95, Brett 66,5–84,5, Wangen 42–66,5, Bein 416,5. Alle Sollwerte bestätigt.
4. 26 DXF mit ezdxf gegen den letzten Commit verglichen: Geometrie identisch. `docs/cnc/` zurückgesetzt, dort wichen sonst
   nur Datum und Zeitstempel ab.
5. Beide PDFs haben 17 Seiten. Angesehen: `schienen-s1-s2` und `schienen-m1` (gezapft), `schienen-m2` (stumpf),
   `elemente-c1-c3` und `bezeichnungen` (gezapft), Vorderansicht (beide). Werte 1 / 39 / 77 und Kette 1 + 76 + 4 + 53 + 168 stimmen,
   keine Beschriftung liegt auf einer anderen. Enge Stellen auf der Vorderansicht gab es schon vorher → Idee 0022.
6. / 7. V21 und alle Höhen nachgezogen, Suche nach den alten Werten in den Dokumenten ohne Treffer.
8. Viewer in Headless-Chrome: Brett und Bein in Schlaf-, Bank-, Pack- und Fahrmodus 1 ausgemessen. Im Bankmodus reicht das
   Bein von 66,5 bis −350 (Boden). Keine Skriptfehler, nur ein 404 für `favicon.ico` vom Testserver.

**Nicht geprüft:** Papierausdruck, die übrigen neu erzeugten Blätter einzeln.
