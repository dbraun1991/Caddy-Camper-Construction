# 0007: Lokale HTML-Seite: Makerspaces als Liste und OpenStreetMap-Karte

Status: Umgesetzt · Value: 8 · Stand: 2026-12-02
Quelle: Diktat 2026-12-02
Berührt: makerspaces/ (neu: index.html, daten.js, karte.js, stil.css, leaflet/), README.md, AGENTS.md, Einkaufsliste.md
Konflikte: –
Hängt ab von: Idee 0006

## Idee

Die Ergebnisse aus Idee 0006 als lokale Seite: Liste und Karte auf einer Seite, mit Filtern, in einem eigenen
Ordner. Vorbild für die Karte ist Triathlonium (`../Triathlonium/src/map.js`, nur lesen, dort nichts ändern).
Entscheidung: [ADR 0040](../adrs/0040-makerspace-map-page-leaflet-osm.md).

## Akzeptanzkriterien

1. Eigener Ordner `makerspaces/` mit `index.html`, kein Build-Schritt, kein npm, alle Texte deutsch. Leaflet 1.9.4
   liegt samt Lizenz im Ordner (Kopie aus `../Triathlonium/node_modules/leaflet/`). Kein CDN.
2. Daten in `daten.js` (per `<script src>`): die 13 Orte der Tabelle in `Einkaufsliste.md` §1, dazu „zu klein“
   (2) und Die Urbanisten als „fällt weg“. Die übrigen weggefallenen und nicht prüfbaren Orte kommen nicht auf die Seite.
   GarageLab/Maschinendorf: ein Eintrag, außer die Webseiten zeigen verschiedene Adressen, dann zwei.
3. Je Ort Adresse und Koordinaten: Adresse von der Betreiberseite (sonst „Hinweis“ mit Quelle), Koordinaten passend zur
   Adresse. Nicht findbar: Ortsmitte, auf der Seite mit „Lage ungefähr“ gekennzeichnet.
4. Breiter Bildschirm: Liste links, Karte rechts, gleichzeitig sichtbar. Bis 900 px Breite: Karte oben, Liste darunter.
5. Jeder Listeneintrag zeigt: Name, Ort, Entfernung, Einschätzung (Farbe **und** Wort), Link zur Webseite,
   Ansprechpartner/Kontakt (E-Mail und Telefon anklickbar; Name nur, wenn der Betreiber ihn als Kontakt nennt, sonst
   „nicht angegeben“), Daten der Maschine (Modell, Arbeitsfläche in mm, Holz / 18 mm), Zugang für Externe, Kosten,
   offene Punkte. Die Kennzeichnung „Hinweis“ aus der Tabelle bleibt sichtbar. Nichts raten.
6. Karte: OSM-Kacheln live mit sichtbarem „© OpenStreetMap contributors“, ein Pin je gefiltertem Ort in der Farbe der
   Einschätzung und mit eigener Form je Einschätzung, 🏠 in Duisburg-Mitte, gestrichelte Kreise 25 / 50 / 100 km,
   Zoom und Verschieben, Startausschnitt zeigt alle Pins, Legende. Mausrad zoomt erst nach Klick in die Karte.
7. Liste und Karte sind verknüpft: Klick auf einen Pin hebt den Eintrag hervor und scrollt hin, Klick auf einen
   Eintrag zentriert den Pin und öffnet sein Schild. Auch per Tastatur bedienbar.
8. Filter wirken sofort auf Liste und Karte: Suchtext (Name, Ort, Maschine), Einschätzung (passt / unklar / zu klein /
   fällt weg), höchste Entfernung, Zugang (offen für alle / nur Mitglieder / nicht angegeben), „Arbeitsfläche
   reicht (mind. 900 × 420 mm)“ (ja / unklar / nein). Start: „zu klein“ und „fällt weg“ aus. Sortieren nach Eignung
   oder Entfernung, Anzahl der Treffer, Knopf „Zurücksetzen“. Leeres Ergebnis zeigt einen Hinweis.
9. Seite funktioniert per Doppelklick (`file://`): Liste, Filter und Pins gehen auch ohne Kacheln. Prüfen, ob OSM die
   Kacheln über `file://` liefert. Laden sie nicht, erscheint auf der Seite ein Hinweis mit
   `python3 -m http.server` (samt Adresse); der Kartenaufruf über den lokalen Server muss gehen.
10. Auf der Seite steht das Recherchedatum und „niemand angefragt“. Niemanden kontaktieren.
11. `README.md`: kurzer Verweis. `AGENTS.md` (englisch): Ordner in „Repo structure“, Hinweis: `daten.js` und Tabelle
    gemeinsam ändern. `Einkaufsliste.md`: Link zur Seite beim Abschnitt. Bestehender Viewer und Modell unverändert.

## Offene Fragen

## Umsetzung

Runner, 2026-12-02.

- `makerspaces/`: `index.html`, `daten.js` (16 Orte), `karte.js`, `stil.css`, `leaflet/` (1.9.4 mit Lizenz). **Nicht im Commit:** Commit `53ceb08` hat den Ordner während des Laufs auf „nur lokal“ gesetzt. Die Links in README und Einkaufsliste gehen deshalb nur lokal.
- `README.md`, `AGENTS.md`, `Einkaufsliste.md`: Verweise. In der Tabelle fünf Entfernungen um 1–2 km berichtigt (genauere Koordinaten).

Test: `python3 modell/modell.py` läuft, weiterhin 0 Überschneidungen. Seite in Chrome und Firefox geprüft (ohne Fenster, per Skript und Bildschirmfoto).

Kriterien:

1. Ordner ohne Build, npm und CDN.
2. 13 + 2 + 1 Orte. GarageLab/Maschinendorf: gleiche Adresse, ein Eintrag.
3. Adressen von Betreiberseiten, Kamp-Lintfort und Krefeld (Straße) als „Hinweis“. Alle Koordinaten gefunden, „Lage ungefähr“ nicht nötig.
4. Breit 1400 px und schmal 420 px angesehen.
5. Alle Felder da. Namen nur für Bochum und Kamp-Lintfort (dort als Kontakt genannt).
6. Pins, Kreise, Haus, Legende (schmal eingeklappt) gesehen; Mausrad erst nach Klick: getestet.
7. Klick auf Pin und Eintrag sowie Leertaste auf dem Pin getestet. Enter: nicht eigens getestet (Leaflet-Standard).
8. Suche, Entfernung, Zugang (Mitglieder), Fläche (ja), leeres Ergebnis, Zurücksetzen und alle Einschätzungen getestet. Die Urbanisten erscheinen nur bei Zugang „alle“, weil keine der drei Stufen stimmt.
9. Ergebnis `file://`: Chrome lädt die Kacheln, Firefox bekommt von OSM „Access blocked“. Die Sperre ist im Skript nicht erkennbar, deshalb steht der Hinweis bei `file://` immer da. Über lokalen Server laden beide Browser. Ohne Kacheln: Liste und Pins gehen, Hinweis erscheint.
10. Text steht auf der Seite, niemand kontaktiert.
11. Erledigt, Viewer und Modell unverändert.

Nicht geprüft: Safari und echte Telefone.
