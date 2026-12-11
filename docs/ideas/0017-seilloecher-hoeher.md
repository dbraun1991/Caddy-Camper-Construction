# 0017: Seillöcher in S1/S2 höher setzen, über die Schubladenschiene

Status: Agent Ready · Value: 7 · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: Löcher höher, damit sie nicht mit den Schienen kollidieren können; noch nichts gebohrt) → [ADR 0016](../adrs/0016-rear-lashing-eyes-carry-the-hold-down.md), Nachtrag 2026-12-11, Punkt „Hole position“
Berührt: modell/parameter.json, modell/modell.js, modell/zeichnungen.py (nur falls nötig), docs/zeichnungen/, List_of_Materials.md, README.md, AGENTS.md
Konflikte: –
Hängt ab von: Idee 0014 (umgesetzt)

## Idee

Die Seillöcher von Idee 0014 liegen bei y 115 und 215 über dem Ladeboden (z 866). Das untere Loch liegt auf Höhe der
Schubladenschiene (y 99–152) und nur 6 mm hinter ihrem Ende (z 850). Sitzt die von Hand montierte Schiene ein paar
Millimeter weiter Richtung R1, läuft sie ins Loch. Neu liegen beide Löcher über der Schiene, bei **y 180 und 280**.
Dann hängt der Abstand nur noch von der Höhe ab. In S1/S2 ist noch nichts gebohrt, es ändern sich also nur Plan und Doku.

## Akzeptanzkriterien

1. `modell/parameter.json`, Block `verankerung`: `hoehen` = [180, 280]. `z`, `durchmesser` und die Abstandsregeln
   bleiben gleich. Die `_z`- bzw. `_hoehen`-Hinweise sind angepasst, falls sie die alte Lage begründen.
2. `python3 modell/modell.py` läuft ohne Abbruch durch `_seilloecher()`. Die Zahl der Überschneidungen steigt nicht.
   `modell/modell.js` ist neu erzeugt. Unter „Umsetzung“ stehen die neuen gemessenen Mindestabstände je Seite, wie bei
   Idee 0014 (erwartet etwa: Schubladenschiene 18 in der Höhe, Oberkante 30). Bricht die Prüfung ab: **nicht** selbst
   verschieben, sondern „Klärung nötig“ setzen, mit den Abständen.
3. Zeichnungen: Auf `brett-s-m` und „Box-Bretter“ stehen die Löcher an der neuen Stelle, bemaßt ab Unterkante und
   Hinterkante (erwartet: Kette ab Unterkante des Wandkörpers 162 / 100, 34 ab Hinterkante). Keine Bemaßung
   überlappt eine andere Beschriftung. `.venv/bin/python modell/zeichnungen.py` läuft für beide Eckvarianten, das PDF
   ist neu erzeugt.
4. Viewer: Die Löcher in S1/S2 sitzen an der neuen Stelle (sie kommen aus `modell.js`, `index.html` sollte keine
   Änderung brauchen). Die Konsole bleibt ohne Fehler.
5. `List_of_Materials.md`:
   - §H5 Punkt 1: neue Lage (34 mm vor der Hinterkante, 162 und 262 mm über der Unterkante des Wandkörpers, also
     180/280 mm über dem Ladeboden). Der Satz zum Abstand zu den Schienen bleibt wahr.
   - V3, Seilstreifen-Regel: Die Eckwinkel bleiben aus z 850–882 **ab 165 mm Höhe** heraus (unterer Lochrand 170
     minus 5 mm). Der Bezug auf ADR 0016 bleibt.
   - Weitere Stellen mit 115/215 oder „ab 95 mm Höhe“ ebenfalls nachziehen (mit `grep` suchen, außer in
     `docs/ideas/0014-*` und in ADRs).
6. `README.md` und `AGENTS.md`: nur anpassen, wo die alten Höhen genannt sind.
7. In keiner DXF stehen Löcher. CNC-Dateien höchstens mit neuem Zeitstempel.

## Offene Fragen

Keine. ADR 0016 ist schon nachgetragen (Director, 2026-12-11).

## Umsetzung

(trägt der Runner ein)
