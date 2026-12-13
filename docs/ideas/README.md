# Ideen — Backlog

**Eine Idee pro Datei**, nummeriert wie die ADRs: `NNNN-kebab-case.md`, vier Stellen, nie
umnummeriert, neue Ideen bekommen die nächste freie Nummer. Ideen sind lebendige Dokumente.
Sobald etwas **entschieden** ist, kommt es als ADR nach [../adrs/](../adrs/) und wird hier nur
verlinkt.

**Schnell ablegen geht vor Vollständigkeit:** Eine Rohidee darf aus Titel, Kopf und ein paar
Stichpunkten bestehen.

## Wie der Backlog funktioniert

- `Value` (0–10, 10 = am wertvollsten) und `Agent Ready` setzt **du oder die Hauptsitzung** ([ADR 0039](../adrs/0039-main-session-directs-the-backlog.md)).
  Die Hauptsitzung tut das nur, wenn keine Frage offen ist, sonst fragt sie. Sie schreibt keinen Code.
- Vor `Agent Ready` braucht die Idee **Akzeptanzkriterien** („Was ist fertig?“), und
  alle Konflikte sind gelöst (`Konflikte: ADR … (…) — gelöst: …`).
- Der **Runner** (zweites Terminal, `/runner`, [ADR 0038](../adrs/0038-idea-backlog-with-runner-agent.md)) nimmt die Agent-Ready-Idee mit dem höchsten
  Value. Bei Gleichstand nimmt er die ältere. Er arbeitet eine nach der anderen, bis keine mehr übrig ist; unter 50 % Auslastung (5 h)
  auch bis zu drei gleichzeitig über Sub-Agents, wenn sie keine Datei gemeinsam haben. Es läuft immer nur ein Runner (Sperre `.runner/lock`).
  Protokoll: [RUNNER.md](RUNNER.md).
- Der Runner entscheidet nichts und schreibt keine ADRs. Bei offenen Fragen, Konflikten oder
  fehlenden Kriterien setzt er `Klärung nötig` und schreibt die Frage in die Idee. Ist der Test
  rot, setzt er seine Änderungen zurück und bricht den Lauf ab.
- Jede fertige Idee wird ein eigener git-Commit (`Idee NNNN: …`); pushen machst du.
- Eine Idee, die von einer unfertigen Idee abhängt, wird übersprungen.
- Vor jeder neuen Idee prüft er die Auslastung (5 h unter 80 %, Woche unter 60 %), damit für
  die Hauptsitzung genug übrig bleibt.

**Status:** Rohidee → Agent Ready → In Arbeit → Umgesetzt · außerdem Klärung nötig, Verworfen.

```mermaid
stateDiagram-v2
  state "Agent Ready" as AgentReady
  state "In Arbeit" as InArbeit
  state "Klärung nötig" as Klaerung
  [*] --> Rohidee
  Rohidee --> AgentReady: du oder Hauptsitzung (Kriterien da, Konflikte gelöst)
  AgentReady --> Klaerung: Runner, offene Frage oder Konflikt
  AgentReady --> InArbeit: Runner nimmt sie
  InArbeit --> Umgesetzt: Test grün
  InArbeit --> Klaerung: Test rot, zurückgesetzt
  Verworfen
```

Ein Lauf des Runners:

```mermaid
flowchart TD
  S(["/runner"]) --> L{"Auslastung 5 h unter 80 %<br/>und Woche unter 60 %?"}
  L -- nein --> Z
  L -- ja --> W{"Agent-Ready-Idee übrig,<br/>deren Abhängigkeiten umgesetzt sind?"}
  W -- nein --> Z([Ende])
  W -- ja --> H["höchster Value,<br/>bei Gleichstand die ältere"]
  H --> K{"Frage, Konflikt oder<br/>fehlende Kriterien?"}
  K -- ja --> KN["Klärung nötig,<br/>Frage in die Idee"]
  KN --> W
  K -- nein --> U[umsetzen, Test]
  U -- grün --> G["Umgesetzt (git: Commit)"]
  G --> L
  U -- rot --> R["zurücksetzen, Klärung nötig"]
  R --> A([Lauf abgebrochen])
```

---

## Agent Ready

| # | Idee | Value | Hinweis |
|---|---|---|---|

## In Arbeit

| # | Idee | Value | Seit |
|---|---|---|---|

## Klärung nötig

| # | Idee | Value | Frage |
|---|---|---|---|

## Rohideen

| # | Idee | Value | Hinweis |
|---|---|---|---|
| [0018](0018-seilloecher-box-bretter-stumpf.md) | Seillöcher fehlen auf „Box-Bretter“ in der Eckvariante `stumpf` | – | vom Runner gefunden, bei 0017 |
| [0020](0020-box-bretter-seilloch-masse.md) | Seilloch-Maße überlappen sich auf „Box-Bretter“ | – | vom Runner gefunden, bei 0019 |
| [0022](0022-vorderansicht-enge-masse.md) | Enge Maße auf der Vorderansicht | – | vom Runner gefunden, bei 0021 |

## Umgesetzt

