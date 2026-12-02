# 0011: Sitze im Viewer auf Plausibilität prüfen und korrigieren

Status: Agent Ready · Value: 7 · Stand: 2026-12-02
Quelle: Auftrag 2026-12-02 („nochmal checken, was auffällt, fixen“)
Berührt: index.html
Konflikte: –
Hängt ab von: Idee 0010

## Idee

Nach Idee 0010 alle Sitze (vorn und hinten, jede Stellung) noch einmal prüfen. Der Nutzer hat ausdrücklich erlaubt,
Auffälliges gleich zu korrigieren, im Rahmen der Regeln unten. Schon aufgefallen (im Code gelesen):

- Sitzfläche hinten: umgeklappt 700 mm tief ab z = 900 (Box-Ende), hochgeklappt 500 mm tief ab z = 1010.
- Lehne hinten: umgeklappt 80 mm dick und 700 mm lang, hochgeklappt 90 mm dick.
- Kopfstützen hinten schweben 30 mm über der Lehne und enden 110 mm höher als vorn (960 / 850 mm).
- Vordersitze: Sitzfläche schwebt 150 mm über dem Ladeboden, ohne Unterbau.

## Akzeptanzkriterien

1. **Fest, nicht ändern:** alle Werte in `fahrzeug` (`modell/parameter.json`), `modell/`, Oberkante der umgeklappten
   Lehne 310 mm, Rückseite der hochgeklappten Lehne bei 920 mm, Lage der Vordersitze bei 2000 mm, Hülle, Box, Bretter,
   Sitzfläche vorn 250 mm (vom Bauherrn gesetzt). Sitzfläche hinten bleibt in beiden Stellungen 230 mm.
2. **Gleiches Teil, gleiche Maße:** Dicke und Breite der Lehne hinten sowie Höhe, Tiefe und Lage der Sitzfläche stimmen
   in beiden Stellungen überein, jeweils aus einer gemeinsamen Größe. Unter F1 bleibt die umgeklappte Lehne als
   Auflage bis zum selben Ende wie heute (z = 1600). Wo ein echtes Klappen das unmöglich macht, bleibt die Abweichung und
   wird begründet.
3. Kopfstützen sitzen auf der Lehne oder haben sichtbare Stangen. Vordersitze schweben nicht. Sitze ragen nicht
   ineinander, durch Dach, Wände, Box oder Klappbretter. Das gilt in allen fünf Modi und allen Stellungen des Knopfs „Rücksitze“.
   Unter F1 bleiben die 10 mm Spalt.
4. Platzhaltermaße gegen eine Quelle zum Caddy Mk3 geprüft (Webseite mit Link), soweit zu finden. Weichen sie deutlich ab
   (über 50 mm) und die Quelle ist eindeutig: anpassen. Keine Quelle: lassen und „keine Quelle“ notieren. Nichts raten.
5. Platzhalter bleiben im Kommentar als Platzhalter gekennzeichnet, Werte aus einer Quelle mit Quelle.
6. „Umsetzung“: Tabelle mit jedem Fund, vorher / nachher, Grund und „behoben“ / „gelassen“. Alle Modi im Browser von
   der Seite und von hinten angesehen. Keine Konsolenfehler.
7. Verlangt eine Korrektur, etwas aus Punkt 1 zu ändern: nicht ändern, als Frage notieren, den Rest fertig machen.

## Offene Fragen

## Umsetzung
