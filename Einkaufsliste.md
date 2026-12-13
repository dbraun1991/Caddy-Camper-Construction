# Einkaufsliste & Budget — VW Caddy Mk3 Camper Ausbau

Preisstand: **Oktober 2026**, Richtpreise aus deutschen Online-Shops (Brutto, inkl. 19 % MwSt., ohne Versand).
Teilenummern beziehen sich auf [List_of_Materials.md](./List_of_Materials.md).

> Sitz-/Tischbretter C1–C3 sind entschieden ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md), [ADR 0031](docs/adrs/0031-boards-flush-with-the-middle-runner-member-minimal-cheeks.md)) und gehen mit den Schubladenkästen in den zweiten CNC-Auftrag. Schienen geliefert, geprüft, Arretierungshebel passen vor die Heckklappe (2026-11-13). Alles andere ist kaufbereit.

---

## 1 — Holz (Birke-Multiplex)

| Pos | Artikel | Menge | Einzelpreis | Summe |
|---|---|---|---|---|
| — | Multiplex Birke 18 mm, 2.500 × 1.250 mm | 3 Platten | 105 – 147 € | **315 – 441 €** |
| — | Multiplex Birke 12 mm, 2.500 × 1.250 mm | 1 Platte | 50 – 105 € | **50 – 105 €** |
| V16 | Ausgleichsleisten 10 × 40 mm unter dem Klappbrett Rücksitz (F1) | 2 m | ~2,5 €/m ¹ | **~5 €** |
| | | | **Teilsumme** | **~370 – 551 €** |

Spanne erklärt sich über die Qualitätsklasse (BB/BB vs. S/BB) und den Händler: Baumarkt (toom, Hornbach) am unteren Ende, Holzfachhandel (Holzland, Holzzentrum) am oberen.