| # | Idee | Value | Datum · Ergebnis |
|---|---|---|---|
| [0001](0001-plattenbedarf-schubladen.md) | Plattenbedarf für den CNC-Auftrag Schubladen + C1–C3 | – | vor 2026-11-24 · übernommen, siehe Quelle |
| [0002](0002-nesting-vorab.md) | Teile selbst auf der Platte anordnen (Nesting)? | – | vor 2026-11-24 · übernommen, siehe Quelle |
| [0003](0003-kanten-abrunden.md) | Gefräste Kanten leicht abrunden | – | vor 2026-11-24 · übernommen, siehe Quelle |
| [0004](0004-lueftungsloecher-liegeflaeche.md) | Lüftungslöcher in F1, F2 und T1 (Matratzenbelüftung) | – | vor 2026-11-24 · übernommen, siehe Quelle |
| [0005](0005-explosionsansicht.md) | Explosionsansicht als eigener Reiter | – | vor 2026-11-24 · übernommen, siehe Quelle |
| [0006](0006-makerspaces-cnc-umkreis-duisburg.md) | Makerspaces mit CNC-Fräse im Umkreis von 100 km um Duisburg | 8 | 2026-12-02 · 13 Treffer, bester: HRW FabLab Bottrop |
| [0007](0007-makerspace-karte-html.md) | Lokale HTML-Seite: Makerspaces als Liste und OpenStreetMap-Karte | 8 | 2026-12-02 · `makerspaces/` (nur lokal) |
| [0008](0008-makerspace-karte-osm-sperre.md) | Makerspace-Karte: OSM-Sperre „Access blocked“ prüfen und lösen | 9 | 2026-12-02 · Start mit `makerspaces/starten.sh` |
| [0009](0009-anfrage-hrw-fablab.md) | Anfragetext für das Anmeldeformular des HRW FabLab | 9 | 2026-12-02 · `makerspace-anfrage.txt` (nur lokal) |
| [0010](0010-ruecksitz-hoehe-fahrmodus.md) | Rücksitze im Viewer: Sitzfläche immer gleich hoch | 6 | 2026-12-02 · Sitzfläche immer 230 mm |
| [0011](0011-sitze-plausibilitaet.md) | Sitze im Viewer auf Plausibilität prüfen und korrigieren | 7 | 2026-12-02 · 8 Funde behoben, 2 gelassen |
| [0012](0012-lueftungsloecher-r1.md) | Lüftungslöcher auch in der Rückwand R1, Ø 20 bestätigt | 6 | 2026-12-11 · R1 19 Löcher (4 an M1/M2 weg), Blatt 14 |
| [0015](0015-klappbein-sitzbretter.md) | Klappbares, verstellbares Bein unter C1/C2 | 3 | 2026-12-11 · Bein 415,5 mm, Umschalter „Beine ausgeklappt“, Verriegelung offen |
| [0014](0014-seil-verankerung-s1-s2.md) | Verankerung an den Rücksitz-Ösen mit Reepschnur + Karabiner | 7 | 2026-12-11 · 2 × Ø 20 je Seitenwand, V19/V20, Löcher in Viewer + Blättern |
| [0016](0016-blattliste-uebersicht-ueberlappt.md) | Blattliste auf dem Übersichtsblatt läuft in den Schriftkopf | 4 | 2026-12-11 · Liste auf zwei Zeilen, links vom Schriftfeld |
| [0017](0017-seilloecher-hoeher.md) | Seillöcher in S1/S2 höher setzen (y 180/280), über die Schubladenschiene | 7 | 2026-12-11 · Abstand Schiene 22,25 (18 in der Höhe), Oberkante 30 |
| [0019](0019-schienenplan-s-m.md) | Schienenplan: Lage aller Schienen auf S1/S2 und M1/M2 | 8 | 2026-12-13 · Blätter 15–17, je Wandseite eine Ansicht, Höhen ab Oberkante B1 |
| [0021](0021-sitzschienen-1mm-hoeher.md) | Sitzbrettschienen C1/C2 1 mm höher, auf einer Unterlage | 8 | 2026-12-13 · Schiene 1–77 über B1 auf Streifen V21, D1/D2 und DXF unverändert |

## Verworfen

| # | Idee | Grund |
|---|---|---|
| [0013](0013-griffloecher-seitenwaende.md) | Grifflöcher in S1/S2 zum Ein- und Ausheben | 2026-12-11, Bauherr: vorerst keine Löcher; zum Anheben an R1 greifen, bis die Finger unter der Box sind (Schubladen nicht leicht herausnehmbar, hinter S1/S2 nur 20 mm) |

---

## Hintergrund (kein Backlog)

| Datei | Inhalt |
|---|---|
| [RUNNER.md](RUNNER.md) | Protokoll des Runner-Agenten (in allen Projekten gleich) |

## Vorlage

```markdown
# NNNN: Titel der Idee

Status: Rohidee · Value: – · Stand: YYYY-MM-DD
Quelle: Diktat YYYY-MM-DD / ADR … / Runner, YYYY-MM-DD, bei Idee NNNN
Berührt: – (Dateien, die eine Umsetzung ändert, z. B. index.html)
Konflikte: – (z. B. ADR 0002 (…) — gelöst: …)
Hängt ab von: – (z. B. Idee 0006)

## Idee

## Akzeptanzkriterien

(fehlt — vor „Agent Ready“ eintragen)

## Offene Fragen

## Umsetzung

(trägt der Runner ein)
```
