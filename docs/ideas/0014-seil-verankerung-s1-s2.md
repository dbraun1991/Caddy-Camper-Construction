# 0014: Verankerung an den Rücksitz-Ösen mit Reepschnur und Karabiner statt Stahlwinkel

Status: Umgesetzt · Value: 7 · Stand: 2026-12-11
Quelle: Gespräch 2026-12-11 (Bauherr: Seil durch zwei Ø-20-Löcher, Karabiner an die Öse, Reepschnur, Dehnung bei der kurzen Länge vernachlässigbar) → [ADR 0016](../adrs/0016-rear-lashing-eyes-carry-the-hold-down.md), Nachtrag 2026-12-11
Berührt: modell/parameter.json, modell/modell.py, modell/modell.js, modell/zeichnungen.py, docs/zeichnungen/, index.html, List_of_Materials.md, Einkaufsliste.md, README.md, AGENTS.md
Konflikte: ADR 0016 (Stahlwinkel außen an S1/S2) — gelöst: Nachtrag 2026-12-11, Seil statt Winkel
Hängt ab von: –

## Idee

Jede Seitenwand (S1, S2) bekommt hinten zwei Löcher Ø 20 übereinander. Eine Reepschnur läuft durch beide Löcher und
mit einem Schraubkarabiner zur Zurröse des Fahrzeugs an den Rücksitzen. Sie hält das hintere Ende der Box unten,
wenn jemand auf den ausgezogenen Sitzbrettern sitzt (Rechnung im Nachtrag von ADR 0016: etwa 250 N pro Seite). Die
Löcher werden von Hand gebohrt, solange die Box noch offen ist, mit dem Forstner Ø 20 wie die Lüftungslöcher.

## Akzeptanzkriterien

1. In `modell/parameter.json` steht ein neuer Block (z. B. `verankerung`): Durchmesser 20, Lochmitte z = 866 ab
   Heckende, Höhen 115 und 215 mm über dem Ladeboden (y in Welt-Koordinaten), gilt für S1 und S2 gespiegelt, mit
   `_hinweis` auf ADR 0016. Es gibt keine festverdrahteten Zahlen in `modell.py` oder `index.html`.
2. `modell.py` prüft die Löcher und bricht mit klarer Meldung ab, wenn eine Bedingung verletzt ist:
   - Der Lochrand hält mindestens 5 mm Abstand zu den Schienen an S1/S2, zu den eingefahrenen Schubladen und
     Brettern (mit Wangen), zu R1 und zu Zapfen.
   - Der Lochrand hält mindestens 50 mm Abstand zur **Unterkante** des Wandkörpers, in Zugrichtung (das Seil zieht
     nach unten). Zu Ober-, Vorder- und Hinterkante sind es mindestens 20 mm. (Geändert 2026-12-11 nach der Rückfrage
     des Runners, siehe unten.)

   Gibt es eine Kollision, die Werte **nicht** selbst verschieben, sondern die Idee auf „Klärung nötig“ setzen,
   mit den gemessenen Abständen.
3. Die Löcher hängen als Merkmal an S1/S2, etwa wie `lueftung` an T1/R1. Danach `python3 modell/modell.py`
   ausführen: Die Zahl der Überschneidungen steigt nicht, `modell/modell.js` ist neu erzeugt.
4. Zeichnungen:
   - Die Löcher erscheinen auf dem Einzelbrett-Blatt `brett-s-m` und auf „Box-Bretter“, bemaßt ab
     Brettunterkante und Hinterkante.
   - Ein Hinweis steht dabei: „Seil-Verankerung (ADR 0016), Kanten innen und außen ca. R3 brechen“.
   - Die Lüftungs-Bohrpläne bleiben unverändert.
   - `.venv/bin/python modell/zeichnungen.py` läuft für beide Eckvarianten, das PDF ist neu erzeugt.
5. Viewer: S1/S2 zeigen im 3D-Reiter und in der Explosion echte Löcher. Ein Seil im Viewer ist nicht nötig. Die
   Konsole bleibt ohne Fehler.
