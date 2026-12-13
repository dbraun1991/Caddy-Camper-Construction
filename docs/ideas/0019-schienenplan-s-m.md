# 0019: Schienenplan — Lage aller Schienen auf S1/S2 und M1/M2

Status: Umgesetzt · Value: 8 · Stand: 2026-12-13
Quelle: Gespräch 2026-12-13 (Bauherr: weitere Ansicht in den statischen Zeichnungen, die die Lage der Schienen auf Seiten- und Trennwänden klar definiert, um sie an der richtigen Stelle anzubringen)
Berührt: modell/zeichnungen.py, docs/zeichnungen/, index.html, README.md, List_of_Materials.md, AGENTS.md
Konflikte: –
Hängt ab von: –

## Idee

Die Schienenhöhen stehen bisher nur als Tabelle in `List_of_Materials.md` §H1. Auf `brett-s-m` fehlen die Schienen. Für die
Montage soll es eigene Blätter geben: je Wandfläche eine Ansicht, so wie man beim Anschrauben auf sie schaut, mit allen
Schienen und Maßen. Die Trennwände tragen auf beiden Seiten Schienen in verschiedener Höhe, deshalb bekommt jede
Seite eine eigene Ansicht. Vorder- und Hinterkante sind je nach Blickrichtung links oder rechts, das ist die
wichtigste Verwechslungsgefahr.

**Drei neue Blätter, A3 quer, 1:5, je zwei Flächen übereinander:**

| Blatt | Datei | Oben | Unten |
|---|---|---|---|
| 15 | `schienen-s1-s2` | S1 innen | S2 innen |
| 16 | `schienen-m1` | M1, Seite zur linken Sektion (C1/D1) | M1, Seite zur Mitte (C3/D3) |
| 17 | `schienen-m2` | M2, Seite zur rechten Sektion (C2/D2) | M2, Seite zur Mitte (C3/D3) |

**Sollwerte** (Modell, 2026-12-13, nur zum Gegenprüfen, nicht fest in den Code schreiben; Höhen in mm über Oberkante B1):

| Fläche | Heckklappe liegt | Schiene | Unterkante | Lochlinie (Mitte) | Oberkante | Länge ab Korpusfront |
|---|---|---|---|---|---|---|
| S1 innen · M2 zur rechten Sektion | links | C1 bzw. C2 (170 kg) | 0 | 38 | 76 | 870 |
| | | D1 bzw. D2 (80 kg) | 81 | 107,5 | 134 | 850 |
| S2 innen · M1 zur linken Sektion | rechts | C2 bzw. C1 (170 kg) | 0 | 38 | 76 | 870 |
| | | D2 bzw. D1 (80 kg) | 81 | 107,5 | 134 | 850 |
| M1 zur Mitte | links | D3 (80 kg) | 163 | 189,5 | 216 | 850 |
| | | C3 (170 kg) | 221 | 259 | 297 | 870 |
| M2 zur Mitte | rechts | D3 (80 kg) | 163 | 189,5 | 216 | 850 |
| | | C3 (170 kg) | 221 | 259 | 297 | 870 |

Der Wandkörper ist 302 mm hoch (Oberkante B1 bis Unterkante T1). Seine Unterkante zwischen den Zapfen ist die
Oberkante B1, die Maße gelten also für die lose Wand und für den verleimten Korpus.

## Akzeptanzkriterien

1. **Quelle:** Alle Lagen kommen aus den Schienenteilen `E-*` und den Wandteilen des Modells. Welche Schiene zu welcher
   Fläche gehört, ergibt sich aus der Lage in x. Kein Schienenmaß steht fest in `zeichnungen.py`. `parameter.json`
   und `modell.py` bleiben unverändert.
2. **Ansicht:** Jede der sechs Flächen ist so gezeichnet, wie man frontal auf sie schaut, seitenrichtig nach der
   Tabelle. An jeder Ansicht stehen groß „Heckklappe / Korpusfront“ und „Rückwand R1“ am jeweiligen Ende, und die
   Überschrift nennt Kürzel, Langname und Seite (z. B. „M1 · Trennwand links · Seite zur Mitte“).
3. **Inhalt je Fläche:** Wandkontur mit Zapfen; die Schienen als gefüllte Rechtecke (Füllung hell genug für die
   Schrift) mit Beschriftung (Element mit Langname, Schienentyp, Traglast, Länge); die Lochlinie jeder Schiene als
   Strichpunktlinie. Auf S1/S2 zusätzlich die Seillöcher und die Lage von R1. Auf M1/M2 die Schienen der Gegenseite
   gestrichelt ohne Füllung, als „Gegenseite“ beschriftet, und der Strich 150 mm über B1 aus §H1.
4. **Maße je Fläche:** von der Oberkante B1 aus jeweils Unterkante, Lochlinie und Oberkante jeder Schiene als Maße
   ab derselben Bezugslinie (nicht nur als Kette), die Abstände zwischen den Schienen und zu T1 sowie Länge und
   Bündigkeit: vorn 0 zur Korpusfront, hinten der Rest bis zur Hinterkante des Wandkörpers. Die Bezugslinie
   „Oberkante B1 = 0“ ist hervorgehoben. Halbe Millimeter erscheinen als „107,5“, nicht gerundet.
