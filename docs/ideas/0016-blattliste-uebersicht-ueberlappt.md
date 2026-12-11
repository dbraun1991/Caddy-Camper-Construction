# 0016: Blattliste auf dem Übersichtsblatt läuft in den Schriftkopf

Status: Umgesetzt · Value: 4 · Stand: 2026-12-11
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

2026-12-11, Runner.

- `modell/zeichnungen.py`, `zeichne_uebersicht()`: Die Blattliste steht jetzt auf zwei Zeilen
  (y 18 und 14, x 25, 2,2 mm). Zeile 1: Blätter 1–8, Zeile 2: Blätter 9–14. Beide enden deutlich
  links vom Schriftfeld, das bei x = BLATT_B − 190 = 230 beginnt. Text und Blattbereiche sind unverändert.
- `docs/zeichnungen/{gezapft,stumpf}/`: alle Blätter und `werkzeichnungen.pdf` neu erzeugt. Bei den anderen Blättern
  ändert sich nur das Rauschen in den Pfaddaten, nicht der Inhalt.

Prüfung:
- Selbsttest: `python3 modell/modell.py` läuft, 0 Überschneidungen (+ 70 gewollte) wie vorher, das Modell ist unverändert.
- Kein Überlappen mit dem Schriftkopf: Sichtprüfung an `bezeichnungen.png` (`--png`) für `gezapft` und `stumpf`. Die zweite
  Zeile endet bei etwa x 145 mm, also weit vor dem Schriftfeld.
- Alle 14 Blätter mit Nummer, Name und Maßstab: 1, 2–4 (1:5), 5 (1:10), 6–8 (1:5), 9–11 (1:5), 12–13 + 14 (1:10).
- Der Text liegt innerhalb des Rahmens. Er überlappt weder die Legende der Isometrie (y 55,5/60) noch die Tabelle (x ≥ 258).
- Die Zeichnungen sind für beide Varianten neu erzeugt, inklusive PDF.