6. In keiner DXF stehen Löcher; der Korpus wird von Hand gebaut.
7. `List_of_Materials.md`:
   - §H5 Punkt 1 neu (zwei Löcher, Reepschnur, Schraubkarabiner, Länge mit Knoten am Auto einstellen, Kanten
     brechen, Hinweis auf ADR 0016).
   - Punkt 3: „solange die Seile noch nicht sitzen“.
   - Montagereihenfolge Schritt 6 angepasst.
   - Der Satz „Winkelpositionen … im Fahrzeug abgenommen“ bezieht sich nur noch auf die optionalen
     Heckklappen-Ösen.
   - Tabelle V: V3 hat 10 Stück (8 innen + 2 optional auf B1). V10 hat 2 Sätze (nur Heckklappen-Ösen).
   - Neu: **V19** Reepschnur 8 mm, statisch, 2 × ca. 1,5 m. **V20** Schraubkarabiner (Kletterkarabiner mit
     Verschluss), 2 Stück.
   - In §H oder bei V3 die Regel: Die inneren Eckwinkel bleiben aus dem Seilstreifen hinten an S1/S2 heraus
     (z 850–882, ab 95 mm Höhe).
8. `Einkaufsliste.md`:
   - V3, V10 an die neuen Mengen anpassen. V19 und V20 eintragen, mit Preis aus einer aktuellen Shop-Quelle (Link).
   - Weil damit Preise neu erhoben sind: Die „Preisstand“-Regel aus AGENTS.md gilt. Entweder nur die neuen Zeilen
     tragen ein eigenes Datum (2026-12-11), oder der Preisstand bleibt und das steht in „Umsetzung“. Keine
     anderen Preise ändern.
   - Kaufreihenfolge Punkt 3 (M8-Sätze/Winkel) auf das Seil umstellen.
   - Die Gesamtsumme nachziehen.
9. `README.md` und `AGENTS.md` (Implemented bzw. Tie-down, ADR 0016) erwähnen kurz die Seil-Verankerung.
10. Unter „Umsetzung“: gemessene Mindestabstände der Löcher zu Schienen, Schublade und R1 pro Seite.

## Offene Fragen

- **Runner, 2026-12-11 — Kriterium 2 verletzt, nichts geändert.** Mit den Werten aus Kriterium 1 (Ø 20, z = 866,
  y = 115 / 215) liegt der Lochrand nur **24 mm** vor der Hinterkante des Wandkörpers (z = 900), gefordert sind
  mindestens 50 mm. Alle anderen Bedingungen sind erfüllt. Gemessen im Modell (Lochrand bis Teil, in der Wandebene,
  für S1 und S2 gleich):

  | Abstand | Loch y 115 | Loch y 215 | gefordert |
  |---|---|---|---|
  | Hinterkante Wandkörper (z 900) | **24** | **24** | ≥ 50 |
  | Vorderkante / Unterkante / Oberkante | 856 / 87 / 195 | 856 / 187 / 95 | ≥ 50 |
  | R1 (z ab 882) | 6 | 6 | ≥ 5 |
  | Schublade D1/D2 eingefahren (bis z 846,5) | 9,5 | 9,5 | ≥ 5 |
  | Schublade-Schiene E-D1-b / E-D2-a (bis z 850, y 99–152) | 6 | — | ≥ 5 |
  | Sitz-Schiene E-C1-b / E-C2-a (bis z 870, y bis 94) | 11 | — | ≥ 5 |
  | Sitzbrett C1/C2 / Wange | 21,5 / 39,5 | — | ≥ 5 |
  | Zapfen | > 40 | > 40 | ≥ 5 |

  Die 50-mm-Kantenregel lässt sich hinten gar nicht einhalten: Die Lochmitte müsste bei z ≤ 840 liegen, und dort
  steht die eingefahrene Schublade (bis z 846,5). Die Löcher liegen zwangsläufig im Streifen z 850–882 (ADR 0016).
  **Frage:** Gilt die 50-mm-Regel hinten nicht (z. B. nur oben/unten/vorn, hinten reicht der R1-Abstand ≥ 5 mm
  bzw. ein kleinerer Randabstand wie 20 mm)? Oder soll die Lage geändert werden? Das Holz zwischen Lochrand und
  Hinterkante ist 24 mm breit, dahinter ist S1/S2 mit R1 verleimt.

  **Antwort Director, 2026-12-11 — gelöst:** Die 50-mm-Regel war zu pauschal. Das Seil zieht nach unten, deshalb
  zählt die 50-mm-Regel nur zur Unterkante (87 mm, erfüllt). Der 24-mm-Steg zur Hinterkante liegt quer zur
  Zugrichtung und ist hinten mit R1 verleimt, die Mindestabstände zu den anderen Kanten sind jetzt 20 mm.
  Lage bleibt (z 866, y 115 / 215). Kriterium 2 ist angepasst.