5. **Hinweise auf den Blättern** (kurz, aus §H1): Maße ab Oberkante B1, nicht ab Zapfenende; Schienenkörper vorn bündig,
   der Hebel (ca. 30 mm) steht vor; paarweise mit Abstandsklotz auf gleiche Höhe lehren; vorderste zwei Bohrungen
   M6 × 30 durchgeschraubt (V9), übrige Schrauben höchstens 16 mm lang (V2 bzw. V18). Einzelne Lochpositionen
   längs der Schiene **nicht** zeichnen: Sie sind nicht gemessen, dazu der Hinweis „Löcher von der Schiene abbohren“.
6. **Blattfolge:** Die neuen Blätter kommen ans Ende (15–17), die Nummern 1–14 bleiben. Alle Blätter zeigen
   „von 17“. Die Blattliste auf „Bezeichnungen“ nennt die neuen Blätter und läuft nicht in den Schriftkopf
   (Idee 0016). Achtung: `BLATT_ELEMENTE` und die Bohrplan-Nummern sind aus `BLATT_GESAMT` abgeleitet.
7. **Ausgabe:** `.venv/bin/python modell/zeichnungen.py --png` läuft für beide Eckvarianten, SVG und
   `werkzeichnungen.pdf` (17 Seiten) sind neu erzeugt. Sichtprüfung der neuen PNGs: keine Beschriftung überlappt eine
   andere oder den Schriftkopf, alle Werte stimmen mit der Sollwerttabelle überein.
8. **Viewer:** Reiter „Statisch“ hat drei neue Einträge im Auswahlfeld, im Stil der vorhandenen, z. B. „Schienenplan
   Seitenwände (S1/S2) — Höhen ab Bodenplatte“. Sie laden in beiden Varianten, die Konsole bleibt ohne Fehler.
9. **Doku:** `README.md` (Einleitung, Blatt-Tabelle, „alle 11 Blätter“ → 17), `List_of_Materials.md` §H1 (Verweis auf
   die Blätter bei der Montagetabelle, deren Werte bleiben), `AGENTS.md` (Blattzahl, Liste der Blätter).
10. `python3 modell/modell.py` meldet weiter 0 offene Überschneidungen. DXF-Dateien ändern sich nicht.

Weicht ein Modellwert von der Sollwerttabelle ab: nichts anpassen, „Klärung nötig“ setzen.

## Offene Fragen

Keine. Drei Blätter statt einem, weil sechs Flächen mit Maßen in 1:5 nicht lesbar auf ein A3 passen (Director, 2026-12-13).

## Umsetzung

**2026-12-13, Runner**

- `modell/zeichnungen.py`: `zeichne_schienenplan()` / `zeichne_schienenflaeche()`; `schienen_an()` ordnet die Schienen
  allein über die Lage in x der Wandfläche zu und leitet daraus die Blickrichtung ab. Blattnummern über
  `BLATT_ELEMENTE`, `BLATT_BOHRPLAN`, `BLATT_SCHIENEN`; Blattliste auf „Bezeichnungen“ jetzt dreizeilig.
- `docs/zeichnungen/`: alle Blätter neu („von 17“), je Variante `schienen-s1-s2`, `schienen-m1`, `schienen-m2`, PDF neu.
- `index.html`: drei neue Einträge im Reiter „Statisch“. `README.md`, `List_of_Materials.md` §H1, `AGENTS.md` nachgezogen.

**Test:** `modell.py` 0 offene Überschneidungen (unverändert), `zeichnungen.py --png` und `cnc.py` laufen durch.

**Kriterien:**

- 1–5: an den PNGs geprüft (alle drei Blätter, beide Varianten), alle Werte gleich der Sollwerttabelle, auch direkt
  aus dem Modell ausgelesen. `parameter.json` und `modell.py` unverändert. Der Strich 150 mm (§H1) steht als Konstante
  im Skript, weil er kein Modellmaß ist; das Skript bricht ab, falls er die Schienen beider Seiten nicht mehr trennt.
- 6–7: beide PDFs haben 17 Seiten, Blattliste endet links vom Schriftkopf, keine Überlappung auf den neuen Blättern.
- 8: im Headless-Chrome geladen, alle drei Blätter in beiden Varianten, keine Skriptfehler (nur das fehlende
  `favicon.ico` des lokalen Testservers).
- 10: Geometrie aller 26 neu geschriebenen DXF mit dem alten Stand verglichen: gleich. Nur Zeitstempel und IDs waren
  neu, deshalb `docs/cnc/` auf den alten Stand zurückgesetzt.

**Nicht geprüft:** Papierausdruck.

**Nebenbei gefunden:** [0020](0020-box-bretter-seilloch-masse.md).
