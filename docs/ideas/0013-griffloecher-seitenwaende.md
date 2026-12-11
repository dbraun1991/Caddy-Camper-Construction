# 0013: Grifflöcher in den Seitenwänden S1/S2 zum Ein- und Ausheben der Box

Status: Verworfen · Value: – · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: Löcher in S1/S2 würden das seltene Ein-/Ausbauen erleichtern, dafür reichen wenige)
Berührt: modell/parameter.json, modell/modell.py, modell/modell.js, modell/zeichnungen.py, docs/zeichnungen/, index.html, List_of_Materials.md, README.md
Konflikte: ADR 0016 (Zurrwinkel außen am hinteren Ende von S1/S2, Fläche muss frei bleiben); ADR 0032 (Erleichtern der Seitenwände, offen; hier geht es nur um Griffe, nicht ums Gewicht)
Hängt ab von: –

## Idee

In S1 und S2 je ein paar Löcher, an denen man die Box greifen und tragen kann. Die Box wird selten aus- und
eingebaut. Die Wände sind noch nicht verleimt und lassen sich flach bohren. Werkzeug: Forstnerbohrer
(Ø 20 ist vorhanden), eventuell zwei Löcher, die mit der Stichsäge zu einem Langloch verbunden werden.

Was das Modell vorgibt (mm, Welt-Koordinaten):
- S1 ist 18 mm dick, die Innenfläche liegt bei x = 542, der Körper reicht von y 18 bis 320.
- Innen liegt die Schiene des Sitzbretts bei y 18–94 und die Schiene der Schublade bei y 99–152, beide 19 mm dick.
- Darüber bleiben bis zur Schublade D1 (Außenfläche x = 522) nur **20 mm Luft** hinter der Wand.
- Frei ist der Streifen y ≈ 165–300 über die ganze Länge. Die Zapfen sitzen nur an der Ober- und Unterkante.
- Am hinteren Ende (z ≈ 900) sitzt außen der Zurrwinkel (ADR 0016).
- Im Auto liegt die Box zwischen den Radkästen, Ladebreite 1120 mm. Von der Seite kommt man dort nicht an die Wand,
  nur von der Heckklappe aus an das vordere Ende. An das hintere Ende kommt man erst, wenn die Box halb draußen ist.
- Zum Vergleich: Hinter der Rückwand R1 liegen bis zu den Schubladen (Rückseite z = 846,5) gut 35 mm Luft, dort
  greift es sich besser. Vorn ist die Box offen, da greift man B1 oder T1 direkt.

## Entscheidung (Bauherr, 2026-12-11)

**Vorerst keine Grifflöcher.** Zum kurzen Anheben greift man an der Rückwand R1 (dahinter gut 35 mm Luft), bis die
Finger unter der Box sind. Antworten auf die offenen Fragen, falls die Idee wieder aufgegriffen wird:

1. Fingerplatz: Die Schubladen lassen sich nicht leicht herausnehmen. Vor dem Ausheben bleiben sie also drin, hinter
   S1/S2 bleiben nur 20 mm.
2. Form: Es gibt Forstnerbohrer bis etwa Ø 40. Ein Langloch wäre also nicht auf Ø 20 beschränkt.
3. Lage und Anzahl: nicht entschieden.
4. R1: Dort greift man ohne Loch, ein Griffloch ist nicht geplant.

## Akzeptanzkriterien

(fehlt — vor „Agent Ready“ eintragen, nach Klärung der Fragen)

## Offene Fragen

1. **Platz für die Finger:** Hinter S1/S2 sind nur 20 mm bis zur Schublade. Zum Einhaken braucht man eher 25–30 mm.
   Kommen die Schubladen (und die Sitzbretter) vor dem Ausheben heraus? Dann ist innen genug Platz. Sonst klemmen
   die Finger.
2. **Form:** einzelne Löcher Ø 20 (ein Finger je Loch, eng) oder ein Langloch aus zwei Bohrungen plus Stichsäge?
   Üblich ist etwa 30–35 × 100 mm. Mit Ø 20 wäre es ein 20 × ~100 mm-Schlitz, also knapp. Gibt es einen größeren
   Forstner (Ø 30/35)?
3. **Lage und Anzahl:** pro Wand zwei Griffe, je einer vorn und einer hinten, mit genug Abstand zum Zurrwinkel?
   Oder nur einer pro Wand? Höhe mittig im freien Streifen (y ≈ 230)?
4. **Auch an R1?** Dahinter ist mehr Platz (35 mm). Ein Griff in R1 hilft der Person, die am hinteren Ende trägt.
   Wenn ja: R1 bekommt auch die Lüftungslöcher (Idee 0012), die Griffe müssen dazu Abstand halten.

## Umsetzung

(trägt der Runner ein)
