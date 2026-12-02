# 0008: Makerspace-Karte: OSM-Sperre „Access blocked“ prüfen und lösen

Status: Agent Ready · Value: 9 · Stand: 2026-12-02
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
