# 0015: Klappbares, längenverstellbares Bein unter den Sitzbrettern C1/C2

Status: Umgesetzt · Value: 3 · Stand: 2026-12-11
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

Runner, 2026-12-11.

**Geändert**

- `modell/parameter.json`: neuer Block `klappbein` (`_hinweis` „Erwartungswerte, Umbau für später, Verriegelung offen
  (Idee 0015)“): `elemente` ["C1", "C2"], `querschnitt` [38, 38], `drehpunkt_innen` 40, `verstellweg` 50 (nur
  dokumentiert), `gummifuss` 10 (in der Länge enthalten), `mindestabstand` 5. Keine Beinlänge eingetragen.
- `modell/modell.py`: `_klappbeine()` erzeugt `C1-K` „Klappbein Sitzbrett links“ und `C2-K` „… rechts“ (Holz,
  `faehrt` und `auszug` wie das Brett, `klappbein_von`). Am Teil: `klappachse` {y 65,5, z 38,5, winkel 90} (Drehachse
  quer an der Brettunterseite, 40 mm vom äußeren Brettende, x mittig zwischen den Wangen), `box` = eingeklappt,
  `box_ausgeklappt`, `laenge`, `abstand_b1`, `abstand_wange`. Asserts mit klarer Meldung: Abstand zu B1 und Wangen
  ≥ 5 mm, Bein nicht länger als das Brett, ausgeklappt ±1 mm am Boden. `klappbein_kollisionen()` prüft die
  ausgeklappte Lage bei ausgefahrenem Brett gegen alle Teile → `MODELL.kollisionen_klappbein`. `explosion()`: Bein
  in der Baugruppe C1/C2 nach unten. `modell/modell.js` neu erzeugt.
- `index.html`: Button „Beine ausgeklappt“; jedes Bein in einer eigenen Drehgruppe um seine Achse (wie F1/F2), die
  Gruppe fährt statt des Beins in z mit dem Brett. Kollisionsanzeige zeigt auch die Überschneidungen der
  ausgeklappten Beine (nur solange das Bein steht), der Zähler am Button zählt sie mit.
- `modell/zeichnungen.py`: `zeichne_klappbein()` auf dem Blatt `elemente-c1-c3`: im Querschnitt das eingeklappte Bein
  gestrichelt, dazu eine Seitenansicht 1:10 (ausgeklappt durchgezogen, eingeklappt gestrichelt) mit Maß Drehpunkt
  40 ab Brettende und Beinlänge 415,5, Hinweis „Erwartungswerte, Verriegelung offen (Idee 0015)“.
  `docs/zeichnungen/` neu erzeugt (beide Varianten + PDF; das Bein erscheint auch in Ansichten und Übersichtstabelle).
- Doku: `List_of_Materials.md` (Glossar C1-K/C2-K, Abschnitt „Klappbein (später)“ in §C), `README.md`
  (Bedienungstabelle: Umschalter), `AGENTS.md` (Implemented). `Einkaufsliste.md` unverändert.

**Werte (Kriterium 9)**

- Beinlänge berechnet: 65,5 (Brettunterseite über dem Ladeboden) + 350 (`fahrzeug.ladekante_hoehe`, nicht gemessen)
  = **415,5 mm**, inkl. 10 mm Gummifuß.
- Eingeklappt (y 27,5–65,5, z 38,5–454 bei eingefahrenem Brett): **9,5 mm zu B1**, **99 mm zu jeder Wange** — auf dem
  ganzen Fahrweg gleich (B1 läuft durch, die Wangen fahren mit). Ausgeklappt steht das Bein bei z 0,5–38,5 des
  Bretts (2 mm innen vom Brettende) bis y −350.
- Umschalter: `setMode` setzt „Beine ausgeklappt“ im Bankmodus an, sonst aus. Ein Bein steht nur, wenn der Schalter
  an **und** sein Brett ausgefahren ist und kein Fahrmodus aktiv ist. Ein Klick auf ein Brett fährt es aus/ein, das
  Bein folgt der Regel (eingefahren → eingeklappt). Der Schalter wirkt in jedem Modus, auch z. B. im Schlafmodus mit
  einzeln ausgefahrenem Sitzbrett.

**Selbsttest:** `python3 modell/modell.py` grün: 112 Teile, 0 Überschneidungen (vorher 0), Klappbeine ausgeklappt: 0.
`zeichnungen.py` läuft für beide Varianten, Ansichten mit derselben Zahl an (gewollten) Überdeckungen wie vorher.

**Kriterien**

1. Parameter geprüft; Länge nur berechnet.
2. Teile, Achse, beide Lagen und Prüfungen wie oben. Negativtest: Querschnitt 38 × 45 → Abbruch „eingeklappt nur
   2.5 mm über B1 … passt nicht in 47.5 mm“; Bein ins Brett geschoben → Kollision C1/C1-K gemeldet.
3. Überschneidungen eingeklappt 0, ausgeklappt 0.
4. Headless-Chrome (Kopie von `index.html` mit Testhaken; Erweiterung nicht verbunden), Weltboxen der Beine:
   Schlafmodus eingeklappt; Bankmodus ausgeklappt bis y −350 bei z −869,5…−831,5; Schalter aus → eingeklappt unter dem
   ausgefahrenen Brett; Packmodus aus, Schalter an bei eingefahrenen Brettern → eingeklappt; Fahrmodus 2 eingeklappt;
   Bankmodus + C1 einfahren → C1-K eingeklappt, C2-K steht; Schlafmodus + Schalter + C2 ausfahren → C2-K steht.
   Konsole ohne Fehler, Button „Überschneidungen (0)“. **Im echten Browser per Maus nicht geprüft.**
5. `MODELL.explosion` C1 enthält C1-K (Richtung nach unten); Legende nimmt den Langnamen aus dem Teil. Reiter
   „Explosion“ nicht per Klick geprüft.
6. Blatt `elemente-c1-c3` als PNG angesehen.
7. `cnc.py` neu laufen lassen: nur Zeitstempel/IDs geändert, zurückgesetzt — DXF von C1–C3 unverändert.
8. Doku wie oben.
9. Siehe Werte.

Neue Rohidee: 0016 (Blattliste auf Blatt 1 läuft seit Idee 0012 in den Schriftkopf).

## Nachtrag Director, 2026-12-11 (nach der Umsetzung)

Der Bauherr hat zwei Entscheidungen getroffen, beide stehen in [ADR 0042](../adrs/0042-folding-leg-self-locking-bracket.md):

1. **Verriegelung:** selbstarretierender Klappbeschlag 38 × 38 mm. Eingeklappt müssen Beschlag und Bein samt Fuß in
   die 47,5 mm unter dem Brett passen. Das testet der Bauherr später am echten Teil.
2. **Fuß:** 3D-gedruckt und kippbar um eine Achse parallel zu x, also längs zur Schiene.
   - Die Platte ist in z höchstens 38 mm tief, in x etwa 120–150 mm breit, mit Anschlägen bei ±20°.
   - Achse aus Stahl (M6/M8), gedruckt in PETG oder ASA, darunter Gummi.

Im Modell bleibt beides unmodelliert. Der Hinweis „Verriegelung offen“ in `parameter.json` und auf dem Blatt
ist damit überholt. Das bereinigt eine Folge-Idee, wenn das Bein ins Modell kommt.
