# 0012: Lüftungslöcher auch in der Rückwand R1, Ø 20 bestätigt

Status: Umgesetzt · Value: 6 · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: F1 mit Forstner Ø 20 im geplanten Diagonalraster gebohrt, „sehr gut“; F2 und T1 folgen; R1 „hört sich sinnig an“; Box noch nicht verleimt)
Berührt: modell/parameter.json, modell/modell.py, modell/modell.js, modell/zeichnungen.py, docs/zeichnungen/, index.html, List_of_Materials.md, README.md, AGENTS.md
Konflikte: ADR 0032 (R1 einzige Wand gegen seitliches Verwinden, „höchstens Lochraster“) — gelöst: Ø 20 im 140er-Diagonalraster nimmt rund 3 % der Fläche weg, keine Fenster ([ADR 0035](../adrs/0035-ventilation-holes-in-the-sleeping-boards.md), Nachtrag 2026-12-11)
Hängt ab von: –

## Idee

Die Feuchte unter der Matratze zieht durch die Löcher in T1 in den Stauraum. Löcher in der Rückwand R1 geben ihr
hinten einen Ausgang, sodass die Luft von vorn nach hinten durchzieht. R1 wird wie T1/F1/F2 von Hand mit dem
Forstnerbohrer gebohrt, solange die Box noch nicht verleimt ist. Gleichzeitig ist Ø 20 jetzt bestätigt und keine
Annahme mehr.

## Akzeptanzkriterien

1. `lueftung.bretter` in `modell/parameter.json` enthält zusätzlich `R1`. `durchmesser` bleibt 20, der Hinweis
   „ANNAHME“ in `_durchmesser` wird ersetzt durch „bestätigt: Forstner Ø 20, F1 so gebohrt (Bauherr 2026-12-11)“.
   `muster`, `abstand`, `rand`, `abstand_hindernis` bleiben unverändert.
2. R1 steht senkrecht (Ebene x–y). Das Raster liegt in der Brettebene: gleiches Diagonalmuster, 140 mm entlang der
   Kante bzw. 70-mm-Hilfsraster, mittig im Brett. `rand` = 50 mm wird ab den Kanten des Brettkörpers gemessen
   (y 18–320, x −542…542), nicht ab den Zapfenspitzen. T1, F1 und F2 ändern sich dabei nicht (Lochzahlen
   78 / 65 / 35 vorher und nachher gleich).
3. Löcher in R1 fallen weg, wenn ihr Rand näher als `abstand_hindernis` = 15 mm an Folgendes kommt:
   die Stirnflächen von M1/M2 an R1 (x ±212…230) samt Zapfen und Schlitz `M1-Zh`/`M2-Zh`, die Zapfen von R1
   selbst und jedes andere Teil, das an einer Fläche von R1 anliegt (Abstand ≤ 1 mm). Die Regel ist allgemein
   gehalten, ohne festverdrahtete Koordinaten.
4. `python3 modell/modell.py` läuft, die Zahl der Überschneidungen steigt nicht, `modell/modell.js` ist neu erzeugt
   und R1 trägt `lueftung` wie T1.
5. Zeichnungen: Die Bohrplan-Blätter (Hilfsraster und Randmaße) zeigen auch R1, im selben Stil und 1:10, beide
   Anreißmethoden. Ist auf den Blättern kein Platz, kommt ein eigenes Blatt dazu, und das Gesamt-PDF wird mit
   erzeugt. Die Blatttitel nennen R1 (z. B. „Bohrplan T1 / F1 / F2 / R1“). Bei R1 werden die Ordinaten ab der
   linken unteren Ecke **von hinten gesehen** gemessen, also so, wie das Brett auf der Werkbank liegt. Welche Seite
   das ist, steht auf dem Blatt.
6. Viewer: R1 hat im 3D-Reiter und im Reiter „Explosion“ echte Löcher (wie `lochBrett()`). In der Konsole stehen
   keine Fehler.
7. In keiner DXF stehen Löcher; der Korpus wird von Hand gebaut.
8. Doku abgeglichen: `List_of_Materials.md` (Absatz „Lüftungslöcher“: R1 dabei, Ø 20 bestätigt statt Annahme,
   Lochzahlen), `README.md` (Zeilen 106, 190, 267: Ø nicht mehr „angenommen“, R1 genannt; Punkt 267 erledigt,
   abhaken), `AGENTS.md` (Implemented, Eintrag zu ADR 0035).
9. Unter „Umsetzung“: Lochzahl pro Brett, Gesamtzahl und eine Liste der Löcher, die in R1 wegen Hindernissen
   weggefallen sind.

## Offene Fragen

## Umsetzung

Runner, 2026-12-11.

**Geändert**

- `modell/parameter.json`: `lueftung.bretter` um `R1` ergänzt, `_durchmesser` = „bestätigt: Forstner Ø 20, F1 so
  gebohrt (Bauherr 2026-12-11)“, Hinweistexte um R1 ergänzt; `muster`/`abstand`/`rand`/`abstand_hindernis` unverändert.
