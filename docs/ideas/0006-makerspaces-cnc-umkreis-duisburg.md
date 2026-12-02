# 0006: Makerspaces mit CNC-Fräse im Umkreis von 100 km um Duisburg

Status: Umgesetzt · Value: 8 · Stand: 2026-12-02
Quelle: Diktat 2026-12-02
Berührt: Einkaufsliste.md, AGENTS.md
Konflikte: –
Hängt ab von: –

## Idee

Die Urbanisten (Dortmund) haben geantwortet: Ihre CNC-Fräse ist **noch nicht für Externe nutzbar**.
Gesucht sind deshalb Makerspaces, FabLabs und offene Werkstätten mit CNC-Fräse im Umkreis von
100 km um Duisburg, für den CNC-Auftrag Schubladen + C1–C3 (`docs/cnc/schubladen/`).
Reine Recherche (Web), kein Modell- oder Viewer-Umbau.

## Akzeptanzkriterien

1. Websuche im Umkreis von 100 km Luftlinie um Duisburg: Ruhrgebiet, Niederrhein, Düsseldorf, Köln/Bonn,
   Bergisches Land, Münsterland, Aachen (Grenzfall) und der niederländische Grenzraum
   (z. B. Venlo, Nijmegen, Arnhem, Eindhoven). Entfernung je Treffer nachrechnen, weiter Entferntes weglassen.
2. Neuer Abschnitt „Makerspaces mit CNC-Fräse (Umkreis 100 km)“ in `Einkaufsliste.md` §1, bei
   „Option: CNC-Fräsen statt Zuschnitt“, mit Recherchedatum und einer Tabelle, je Treffer: Name mit Link,
   Ort, ca. Entfernung ab Duisburg (Luftlinie), Fräse/Modell, Arbeitsfläche in mm, Holz/18-mm-Multiplex erlaubt,
   Zugang für Externe (Mitgliedschaft, Einweisung, Betreuung), Kosten, Kontakt, offene Punkte.
3. Je Treffer eine Einschätzung „passt / passt nicht / unklar“. Maßstab: Das längste Teil misst 870 mm, das
   breiteste 386 mm, nötig sind also ca. 900 × 420 mm Arbeitsfläche, Material 18 mm (Vorzuschnitt möglich,
   siehe `docs/plattenoptimum/`). Kleinere Fräsen in einer kurzen Liste „zu klein“ nennen.
4. Nur belegte Angaben: was auf keiner Webseite steht, heißt „nicht angegeben“. Nichts raten. Die Quelle
   ist die Seite des Betreibers, Verzeichnisse (fablabs.io, offene-werkstaetten.org …) nur als Hinweis,
   und so gekennzeichnet. Geschlossene oder seit Längerem inaktive Orte kennzeichnen.
5. Tabelle nach Eignung sortiert, danach nach Entfernung. Darunter die höchstens drei besten Kandidaten
   mit je einem Satz Begründung. Das bestehende HRW FabLab (Bottrop) dabei mit prüfen und dort einordnen.
6. **Niemanden kontaktieren**, keine Formulare, keine E-Mails, keine Anmeldungen. In Suchanfragen keine
   persönlichen Daten.
7. `AGENTS.md`, Abschnitt „CNC job not placed yet“ (englisch): Urbanisten haben abgesagt (Antwort gemeldet
   2026-12-02, Fräse noch nicht für Externe nutzbar), Verweis auf die neue Tabelle.
8. Modell, Zeichnungen und DXF bleiben unverändert, die Überschneidungszahl von `modell/modell.py` ebenso.

## Offene Fragen

## Umsetzung

Runner, 2026-12-02.

- `Einkaufsliste.md` §1: neuer Abschnitt mit 13 Treffern, besten Kandidaten, „zu klein“, „fällt weg“, „nicht prüfbar“.
- `AGENTS.md`, „CNC job not placed yet“: Absage der Urbanisten und Verweis auf die Tabelle.

Test: `python3 modell/modell.py` läuft, weiterhin 0 Überschneidungen.

Kriterien:

1. Suche in allen genannten Regionen, dazu drei Verzeichnisse. Luftlinie aus Koordinaten gerechnet; Siegen (108 km) und Maastricht weggelassen.
2. Abschnitt mit Datum und allen geforderten Spalten vorhanden.
3. Einschätzung je Treffer; „zu klein“-Liste vorhanden (Eindhoven nur nach dem Wort „Small“, ohne Maß).
4. Fehlendes heißt „nicht angegeben“; Angaben Dritter sind als „Hinweis“ markiert.
5. Sortiert: passt, dann unklar, je nach Entfernung. Bottrop eingeordnet.
6. Niemand kontaktiert, keine Formulare, keine persönlichen Daten in Suchanfragen.
7. Erledigt.
8. Modell, Zeichnungen und DXF unverändert (git).

Nicht geprüft: Geräteseite Kamp-Lintfort (nicht erreichbar) und die unter „Nicht prüfbar“ genannten Orte. Das fablabs.io-Verzeichnis war nur teilweise ladbar.
