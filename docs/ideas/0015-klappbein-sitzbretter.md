# 0015: Klappbares, längenverstellbares Bein unter den Sitzbrettern C1/C2

Status: Agent Ready · Value: 3 · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: unter den Sitzbänken an der äußersten Kante ein Bein zum Abklappen, je nach Untergrund leicht kürzer oder länger; nicht für den Tisch C3; im Viewer mit Umschalter „ausgeklappt“; Umbau für später, vorerst mit Erwartungswerten arbeiten)
Berührt: modell/parameter.json, modell/modell.py, modell/modell.js, modell/zeichnungen.py, docs/zeichnungen/, index.html, List_of_Materials.md, README.md, AGENTS.md
Konflikte: –
Hängt ab von: –

## Idee

Ein Bein an der Außenkante jedes Sitzbretts, nach innen unter das Brett klappbar. Im Bankmodus steht es auf dem Boden.
So geht das Gewicht der sitzenden Person in den Boden statt als Hebel über die Schienen in die Box. Das entlastet die
170-kg-Schienen, und das Kippmoment sinkt (bisher ~770 Nm bei zwei Personen, ADR 0016, Nachtrag 2026-12-11). Die
Seil-Verankerung (Idee 0014) bleibt als Sicherung, falls das Bein nicht ausgeklappt ist.

Platz laut Modell (mm):
- C1 (Brett x 250–522, Unterseite y 65,5, Wangen x 250–268 und 504–522, Wangen-Unterkante y 41).
- Zwischen den Wangen ist es 236 mm breit und 47,5 mm hoch bis zur Oberkante von B1 (y 18), auf einer Länge von 870 mm.
- Ein zusammengeklapptes Bein darf deshalb höchstens etwa 40 mm dick sein.
- Die Beinlänge ist etwa 415 mm (Brettunterseite 65,5 + `fahrzeug.ladekante_hoehe` 350). Die 350 sind **nicht gemessen**.

Vorschlag (Director): Teleskop-Rohr Ø 25–30 mit Rastknopf (Verstellweg ≥ 100 mm), eventuell mit einem Stellfuß zum
Feinjustieren. Dazu ein Klappbeschlag, der ausgeklappt einrastet, und eine Klapperhalterung für die Fahrt. Bein
so einstellen, dass es ohne Last gerade aufsteht, dann erst setzen. Ein zu langes Bein verspannt die Schiene.

## Akzeptanzkriterien

Die Verriegelung bei 90° ist **bewusst offen** (Bauherr, 2026-12-11). Sie wird nicht modelliert und blockiert die
Umsetzung nicht. Alle Maße sind Erwartungswerte.

1. **Parameter:** In `modell/parameter.json` steht ein neuer Block (z. B. `klappbein`), mit `_hinweis` „Erwartungswerte,
   Umbau für später, Verriegelung offen (Idee 0015)“. Er enthält:
   - die Elemente `["C1", "C2"]`, nicht C3;
   - den Leistenquerschnitt 38 × 38;
   - die Lage des Drehpunkts: 40 mm innen vom äußeren Brettende, mittig zwischen den Wangen;
   - den Verstellweg ±50 als dokumentierten Wert, ohne Geometrie;
   - den Gummifuß als Teil der Länge.

   Die Beinlänge wird berechnet, nicht eingetragen: von der Brettunterseite bis zum Boden, also
   `fahrzeug.ladekante_hoehe` plus Höhe der Brettunterseite über dem Ladeboden.
2. **Modellteile** `C1-K` und `C2-K`, Langname „Klappbein Sitzbrett links“ bzw. „… rechts“, Material Holz.
   - Sie fahren mit ihrem Element (`faehrt` wie C1/C2).
   - Am Teil stehen die Drehachse und beide Lagen: eingeklappt (liegt unter dem Brett zwischen den Wangen, nach
     innen Richtung Box) und ausgeklappt (senkrecht nach unten).
   - In `modell.py` gibt es eine Prüfung mit klarer Fehlermeldung: Eingeklappt hält das Bein mindestens 5 mm Abstand
     zu B1 und zu den Wangen, im eingefahrenen Zustand und auf dem ganzen Fahrweg. Ausgeklappt reicht es bis
     zum Boden (± 1 mm).
   - Passt der Querschnitt nicht in die 47,5 mm unter dem Brett: nicht selbst ändern, sondern „Klärung nötig“ setzen.