- `modell/modell.py` `_lueftung()`: Brettebene aus der dünnsten Achse — liegend (dünn in y) wie bisher x–z mit
  unveränderter Hindernisregel, stehend (dünn in z, R1) x–y. Hindernisse für stehende Bretter allgemein: jedes Teil,
  dessen Quader höchstens 1 mm von R1 entfernt ist (berührt/durchdringt), in die Brettebene projiziert — keine
  festen Koordinaten. `lueftung` trägt jetzt `ebene` ("xz"/"xy"), bei R1 `y` statt `z`, Mitten `[x, y]`, dazu
  `ausgelassen` (Rasterpunkte, die wegen Hindernissen wegfallen). `modell/modell.js` neu erzeugt.
- `index.html`: `lochBrett()` kann beide Ebenen (R1 in x–y, um die Stärke in z extrudiert) — gilt für den
  3D-Reiter und „Explosion“. Legende „T1/F1/F2 und R1 … Ø 20“, Blattauswahl um „Bohrplan Rückwand (R1)“ ergänzt.
- `modell/zeichnungen.py`: Zeichnen je Brett in `_zeichne_raster()` / `_zeichne_randmasse()` ausgelagert,
  `_bohrbrett()` kann die Ebene x–y (u ab Beifahrerseite, v ab Unterkante Brettkörper). Neues **Blatt 14
  „Bohrplan Rückwand R1“** (`zeichne_bohrplan_r1()`, 1:10): oben Hilfsraster, unten Randmaße, Schlitze für M1/M2
  eingezeichnet. Blätter 12/13 zeigen weiter nur T1/F1/F2 (auf ihnen war kein Platz für R1 mit Randmarken);
  Hinweis auf Blatt 12: Ø bestätigt statt ANNAHME, Verweis auf Blatt 14. Blattzahl 13 → 14, Verweise auf der
  Übersicht und Box-Bretter angepasst. `docs/zeichnungen/` (SVG + `werkzeichnungen.pdf`, beide Varianten) neu erzeugt.
- Doku: `List_of_Materials.md` (Absatz Lüftungslöcher), `README.md` (Blattliste + neue Zeile Bohrplan R1, Absatz
  Liegefläche, Punkt Lüftungslöcher abgehakt), `AGENTS.md` (Implemented-Eintrag ADR 0035, TODO zu 0012, Blattzahl 14).

**Lochzahlen:** T1 78, F1 65, F2 35 (vorher und nachher gleich), R1 19 — zusammen 197.

**In R1 weggefallen (4):** Mitten x = −210 / +210 bei y = 99 und y = 239 (Welt-mm; auf dem Blatt u = 332 / 752,
v = 81 / 221) — Lochrand zu nah an den Stirnflächen von M2 bzw. M1 (x ±212…230). Die Mittelreihe (y = 169) hat bei
x ±210 keinen Rasterpunkt (Schachbrett), dort sitzen die Schlitze `M1-Zh`/`M2-Zh`.

**Selbsttest:** `python3 modell/modell.py` grün, 110 Teile, 0 Überschneidungen (vorher 0). `zeichnungen.py` läuft
ohne Fehler (beide Varianten, PDF mit 14 Blättern).

**Kriterien**

1. Parameter geprüft (JSON lädt, Werte wie gefordert).
2. R1-Raster in x–y, Rand ab Brettkörper y 18–320 / x −542…542: Linien x −490…490 (15), y 99/169/239 → 52 mm bzw.
   81 mm Rand. T1/F1/F2 mit 78/65/35 nachgezählt.
3. Regel allgemein (≤ 1 mm Abstand in allen Achsen); erfasst M1/M2 samt `M1-Zh`/`M2-Zh`, die eigenen Zapfen
   `R1-Z*` sowie S1/S2, B1, T1, F1 an den Kanten (deren Projektion liegt außerhalb des Brettkörpers, wirkt dort
   also nicht).
4. `modell.js` neu, R1 hat `lueftung` (ebene xy, 19 Mitten).
5. Eigenes Blatt 14 „Bohrplan Rückwand R1“, beide Methoden, 1:10, als PNG angesehen; Ordinaten ab Ecke unten
   links von hinten gesehen (Außenseite zu den Rücksitzen, links = Beifahrerseite), so auf dem Blatt beschriftet.
   Gesamt-PDF neu.
6. Headless-Chrome (Kopie von `index.html` mit Fehler-Sammler, Erweiterung nicht verbunden): keine Konsolenfehler,
   R1-Mesh mit 19 Löchern an Welt-Box −542…542 / 18…320 / 882…900, Strahl durch eine Lochmitte trifft nichts,
   durch volles Holz trifft er. Der Reiter „Explosion“ nutzt dieselbe `lochBrett()`; **dort nicht per Klick im
   Browser geprüft.**
7. `cnc.py` neu laufen lassen: DXF unterscheiden sich nur in Zeitstempeln/IDs, keine Löcher; Änderungen
   zurückgesetzt (`docs/cnc/` nicht committet).
8. Doku wie oben.
9. Siehe Lochzahlen und weggefallene Löcher.
