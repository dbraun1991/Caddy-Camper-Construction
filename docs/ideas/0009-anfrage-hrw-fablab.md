# 0009: Anfragetext für das Anmeldeformular des HRW FabLab

Status: Agent Ready · Value: 9 · Stand: 2026-12-02
Quelle: Auftrag 2026-12-02
Berührt: makerspace-anfrage.txt (neu, nicht in git)
Konflikte: –
Hängt ab von: –

## Idee

Den Text an die Urbanisten (`makerspace-anfrage-vorlage.txt`, nur lokal) für die Anmeldung zum offenen Abend im
HRW FabLab Bottrop anpassen: https://hrw-fablab.de/anmeldung/

Die Dateien `makerspace-anfrage*.txt` enthalten die Telefonnummer und stehen in der `.gitignore`: nicht mit
`git add -f` aufnehmen, Nummer nicht in diese Datei oder in Commits schreiben. `makerspace-anfrage.txt` ist vor dem Lauf
nicht vorhanden; ein Zurücksetzen löscht nur diese Datei, nie die Vorlage.

Gelesen am 2026-12-02 (Anmeldung, offener Abend, FAQ, Geräte):

- Felder: Name*, E-Mail*, Datum* (09.12.2026, 20.01., 27.01., 03.02.2027), weitere Personen, Bereich* (höchstens 2,
  u. a. Holzbereich), „Was möchtest Du tun? (Bitte Genau)“* als einziges Textfeld.
- Offener Abend mittwochs 15:30–19:30, 30 Plätze. Kostenlos, „solange der Materialverbrauch sich in Grenzen hält“;
  das FabLab bittet um eine Dokumentation des Projekts.
- Portalfräse EAS Versatil 2500 im Holzbereich. Nicht angegeben: Nutzung am offenen Abend, Einweisung, eigenes
  Material, CAM, Fräser, Spannen.

## Akzeptanzkriterien

1. `makerspace-anfrage.txt` im Hauptordner, reiner Text (UTF-8), deutsch, „ihr“-Form, im freundlichen Ton der Vorlage.
2. Oben „Ausfüllhilfe“: Bereich = Holzbereich; Name, E-Mail, Datum und weitere Personen trägt der Nutzer selbst ein.
   Darunter, klar abgetrennt, der Text zum Kopieren für „Was möchtest Du tun?“, höchstens 2000 Zeichen.
3. Der Text passt zum Formular: zuerst in ein bis zwei Sätzen, was an der Portalfräse EAS Versatil 2500 gefräst werden soll,
   dann Umfang, dann Fragen. Nichts mehr von Urbanisten, High-Z, 1:1-Betreuung oder Spende.
4. Erhalten: Link zu den DXF mit „Schubladenkästen und Tischbretter (Dropdown links oben)“, DXF-Merkmale, Rest schon
   von Hand gesägt, 24 Teile, längstes 870 mm, Material und Plattenmaße (bringe ich mit), Fräsmeter kurz gefasst,
   Kantenbruch R2 optional, Telefonnummer und Grußformel aus der Vorlage.
5. Fragen, kurz und nummeriert: Portalfräse am offenen Abend nutzbar, Einweisung oder Betreuung nötig? Eigenes Material ok?
   Kosten über „kostenlos“ hinaus bei diesem Umfang? Fräser Ø 6 mm und R2 da, oder mitbringen (Spindel, Spannzange)?
   CAM-Software, passen die DXF (Haltestege fehlen noch)? Opferplatte, Spannen? Reichen 4 Stunden, oder mehrere Abende /
   anderer Termin, oder erst zur Besprechung kommen?
6. Ein Satz: Das Projekt ist unter dem Link dokumentiert, gern zur Dokumentation im FabLab.
7. Zahlen gegen `docs/cnc/schubladen/AUFTRAG.md` und `docs/plattenoptimum/` geprüft; Abweichungen in „Umsetzung“ nennen und
   die Zahl aus den Projektdateien nehmen. Was dort nicht steht, aus der Vorlage übernehmen und als „nicht geprüft“ nennen.
8. Formular nicht ausfüllen, nichts absenden, niemanden kontaktieren.

## Offene Fragen

## Umsetzung
