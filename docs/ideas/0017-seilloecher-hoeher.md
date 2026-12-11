# 0017: Seillöcher in S1/S2 höher setzen, über die Schubladenschiene

Status: Umgesetzt · Value: 7 · Stand: 2026-12-11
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

2026-12-11, Runner.

- **Modell:** `modell/parameter.json` → `verankerung.hoehen` = [180, 280]. `_hoehen` sagt jetzt, warum beide Löcher über
  der Schubladenschiene (y 99–152) liegen. `z` 866, Ø 20 und die Abstandsregeln sind unverändert. `modell/modell.js` ist neu erzeugt.
- **Gemessene Mindestabstände je Seite** (S1 = S2, Lochrand in der Wandebene, aus `seilloecher.abstaende`): R1 6,0 ·
  Schublade D1/D2 9,5 · Schubladenschiene 22,25 (in der Höhe allein 18, dazu 16 in z, weil die Schiene bei z 850 endet) ·
  Kante hinten 24 · Kante oben 30 · Zapfen S-Z3o / R1-Z…o 33,1 · Sitzbrettschiene 76 · Sitzbrett C1/C2 86,5 ·
  Wangen 104,5 · Kante unten 152. Die Prüfung in `_seilloecher()` bricht nicht ab.
- **Zeichnungen:** Die Löcher kommen über `zeichne_seilloecher()` aus dem Modell. `brett-s-m` (1:5) zeigt beide
  Varianten mit der Kette 162 / 100 ab Unterkante des Wandkörpers und 34 ab Hinterkante. Auf „Box-Bretter“ (1:10, nur
  `gezapft`) lag das 34er-Maß über dem oberen Loch jetzt auf der Oberkante bzw. den Zapfenlinien. Deshalb hat
  `modell/zeichnungen.py` eine Änderung: Das Maß sitzt dort unter dem oberen Loch, zwischen den beiden Löchern
  (`abstand_u` −6 statt 6). Die Zahl steht wie vorher mittig über der Hinterkante und überlappt keine Beschriftung.
  Beide Eckvarianten und die PDFs sind neu erzeugt. Sichtprüfung an den PNGs (`--png`).
- **Doku:** `List_of_Materials.md` §H5 Punkt 1: 162/262 über der Unterkante des Wandkörpers = 180/280 über dem Ladeboden,
  „beide über der Schubladenschiene“. Der Satz zum Abstand zu Schienen, Schublade, Brett und R1 (≥ 5 mm, Modellprüfung)
  bleibt wahr. V3: Seilstreifen z 850–882 **ab 165 mm Höhe**. `grep` nach 115/215/„95 mm“ findet sonst nur noch
  0014, ADRs und nicht verwandte Werte (Scharnierband 115, Zeichnungslage). In `README.md` und `AGENTS.md` stehen
  keine Höhen, deshalb sind sie unverändert.
- **CNC:** `cnc.py` kennt keine Seillöcher, die DXF sind nicht betroffen und nicht neu erzeugt.

Prüfung:
1. `parameter.json` wie gefordert, siehe oben.
2. Selbsttest `python3 modell/modell.py`: 112 Teile, 0 Überschneidungen (+ 70 gewollte), wie vorher.
3. PNG-Sichtprüfung von `brett-s-m` (gezapft, stumpf) und „Box-Bretter“ (gezapft). In der Variante `stumpf` zeigt
   „Box-Bretter“ keine Seillöcher. Das war schon vorher so (die Wände dort haben keinen Rohzuschnitt), deshalb gibt
   es dazu die neue Rohidee 0018.
4. Viewer headless in Chrome (CDP): `lochBrett()` für S1/S2, Strahlen quer durch die Wand. Bei y 180 und 280 (z 866)
   trifft der Strahl nichts (Loch), bei den alten Stellen 115/215 trifft er Holz. Keine Konsolenfehler oder -warnungen.
   Das Bild selbst habe ich nicht angesehen.
5. `List_of_Materials.md` nachgezogen, siehe oben.
6. `README.md` und `AGENTS.md`: keine alten Höhen, keine Änderung.
7. Keine DXF geändert.
