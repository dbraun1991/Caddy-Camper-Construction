# Zuschnitt im Baumarkt — Material für das HRW FabLab (Termin 09.12.2026)

> **Überholt (2026-12-04):** Gekauft wurde stattdessen über den Online-Zuschnitt von Hornbach (Duisburg-Wanheimerort): 3 × 900 × 1190 in 18 mm, 1 × 900 × 1190 in 12 mm und je ein Probestück 300 × 300. Mehr als 1190 mm Breite schneidet Hornbach nicht. Details in [`Einkaufsliste.md`](../Einkaufsliste.md) §1 „HRW FabLab — Antwort und Vorbereitung“. Diese Seite bleibt als Vorlage, falls einmal ein Zuschnitt mit Resten nötig wird.

Stand 2026-12-04. Von Hand geschrieben, nicht generiert. Grundlage: Fräsbett-Variante 900 × 1250 in [`plattenoptimum/PLATTENOPTIMUM.md`](plattenoptimum/PLATTENOPTIMUM.md). Hintergrund zum FabLab: [`Einkaufsliste.md`](../Einkaufsliste.md) §1 „HRW FabLab — Antwort und Vorbereitung“.

Ziel: **4 Stücke 900 × 1250 mm** (3 × 18 mm, 1 × 12 mm) und **alle Reststücke mitnehmen**. Beim letzten Zuschnitt gab es nur die ausdrücklich bestellten Teile. Deshalb stehen die Reste diesmal als eigene Positionen im Auftrag.

Nur gerade Querschnitte, die 1250-mm-Kante bleibt ungeschnitten. Die Faserrichtung ist egal (`docs/cnc/schubladen/AUFTRAG.md`, Annahme 4). Maßtoleranz ±2 mm ist unkritisch, das Fräsbett hat 10 mm Rand.

## Zettel für den Zuschnitt (ausdrucken oder vorzeigen)

> **Zuschnitt Birke-Multiplex — bitte alle Reststücke mitgeben, auch schmale Streifen.**
>
> **Platte 1: 18 mm, 2500 × 1250** (ganze Platte)
> 1. Quer auf **900** → Stück A 900 × 1250
> 2. Rest quer auf **900** → Stück B 900 × 1250
> 3. **Rest ca. 690 × 1250 — bitte mitgeben**
>
> **Platte 2: 18 mm, 1250 × 1250** (halbe Platte)
> 1. Quer auf **900** → Stück C 900 × 1250
> 2. **Rest ca. 345 × 1250 — bitte mitgeben**
>
> **Platte 3: 12 mm, 1250 × 1250** (halbe Platte)
> 1. Quer auf **900** → Stück D 900 × 1250
> 2. **Rest ca. 345 × 1250 — bitte mitgeben**
>
> Insgesamt 4 Schnitte, 7 Teile zum Mitnehmen.

```
Platte 1 (18 mm, 2500 × 1250)
┌──────────────┬──────────────┬──────────┐
│      A       │      B       │   Rest   │ 1250
│  900 × 1250  │  900 × 1250  │ ~690     │
└──────────────┴──────────────┴──────────┘
      900            900         ~690  (Schnittfuge ~4 mm je Schnitt)

Platte 2 (18 mm, 1250 × 1250)     Platte 3 (12 mm, 1250 × 1250)
┌──────────────┬─────┐            ┌──────────────┬─────┐
│      C       │Rest │ 1250       │      D       │Rest │ 1250
│  900 × 1250  │~345 │            │  900 × 1250  │~345 │
└──────────────┴─────┘            └──────────────┴─────┘
```

## Falls es keine halben Platten (1250 × 1250) gibt

Dann eine ganze Platte 2500 × 1250 kaufen und so schneiden:

- **18 mm:** quer auf 900 → Stück C. Den Rest von ca. 1595 mm ein zweites Mal **halbieren** (→ 2 × ca. 795 × 1250). Dann passen die Reste ins Auto, und alles wird mitgenommen.
- **12 mm:** genauso → Stück D, dazu 2 × ca. 795 × 1250 Rest.

Das kostet etwa 50–100 € mehr, dafür bleiben große Reste übrig. Halbe Platten 1250 × 625 helfen nicht weiter, weil ein 900 × 1250-Stück daraus nicht entsteht.

## Im Baumarkt prüfen

- **Plane Platten** auswählen: Das FabLab spannt per Vakuum, und eine verzogene Platte saugt sich schlecht an. Zu Hause liegend lagern.
- Wenn ein Messschieber dabei ist: die **Dicke** an zwei, drei Stellen messen, vor allem bei der 12-mm-Platte. Die Schlitze der Böden sind auf 12 mm + 0,2 mm Luft gezeichnet. Liegt die Platte deutlich darüber, die DXF vor dem 09.12. neu erzeugen. Werte notieren.
- Qualität mindestens eine gute Sichtseite (BB).

## Was zum FabLab mitkommt

Nur das Material (Entscheidung Bauherr, 2026-12-04): die Stücke A–D und die Reste (für einen Probeschnitt). Fräser, Opferplatte und Spannmittel stellt das FabLab.

Welche Teile auf welchem Stück liegen: A/B/C (18 mm) — C1, C2, C3 + 1 × D3-S · 4 × D1-S/D2-S + 1 × D3-S · alle E1/E2 + 6 Wangen; D (12 mm) — die drei Böden. Bild: [`plattenoptimum/fraesbett-900x1250-18mm.svg`](plattenoptimum/fraesbett-900x1250-18mm.svg), [`…-12mm.svg`](plattenoptimum/fraesbett-900x1250-12mm.svg).
