# 0012: Lüftungslöcher auch in der Rückwand R1, Ø 20 bestätigt

Status: Agent Ready · Value: 6 · Stand: 2026-12-11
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

(trägt der Runner ein)
