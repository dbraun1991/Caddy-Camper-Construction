# 0010: Rücksitze im Viewer: Sitzfläche immer gleich hoch

Status: Agent Ready · Value: 6 · Stand: 2026-12-02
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