**Zuschnitt:** 8 – 25 € je nach Händler. Lohnt sich hier klar — die großen Teile (T1, F1, F2, B1 je 1.120 mm breit) sind ohne Formatkreissäge kaum exakt zu schneiden, und ADR 0007 setzt maßhaltige Stirnkanten voraus. **Budget: ~20 €.** Erste Bestellung: 9 Teile in 18 mm, Maße in [List_of_Materials.md §Korpus](./List_of_Materials.md#korpus--unterbau-900-mm-tief-320-mm-hoch-1120-mm-breit) (Wände 340 mm hoch, [ADR 0020](docs/adrs/0020-through-tenons-instead-of-routed-grooves.md)). Passt rechnerisch auf 2 Platten; die 3. Platte und die 12-mm-Platte erst für Schubladen und Sitzbretter.

### Option: CNC-Fräsen statt Zuschnitt

Statt Zuschnitt + Stich-/Kreissäge können die 9 Bretter der ersten Bestellung fertig gefräst werden — mit Zapfen, Schlitzen und Aussparungen. Die Dateien liegen bereit: [`docs/cnc/gezapft/`](docs/cnc/gezapft/) (DXF je Brett + [`AUFTRAG.md`](docs/cnc/gezapft/AUFTRAG.md) zum Mitschicken, im Viewer Reiter „DXF · CNC“, [ADR 0023](docs/adrs/0023-cnc-dxf-export-with-dogbones.md)). **Preis: auf Anfrage**, noch kein Angebot. Fräserdurchmesser (angenommen 6 mm) und Passungsluft (0,2 mm) erst nach Rückmeldung des Anbieters in `modell/parameter.json` → `cnc` festlegen und neu erzeugen.

**Zweiter Auftrag: Schubladenkästen D1–D3 + Sitz-/Tischbretter C1–C3** ([`docs/cnc/schubladen/`](docs/cnc/schubladen/), [ADR 0024](docs/adrs/0024-cnc-drawer-boxes-finger-joints-and-lightening-windows.md)): 12 Wände in 18 mm mit Fingerzinken und Fenstern (D1/D2) bzw. Lochraster (D3), 3 Böden in 12 mm mit Zapfen, dazu 3 Sitz-/Tischbretter und 6 Wangen in 18 mm (seit 2026-11-13) — Material dafür ist die 3. Platte 18 mm und die 12-mm-Platte aus der Tabelle oben. Die 18-mm-Teile passen **nicht ganz** auf eine Platte: Die grobe Anordnung in `modell/cnc.py` ([ADR 0033](docs/adrs/0033-plate-count-estimate-shop-nests.md), Vorschau im Reiter „DXF · CNC“) bekommt alles bis auf die beiden Seitenwände von D3 (850 × 229,5 mm) unter. Dafür ein Reststück aus dem Korpus-Zuschnitt (mind. 870 × 250 mm, zweimal) mitbringen oder nach Reststücken des Betriebs fragen, statt eine 4. Platte zu kaufen. Die 12-mm-Böden belegen nur ~¼ der Platte — falls der Händler halbe Platten verkauft, reicht eine halbe. Das Nesting macht der Dienstleister selbst. Preis ebenfalls auf Anfrage. Die Schienenstärke (bestimmt die Kastenbreite) ist gemessen: 19 mm wie geplant (2026-11-12). Vor der Bestellung nur noch die Schraublöcher der Schiene gegen das volle Schienenband prüfen. Schrauben V8 und Eckleisten V12 entfallen dadurch, ohne Frontblenden auch die Griffe V6 ([ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md)).

Anbietersuche (**Recherche 2026-11-07**, nur Webseiten gelesen, niemand angefragt). Ziel: Abholung selbst, Raum Duisburg.

| Anbieter | Ort | Stand laut Webseite | Offen |
|---|---|---|---|
| [Brockmann Holz](https://brockmann-holz.de/timber-processing.html) | Bataverstraße 1, 47809 Krefeld · 02151 5124-0 · info@brockmann-holz.de | CNC-Bearbeitungszentrum (Fräsen von Konturen); Birke-Multiplex BFU 100, 4–50 mm, 1.250 × 2.500 mm | Privatkunden? Abholung? Dateiformat? — **erster Kandidat** |
| [RheinRuhr-Holz](https://rheinruhr-holz.de/) | Zinkstr. 30, 45356 Essen | Privatkunden ja, Abholung kostenlos; Zuschnitt nur für Balken (KVH) | kein CNC-Fräsen genannt — höchstens Material |
| [HRW FabLab](https://fablabs.io/labs/hrwfablab?locale=es) | Bottrop | „CNC milling“ gelistet | ob eine Portalfräse für ganze Platten da ist; selbst fräsen |
| Verzeichnis [wlw.de, Duisburg](https://www.wlw.de/de/suche/cnc-fraesarbeiten-fuer-holz/duisburg) | Duisburg / Moers | Einträge u. a. A-Z Möbelfertigteile Tischlerservice, hasenkamp Service (Moers) | alles ungeprüft |
| [Panelzz](https://www.panelzz.com/de/service/maatwerk/) | Wijlre (NL), Versand | fräst Multiplex nach DXF 1:1, Nesting | keine Birke im Sortiment |
| [Hobeth / Holz-Zentrum Theile](https://hobeth.de/holz-cnc-fraesen-lassen/) | Elsterwerda (Brandenburg), Versand | DXF/STEP, auch privat | weit weg |
| [Plattenzuschnitt24](https://www.plattenzuschnitt24.de/Multiplexplatten-Zuschnitt/Multiplexplatte-Birke/) | online, Versand | Birke-Multiplex „gesägt oder gefräst“ | ob Konturen nach DXF |

#### Makerspaces mit CNC-Fräse (Umkreis 100 km)

Mit Karte und Filtern: [`makerspaces/index.html`](makerspaces/index.html) (nur lokal, nicht in git; im Browser öffnen).

**Recherche 2026-12-02**, nur Webseiten gelesen, niemand angefragt. Gesucht für Schubladen + C1–C3. Nötig: ca. 900 × 420 mm Arbeitsfläche, Material 18 mm (Vorzuschnitt siehe [`docs/plattenoptimum/`](docs/plattenoptimum/)). Entfernung = Luftlinie ab Duisburg-Mitte, gerundet. „Passt“ heißt: Die Fläche reicht und Privatleute kommen hinein. Ob der Auftrag angenommen wird, ist überall offen. „Hinweis“ = Angabe nicht von der Seite des Betreibers.

| Name | Ort · km | Fräse | Arbeitsfläche (mm) | Holz / 18-mm-Multiplex | Zugang für Externe | Kosten | Kontakt | Offen | Einschätzung |
|---|---|---|---|---|---|---|---|---|---|
| [HRW FabLab](https://hrw-fablab.de/geraete/) | Bottrop · 16 | Portalfräse EAS Versatil 2500 SB mit Werkzeugwechsler; auch Shaper Origin | 2500 × 1250 × 170 ([eigene Kursseite 2025](https://fabacademy.org/2025/labs/bottrop/Assignments/week07/)) | Fräse steht im Holzbereich; eigenes Material ok (Antwort 2026-12-04) | öffentlich, [offener Abend](https://hrw-fablab.de/der-offene-abend/) Mi 15:30–19:30 mit Anmeldung; CNC mit Betreuung (Antwort 2026-12-04) | keine Kosten (Antwort 2026-12-04) | info@hrw-fablab.de · 0208 88254-767 | — | **angemeldet, 1. Termin 09.12.2026** |
| [RUB-Makerspace](https://makerspace.ruhr-uni-bochum.de/en/holzwerkstatt/) | Bochum · 35 | SmartBench Precision Pro (Yeti); auch 2 × Shaper Origin | nicht angegeben; Hinweis (Händler/Hersteller, V1.3): 2500 × 1250 | Holzwerkstatt; 18 mm: nicht angegeben | ja, privat: [Do 13–19](https://makerspace.ruhr-uni-bochum.de/ms-nutzen/), weitere Termine nach Absprache; Sicherheits- + Maschinenunterweisung Pflicht | Yeti: Unterweisung 40 €, dann 14 €/h ([Preisliste ab 2026-09-01](https://makerspace.ruhr-uni-bochum.de/data/rub-makerspace_gebuehren.pdf)); Sicherheitsunterweisung dort mal 20 €, mal kostenlos | makerspace@rub.de | Termin für die Yeti-Unterweisung; Maschinenversion | **passt** |
| [MakerSpace Bonn](https://makerspacebonn.de/index.php/werkeug-und-raeume/geraete-maschinen-werkzeug) | Bonn · 86 | SmartBench (Yeti) | Werkstück bis 2500 × 1250 | „Holz, Acrylglas usw.“; 18 mm: nicht angegeben | nur Mitglieder; Einweisung im [CNC-Workshop](https://makerspacebonn.de/index.php?view=article&id=369:workshop-grundlagen-cnc-fraese-einweisung-yeti&catid=10) (zuletzt gefunden: 2026-01-29) | 10 €/Monat + 6 Arbeitsstunden je Quartal, sonst 10 € je Stunde ([Beitragsordnung 2023](https://makerspacebonn.de/images/MSB-Files/beitragsordnung.pdf)); Workshop kostenlos | anmeldung@makerspacebonn.de | nächster Workshop; Mindestlaufzeit | **passt**, aber weit |
| [FabLab Kamp-Lintfort](https://www.hochschule-rhein-waal.de/go/cpX-15e03) | Kamp-Lintfort · 17 | Hinweis (Suchergebnis zur [Geräteseite](https://fablab.hochschule-rhein-waal.de/fab-tools), selbst nicht erreichbar): EasyWorker Master Pro 2513 | Hinweis (wie links): 2600 × 1400 × 300 | Hinweis: Holzbearbeitung; 18 mm: nicht angegeben | „offene Werkstatt“; Hinweis ([Schoolfablab](https://www.schoolfablab.de/workshops)): OpenLab 1. + 3. Mo 16–20 | nicht angegeben | FabLab@hochschule-rhein-waal.de | Fräse noch da? Die aktuelle Hochschulseite nennt keine. Für Externe? | unklar |
| [GarageLab](https://www.garage-lab.de/faq) / [Maschinendorf](https://www.maschinendorf.de/preise) | Düsseldorf · 23 | nicht angegeben; die [Holzwerkstatt-Seite](https://www.maschinendorf.de/werkst%C3%A4tten/holzwerkstatt) nennt keine CNC. Hinweis ([Visit Düsseldorf](https://www.visitduesseldorf.de/storys/2026/01/13/coworkingspace-maschinendorf-flingern/)): CNC-Fräsen vorhanden | nicht angegeben | Plattenwerkstoffe ja; CNC: nicht angegeben | GarageLab: Mitglieder + Einweisung; Maschinendorf: auch tageweise | GarageLab: Hinweis 19 €/Monat; Maschinendorf: Professional 27,50 € netto/Monat ([Vanausbau](https://www.maschinendorf.de/vanausbau)), Tag: Hinweis ca. 35 € | hallo@maschinendorf.de | Gibt es eine große Holz-CNC? | unklar |
| [Halle 1, Westf. Hochschule](https://halle1wh.de/maschinen/) | Gelsenkirchen · 24 | Portalfräse VHF CAM 2030 | nicht angegeben; Hinweis (Gebrauchthändler): ca. 2030 × 3020 | Liste „Holz“; 18 mm: nicht angegeben | „für alle“, nur mit Termin, [Einweisung](https://halle1wh.de/faq/); Mo/Di/Do/Fr 10–17 | Maschinen kostenfrei, Material extra | halle1-support@w-hs.de · 0209 9596-247 | Fläche bestätigen. War im November geschlossen (Hinweis stand am 2026-12-02 noch da) | unklar, vermutlich groß genug |
| [Makerspace Bocholt](https://makerspace-bocholt.de/maschinenliste/) | Bocholt · 46 | Volksfräse VF1 | „900×600“ (Einheit und nutzbarer Weg nicht genannt) | Holzwerkstatt; 18 mm: nicht angegeben | Mitglieder, Einweisung Pflicht | [11 oder 33 €/Monat](https://makerspace-bocholt.de/preise-zeiten/), mind. 3 Monate; Fräse 0,10 €/min | info@makerspace-bocholt.de | Reichen 900 mm für 870-mm-Teile mit Einspannung? | unklar, sehr knapp |
| [Dingfabrik](https://dingfabrik.de/geraete-in-der-dingfabrik/) | Köln · 55 | [Geräteliste](https://xwiki.dingfabrik.de/xwiki/bin/view/Main/Ger%C3%A4teliste/): CNC14; auch Shaper Origin | nicht angegeben | „Holzfräsen“ genannt; 18 mm: nicht angegeben | [freitags 19–22 offen](http://dingfabrik.de/mitmachen/), sonst Mitglieder; Einweisung | nicht angegeben | [Webseite](https://dingfabrik.de/) | Größe der CNC14 | unklar |
| [FabLab Lünen](http://www.fablab-luenen.de) | Lünen · 57 | „CNC-Fräse“, Modell nicht angegeben | nicht angegeben | nicht angegeben | Open Lab; Fräse für Externe: nicht angegeben | nicht angegeben | [Webseite](http://www.fablab-luenen.de) | Modell, Größe | unklar |
| [FabLab Hamm](https://www.fablab-hamm.de/about) | Hamm · 79 | „CNC-Fräsen“, Modell nicht angegeben | nicht angegeben | nicht angegeben | Mitglieder und Besucher; Einweisung: nicht angegeben | nicht angegeben | [Webseite](https://www.fablab-hamm.de) | Modell, Größe | unklar |
| [Hansawerkstatt](https://b-side.ms/kultur/offene-werkstatt) | Münster · 84 | CNC-Fräsen, Modell nicht angegeben | nicht angegeben | nicht angegeben | offen für alle, CNC auf Anfrage | Spende | 3d-cnc@B-Side.ms | Modell, Größe | unklar |
| [Fab Lab Aachen](https://hci.rwth-aachen.de/milling) | Aachen · 87 | Stepcraft 840, laut [Seite](https://hci.rwth-aachen.de/router) **in Wartung**; MultiCAM 3000 nur eingeschränkt zugänglich | nicht angegeben | Stepcraft: „wood and similar materials“; 18 mm: nicht angegeben | [Di 13–19](https://hci.rwth-aachen.de/fablab_access) für alle; Hilfe dort nur für 3D-Druck und Laser genannt | nicht angegeben | fablab@cs.rwth-aachen.de | Wartung, Größe | unklar, derzeit eher nicht |
| [TkkrLab](https://www.tkkrlab.nl) | Enschede (NL) · 87 | Hinweis ([MakerIndex](https://makerindex.org/makerspaces/tkkrlab)): Zen CNC | nicht angegeben | nicht angegeben | nicht angegeben | Hinweis: erfragen | [Webseite](https://www.tkkrlab.nl) | Größe | unklar |

**Beste Kandidaten:**

1. **HRW FabLab Bottrop:** Öffentlich, kostenlos, nah, und die Fräse nimmt ganze Platten auf. Früher stand es hier nur als „CNC milling gelistet“; jetzt ist die Portalfräse belegt.

#### HRW FabLab — Antwort und Vorbereitung (Stand 2026-12-04)

Antwort des Betreuers für den Holzbereich (2026-12-04) auf die Fragen der Anfrage (`makerspaces/makerspace-anfrage.txt`):

- Portalfräse mit Betreuung: **ja**. Eigenes Material: **ja**. Weitere Kosten: **nein**.
- Schaftfräser Ø 6 mm: **vorhanden**. Ein eigener Fräser ist willkommen, dann aber mit Artikelnummer, damit er in Fusion angelegt werden kann. **Kein Abrundfräser R2** → Kantenbruch von Hand (Rückfallebene aus [ADR 0034](docs/adrs/0034-milled-r2-edge-break-top-side-only.md)).
- CAM: **Autodesk Fusion**. Die DXF werden als Skizze importiert und extrudiert, die Werkzeugwege und Haltestege entstehen dort.
- Opferplatte aus MDF mit **Vakuumtisch**: Ganze Platten brauchen keine Schrauben.
- Am ersten Termin werden die Teile in Fusion angelegt und die Werkzeugwege programmiert; danach reicht die Zeit wahrscheinlich nur noch für **eine Platte**. Wie viele Termine es insgesamt werden, ist offen (weitere Termine: 20.01., 27.01., 03.02.2027).
- „Keine Dogbones gesehen“: Sie **sind drin**, als Bögen R3 an jeder Innenecke (geprüft 2026-12-04, auch online). Bei Ø 6 mm stehen sie nur knapp 1 mm über die Ecke hinaus und sind in der Gesamtansicht kaum zu sehen → dem FabLab sagen, dass es **keine zweiten** setzen soll.
- Spindel und Spannzange sind nicht beantwortet. Laut [Kursseite 2025](https://fabacademy.org/2025/labs/bottrop/Assignments/week07/) ist es eine Versatil 2500 SB mit automatischem Werkzeugwechsler; EAS bietet den Wechsler für [SK30-Aufnahmen](https://easgmbh.de/produkt/werkzeugwechsler-36kw-iso-30/) an. Welche Spannzange darin sitzt, ist nicht bekannt → **keinen eigenen Fräser kaufen**, solange das nicht geklärt ist.

**Bis zum 09.12. besorgen:**

| Was | Menge | Zuschnitt | ca. |
|---|---|---|---|
| Birke-Multiplex 18 mm | 3 × 900 × 1190 + 1 × 300 × 300 (Probestück) | ✓ **gekauft 2026-12-04**, Hornbach | **151,77 €** |
| Birke-Multiplex 12 mm | 1 × 900 × 1190 + 1 × 300 × 300 (Probestück) | ✓ **gekauft 2026-12-04**, Hornbach | **41,74 €** |
| Digitaler Messschieber 150 mm, Auflösung 0,01 mm, Stahl | 1 | — | 15 – 35 € |

**Holz gekauft (Bauherr, 2026-12-04): 193,51 €.** Bestellt über den Online-Zuschnitt von Hornbach, Abholung im Markt Duisburg-Wanheimerort. Material: Multiplex Eukalyptus/Birke, BB/BB, phenolharzverleimt, Rohplatte 2500 × 1220 (Art.-Nr. 10578443 für 18 mm, 10578455 für 12 mm). Hornbach besäumt die Platte. Das größte Stück ist deshalb **2470 × 1190**, 900 × 1250 geht nicht. Auf 900 × 1190 passen die Teile genauso: 3 Stücke in 18 mm, 1 Stück in 12 mm. Online zahlt man nur die bestellte Fläche, der Rest bleibt im Markt. Die beiden Probestücke 300 × 300 sind deshalb mitbestellt. Sie sind für den Probeschnitt (Zapfen in Schlitz) und kosten zusammen etwa 20 €. Auf den Stücken selbst bleibt kaum Platz frei: in 18 mm nur ~138 × 274 auf Stück 3, in 12 mm ein Streifen von ~880 × 176. Verteilung der Teile: [`docs/plattenoptimum/`](docs/plattenoptimum/) (gerechnet für 900 × 1250, passt auch auf 900 × 1190). Die Stücke zu Hause **liegend lagern**, wegen des Vakuumtischs. Die **Plattendicke messen**: Die Schlitze sind auf 12 mm + 0,2 mm Luft gezeichnet. Liegt die Platte deutlich darüber, müssen die DXF vor dem Termin neu erzeugt werden. Zum FabLab kommt **nur das Material** mit (Bauherr, 2026-12-04), dazu die Probestücke. Fräser, Opferplatte und Spannmittel stellt das FabLab. Der vorher geplante Zuschnitt im Baumarkt mit Resten ([`docs/zuschnitt-baumarkt.md`](docs/zuschnitt-baumarkt.md)) ist damit überholt.
2. **RUB-Makerspace Bochum:** Privatpersonen sind ausdrücklich willkommen, und die Preise für die Yeti-Fräse stehen fest.
3. **Halle 1 Gelsenkirchen:** Offen für alle, kostenlos und nah; nur die Arbeitsfläche muss noch bestätigt werden.

**Zu klein:** Stadslab Eindhoven (NL, 88 km): [„Small CNC“](https://www.stadslabeindhoven.nl/maker-space-2/), Maß nicht angegeben. Hochschule Niederrhein, Krefeld (19 km): auf der [Seite](https://www.hs-niederrhein.de/makerspace/) nur eine Platinenfräse.

**Fällt weg:**

- Die Urbanisten, Dortmund (48 km): [Fräse da](https://dieurbanisten.de/locations/offene-werkstatt-manufaktur/), laut Antwort (gemeldet 2026-12-02) noch nicht für Externe nutzbar.
- Geschlossen oder umgebaut: [Machwerk Hennef](https://www.machwerk-hennef.de/) (derzeit zu), [Dezentrale Dortmund](http://dezentrale-dortmund.de/) (kein Makerspace mehr), [WandelWerk Köln](http://www.wandelwerk.koeln) (beendet), [Startupscheune Duisburg](https://startupscheune.de/) (wird zu „scheune.47“).
- Vermutlich inaktiv: [bastelbude Dinslaken](https://bastelbude.grade.de/category/cnc/) (gefundene CNC-Beiträge von 2014 und 2017).

**Nicht prüfbar:** ob-ej-kt Langenfeld, Selfmade Dortmund, FabLab Frechen, Hackalot Eindhoven und Green FabLab Kamp-Lintfort (Seiten nicht lesbar). Makerspace Kaarst, Ehrenwerk Köln, Studiwerkstatt Aachen, DevLab Wuppertal, UN-Hack-Bar Unna und MakerSpace Schwerte stehen mit „CNC“ im Verzeichnis [offene-werkstaetten.org](https://www.offene-werkstaetten.org/de/werkstatt-suche) (Hinweis), eine Holz-CNC wurde nicht belegt. Venlo, Nijmegen und Arnhem: keine CNC-Holzfräse auf den gelesenen Seiten gefunden. Die Liste ist deshalb nicht garantiert vollständig.

Nur Plattenzuschnitt (gerade Schnitte, für Zapfen/Schlitze nicht ausreichend, aber z. B. für die reinen Rechtecke F1/F2 oder die Variante „stumpf“):

| Anbieter | Ort | Stand laut Webseite (2026-11-07) | Offen |
|---|---|---|---|
| [myspiegel.de](https://www.myspiegel.de/multiplex-birke-pb-1193.html) | Holländische Str. 207b, 34127 Kassel · **versendet** | Zuschnitt-Konfigurator für Rechtecke (max. 122 × 247 cm, Mindestfläche 0,3 m²); Lieferung mit eigenen Fahrzeugen, in Deutschland 9,90 €, ca. 5–8 Arbeitstage; Abholung im Werk Kassel möglich. Birke-Multiplex in sechs Stärken von 4 bis 21 mm; Äste ausgebessert und „deutlich zu erkennen“, laut Shop **„zum Möbelbau nicht geeignet“** | ob 18 mm lieferbar ist (Stärken nicht einzeln genannt); kein Fräsen nach DXF genannt |
| [AuProTec](https://auprotec.de/de/zuschnitt/multiplex-platten/c/000484) | online | „Zuschnitt nach Maß“, Birke-Multiplex 6,5–30 mm | Produktseite ließ sich nicht auslesen — Fräsen, Versand und Standort nicht geprüft |

Holz Leineweber in Duisburg hat 2019 geschlossen. Daneben lohnt die direkte Frage bei Tischlereien in Duisburg/Moers — viele haben eine CNC-Nesting-Anlage, ohne es online anzubieten.

---

## 2 — Vollauszug-Schienen (der größte Einzelposten)

| Pos | Artikel | Menge | Einzelpreis/Paar | Summe |
|---|---|---|---|---|
| E1 | Schwerlastschiene AOLISHENG 850 mm · 170 kg · 76 mm hoch · Arretierung — Sitzbretter links/rechts (C1/C2) + Tischbrett Mitte (C3) | 3 Paare | 104,99 € | **~315 €** |
| E2 | Schiene AOLISHENG 850 mm · 80 kg · 53 mm hoch · Arretierung — Schubladen (D1–D3) | 3 Paare | 61,99 € | **~186 €** |
| | | | **Teilsumme** | **~501 €** |

Gut **ein Drittel des Gesamtbudgets**. Beide aus derselben 850-mm-Serie ([ADR 0017](docs/adrs/0017-850-mm-runners-in-900-mm-corpus.md)); Schwerlast überall, wo eine Person sitzen kann — auch auf dem Tischbrett C3 ([ADR 0021](docs/adrs/0021-table-board-on-170-kg-runners.md)). Bestellt sind 2 × E1 + 4 × E2 (2026-11-04): Stand 2026-11-12 laut Bauherr: **3 Paare E1 + 3 Paare E2**, passend bestellt. 170-kg-Schiene: Einbaumaß laut Hersteller 19,2 + 0,5 mm je Seite, passt. Geliefert, gemessen 2026-11-12: beide Typen **19 mm** stark wie geplant, Höhen 53 / 76 mm, Längen 850 / **870 mm** (+ Arretierungshebel vorn), 170-kg-Schiene für **M6**-Schrauben ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md)).

- Bei den Sitz- und Tischbrettern **nicht** sparen: dort sitzt eine Person bei 850 mm Auszug, und ADR 0008 macht die Arretierung zur harten Anforderung.
- Preisvergleich: Nicht-Amazon-Quellen (teleskopschienen-shop.de, teleskopschienen24.de) lagen bei 900 mm/120 kg um ~84 €/Paar — 850 mm dort prüfen.

---

## 3 — Befestigungsmaterial

| Pos | Artikel | Menge | Summe |
|---|---|---|---|
| V1 | Schrauben Torx Senkkopf 4 × 45 mm | ~80 Stk. (1 Pack 100) | ~12 € |
| V2 | Schrauben Torx 3,5 × 16 mm, Flach-/Tellerkopf (80-kg-Schienen) | ~70 Stk. (1 Pack 100) | ~8 € |
| V18 | Schrauben Torx 5 × 16 mm, Flach-/Tellerkopf (170-kg-Schienen, M6-Löcher) | ~60 Stk. (1 Pack 100) | ~10 € ² |
| V3 | Stahlwinkel 40 × 40 × 2 mm (8 innen + 2 optional auf B1) | 10 Stk. | ~18 € ³ |
| V4 | Holzdübel Ø 8 × 40 mm | ~30 Stk. (1 Pack 50) | ~6 € |
| V5 | Holzleim D3 wasserfest, 750 ml | 1 Flasche | ~12 € |
| V7 | Schrauben 4 × 30 / 4 × 40 mm | je 1 Pack 100 | ~20 € |
| V9 | M6 × 30 Durchsteckschrauben + U-Scheibe + Stoppmutter | 24 Sätze | ~15 € ² |
| V10 | M8 × 30/40 + U-Scheibe + Stoppmutter (nur Heckklappen-Ösen, optional) | 2 Sätze | ~6 € ³ |
| V11 | Spanngurt mit Ratsche | 2 Stk. | ~20 € |
| V15 | Gurtschlaufe verstellbar (Gurtband ~25 mm + Klemmschnalle), Klappbrett Kopfende (F2) ↔ Kopfstütze | 2 Stk. | ~10 € ¹ |
| V17 | Kistenbänder (T-Form), **bereits vorhanden** — 4 groß (Band 145 mm), 2 klein (Band 115 mm): 3 groß Deckplatte ↔ Klappbrett Rücksitz oben, klein–groß–klein zwischen den Klappbrettern unten (ADR 0037) | 6 Stk. | ~15 € ¹ |
| V19 | Reepschnur 8 mm, statisch, Seil-Verankerung an den Rücksitz-Ösen (ADR 0016) — gebraucht 2 × ca. 1,5 m; online nur als 50-m-Rolle gefunden: [Edelrid PES Cord 8 mm, Bergfreunde](https://www.bergfreunde.de/edelrid-pes-cord-8mm-reepschnur/) ab 71,96 € (Preisstand 2026-12-11) — Meterware im Bergsportladen vor Ort ist meist deutlich günstiger, Preis nicht belegt | 3 m | ~72 € ⁴ |
| V20 | Schraubkarabiner (Kletterkarabiner mit Verschluss), z. B. [Salewa HMS Screw G2, Sport-Conrad](https://www.sport-conrad.com/produkte/salewa/screw-g2.html) 12,70 € (Preisstand 2026-12-11) | 2 Stk. | ~25 € ⁴ |
| V21 | Unterlage Sitzschienen C1/C2: Streifen 870 × ca. 19 × 1 mm, hart (Alu oder HPL) | 4 Stk. | ~10 € ⁵ |
| | | **Teilsumme** | **~261 €** |

¹ V15/V16/V17 am 2026-10-17 ergänzt — grobe Schätzung, Quellen noch nicht geprüft.  
² V9 (M6 statt M5) und V18 am 2026-11-12 nach dem Datenblatt der 170-kg-Schiene geändert bzw. ergänzt ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md)) — grobe Schätzung.  
³ V3/V10: Menge am 2026-12-11 gesenkt (Seil statt Winkel an den Rücksitz-Ösen, [ADR 0016](docs/adrs/0016-rear-lashing-eyes-carry-the-hold-down.md), Nachtrag), Preis unverändert vom Preisstand Oktober 2026 (für weniger Stück eher etwas günstiger).  
⁴ V19/V20 am 2026-12-11 neu, Preise an dem Tag aus den verlinkten Shops — eigener Preisstand, der Preisstand oben gilt für die übrigen Zeilen. V19 ist mit der ganzen 50-m-Rolle gerechnet (vorsichtig).  
⁵ V21 am 2026-12-13 neu ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md), Nachtrag) — grobe Schätzung, Preis nicht recherchiert.

---

## 4 — Ausbau / Sonstiges

| Pos | Artikel | Menge | Summe |
|---|---|---|---|
| G1 | Matratze — **Variante A:** Standard 100 × 200 × 8–13 cm Kaltschaum | 1 | 60 – 150 € |
| G1 | Matratze — **Variante B:** Maßanfertigung 110 × 200 × 8 cm | 1 | 230 – 550 € |
| G2 | Matratzenbezug, atmungsaktiv | 1 | 30 – 60 € |
| G3 | Antirutschmatte / Gummimatte 1.120 × 900 mm | 1 | 15 – 30 € |
| G4 | Kantenband Buche 18 mm selbstklebend | ~8 m | ~10 € |
| G5 | Holzöl / Hartwachsöl | 0,75 l | 20 – 30 € |
| | | **Teilsumme (Variante A)** | **~135 – 280 €** |
| | | **Teilsumme (Variante B)** | **~305 – 680 €** |

**Zur Matratze:** die geplanten **1.100 mm** sind kein Handelsmaß — Standardgrößen sind 900 oder 1.000 mm. Drei Wege:

1. **100 × 200 cm von der Stange** (60 – 150 €) und 100 mm Luft in Kauf nehmen oder mit einem Schaumstreifen füllen. Günstigste Lösung.
2. **Schaumplatte RG40, 2.000 × 1.100 × 80 mm zuschneiden lassen** (~100 – 160 €) und separat beziehen. Bestes Preis-Leistungs-Verhältnis beim geplanten Maß.
3. **Wohnmobil-Matratze nach Maß** (230 – 550 €, Vanmade/Frankenschaum/matratzenachmass). Komfortabel, aber hier der teuerste Posten pro Nutzen.

---

## 5 — Gesamtbudget

| Block | Günstig | Mittel (realistisch) | Komfort |
|---|---|---|---|
| Holz + Zuschnitt | 390 € | 467 € | 571 € |
| Schienen | 501 € | 501 € | 501 € |
| Befestigungsmaterial | 261 € | 261 € | 261 € |
| Ausbau / Sonstiges | 135 € | 230 € | 680 € |
| **Summe** | **~1.285 €** | **~1.460 €** | **~2.015 €** |
| + Puffer 10 % (Verschnitt, Nachkauf, Versand) | ~130 € | ~145 € | ~200 € |
| **Gesamt** | **~1.415 €** | **~1.605 €** | **~2.215 €** |

### Realistische Planungsgröße: **~1.600 €**

Das setzt voraus: Multiplex aus dem Baumarkt mit Zuschnitt, die empfohlenen Schienen, Matratze als zugeschnittene Schaumplatte, Werkzeug schon vorhanden.

**Nicht enthalten:** Werkzeug (Akkuschrauber, Handkreissäge mit Führungsschiene und Stichsäge für die Zapfen, Feilen — oder Dübelhilfe bei stumpfer Variante, Senker), Versandkosten, sowie die noch offenen Punkte Belüftung und 12-V-Installation aus der [README](./README.md#weiterführende-planung).

---

## 6 — Einordnung

Die kommerzielle Alternative [Moonbox 111](https://www.moonbox.de/products/moonbox-111) liegt je nach Ausstattung bei grob 900 – 1.400 € — allerdings ohne Vollauszüge in dieser Tragfähigkeit und ohne drei unabhängige Sektionen. Der Eigenbau rechnet sich hier nicht über den Preis, sondern über die Vollauszug-Funktion und die Passgenauigkeit; die 6 Schwerlastschienen allein kosten mehr als ein Drittel einer Moonbox.

---

## 7 — Kaufreihenfolge

Die Montagereihenfolge in [§H](./List_of_Materials.md#montagereihenfolge) gibt die Kaufreihenfolge vor — der fertige Korpus liefert das verbindliche Innenmaß, nicht die Zeichnung:

1. **Jetzt:** Holz 18 mm + 12 mm mit Zuschnitt (oder die 18-mm-Teile CNC-gefräst, §1), Leim, Dübel, Schrauben V1/V2/V7, Winkel V3, Spanngurte V11 → Korpus bauen, die Seillöcher in S1/S2 vor dem Verleimen bohren
2. **Schienen** E1 (3 Paare) + E2 (3 Paare), Durchsteckschrauben V9, Unterlagestreifen V21 → Arretierung und Stärke prüfen, einmessen und montieren (Bretter C1–C3 kommen aus dem CNC-Auftrag der Schubladen)
3. **Für den Einbau im Fahrzeug:** Reepschnur V19 und Schraubkarabiner V20 für die Rücksitz-Ösen (Seil durch die zwei Löcher in S1/S2, Länge am Auto mit Knoten einstellen, ADR 0016, Nachtrag 2026-12-11); M8-Sätze V10 nur für die optionalen Heckklappen-Ösen (Gewinde erst am Auto prüfen)
4. **Zuletzt:** Matratze G1 + Bezug G2 — erst messen, wenn die Liegefläche real liegt; Scharniere V17, Gurtschlaufen V15 und Ausgleich V16 beim Anpassen von F1/F2 im Fahrzeug
