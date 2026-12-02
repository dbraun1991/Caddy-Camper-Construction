# 0010: Rücksitze im Viewer: Sitzfläche immer gleich hoch

Status: Umgesetzt · Value: 6 · Stand: 2026-12-02
Quelle: Auftrag 2026-12-02
Berührt: index.html
Konflikte: –
Hängt ab von: –

## Idee

Im Viewer springt die Sitzfläche der Rücksitze: umgeklappt ist ihre Oberkante bei 230 mm über dem Ladeboden
(`rsTop - rsBackH` = 310 − 80), hochgeklappt (Fahrmodus 2) bei 430 mm (`sitzH`). Der Nutzer: Die Sitzfläche müsste immer
gleich hoch sein. Gemessen sind nur die Oberkante der umgeklappten Lehne (310 mm) und die Ladetiefe (920 mm), der
Rest sind Platzhalter (ADR 0010, ADR 0019). Die Höhe der Lehne (950 mm ab Ladeboden, Kopfstützen bis 1160 mm) gehört mit geprüft.

## Akzeptanzkriterien

1. Sitzfläche hochgeklappt: Oberkante 230 mm, aus derselben Größe berechnet wie umgeklappt (`rsTop - rsBackH`), keine
   zweite Zahl. Die gemessenen 310 mm und `modell/` bleiben unverändert.
2. Lehne und Kopfstützen sinken um dieselben 200 mm: Lehne bis 750 mm, Kopfstützen bis 960 mm. Die Lehne behält so
   ihre 520 mm über der Sitzfläche. Im Kommentar bleibt stehen, dass das Platzhalter sind.
3. Rückseite der Lehne bleibt bei z = Ladetiefe (920 mm). Umgeklappte Darstellung, Vordersitze und Hülle unverändert.
4. In „Umsetzung“ als Tabelle: Höhen vorher/nachher von Sitzfläche, Lehne und Kopfstützen der Rücksitze, daneben die
   Vordersitze und das Dach. Ein Satz, ob es zusammenpasst. Passt etwas anderes nicht: nur notieren, nicht ändern.
5. Fahrmodus 1, Fahrmodus 2, Schlafmodus und der Knopf „Rücksitze“ im Browser angesehen: Bilder der Seite passen,
   Sitze stoßen im Fahrmodus 2 nicht sichtbar in Box oder Klappbretter. Keine Konsolenfehler.

## Offene Fragen

## Umsetzung

Runner, 2026-12-02.

**Geändert:** `index.html`. Die Höhe der hochgeklappten Sitzfläche wird jetzt aus `rsTop - rsBackH` berechnet. Die Lehne ist
520 mm höher, die Kopfstützen hängen an der Lehne.

### Höhen (Oberkante in mm über dem Ladeboden)

| Teil | vorher | nachher |
|---|---|---|
| Rücksitz, Sitzfläche umgeklappt | 230 | 230 |
| Rücksitz, Sitzfläche hochgeklappt | 430 | 230 |
| Rücksitz, Lehne hochgeklappt | 950 | 750 |
| Rücksitz, Kopfstützen hochgeklappt | 1160 | 960 |
| Vordersitz, Sitzfläche | 250 | 250 |
| Vordersitz, Lehne mit Kopfstütze | 850 | 850 |
| Dach | 1200 | 1200 |

Es passt zusammen: Die Sitzflächen vorn und hinten liegen nur 20 mm auseinander, und unter dem Dach bleiben 240 mm frei.
Auffällig, nicht geändert: Die Kopfstützen hinten sind 110 mm höher als die vorn. Fast alle Werte sind Platzhalter.

### Kriterien

1. Sitzfläche 230 mm aus derselben Größe. `modell/` unverändert.
2. Lehne 750, Kopfstützen 960 mm. Der Kommentar nennt sie weiter Platzhalter.
3. Nur die eine Zeile mit Höhen und Tiefen geändert (git diff).
4. Siehe Tabelle.
5. Chrome ohne sichtbares Fenster: Schlafmodus, Fahrmodus 1 und 2 sowie alle drei Stellungen des Knopfs von hinten und von der Seite fotografiert, die wichtigsten Bilder angesehen. Sitze berühren weder Box noch Klappbretter. Keine Konsolenfehler.

Test: `python3 modell/modell.py` läuft, weiterhin 0 Überschneidungen.
