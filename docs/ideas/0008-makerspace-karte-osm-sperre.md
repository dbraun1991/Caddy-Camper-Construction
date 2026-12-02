# 0008: Makerspace-Karte: OSM-Sperre „Access blocked“ prüfen und lösen

Status: Umgesetzt · Value: 9 · Stand: 2026-12-02
Quelle: Hauptsitzung 2026-12-02 (Wunsch: prüfen, was prüfbar ist, und eine Lösung)
Berührt: makerspaces/karte.js, makerspaces/index.html, makerspaces/starten.sh (neu)
Konflikte: ADR 0040 (Kacheln live von OSM) — gelöst: OSM bleibt, ein anderer Anbieter gehört nicht zu dieser Idee
Hängt ab von: Idee 0007

## Idee

Beim Nutzer zeigt die Karte „Access blocked“ mit Hinweis auf die Nutzungsregeln von OSM. Vermutung: Die Seite wurde in
Firefox per `file://` geöffnet, dann fehlt der Referrer. Das ist nicht bestätigt. Prüfen und so lösen, dass ein einziger
Start genügt.

**Achtung:** `makerspaces/` ist in der `.gitignore`. Git kann hier nichts zurücksetzen: vor jeder Änderung die Dateien
nach `.runner/backup/0008/` kopieren und diese Kopien zum Zurücksetzen nehmen. Den Ordner nicht mit `git add -f` aufnehmen.

## Akzeptanzkriterien

1. Geprüft und in „Umsetzung“ als Tabelle notiert: Firefox und Chrome, jeweils `file://` und `http://localhost`, mit
   frischem Profil. Je Fall: Karte da oder gesperrt, gesendeter Referrer, HTTP-Status, Wortlaut der Sperre. Nur die echte
   Seite in echten Browsern laden, wenige Aufrufe.
2. Aktuelle Regeln (https://operations.osmfoundation.org/policies/tiles/) lesen und jede Anforderung, die die Seite
   betrifft, mit „erfüllt“ / „nicht erfüllt“ notieren.
3. Die Seite sendet über `http://localhost` sicher einen Referrer (`referrerPolicy: 'strict-origin-when-cross-origin'`
   an der Kachelebene). Keine Referrer-Sperre in der Seite.
4. `makerspaces/starten.sh`: ein Aufruf, aus jedem Ordner, startet den lokalen Server nur auf `127.0.0.1`, öffnet die
   Seite im Standardbrowser, beendet sich mit Strg+C. Ist Port 8000 belegt, nimmt es den nächsten freien.
5. Über `file://` erscheint statt der Sperrbilder ein klarer Hinweis mit diesem Aufruf; OSM wird dann nicht angefragt.
   Liste, Filter und Pins gehen weiter.
6. Keine Umgehung: kein gefälschter Referrer oder User-Agent, kein Proxy, kein Vorabladen, keine Tarnung.
7. Nach der Änderung zeigt `starten.sh` in Firefox und Chrome echte Kartenbilder (Bildschirmfoto angesehen, keine Sperrbilder).
   Gelingt das nicht: `Klärung nötig` mit dem Befund und 2–3 anderen Kartenanbietern (Regeln, Kosten, Schlüssel nötig?).
   Nicht selbst wechseln.

## Offene Fragen

## Umsetzung

Runner, 2026-12-02.

**Ursache bestätigt:** Firefox sendet beim Öffnen per Doppelklick (`file://`) keinen Referrer. Der Referrer sagt OSM, von
welcher Seite die Anfrage kommt. Ohne ihn schickt OSM an Firefox Sperrbilder.

**Geändert:** (der Ordner `makerspaces/` ist nicht in git, also auch nicht im Commit)

- `makerspaces/karte.js`: Referrer-Einstellung an der Kachelebene. Bei `file://` keine Anfrage an OSM, dafür ein Hinweis.
- `makerspaces/starten.sh`: neu, startet Server und Browser.
- `makerspaces/index.html`: keine Änderung nötig.

### Messung vor der Änderung

Chrome 158 und Firefox 161, je frisches Profil, ohne sichtbares Fenster, je 16 Kacheln pro Aufruf.

| Browser | Aufruf | Karte | Referrer | HTTP-Status | Wortlaut der Sperre |
|---|---|---|---|---|---|
| Chrome | `file://` | da | keiner | 200 | – |
| Chrome | `http://localhost` | da | `http://localhost:8000/` | 200 | – |
| Firefox | `file://` | gesperrt | keiner | 200 | „403 Access blocked. App is not following the tile usage policy of OpenStreetMap's volunteer-run servers: http://osm.wiki/Blocked“ |
| Firefox | `http://localhost` | da | `http://localhost:8000/` | 200 | – |

Das Sperrbild zeigt „403“, der echte Status ist aber 200. Warum Chrome ohne Referrer durchkommt, ist nicht geklärt.

### Regeln von OSM (gelesen 2026-12-02)

| Anforderung | Stand nach der Änderung |
|---|---|
| Richtige Adresse, nur HTTPS | erfüllt |
| „© OpenStreetMap contributors“ sichtbar | erfüllt |
| Gültiger User-Agent | erfüllt (der des Browsers) |
| Referrer wird gesendet | erfüllt über `localhost`; bei `file://` keine Anfrage |
| Keine Sperre des Referrers | erfüllt |
| Kacheln zwischenspeichern, kein „no-cache“ | erfüllt (Standard der Browser, nicht eigens gemessen) |
| Kein Vorabladen, kein Offline-Speichern | erfüllt |
| Keine Tarnung | erfüllt |
| Keine Urheberrechtsverletzung fördern | erfüllt |
| Empfohlen: Adresse ohne Update austauschbar | nicht erfüllt (steht fest in `karte.js`) |
| Empfohlen: Link „Kartenfehler melden“ | nicht erfüllt |
| Empfohlen: Kontaktadresse | nicht erfüllt (Seite ist nur lokal) |
| Empfohlen: HTTP/2 oder HTTP/3 | nicht gemessen (macht der Browser) |

### Kriterien

1. Messung: siehe Tabelle.
2. Regeln: siehe Tabelle.
3. In beiden Browsern gemessen: Alle 16 Kacheln senden den Referrer `http://localhost:8001/`.
4. Aus `/tmp` gestartet, nur auf `127.0.0.1`. Port 8000 war belegt, es nahm 8001. Strg+C im Terminal beendet sauber. Der Aufruf des Browsers wurde mit einem Ersatzprogramm geprüft, nicht mit dem echten Standardbrowser.
5. Beide Browser bei `file://`: 0 Anfragen an OSM, Hinweis da, 13 Pins, Filter geht.
6. Nichts umgangen.
7. Firefox und Chrome über den Server von `starten.sh`: echte Kartenbilder, Bildschirmfotos angesehen.

Test: `python3 modell/modell.py` läuft, weiterhin 0 Überschneidungen.
