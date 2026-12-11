# 0015: Klappbares, längenverstellbares Bein unter den Sitzbrettern C1/C2

Status: Rohidee · Value: 3 · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: unter den Sitzbänken an der äußersten Kante ein Bein zum Abklappen, je nach Untergrund leicht kürzer oder länger; nicht für den Tisch C3; im Viewer mit Umschalter „ausgeklappt“; Umbau für später, vorerst mit Erwartungswerten arbeiten)
Berührt: – (offen; vermutlich modell/parameter.json, modell/modell.py, modell/modell.js, index.html, modell/zeichnungen.py, List_of_Materials.md, Einkaufsliste.md, README.md)
Konflikte: –
Hängt ab von: –

## Idee

Ein Bein an der Außenkante jedes Sitzbretts, nach innen unter das Brett klappbar. Im Bankmodus steht es auf dem Boden.
So geht das Gewicht der sitzenden Person in den Boden statt als Hebel über die Schienen in die Box. Das entlastet die
170-kg-Schienen, und das Kippmoment sinkt (bisher ~770 Nm bei zwei Personen, ADR 0016, Nachtrag 2026-12-11). Die
Seil-Verankerung (Idee 0014) bleibt als Sicherung, falls das Bein nicht ausgeklappt ist.

Platz laut Modell (mm):
- C1 (Brett x 250–522, Unterseite y 65,5, Wangen x 250–268 und 504–522, Wangen-Unterkante y 41).
- Zwischen den Wangen ist es 236 mm breit und 47,5 mm hoch bis zur Oberkante von B1 (y 18), auf einer Länge von 870 mm.
- Ein zusammengeklapptes Bein darf deshalb höchstens etwa 40 mm dick sein.
- Die Beinlänge ist etwa 415 mm (Brettunterseite 65,5 + `fahrzeug.ladekante_hoehe` 350). Die 350 sind **nicht gemessen**.

Vorschlag (Director): Teleskop-Rohr Ø 25–30 mit Rastknopf (Verstellweg ≥ 100 mm), eventuell mit einem Stellfuß zum
Feinjustieren. Dazu ein Klappbeschlag, der ausgeklappt einrastet, und eine Klapperhalterung für die Fahrt. Bein
so einstellen, dass es ohne Last gerade aufsteht, dann erst setzen. Ein zu langes Bein verspannt die Schiene.

## Akzeptanzkriterien

(fehlt — vor „Agent Ready“ eintragen, nach Klärung der Fragen)

## Offene Fragen

Geklärt 2026-12-11:
- Nur C1/C2, nicht C3.
- Das Bein kommt ins Modell. Im Viewer gibt es einen Umschalter „Bein ausgeklappt“.
- Es ist ein Umbau für später. Die Maße sind Erwartungswerte; Ladekante 350 gilt, bis sie gemessen ist.

Offen:
1. **Wie bleibt das Bein bei 90°?** Vorschlag des Directors, Entscheidung fehlt:
   - Ein selbstarretierender Klappbeschlag für Tischbeine, 38 × 38 mm, rastet bei 90° ein und wird mit einem Hebel
     gelöst. Zusammengeklappt ist er etwa 42 mm hoch; frei sind 47,5 mm, das ist knapp, vor dem Kauf nachmessen.
   - Darin steckt ein Holzbein aus zwei Leisten. Die untere Leiste hat ein Langloch und wird mit einer
     Sterngriffschraube festgeklemmt, das ergibt etwa 100 mm stufenlosen Verstellweg.
   - Unten kommt ein Gummifuß dran.
   - Alternativen: ein Scharnier mit Anschlag, das Bein ein paar Grad über 90° nach außen gestellt, sodass die Last
     es an den Anschlag drückt, dazu ein Riegel. Oder Teleskop-Rohr Ø 25–30 mit Rastknopf.

## Umsetzung

(trägt der Runner ein)
