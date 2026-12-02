# 0011: Sitze im Viewer auf Plausibilität prüfen und korrigieren

Status: Umgesetzt · Value: 7 · Stand: 2026-12-02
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

Runner, 2026-12-02. Geändert: `index.html`. Maße in mm, z = Abstand vom Heck.

### Funde

| Fund | vorher | nachher | Grund | Stand |
|---|---|---|---|---|
| Sitzfläche hinten, Lage und Tiefe | umgeklappt z 900–1600, hochgeklappt z 1010–1510 | beide z 920–1500 | gleiches Teil | behoben |
| Lehne hinten, Dicke | umgeklappt 80, hochgeklappt 90 | beide 80 | gleiches Teil; 80 ergibt mit 230 die gemessenen 310 | behoben |
| Breite von Lehne und Sitzfläche | zweimal einzeln berechnet | eine gemeinsame Größe, weiter 1090 | gleiches Teil | behoben |
| Hochgeklappte Lehne | ging bis zum Ladeboden | steht auf der Sitzfläche (230–750) | Sitzfläche liegt jetzt auch darunter | behoben |
| Umgeklappte Lehne, hinteres Ende | z 900 | z 920 | gemessene Ladetiefe | behoben |
| Umgeklappte Lehne, Länge | 700 | 680, hochgeklappt 520 | F1 braucht die Auflage bis z 1600 | gelassen |
| Kopfstützen hinten | schweben 30 über der Lehne, enden bei 960 | sitzen auf der Lehne, enden bei 930 | Spalt | behoben |
| Kopfstützen hinten höher als vorn | 110 | 80 | Platzhalter, keine Quelle | gelassen |
| Vordersitze | schweben 150 | Unterbau bis zum Ladeboden | schwebten | behoben |
| Knopf „Rücksitze“ im Schlaf-, Bank- und Packmodus | Lehne ging durch F1 und Matratze | Knopf überspringt „hochgeklappt“ | F1 liegt dort | behoben |

### Quellen

- Höhe der umgeklappten Bank: rund 320 ([Forum, Nutzerangabe zum Caddy 3 Maxi](https://www.hochdachkombi.de/threads/unterschied-hoehe-umgelegter-ruecksitzbank-caddy-3-4.18814/), im Suchergebnis gelesen, Seite nicht geöffnet). Passt zu den gemessenen 310.
- Sitztiefe, Lehnenhöhe, Lehnendicke, Sitzbreite, Kopfstützen, alle Vordersitzmaße: **keine Quelle** in drei Suchen. Deshalb gelassen.

### Kriterien

1. Feste Werte und `modell/` unverändert.
2. Gemeinsame Größen für beide Stellungen. Einzige Abweichung: Länge der umgeklappten Lehne (siehe Tabelle).
3. Überschneidungen in einer Prüfkopie berechnet: fünf Modi, alle erreichbaren Stellungen des Knopfs, 0 Treffer. Spalt unter F1 bleibt 10.
4. Siehe „Quellen“.
5. Kommentare nennen gemessene Werte und Platzhalter.
6. Alle fünf Modi in Chrome (ohne sichtbares Fenster) von hinten und von der Seite angesehen. Keine Konsolenfehler. Der neue Unterbau der Vordersitze ist auf den Bildern hinter der Hülle kaum zu sehen; seine Lage ist nur berechnet.
7. Keine Frage offen: kein fester Wert musste geändert werden.

Für die Hauptsitzung: Der Knopf verhält sich anders. Die README nennt alle drei Stellungen ohne diese Einschränkung.

Test: `python3 modell/modell.py` läuft, weiterhin 0 Überschneidungen.
