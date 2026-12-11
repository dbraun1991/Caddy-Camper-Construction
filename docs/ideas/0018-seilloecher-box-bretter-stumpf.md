# 0018: Seillöcher fehlen auf „Box-Bretter“ in der Eckvariante `stumpf`

Status: Rohidee · Value: – · Stand: 2026-12-11
Quelle: Runner, 2026-12-11, bei Idee 0017
Berührt: modell/zeichnungen.py, docs/zeichnungen/
Konflikte: –
Hängt ab von: –

## Idee

Auf dem Blatt „Box-Bretter“ (1:10) zeichnet `zeichne_bretter()` die Seillöcher von S1/S2 nur bei Wänden mit
Rohzuschnitt (`"zuschnitt" in t`), also nur in der Variante `gezapft`. In `stumpf` fehlen dort Löcher, Bemaßung und der
Hinweis „Seil-Verankerung: 2 × Ø 20 …“. Auf `brett-s-m` sind sie in beiden Varianten vorhanden. Das war schon vor
Idee 0017 so (seit Idee 0014). Auch der Hinweistext rechts auf `brett-s-m` erwähnt die Löcher in `stumpf` nicht
(dort steht nur „Ohne Zapfen: Platte nur auf Rohmaß zuschneiden.“).

## Akzeptanzkriterien

(fehlt — Hauptsitzung)

## Offene Fragen

- Soll `stumpf` überhaupt noch gepflegt werden? Der Korpus ist gezapft gebaut (2026-11-24).

## Umsetzung

(trägt der Runner ein)