- **Runner, 2026-12-11 (zweiter Lauf) — Code V18 ist schon vergeben, nichts geändert.** Kriterium 7/8 verlangen
  neu **V18** Reepschnur und **V19** Schraubkarabiner. `V18` gibt es aber bereits seit
  [ADR 0028](../adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md): „Spanplattenschrauben Torx
  5 × 16 mm (170-kg-Schienen an Wände und Wangen)“, ~60 Stk. — in `List_of_Materials.md` (Tabelle V, Zeile
  Schraubenlänge), `Einkaufsliste.md` (Zeile V18 + Fußnote ²) und `modell/parameter.json` (`_rand_lochreihe`).
  Codes sind stabil (AGENTS.md) und dürfen nicht umnummeriert werden. Auch der Nachtrag in ADR 0016 nennt V18/V19.
  **Frage:** Welche Codes sollen Reepschnur und Karabiner bekommen — Vorschlag **V19** Reepschnur, **V20**
  Schraubkarabiner (nächste freie)? Dann bitte Kriterien 7/8 und den ADR-0016-Nachtrag anpassen. Alles andere
  ist geprüft und passt (Abstände siehe erste Frage; mit der neuen Randregel erfüllt: Unterkante 87 ≥ 50,
  Hinterkante 24 ≥ 20).

  **Antwort Director, 2026-12-11 — gelöst:** Mein Fehler. **V19** Reepschnur, **V20** Schraubkarabiner. Kriterien 7/8 und
  ADR 0016 sind angepasst. V18 (Schrauben 5 × 16) bleibt unverändert.

## Umsetzung

Runner, 2026-12-11.

- **Modell:** neuer Block `verankerung` in `modell/parameter.json` (Wände S1/S2, Ø 20, z 866, Höhen 115/215 über dem Ladeboden, Abstände 5 / 50 / 20 mm). `_seilloecher()` in `modell/modell.py` hängt `seilloecher` (Mitten, Ebene yz, gemessene Abstände) an S1/S2 und bricht ab, wenn eine Regel verletzt ist. Gegenproben mit z 875, y 60 und z 845 brechen wie gewollt ab. 112 Teile, 0 Überschneidungen (vorher 0).
- **Gemessene Abstände je Seite** (S1 = S2, Lochrand bzw. Seil im senkrechten Streifen): R1 6,0 · Schubladenschienen 6,0 · Schublade D1/D2 9,5 · Sitzbrettschienen 11,0 · Sitzbrett C1/C2 21,5 · Wangen 39,5 · Hinterkante 24 · Unterkante des Wandkörpers 87 · Oberkante 95 mm.
- **Viewer:** `lochBrett()` bohrt auch die Seillöcher (Ebene yz), echte Löcher in S1/S2. Headless-Test: Strahlen durch alle Lochmitten treffen nichts (S1/S2 je 2, R1 19, T1 78), keine Konsolenfehler.
- **Zeichnungen:** `zeichne_seilloecher()` auf `brett-s-m` (1:5, Kette ab Unterkante 97/100, 34 ab Hinterkante, Hinweis Kanten R3 brechen) und „Box-Bretter“ (1:10). Beide Eckvarianten + PDF neu erzeugt. CNC unverändert (die DXF ändern sich nur im Zeitstempel).
- **Doku:** `List_of_Materials.md` §H5 Punkt 1 und 3, Montagereihenfolge Schritt 6, Winkelsatz nur noch für die Heckklappen-Ösen, V3 → 10 Stk. mit Seilstreifen-Regel (z 850–882 ab 95 mm Höhe frei lassen), V10 → 2 Sätze, neu V19/V20, Glossar V1 … V20. `Einkaufsliste.md`: V3/V10 Menge, V19 (Edelrid PES Cord 8 mm, Bergfreunde, nur als 50-m-Rolle gefunden, ab 71,96 €) und V20 (Salewa HMS Screw G2, Sport-Conrad, 12,70 €) mit eigenem Preisstand 2026-12-11, Kaufreihenfolge Punkte 1 und 3, Summen neu (Planungsgröße ~1.600 €). README und AGENTS ergänzt.
- **Hinweis:** Meterware 8 mm mit belegtem Meterpreis online nicht gefunden. V19 ist mit der ganzen Rolle gerechnet, im Laden vor Ort wohl deutlich günstiger.