3. **Überschneidungen:** `python3 modell/modell.py` läuft. Die Zahl der Überschneidungen steigt nicht, in keiner der
   beiden Lagen. `modell/modell.js` ist neu erzeugt.
4. **Viewer, 3D-Reiter:** Es gibt einen Umschalter „Beine ausgeklappt“.
   - Ausgeklappt ist ein Bein nur, wenn sein Brett ausgefahren ist. Bei eingefahrenem Brett und in den Fahrmodi
     ist es immer eingeklappt.
   - Voreinstellung im Bankmodus: ausgeklappt. Sonst: eingeklappt.
   - Klickt man ein Brett zum Ein- oder Ausfahren an, folgt das Bein dieser Regel.
   - Das Bein klappt um seine Drehachse, genau wie die Klappbretter F1/F2 um ihre Achsen.
   - Die Kollisionsanzeige berücksichtigt das Bein. Die Konsole bleibt ohne Fehler.
5. **Explosion:** Die Beine sind in der Baugruppe C1/C2 enthalten (Richtung in `modell.explosion()`), mit Code und
   Langname in der Legende.
6. **Zeichnungen:** Auf dem Blatt `elemente-c1-c3` erscheint das Bein im Querschnitt bzw. in der Seitenansicht von
   C1/C2, eingeklappt gestrichelt. Bemaßt sind Drehpunkt und Beinlänge, dazu der Hinweis „Erwartungswerte,
   Verriegelung offen (Idee 0015)“. `.venv/bin/python modell/zeichnungen.py` läuft.
7. **CNC:** Die DXF von C1–C3 bleiben unverändert. Das Bein wird nicht gefräst.
8. **Doku:**
   - `List_of_Materials.md`: Glossar „Bezeichnungen“ mit `C1-K`/`C2-K`. Ein kurzer Abschnitt „Klappbein (später)“:
     Holzbein 38 × 38 aus zwei Leisten mit Langloch und Sterngriff, etwa 100 mm Verstellweg, Gummifuß, Beschlag
     offen. Hinweis zum Einstellen: Das Bein muss ohne Last gerade aufstehen.
   - `README.md`: der Umschalter.
   - `AGENTS.md`: Eintrag unter Implemented.
   - `Einkaufsliste.md` bleibt unverändert, solange die Bauart offen ist.
9. **Unter „Umsetzung“:** die berechnete Beinlänge, die Abstände des eingeklappten Beins zu B1 und zu den Wangen, und
   wie der Umschalter mit Klicks und Modi zusammenspielt.

## Offene Fragen

Geklärt 2026-12-11:
- Nur C1/C2, nicht C3.
- Das Bein kommt ins Modell. Im Viewer gibt es einen Umschalter „Bein ausgeklappt“.
- Es ist ein Umbau für später. Die Maße sind Erwartungswerte; Ladekante 350 gilt, bis sie gemessen ist.

Bewusst offen, blockiert nicht (Bauherr 2026-12-11: „lass das noch offen“):
- **Wie bleibt das Bein bei 90°?** Vorschlag des Directors:
   - Ein selbstarretierender Klappbeschlag für Tischbeine, 38 × 38 mm, rastet bei 90° ein und wird mit einem Hebel
     gelöst. Zusammengeklappt ist er etwa 42 mm hoch; frei sind 47,5 mm, das ist knapp, vor dem Kauf nachmessen.
   - Darin steckt ein Holzbein aus zwei Leisten. Die untere Leiste hat ein Langloch und wird mit einer
     Sterngriffschraube festgeklemmt, das ergibt etwa 100 mm stufenlosen Verstellweg.
   - Unten kommt ein Gummifuß dran.
   - Alternativen: ein Scharnier mit Anschlag, das Bein ein paar Grad über 90° nach außen gestellt, sodass die Last
     es an den Anschlag drückt, dazu ein Riegel. Oder Teleskop-Rohr Ø 25–30 mit Rastknopf.

## Umsetzung

(trägt der Runner ein)
