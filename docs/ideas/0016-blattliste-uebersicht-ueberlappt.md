# 0016: Blattliste auf dem Übersichtsblatt läuft in den Schriftkopf

Status: In Arbeit (Runner, 2026-12-11 16:07) · Value: 4 · Stand: 2026-12-11
Quelle: Runner, 2026-12-11, bei Idee 0015 (Folge von Idee 0012)
Berührt: modell/zeichnungen.py, docs/zeichnungen/
Konflikte: –
Hängt ab von: –

## Idee

Seit Idee 0012 (Blatt 14 „Bohrplan Rückwand R1“) ist die Zeile „Blätter: 1 Bezeichnungen · 2–4 Ansichten … · 14 Bohrplan
R1 (1:10)“ unten auf Blatt 1 „Bezeichnungen“ so lang, dass sie in den Schriftkopf rechts unten hineinläuft
(`zeichne_uebersicht()`, Text bei x 25, y 14). Die Zeile kürzer fassen oder auf zwei Zeilen umbrechen.

## Akzeptanzkriterien

- Die Blattliste unten auf Blatt 1 „Bezeichnungen“ (`zeichne_uebersicht()`) überlappt den Schriftkopf nicht mehr,
  weder in `gezapft` noch in `stumpf` (Sichtprüfung am SVG/PNG, `--png`).
- Alle 14 Blätter stehen weiter mit Nummer, Name und Maßstab in der Liste (auf zwei Zeilen umbrochen oder kürzer
  gefasst, ohne ein Blatt wegzulassen).
- Der Text bleibt innerhalb des Zeichnungsrahmens und überlappt keine andere Beschriftung auf Blatt 1.
- Die Zeichnungen sind für beide Eckvarianten neu erzeugt, inklusive `werkzeichnungen.pdf`
  (`.venv/bin/python modell/zeichnungen.py`).
- Am Modell ändert sich nichts. `python3 modell/modell.py` läuft, und die Zahl der Überlappungen bleibt gleich.

## Offene Fragen

Keine.

## Umsetzung

(trägt der Runner ein)
