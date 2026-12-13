# VW Caddy Mk3 — Camper Aufbau 3D Viewer

Interaktiver 3D-Viewer zur Planung des Camper-Ausbaus eines VW Caddy Mk3 (2010–2015).  
Gebaut mit [Three.js r128](https://threejs.org) — keine Installation, kein Build-Tool, direkt im Browser öffnen.

**Live-Demo: [dbraun1991.github.io/Caddy-Camper-Construction](https://dbraun1991.github.io/Caddy-Camper-Construction/)**

---

## Dateien

```
index.html                  — Viewer: Reiter „Dynamisch · 3D“, „Explosion“, „Statisch · Werkzeichnungen“ und „DXF · CNC“
modell/parameter.json       — gemeinsame Datenbasis: alle Hauptmaße (mm)
modell/modell.py            — leitet daraus alle Bauteile + Überschneidungen ab → modell/modell.js
modell/zeichnungen.py       — Werkzeichnungen mit build123d → docs/zeichnungen/
modell/cnc.py               — CNC-Dateien (DXF) + Auftrag für den Fräs-Dienstleister → docs/cnc/
List_of_Materials.md        — Holzteile, Schienen, Befestigungsmaterial, Verbindungstechnik
Einkaufsliste.md            — Einkaufsliste, Preise und Gesamtbudget
Hinweise-Sommernutzung.md   — Rechtliches, Zuladung, Lüftung, Sicht-/Insektenschutz (Sommerbetrieb)
makerspaces/index.html      — Makerspaces mit CNC-Fräse um Duisburg: Liste + OpenStreetMap-Karte mit Filtern (nur lokal, nicht in git)
README.md
docs/adrs/                   — Architecture Decision Records
docs/pics/                   — Screenshots des Viewers
docs/zeichnungen/            — Draufsicht, Vorderansicht, Seitenansicht, Box-Bretter, Einzelbretter (SVG, A3) je Eckausbildung
```

→ Vollständige Stückliste, Maßtabellen, Schienen-Optionen und **Verbindungstechnik**: **[List_of_Materials.md](./List_of_Materials.md)**

---

## Starten

```bash
# einfach im Browser öffnen
open index.html
```

Einzige Voraussetzung: Internetverbindung beim ersten Öffnen (Three.js wird per CDN geladen).

---

## Bedienung

| Aktion | Steuerung |
|---|---|
| Drehen | Linksklick + Ziehen |
| Zoomen | Scrollrad · Touch: Pinch (zwei Finger) |
| Drehen (Touch) | Ein Finger ziehen |
| Verschieben | Rechte Maustaste ziehen oder Shift + linke Maustaste ziehen · Touch: zwei Finger ziehen (gleichzeitig Pinch-Zoom) |
| Drehpunkt setzen | Doppelklick auf ein Teil — die getroffene Stelle wird zum Drehpunkt; Reset stellt den Standard-Drehpunkt wieder her |
| Caddy-Hülle ein-/ausblenden | Button „Caddy-Hülle“ (transparente Fahrzeugkarosserie, Heckklappe hochgeklappt) |
| Rücksitze umgeklappt / hochgeklappt / ausgebaut | Button „Rücksitze“ (Fahrmodus 2 klappt sie automatisch hoch) |
| Schublade / Brett einzeln aus- oder einfahren | Klick bzw. Tipp auf das Element (Schlaf-, Bank- und Packmodus; nicht in den Fahrmodi). Der Modus-Button stellt die Grundstellung wieder her |
| Ansicht zurücksetzen | Reset-Button (Standardansicht: von hinten rechts, Caddy-Hülle sichtbar, Standard-Drehpunkt) |
| Klappbeine | Button „Beine ausgeklappt“ — die Beine unter den Sitzbrettern C1/C2 (Klappbein, Erwartungswerte, [Idee 0015](docs/ideas/0015-klappbein-sitzbretter.md)) klappen bis zum Boden, aber nur bei ausgefahrenem Brett; eingefahren und in den Fahrmodi immer eingeklappt. Im Bankmodus voreingestellt an, sonst aus; ein Klick auf ein Brett nimmt sein Bein mit |
| Überschneidungen anzeigen | Button „Überschneidungen“ — rot, bezogen auf den eingefahrenen Zustand (Klappbeine auch ausgeklappt geprüft) |
| Legende ein-/ausblenden | Button „Legende“ — am Handy (≤ 700 px Breite) standardmäßig ausgeblendet, weil sie sonst die Szene verdeckt |
| Explosionsansicht | Reiter „Explosion“: ein Bauteil per Auswahl (Box, D1/D2, D3, C1/C2, C3), Regler „Auseinander“ 0–250 mm, Kürzel als Etiketten (abschaltbar), Button „Legende“ mit Kürzel → Langname aller Teile des gewählten Objekts (am Handy standardmäßig aus), Langname beim Zeigen/Antippen, Zapfen grün; direkt verlinkbar mit `index.html#explosion` ([ADR 0036](docs/adrs/0036-exploded-view-tab.md)) |
| Werkzeichnungen | Reiter „Statisch · Werkzeichnungen“ (oben rechts), direkt verlinkbar mit `index.html#statisch` |
| CNC-Dateien | Reiter „DXF · CNC“: Vorschau jeder DXF, Download und alle Hinweise zum Auftrag, direkt verlinkbar mit `index.html#cnc` |

### Modi

Alle 6 beweglichen Elemente (3 Schubladen + 2 Sitzbretter + 1 Tischbrett) sind in jedem Modus als vollständige 3D-Körper sichtbar. Der Modus bestimmt ihre Grundstellung — eingeklappt (im Korpus) oder ausgefahren (in −z-Richtung vor dem Fahrzeugheck). Danach lässt sich jedes Element per Klick einzeln umschalten, z. B. im Bankmodus eine Schublade über dem Sitzbrett öffnen.

| Modus | Schubladen | Sitzbretter L/R + Tischbrett M |
|---|---|---|
| **Schlafmodus** | eingeklappt | eingeklappt |
| **Bankmodus** | eingeklappt | 870 mm ausgefahren |
| **Packmodus** | 850 mm ausgefahren | eingeklappt |
| **Fahrmodus 1** | eingeklappt | eingeklappt — Klappbretter (F1, F2) auf die Deckplatte geklappt, Matratze verstaut |
| **Fahrmodus 2** | eingeklappt | wie Fahrmodus 1, Rücksitze hochgeklappt → 5 Sitzplätze |

Die Klappbretter hängen an Kistenbändern (V17): Deckplatte ↔ Klappbrett Rücksitz oben (3 große), Klappbrett Rücksitz ↔ Klappbrett Kopfende unten (klein – groß – klein), jeweils bei x = −400 / 0 / +400, Grundplatte auf dem Brett zur Box hin, Band auf dem klappenden Brett. So klappen beide als Stapel auf die Box (Klappbrett Rücksitz umgedreht auf der Deckplatte, Klappbrett Kopfende darauf, Stapelhöhe 390 mm) — [ADR 0019](docs/adrs/0019-hinged-sleeping-boards-fold-onto-the-corpus.md), [ADR 0037](docs/adrs/0037-strap-hinges-layout-plate-on-the-fixed-side.md). Beim Fahren den Stapel mit einem Spanngurt sichern.

Die Führungsschienen sind als Teleskop dargestellt ([ADR 0030](docs/adrs/0030-telescopic-rail-visualization.md)), silbergrau, nach innen dunkler: das Gehäuse an der Wand bleibt stehen, das Mittelteil (55 mm hoch) fährt 430 mm aus, das Innenteil (30 mm hoch) mit Arretierungshebel fährt mit dem Element die volle Länge — so wie es am Auto aussieht.

---

## Screenshots

| Schlafmodus | Bankmodus | Packmodus |
|---|---|---|
| [![Schlafmodus](docs/pics/schlafmodus.jpg)](docs/pics/schlafmodus.jpg) | [![Bankmodus](docs/pics/bankmodus.jpg)](docs/pics/bankmodus.jpg) | [![Packmodus](docs/pics/packmodus.jpg)](docs/pics/packmodus.jpg) |
| alles eingeklappt | Sitz-/Tischbretter ausgefahren (Screenshot noch mit 900 mm) | Schubladen ausgefahren (Screenshot noch mit 900 mm) |

---

## Werkzeichnungen

Ein Übersichtsblatt „Bezeichnungen“, drei Ansichten nach Dreitafelprojektion (DIN A3 quer, Maßstab 1:5), ein Zuschnittblatt „Box-Bretter“ (1:10), drei Einzelbrett-Blätter (1:5) zum Sägen, zwei Schubladenblätter (1:5: alle Kastenbretter von D1/D2 bzw. D3 flach, Kontur wie die CNC-Dateien, bemaßt), ein Blatt Sitz-/Tischbretter (1:5), drei Bohrplan-Blätter für die Lüftungslöcher der Liegefläche und der Rückwand R1 (1:10) und drei Schienenpläne (1:5) mit der Lage aller Schienen auf Seiten- und Trennwänden, erzeugt mit [build123d](https://github.com/gumyr/build123d) aus derselben Datenbasis wie der 3D-Viewer:

| Ansicht | Blickrichtung | Wände gezapft |
|---|---|---|
| **Bezeichnungen** (Blatt 1, Übersicht) | Isometrie der Box mit allen Brett-Kürzeln, Tabelle aller Kürzel mit Langnamen | [SVG](docs/zeichnungen/gezapft/bezeichnungen.svg) |
| **Vorderansicht** (Aufriss) | von der Heckklappe auf die offene Korpusfront | [SVG](docs/zeichnungen/gezapft/vorderansicht.svg) |
| **Draufsicht** (Grundriss) | von oben, Deckplatte T1 abgenommen | [SVG](docs/zeichnungen/gezapft/draufsicht.svg) |
| **Seitenansicht** (Seitenriss) | von der Fahrerseite | [SVG](docs/zeichnungen/gezapft/seitenansicht.svg) |
| **Box-Bretter** (Zuschnitt, 1:10) | jede Platte der Box und der Liegefläche einzeln, mit Maß, Stückzahl, Zapfen, Schlitzen und Zuschnittliste | [SVG](docs/zeichnungen/gezapft/box-bretter.svg) |
| **Bodenplatte B1 / Deckplatte T1** (1:5) | Boden- und Deckplatte zum Sägen: jeder Schlitz und jede Aussparung bemaßt, Abfall grau | [SVG](docs/zeichnungen/gezapft/brett-b1-t1.svg) |
| **Seitenwände S1/S2 + Trennwände M1/M2** (1:5) | Seiten- und Trennwände: Zapfen oben/unten, Absatz und hinterer Zapfen an M1/M2 bemaßt | [SVG](docs/zeichnungen/gezapft/brett-s-m.svg) |
| **Rückwand R1** (1:5) | Rückwand: Zapfen und die zwei Schlitze für M1/M2 bemaßt | [SVG](docs/zeichnungen/gezapft/brett-r1.svg) |
| **Schublade D1 / D2** (1:5) | Seitenwand, Kastenfront mit Griff, Kastenrückwand, Boden: Zinken, Bodenschlitze/-zapfen, Fenster, Löcher, Griff und Schienenband bemaßt | [SVG](docs/zeichnungen/gezapft/schublade-d1-d2.svg) |
| **Schublade D3** (1:5) | dieselben vier Bretter für die Mittelschublade (Lochraster statt Fenster) | [SVG](docs/zeichnungen/gezapft/schublade-d3.svg) |
| **Sitz-/Tischbretter C1–C3** (1:5) | Brett und Wange zum Nachmessen der gefrästen Teile: Aussparungen, Zapfen, Gesamtmaße, Querschnitt | [SVG](docs/zeichnungen/gezapft/elemente-c1-c3.svg) |
| **Bohrplan Liegefläche T1 / F1 / F2** (1:10) | Lüftungslöcher im 45°-Muster zum Anreißen mit Hilfsraster 70 mm (gebohrt wird jede zweite Kreuzung), Ketten ab Brettkante (Ø 20 bestätigt, [ADR 0035](docs/adrs/0035-ventilation-holes-in-the-sleeping-boards.md)) | [SVG](docs/zeichnungen/gezapft/bohrplan-liegeflaeche.svg) |
| **Bohrplan Liegefläche — Randmaße** (1:10) | wo jede Schräglinie durch die Bohrungen die Brettkanten trifft, als Maß ab der Ecke unten links — Marken setzen, mit dem Lineal verbinden | [SVG](docs/zeichnungen/gezapft/bohrplan-randmasse.svg) |
| **Bohrplan Rückwand R1** (1:10) | Lüftungslöcher in R1 im selben Muster, Hilfsraster und Randmaße auf einem Blatt, von hinten gesehen (Außenseite, Beifahrerseite links); Löcher an M1/M2 ausgelassen | [SVG](docs/zeichnungen/gezapft/bohrplan-r1.svg) |
| **Schienenplan Seitenwände S1/S2** (1:5) | Innenseiten frontal, wie beim Anschrauben: Unterkante, Lochlinie und Oberkante jeder Schiene ab Oberkante B1, Länge ab Korpusfront, Seillöcher | [SVG](docs/zeichnungen/gezapft/schienen-s1-s2.svg) |
| **Schienenplan Trennwand links M1** (1:5) | beide Seiten einzeln (zur linken Sektion, zur Mitte), Schienen der Gegenseite gestrichelt, Bleistiftstrich 150 mm über B1 | [SVG](docs/zeichnungen/gezapft/schienen-m1.svg) |
| **Schienenplan Trennwand rechts M2** (1:5) | ebenso (zur rechten Sektion, zur Mitte) | [SVG](docs/zeichnungen/gezapft/schienen-m2.svg) |

Sichtbare Kanten durchgezogen, verdeckte Kanten gestrichelt. **Rot hinterlegt** sind rechnerische Überschneidungen zweier Bauteile — Stellen, an denen der Plan so nicht baubar ist. **Grün** hinterlegt sind gewollte Überdeckungen: Die Zapfen der Wände stecken in Schlitzen und Aussparungen. Dieselben Blätter gibt es für die Rückfallvariante ohne Zapfen (`stumpf`, Ordner nebenan, im Viewer per Auswahlfeld).

**Zum Drucken:** alle 17 Blätter einer Variante in Blattreihenfolge als ein PDF, DIN A3 quer — [gezapft](docs/zeichnungen/gezapft/werkzeichnungen.pdf) · [stumpf](docs/zeichnungen/stumpf/werkzeichnungen.pdf). Beim Drucken „Tatsächliche Größe“ (100 %) wählen, sonst stimmen die Maßstäbe nicht.

Neu erzeugen nach einer Maßänderung in `modell/parameter.json`:

```bash
python3 modell/modell.py                                   # Viewer-Daten, ohne Zusatzpakete
python3 -m venv .venv && .venv/bin/pip install -r modell/requirements.txt   # einmalig
.venv/bin/python modell/zeichnungen.py                     # Zeichnungen + werkzeichnungen.pdf (--png für zusätzliche PNGs)
```

> Entscheidungsprotokoll: [ADR 0015](docs/adrs/0015-shared-model-data-for-viewer-and-drawings.md)

### CNC-Dateien (DXF)

Für einen CNC-Fräs-Dienstleister liegen alle Bretter der Box und der Liegefläche als DXF bereit — hochladen, fertige Bretter abholen, ohne Stich- und Kreissäge. Je Eckausbildung ein Ordner, z. B. [`docs/cnc/gezapft/`](docs/cnc/gezapft/):

- eine DXF je Brettform (`b1-t1`, `s1-s2`, `m1-m2`, `r1`, `f1`, `f2`), 1:1 in mm, Layer `AUSSENKONTUR` und `INNENKONTUR`, nur Durchfräsungen, keine Bohrungen
- `alle-teile.dxf`: alle 9 Teile nebeneinander (Übersicht, kein Nesting)
- Schubladen-Auftrag zusätzlich Layer `KANTE_R2` (grün): Kantenbruch R2 von oben an Oberkanten, Griff, Fenster, Löchern und C1–C3 ringsum, Fügeflächen scharf ([ADR 0034](docs/adrs/0034-milled-r2-edge-break-top-side-only.md))
- `vorschau/platten-18mm.svg` (und `…-gedreht.svg`): grobe Plattenbelegung auf 2.500 × 1.250 zur Schätzung des Plattenbedarfs, nur für uns ([ADR 0033](docs/adrs/0033-plate-count-estimate-shop-nests.md))
- im Viewer im Reiter „DXF · CNC“: Vorschau, Download und dieselben Hinweise wie in `AUFTRAG.md` (Daten aus `docs/cnc/cnc.js` und `vorschau/*.svg`, beides von `modell/cnc.py` erzeugt)
- [`AUFTRAG.md`](docs/cnc/gezapft/AUFTRAG.md): Stückliste und **alle Annahmen** zum Mitschicken — Fräser Ø 6 mm (bestimmt die Dogbones in den Innenecken), 0,2 mm Passungsluft in Schlitzen und Aussparungen

**Schubladenkästen D1–D3** und **Sitz-/Tischbretter C1–C3** (Brett + zwei Wangen mit je 5 Zapfen durch offene Aussparungen am Brettrand, seit 2026-11-13) sind ein eigener Auftrag in [`docs/cnc/schubladen/`](docs/cnc/schubladen/) (im Viewer: Auswahl „Schubladenkästen“). Schubladen: Seitenwände, Kastenfront mit Griffausschnitt, Kastenrückwand und Böden mit Fingerzinken, Bodenzapfen, Fenstern in den Seitenwänden der äußeren Schubladen und einem Lochraster in allen übrigen Wänden ([ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md)) ([ADR 0026](docs/adrs/0026-windows-for-outer-drawers-hole-grid-for-middle-drawer.md)), berechnet aus `modell/parameter.json` → `schubladen` und den Kastenmaßen im Modell ([ADR 0024](docs/adrs/0024-cnc-drawer-boxes-finger-joints-and-lightening-windows.md)). Die Kastenbreiten hängen an der Schienenstärke — gemessen 19 mm wie geplant (2026-11-12).

Die Annahmen stehen in `modell/parameter.json` → `cnc`. Nach der Rückmeldung des Dienstleisters dort anpassen und neu erzeugen:

```bash
.venv/bin/python modell/cnc.py
```

> Entscheidungsprotokoll: [ADR 0023](docs/adrs/0023-cnc-dxf-export-with-dogbones.md) · Schubladen: [ADR 0024](docs/adrs/0024-cnc-drawer-boxes-finger-joints-and-lightening-windows.md)

---

## Aufbau / Maße

> Bezeichnungen: A = Liegefläche (waagerecht oben), B = Wände (senkrecht), F = Fußboden (waagerecht unten), C = Auszugbretter, D = Schubladen, E = Schienen, V = Verbindungsmittel & Beschläge, G = Ausstattung — vollständiges Glossar mit Langnamen in [List_of_Materials.md → Bezeichnungen](./List_of_Materials.md#bezeichnungen). Links/rechts immer aus Fahrersicht.

Basis: VW Caddy Mk3 Kombi, Erstzulassung 05/2012, Laderaumbreite nutzbar **1.120 mm**.

**Am Fahrzeug nachgemessen (2026-10-17):** Breite zwischen den Radkästen 1.130–1.140 mm (Korpus bleibt bewusst 1.120 mm, 10–20 mm Spiel) · Box 1.120 × 900 × 338 mm passt durch die Heckklappe, keine Ladekante · Ladetiefe bis zu den Rücksitzen 920–930 mm · Boden eben · umgeklappte Rücksitzlehnen 310 mm hoch · Heck → Kopfstützen 2.000 mm. Details: [List_of_Materials.md → Fahrzeugmaße](./List_of_Materials.md#fahrzeugmaße-am-eigenen-fahrzeug-nachgemessen-2026-10-17). Im Viewer prüft der Reiter „Statisch“ den Plan automatisch gegen diese Werte.

### Unterbau (Kofferraum)

| Maß | Wert |
|---|---|
| Breite | 1.120 mm |
| Tiefe | 900 mm |
| Höhe | 320 mm (= Ladebodenhöhe → Plattform) |
| Wandstärke | 18 mm Birke-Multiplex |

### 3 Sektionen (Breite)

Nutzbare Innenhöhe: 320 mm − 18 mm Bodenplatte = **302 mm**.

Sektionsbreiten nach Abzug der Seitenwände S1/S2 (18 mm innen): **312 mm** L/R · **424 mm** Mitte.

| Sektion | Innenbreite | Element oben | Element unten |
|---|---|---|---|
| Links | 312 mm | Schublade 226,5 mm hoch · 272 mm breit | Sitzbrett-Element 42,5 mm hoch (Brett auf gezapften Wangen, bündig mit dem 55-mm-Schienenteil) · 272 mm breit |
| Mitte | 424 mm | Tischbrett-Element 42,5 mm hoch (Brett auf gezapften Wangen, bündig mit dem 55-mm-Schienenteil) · 384 mm breit | Schublade 229,5 mm hoch · 384 mm breit |
| Rechts | 312 mm | Schublade 226,5 mm hoch · 272 mm breit | Sitzbrett-Element 42,5 mm hoch (Brett auf gezapften Wangen, bündig mit dem 55-mm-Schienenteil) · 272 mm breit |

Breitenformel: Innenbreite − 2 × 19 mm Schiene − 2 mm Spalt = Elementbreite.  
Schienen: AOLISHENG — 170 kg / 76 mm / 870 mm lang für die Sitzbretter C1/C2 und das Tischbrett C3 (auch dort darf jemand sitzen, [ADR 0021](docs/adrs/0021-table-board-on-170-kg-runners.md)), 80 kg / 53 mm / 850 mm für die Schubladen. Stärke je Seite: 19 mm, an beiden Typen gemessen (2026-11-12); Höhenplan und Datenblatt: [ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md). Im Render dunkelgrau dargestellt.

Alle Elemente fahren auf **Vollauszug-Schienen 850 mm Schwerlast** aus ([ADR 0017](docs/adrs/0017-850-mm-runners-in-900-mm-corpus.md)): Korpus 900 mm − Rückwand 18 mm = 882 mm lichte Tiefe → 32 mm Luft hinter Schienen, Kästen (830 mm) und Brettern (850 mm).

### Liegefläche (gesamt ~2.000 mm)

| Segment | Länge | Funktion |
|---|---|---|
| T1 Deckplatte | 900 mm | Fest, Deckel der Box |
| F1 Klappbrett Rücksitz | 700 mm | Auf umgeklappten Rücksitzlehnen (310 mm hoch → 10 mm Ausgleich) |
| F2 Klappbrett Kopfende | 400 mm | Kopfbereich, 2 Gurtschlaufen um die Vordersitz-Kopfstützen |

Matratzenbreite: **1.100 mm** (passt in 1.120 mm Innenbreite).

T1, F1 und F2 bekommen Lüftungslöcher unter der Matratze, die Rückwand R1 dasselbe Raster als Ausgang nach hinten (Muster um 45° gedreht, Schräglinien alle 140 mm an der Kante, Löcher 99 mm auseinander, Ø 20 bestätigt, von Hand gebohrt, [ADR 0035](docs/adrs/0035-ventilation-holes-in-the-sleeping-boards.md)).

---

## Farblegende

| Farbe | Bedeutung |
|---|---|
| Dunkelbraun (transparent) | Holz / Korpus + Liegefläche (R1, S1/S2, M1/M2, B1, T1, F1, F2 · Birke-Multiplex) |
| Türkis (transparent) | Sitzbrett L/R (C1, C2) |
| Orange (transparent) | Tischbrett Mitte (C3) |
| Blau (transparent) | Schubladen × 3 |
| Silbergrau, nach innen dunkler | Führungsschienen: Gehäuse (hell, fest) · Mittelteil · Innenteil + Hebel (dunkel, fahren aus) |
| Weiß (transparent) | Matratzenumriss |
| Dunkles Traubenrot (60 % deckend) | Caddy-Hülle mit Türöffnungen und offener Heckklappe (Ladebreite, Lehnenhöhe und Länge nachgemessen, übrige Maße Platzhalter) |
| Hellgrün (transparent) | Lade-Referenzebene im Kofferraum (y = 0) |
| Schiefergrau (transparent) | Rücksitzbank (umgeklappt oder ausgebaut) |

---

## Technologie

- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) via CDN
- Kein Framework, kein Build-Schritt
- Funktioniert in jedem modernen Browser (Chrome, Firefox, Safari, Edge)
- Touch-Steuerung für mobile Geräte unterstützt

### Render-Architektur

> Entscheidungsprotokolle: [ADR 0004](docs/adrs/0004-static-scene-graph-with-z-position-toggle.md) (Szenengraph), [ADR 0009](docs/adrs/0009-translucent-caddy-shell-overlay.md) (Caddy-Hülle), [ADR 0015](docs/adrs/0015-shared-model-data-for-viewer-and-drawings.md) (gemeinsame Datenbasis)

Alle Bauteile kommen aus `MODELL.teile` (`modell/modell.js`) — jeweils ein Quader in mm, im eingefahrenen Zustand. Der Viewer enthält keine eigenen Bauteilmaße mehr; nur die Caddy-Hülle ist weiterhin direkt in `index.html` definiert.

Alle Elemente — Korpusbretter, Liegefläche, Schubladen, Sitz-/Tischbretter und Führungsschienen — leben permanent in der statischen Szenengruppe `sg`. Beim Moduswechsel wird nur die Z-Position der 6 Elemente plus ihrer jeweils zugehörigen Schienen-Innenmember verschoben — Mittelteile der Schienen nur um ihren eigenen Auszug.

```
sg    — Korpus (R1, S1/S2, M1/M2, B1), Liegefläche (T1, F1, F2), Matratze,
        alle 6 Elemente + 12 Führungsschienen als Teleskop (immer sichtbar)
bankG — (leer, reserviert)
packG — (leer, reserviert)
caddyG — transparente Caddy-Hülle (Wände mit Türöffnungen, Dach, Radkästen, Vordersitze, Lade-Referenzebene, Rücksitzbank, Unterbau und Räder auf 350 mm Ladekante (Annahme)), per Button ausblendbar
```

Der Reiter „Explosion“ hat eine eigene Szene und Kamera und baut nur das gewählte Bauteil aus denselben Helfern (`window.BAUTEILE3D`), Richtungen aus `MODELL.explosion` ([ADR 0036](docs/adrs/0036-exploded-view-tab.md)).

Der Korpus besteht aus Einzelbrettern (keine Vollbox): S1/S2 Seitenwände links/rechts, R1 Rückwand, B1 Boden, M1/M2 Trennwände. Die Vorderseite ist offen.

---

## Weiterführende Planung

- [x] Verbindungstechnik Korpus — [List_of_Materials.md §H](./List_of_Materials.md#h--verbindungstechnik) · [ADR 0007](docs/adrs/0007-dowel-screw-bracket-joinery.md)
- [x] Schubladendetails (Kastenbau, Front, Griff) — [§H2/§H3](./List_of_Materials.md#h2--schubladenkästen-d1d3) · [ADR 0011](docs/adrs/0011-drawer-box-panel-shear-joinery.md) · Kastenbau als CNC-Teile mit Fingerzinken, Bodenzapfen und Fenstern: [ADR 0024](docs/adrs/0024-cnc-drawer-boxes-finger-joints-and-lightening-windows.md) · ohne Frontblenden, Griffausschnitt in der Kastenfront: [ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md)
- [x] Schienenbefestigung an Wänden und Trennwänden — [§H1](./List_of_Materials.md#h1--schienenbefestigung-an-wänden-und-trennwänden)
- [x] Befestigung Unterbau im Fahrzeug — Rücksitz-Ösen neben dem Korpus, Seil-Verankerung: Reepschnur durch zwei Löcher Ø 20 hinten in S1/S2, Schraubkarabiner in die Öse (Nachtrag 2026-12-11) — [§H5](./List_of_Materials.md#h5--befestigung-des-korpus-im-fahrzeug) · [ADR 0012](docs/adrs/0012-non-destructive-vehicle-tie-down.md) · [ADR 0016](docs/adrs/0016-rear-lashing-eyes-carry-the-hold-down.md)
- [x] Klappbare Liegefläche: F1/F2 per Scharnier an der Box, zum Fahren zurückklappbar (Fahrmodus 1/2) — [ADR 0019](docs/adrs/0019-hinged-sleeping-boards-fold-onto-the-corpus.md)
- [x] Brett 3 (F2) an den Vordersitz-Kopfstützen: 2 verstellbare Gurtschlaufen — [§H4](./List_of_Materials.md#h4--liegefläche-stöße-t1--f1--f2)
- [x] Fahrzeug nachgemessen (Breite, Heckklappe, Tiefe, Lehnenhöhe, Länge, Zurrösen) — [List_of_Materials.md](./List_of_Materials.md#fahrzeugmaße-am-eigenen-fahrzeug-nachgemessen-2026-10-17)
- [x] Budget und Kaufreihenfolge — [Einkaufsliste.md](./Einkaufsliste.md)
- [x] Rechtliches (Rasten vs. Campen), Zuladung, Lüftung (CO₂ + Hitze), Sicht-/Insektenschutz für Sommerbetrieb — [Hinweise-Sommernutzung.md](./Hinweise-Sommernutzung.md)

Offen:

- [x] **Größe der bereits gekauften Scharniere (V17) aufgenommen** (2026-11-22): Kistenbänder, Grundplatte 70 × 30, Band 35 × 145 (groß, 4 Stk.) / 115 (klein, 2 Stk.), Belegung und Lage in [ADR 0037](docs/adrs/0037-strap-hinges-layout-plate-on-the-fixed-side.md)
- [ ] Am Auto prüfen: Rolle der oberen Scharniere steht im Fahrmodus ~4 mm über die Box hinaus (z 900, ~340 mm Höhe) — kommt die aufrechte Rücksitzlehne dort näher als die 20–30 mm am Boden?
- [x] **F1 und F2 bleiben ohne Löcher** (Bauherr, 2026-11-13) — die Frage war: warum keine Materialersparnis bei F1 und F2? Sie tragen kaum Last — vor allem F1, das vollflächig auf den umgeklappten Rücksitzlehnen aufliegt (mit Ausgleich V16, §H4); F2 trägt nur den Kopfbereich und hängt an den Gurtschlaufen V15. Bewertung in [ADR 0032](docs/adrs/0032-lightening-the-corpus-boards-hole-grid-or-windows.md) prüfen
- [ ] **Korpus nachträglich erleichtern?** Korpus ist fertig (Zapfen und Schlitze von Hand mit der Stichsäge, 2026-11-24), erleichtern hieße also von Hand nacharbeiten; Lochmuster (Wunsch) oder Fenster in S1/S2, R1 (nur Lochmuster), optional B1 — T1, F1/F2, M1/M2 bleiben massiv. Ersparnis 1,5–6,5 kg — [ADR 0032](docs/adrs/0032-lightening-the-corpus-boards-hole-grid-or-windows.md)
- [x] ADR 0013 entschieden: Sitz-/Tischbrett als Brett oben auf zwei Wangen, Höhenplan — [ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md)
- [x] **Arretierungshebel vs. Heckklappe am Auto geprüft (2026-11-13): passt genau.** Vorher: die Hebel ragen ~30 mm vor die Korpusfront, Luft laut Messung 20–30 mm; hinten ist 1 cm Reserve, sollte passen — beim Testaufbau prüfen, **bevor die Schubladenhölzer bestellt werden** (Notlösung: Schienen nach hinten durch R1) ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md))
- [ ] Lochgröße der 80-kg-Schiene prüfen (V2 3,5 mm passt nur zu kleinen Löchern)
- [x] Verbindung Brett ↔ Wangen bei C1–C3: Wangen mit 5 Durchzapfen je Wange durch das Brett, verleimt — [ADR 0029](docs/adrs/0029-cheeks-sized-to-the-moving-runner-member-flush-seat-taller-middle-drawer.md); Sitz- und Tischfläche bündig mit dem 55-mm-Schienenteil, Wangen nur 24,5 mm (15 mm Holz unter der Lochreihe), D3 +15 mm — [ADR 0031](docs/adrs/0031-boards-flush-with-the-middle-runner-member-minimal-cheeks.md)
- [x] Fertigung C1–C3: CNC-gefräst im selben Auftrag wie die Schubladenkästen (2026-11-13) — [`docs/cnc/schubladen/`](docs/cnc/schubladen/AUFTRAG.md)
- [x] Eckausbildung Korpus — Boden B1 und Deckel T1 durchgehend, Wände mit Zapfen 18 × 50 mm durch B1 und T1, Wandzuschnitt 340 mm hoch — [ADR 0018](docs/adrs/0018-continuous-bottom-and-lid-walls-in-grooves.md), [ADR 0020](docs/adrs/0020-through-tenons-instead-of-routed-grooves.md)
- [x] Lichte Tiefe 882 mm vs. Schienenlänge — gelöst mit 850-mm-Schienen, Korpus bleibt 900 mm (20–30 mm Luft zu den Rücksitzen, 32 mm hinter den Schienen) — [ADR 0017](docs/adrs/0017-850-mm-runners-in-900-mm-corpus.md)
- [ ] **CNC-Anbieter anfragen** (Privatkunde, Abholung, Dateiformat, Fräserdurchmesser, Passung, Probestück) und danach `cnc` in `modell/parameter.json` anpassen + `modell/cnc.py` neu erzeugen — Kandidaten im Raum Duisburg: [Einkaufsliste.md §1](./Einkaufsliste.md#option-cnc-fräsen-statt-zuschnitt), erster Kandidat Brockmann Holz (Krefeld)
- [x] **Plattenbedarf** ([ADR 0033](docs/adrs/0033-plate-count-estimate-shop-nests.md)): `modell/cnc.py` ordnet die Teile grob auf 2.500 × 1.250 an (Faser längs und frei gedreht) und zeigt die Plattenzahl im Reiter „DXF · CNC“. Das Nesting für den Auftrag macht der Anbieter (`alle-teile.dxf` bleibt ungenestet); beim Anfragen nach Reststücken für die beiden D3-Seitenwände fragen
- [x] **Kantenbruch R2** an den gefrästen Schubladen- und Brettteilen, von oben auf eigenem DXF-Layer, Unterseite von Hand — [ADR 0034](docs/adrs/0034-milled-r2-edge-break-top-side-only.md)
- [x] **Lüftungslöcher T1/F1/F2 und R1**: Raster, Modell, Viewer und Bohrplan stehen ([ADR 0035](docs/adrs/0035-ventilation-holes-in-the-sleeping-boards.md)); Ø 20 bestätigt (Forstner, F1 so gebohrt, 2026-12-11), R1 mit demselben Raster
- [x] **Explosionsansicht** als eigener Reiter (Box, Schubladen, Sitz-/Tischbretter einzeln) — [ADR 0036](docs/adrs/0036-exploded-view-tab.md)
- [x] **Holz für den CNC-Auftrag gekauft** (2026-12-04, Hornbach Duisburg-Wanheimerort, Online-Zuschnitt, 193,51 €): 18 mm 3 × 900 × 1190 + Probestück 300 × 300, 12 mm 1 × 900 × 1190 + Probestück 300 × 300 — [Einkaufsliste.md §1](./Einkaufsliste.md#hrw-fablab--antwort-und-vorbereitung-stand-2026-12-04)
- [x] Schienen vollständig bestellt: 3 Paare 170 kg + 3 Paare 80 kg (2026-11-12) — [ADR 0021](docs/adrs/0021-table-board-on-170-kg-runners.md)
- [x] Schienenstärke gemessen (2026-11-12): beide Typen 19 mm wie geplant, Höhe 53 mm bestätigt
- [ ] Schienen weiter prüfen: Arretierung im ausgezogenen Zustand (170 kg), Höhe der 170-kg-Schiene (gemessen ~74 mm, Modell 76 mm laut Datenblatt), Lage der Schraublöcher (gegen das Schienenband der Schubladen-Seitenwände)
- [x] Frontblenden — entfallen: die Kastenfront ist die sichtbare Front, die Blenden hätten die Schienen der Sitz-/Tischbretter blockiert. Seitdem keine Überschneidungen mehr im Modell — [ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md)
- [x] Bezeichnung links/rechts: immer aus Sicht des Fahrers — Sektion L (C1, D1) = Fahrerseite, R (C2, D2) = Beifahrerseite

Bewusst offen gelassen (keine Entscheidung nötig, um weiterzubauen):

- Matratze (1.100 mm ist kein Handelsmaß — Varianten in [Einkaufsliste.md §4](./Einkaufsliste.md#4--ausbau--sonstiges))
- Zuladung im Zulassungsschein prüfen (Feld F.1 − Leergewicht) — siehe [Hinweise-Sommernutzung.md §2](./Hinweise-Sommernutzung.md#2--zulassung--stvzo-serienfahrzeug-bleibt-verkehrssicher)
- 12V-Anschluss / Beleuchtung
- Belüftung / Feuchteschutz Unterbau — nur für Nutzung außerhalb des Sommers relevant, siehe [Hinweise-Sommernutzung.md](./Hinweise-Sommernutzung.md)

## Ideen und Runner

Neue Ideen landen als nummerierte Dateien in [docs/ideas/](docs/ideas/README.md). Eine zweite
Claude-Code-Sitzung, der **Runner**, setzt Ideen mit Status `Agent Ready` nacheinander um, die mit dem
höchsten Value zuerst ([ADR 0038](docs/adrs/0038-idea-backlog-with-runner-agent.md)):

```sh
cd ~/code/devland/Caddy-Camper-Construction
claude
> /runner            # ein Lauf
> /loop 2h /runner   # über Nacht alle zwei Stunden
```

- Die Hauptsitzung (das normale Gespräch) legt Ideen ab, schreibt Akzeptanzkriterien, vergibt Value
  und `Agent Ready`, fragt bei Unklarem und schreibt selbst keinen Code ([ADR 0039](docs/adrs/0039-main-session-directs-the-backlog.md)).
- Der Runner entscheidet nichts und schreibt keine ADRs; bei offenen Fragen setzt er `Klärung nötig`.
  Er beginnt eine neue Idee nur, solange die Auslastung unter 80 % (5 h) und 60 % (Woche) liegt.
  Unter 50 % (5 h) setzt er bis zu drei Ideen ohne gemeinsame Dateien gleichzeitig über Sub-Agents um;
  zwei Runner auf einmal verhindert die Sperre `.runner/lock` ([ADR 0041](docs/adrs/0041-runner-parallel-waves-and-lock.md)).
- Jede umgesetzte Idee wird ein eigener git-Commit; **pushen machst du.**
- Protokoll: [docs/ideas/RUNNER.md](docs/ideas/RUNNER.md) (in allen devland-Projekten gleich).
