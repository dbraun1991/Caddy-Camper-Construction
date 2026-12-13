# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

## What this is

A planning project for converting a VW Caddy Mk3 (Kombi, 05/2012, usable load width 1,120 mm)
into a camper: a fixed under-floor storage unit with three pull-out sections
(2 drawers + a seat/table board each) and a stacked sleeping platform. The repo holds
both the physical build plan (materials, dimensions, joinery) and a browser-based
3D viewer used to check that plan visually before cutting any wood.

There is no application server, no package.json, and no build pipeline. Viewing
needs only static files (`index.html`, `modell/modell.js`, `docs/zeichnungen/`);
regenerating them after a dimension change runs two Python scripts (ADR 0015).

## Repo structure

```
index.html                 — viewer: tab "Dynamisch" (Three.js r128 via CDN), tab "Explosion"
                              (one assembly exploded, ADR 0036), tab "Statisch"
                              (workshop drawings), tab "DXF · CNC" (docs/cnc/cnc.js);
                              builds all parts from modell/modell.js
modell/parameter.json      — single source of all build dimensions (mm)
modell/modell.py           — derives every part as a box + overlap check → modell/modell.js
                              (stdlib only; generated file is committed)
modell/zeichnungen.py      — build123d: 17 A3 sheets as SVG per corner variant plus
                              werkzeichnungen.pdf (all sheets, for printing)
                              → docs/zeichnungen/ (committed)
modell/cnc.py              — 2D DXF per board for a CNC routing service, dogbones +
                              slot clearance from `cnc` in parameter.json → docs/cnc/
                              (committed, ADR 0023)
modell/plattenoptimum.py   — cheapest sheet-format mix (least offcut) for the drawer job
                              plus a "Fräsbett" variant (smaller router, sheets cut
                              into bed-sized pieces, `FRAESBETTEN`) → docs/plattenoptimum/
                              (committed, rerun after a size change)
modell/requirements.txt    — build123d (+ cairosvg, pypdf) for drawings and DXF; .venv/ (gitignored)
List_of_Materials.md       — bill of materials, dimensions, hardware options, joinery (§H)
Einkaufsliste.md           — shopping list, current prices, total budget estimate
Hinweise-Sommernutzung.md  — legal (rasten vs. campen), payload, ventilation, privacy/
                              insect protection for summer-only use — not build-specific,
                              but references the build where it's affected (Bankmodus,
                              F2 headrest mounting, ADR 0012)
README.md                  — usage, controls, dimensions overview, render architecture notes
docs/adrs/                 — architecture decision records (see below)
docs/ideas/                — idea backlog, NNNN-kebab.md, German (README.md = backlog, RUNNER.md = runner protocol)
docs/zuschnitt-baumarkt.md — hand-written DIY-store cut order (4 × 900 × 1250, keep all offcuts) for the HRW FabLab sessions
docs/zeichnungen/          — generated drawings, one folder per `eckausbildung` variant
docs/cnc/                  — generated DXF + AUFTRAG.md + vorschau/*.svg per variant and for the
                              drawer boxes (docs/cnc/schubladen/, ADR 0024),
                              cnc.js (parts + notes for the viewer tab, via <script src>)
makerspaces/               — standalone page: makerspaces with CNC routers, list + Leaflet/OSM map (ADR 0040), local only (gitignored);
                              leaflet/ is a vendored copy. `daten.js` mirrors the table in `Einkaufsliste.md` §1:
                              always change both together
```

There are no tests or linter. "Running" the project means opening `index.html` in
a browser (internet connection required on first load for the Three.js CDN
script). After editing `modell/parameter.json` or `modell/modell.py`, regenerate:
`python3 modell/modell.py`, `.venv/bin/python modell/zeichnungen.py` and
`.venv/bin/python modell/cnc.py` (add
`--png` to also render PNGs for a visual check; PNGs are gitignored). The overlap
count printed by both scripts is the closest thing to a test — it should only go
down.

## Conventions to preserve

- **Language**: all user-facing content (UI strings, README, code comments in
  `index.html`) is German. Keep new user-facing text in German; match the existing
  tone. `AGENTS.md` and `docs/adrs/` are the exception — write those in English.
- **Units**: all real-world dimensions are millimeters. `index.html` converts to
  Three.js scene units via a single scale constant `S = 0.01` (1 mm = 0.01 units).
  Don't introduce a second unit system or hardcode pre-scaled numbers — add new
  geometry in mm and let `box()` apply `S`.
- **One source for build dimensions** ([ADR 0015](docs/adrs/0015-shared-model-data-for-viewer-and-drawings.md)).
  Build parts (corpus, platform, drawers, boards, rails, mattress) are defined
  only in `modell/parameter.json` + `modell/modell.py`. Never add a build part or
  a dimension directly in `index.html` or `zeichnungen.py` — add it to the model
  and regenerate. Only the Caddy shell (vehicle context, not built) lives in
  `index.html`.
- **No bundler, no framework, opens without a build step.** The viewer loads
  `modell/modell.js` via `<script src>` (not `fetch`, which fails on `file://`).
  Python is for generating, never needed to view.
- **Keep the files in sync.** A dimension, part, or hardware change in the model
  usually needs to be reflected in `List_of_Materials.md` and `README.md` (e.g.
  section widths, rail specs, board thicknesses), and a part or quantity change
  also affects `Einkaufsliste.md`.
- **Part codes + long names.** Codes (`T1`, `S1`, `C3`, …) are stable
  position numbers used by the model, drawings and ADRs — don't renumber them.
  User-facing German text pairs them with the long name from the glossary in
  `List_of_Materials.md` ("Bezeichnungen"), e.g. "Klappbrett Rücksitz (F1)";
  the model's `name` field holds the same long name (`GRUPPEN`, `ELEMENTE` in
  `modell/modell.py`). Keep the three in sync when adding a part. Board letters
  are English mnemonics ([ADR 0022](docs/adrs/0022-mnemonic-board-codes.md),
  2026-11-07): `B1` Bottom (Bodenplatte), `R1` Rear (Rückwand), `S1`/`S2` Side,
  `M1`/`M2` Mid (dividers), `T1` Top (Deckplatte), `F1`/`F2` Fold (hinged
  sleeping boards), hinges `H1-*`/`H2-*`. Before that the boards were
  `F1`, `B1`, `B2-F`/`B2-B`, `B3-1`/`B3-2`, `A1`–`A3` — the same codes now mean
  different parts, so read dated notes and old printouts with care.
  Fasteners/fittings are `V1`–`V17` (renamed from `F1`–`F17` on 2026-10-17).
- **Left/right means as seen from the driver's seat** (facing forward, LHD):
  left = driver side = +x, right = passenger side = −x. Section `L` (`C1`, `D1`,
  `S1`) is on the driver side. The Vorderansicht looks forward through the
  tailgate, so left in the drawing is left for the driver too.
- **Prices in `Einkaufsliste.md` are dated estimates**, not quotes. They carry a
  "Preisstand" line — when refreshing them, re-check the sources and move that
  date; don't edit individual numbers and leave a stale date behind.
- **Scene graph**: all geometry lives permanently in the static group `sg`; mode
  switching (`setMode`) moves, along Z by the rail length, the parts whose
  model entry has `faehrt` set (drawer boxes + fronts, seat/table boards, and
  their rail inner-members), and in the two driving modes rotates the pivot
  groups of the hinged boards `F1`/`F2` by 180° around the axes in
  `MODELL.klappachsen` ([ADR 0019](docs/adrs/0019-hinged-sleeping-boards-fold-onto-the-corpus.md)).
  Extension is tracked per element (`ausgefahren[C1…D3]`, each moving part
  mapped by `elementVon()` / `kasten`): the mode sets the defaults, then a click
  or tap on an element (raycast, not while dragging) toggles just that one in
  Schlaf-/Bank-/Packmodus — not in the driving modes.
  See [docs/adrs/0004-static-scene-graph-with-z-position-toggle.md](docs/adrs/0004-static-scene-graph-with-z-position-toggle.md)
  before changing how modes are represented.
- When a change reflects a real architectural or build decision (not just a tweak),
  add or update an ADR in `docs/adrs/` rather than only explaining it in a commit
  message.

## Features & Future Work

### Implemented

- Measured strap hinges `V17` ([ADR 0037](docs/adrs/0037-strap-hinges-layout-plate-on-the-fixed-side.md),
  2026-11-22): base plate 70 × 30, strap 35 × 145 (4 large) / 115 (2 small),
  three large on top of `T1`↔`F1`, small–large–small under `F1`↔`F2`, x = −400 / 0 /
  +400; plate on the fixed side, strap on the swinging board. Model parts
  `H…-n-G` / `H…-n-B` with `auf` (board) + `seite`, leaves on `F1`/`F2` rotate via
  `klappt_mit`, knuckles as `MODELL.scharnierrollen` (viewer only). Drawn on the
  Bohrplan sheets, "Box-Bretter" and the overview (`zeichne_scharniere()`);
  smallest vent-hole-to-leaf distance 22.5 mm. Stack 390 mm.
- Folding legs under the seat boards (idea 0015, 2026-12-11, expected values, lock at 90° deliberately
  open): `klappbein` in `modell/parameter.json`, parts `C1-K`/`C2-K` (`_klappbeine()`, travel with their
  board, `klappachse` + `box_ausgeklappt`; length = board underside + `fahrzeug.ladekante_hoehe`, not
  measured), checks folded clearance to `B1`/cheeks ≥ 5 mm and floor contact; deployed overlaps in
  `MODELL.kollisionen_klappbein` (`klappbein_kollisionen()`). Viewer: button "Beine ausgeklappt" — a leg
  stands only while its board is extended, never in the driving modes; Bankmodus sets it on, other modes
  off; the leg rotates in its own pivot group that travels in z. Explosion C1/C2 and the sheet
  `elemente-c1-c3` (`zeichne_klappbein()`: side view 1:10 + folded leg in the cross-section) show it. Not in
  any DXF, not in `Einkaufsliste.md` until the hardware is chosen.
- Exploded-view tab "Explosion" ([ADR 0036](docs/adrs/0036-exploded-view-tab.md), 2026-11-17):
  dropdown Box / D1/D2 / D3 / C1/C2 / C3, slider "Auseinander" 0–250 mm,
  code labels + long name on hover/tap, toggleable legend code → long name,
  tenons green; own scene/camera,
  geometry via `window.BAUTEILE3D` from the 3D tab, directions from
  `modell.explosion()` → `MODELL.explosion` (add new parts there).
- Ventilation holes in `T1`/`F1`/`F2` and the rear wall `R1` ([ADR 0035](docs/adrs/0035-ventilation-holes-in-the-sleeping-boards.md)):
  pattern rotated 45° (`lueftung.muster: diagonal`, builder 2026-11-17: diagonal
  lines every 140 mm along an edge = 70 mm helper grid, every other crossing
  drilled; Ø 20 confirmed 2026-12-11, Forstner, F1 drilled), holes skipped near hinges and walls
  under `T1` (`_lueftung()`); `R1` (idea 0012) has the grid in its own plane
  (`lueftung.ebene: xy`, holes `[x, y]`), skipping holes near every part that
  touches it (`M1/M2` end faces + tenons, own tenons) → 19 holes, 197 in total.
  Drawn with real holes in the viewer (`lochBrett()`, both planes), drawing
  sheets "Bohrplan Liegefläche" (helper grid, `zeichne_bohrplan()`), "… Randmaße"
  (where each diagonal meets the board edges, ordinates from the bottom-left
  corner, `zeichne_bohrplan_rand()`) and "Bohrplan Rückwand R1" (both methods,
  seen from behind = outer face, passenger side left, `zeichne_bohrplan_r1()`),
  1:10, drilled by hand — not in any DXF.
- Drawer CNC job: R2 edge break on the top side as DXF layer `KANTE_R2`
  ([ADR 0034](docs/adrs/0034-milled-r2-edge-break-top-side-only.md), `_kanten_r2()`
  in `cnc.py`): top rims, grip, windows, holes, `C1`–`C3` all round; joint faces,
  bottoms, cheeks sharp; underside by hand. Plate-count estimate per job
  ([ADR 0033](docs/adrs/0033-plate-count-estimate-shop-nests.md)).
- 3D viewer with orbit (drag), pan (right-drag / Shift-drag / two fingers),
  zoom (scroll/pinch), double-click on a part to make that point the orbit
  centre, and camera reset (also resets the centre), mouse + touch. A single
  click on an element toggles it after ~260 ms so a double-click does not.
- Five modes — Schlafmodus / Bankmodus / Packmodus, plus Fahrmodus 1/2 (hinged
  boards `F1`/`F2` folded onto the box; in 2 also rear seats upright, 5 seats,
  ADR 0019) — toggling the extension of
  3 drawers and 2 seat boards + 1 table board along the rails; in Schlaf-,
  Bank- and Packmodus a click/tap on a drawer or board extends/retracts it
  individually.
- Full corpus geometry (side walls, back wall, floor, two dividers) at real
  dimensions, plus the three-piece sleeping platform and a mattress outline.
- Rail visualization as a telescope ([ADR 0030](docs/adrs/0030-telescopic-rail-visualization.md),
  replacing ADR 0005): wall housing stays, middle member travels
  `auszug_mitte`, inner member + lock lever travel with the element; silver
  grey, darker further in; dimensions from `schienen.typen.*` (80 kg values
  estimated). The model still has one box per runner side.
- Mobile support: pinch-zoom, controls clear of the phone's system navigation
  (`100dvh` + safe-area inset), legend toggle button ("Legende", hidden by
  default at ≤ 700 px width, on a dark backing when shown).
- Translucent Caddy shell (60 % opacity, open rear, visible by default, toggle button) in its own group
  `caddyG`, see [ADR 0009](docs/adrs/0009-translucent-caddy-shell-overlay.md) and
  [ADR 0010](docs/adrs/0010-detailed-caddy-shell.md): door openings, front seats,
  rear bench (flipped flat / removed toggle), load-floor reference plane.
  Tailgate shown permanently open (hinged at the roof edge). Load width, folded
  rear-seat height and length to the headrests come from the measured
  `fahrzeug` block in `modell/parameter.json`; everything else is a placeholder.
- Shared part model (`modell/`) driving both the 3D tab and build123d workshop
  drawings (Draufsicht / Vorderansicht / Seitenansicht, A3 1:5, hidden edges
  dashed, overlaps red, intended tenon overlaps green) for the two
  corner-construction variants (`gezapft`, `stumpf`), a fourth sheet
  "Box-Bretter" (every corpus/platform board flat at 1:10 with tenons, slots and a
  cut list, `zeichne_bretter()`), three single-board sheets at 1:5 (`brett-b1-t1`,
  `brett-s-m`, `brett-r1`, `zeichne_detail()`) with every tenon, slot and
  notch dimensioned from the board edge and the waste shaded, two drawer sheets
  at 1:5 (`schublade-d1-d2`, `schublade-d3`, `zeichne_schublade()`: every box
  board flat with the CNC contour from `modell.schubladen_bretter()` minus
  dogbones/clearance, dimensioned: fingers, bottom slots/tabs, windows/holes,
  grip, runner band), a sheet for the seat/table elements at 1:5
  (`elemente-c1-c3`, `zeichne_elemente()`: board and cheek flat with notch/tenon
  positions and overall sizes, plus a cross-section, for checking the milled
  parts), three runner sheets at 1:5 at the end of the set (sheets 15–17, `schienen-s1-s2`,
  `schienen-m1`, `schienen-m2`, `zeichne_schienenplan()`, idea 0019: each wall face seen
  frontally, runners found by their x position via `schienen_an()`, bottom edge / hole line /
  top edge from the top of `B1`, opposite-face runners dashed), every board on every sheet with its overall length and height
  dimensioned in addition to the chains (builder, 2026-11-15), an overview sheet
  "Bezeichnungen" (sheet 1: isometric view with board codes + table of every
  code and long name, `zeichne_uebersicht()`), all sheets merged into
  `werkzeichnungen.pdf` per variant for printing on A3, DXF files for a CNC
  service (`modell/cnc.py`, [ADR 0023](docs/adrs/0023-cnc-dxf-export-with-dogbones.md):
  dogbones and slot clearance from the `cnc` parameters, which are still
  assumptions until a service confirms cutter Ø and fit; shown in the viewer tab
  "DXF · CNC" with previews, downloads and the same notes as `AUFTRAG.md`,
  generated from one list in `cnc.abschnitte()`); the drawer boxes are a second
  CNC job (`docs/cnc/schubladen/`, [ADR 0024](docs/adrs/0024-cnc-drawer-boxes-finger-joints-and-lightening-windows.md):
  finger-jointed corners, 12 mm bottom with tabs through slots in all four walls,
  lightening windows in the side walls of `D1/D2` (reach in while seated) and a
  Ø 25 mm hole grid in `D3` so nothing falls out (ADR 0026), both keeping the
  runner band solid; board
  geometry from `modell.schubladen_bretter()`, parts `D*-S`/`-E1`/`-E2`/`-B`; no front
  panels, the box front `-E1` is the visible front with a milled grip cut-out and
  every end wall gets the hole grid ([ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md),
  `D1-F`…`D3-F` retired); the 3D tab
  draws the drawers from these boards via `modell.schubladen_3d()` → `MODELL.schubladen_3d`,
  extruded `THREE.Shape`s, instead of the `D1`–`D3` blocks), plus an overlap
  report in the "Statisch" tab and a collision toggle in the 3D tab
  ([ADR 0015](docs/adrs/0015-shared-model-data-for-viewer-and-drawings.md)).
- Full bill of materials with cut list, hardware options and links, and a
  documented joinery method for every junction in the build
  ([List_of_Materials.md](List_of_Materials.md) §H): corpus shell (ADR 0007),
  rail-to-wall attachment (§H1), drawer boxes (ADR 0024, replacing ADR 0011's
  box joinery) and front panels (ADR 0011),
  sleeping-platform board joints (§H4), and vehicle tie-down (ADR 0012, amended by ADR 0016:
  rear lashing eyes beside the corpus; since the 2026-12-11 amendment a rope anchor instead of the
  brackets — idea 0014: two Ø 20 holes per side wall, `verankerung` in `modell/parameter.json`,
  `_seilloecher()` checks clearances and hangs `seilloecher` on `S1/S2`, drawn on `brett-s-m` and
  "Box-Bretter", real holes in the viewer; cord `V19`, screwgate carabiner `V20`).
- Shopping list with dated price estimates, a three-tier total budget, and a
  buy order derived from the assembly order ([Einkaufsliste.md](Einkaufsliste.md)).
- Summer-use considerations beyond the physical build — legal distinction between
  resting and camping (directly relevant because Bankmodus extends furniture out
  the open tailgate), a rough build-weight estimate against vehicle payload,
  ventilation (both heat buildup *and* CO2 from breathing — the latter is not
  seasonal and is treated as in-scope, not deferred), privacy/insect protection
  ([Hinweise-Sommernutzung.md](Hinweise-Sommernutzung.md)). Standheizung and
  condensation/mould management (moisture settling on cold surfaces) are
  deliberately out of scope there — summer-only use was the stated assumption;
  revisit if the vehicle is ever used outside summer. Don't conflate that
  deferred condensation topic with the CO2/fresh-air one, which stays covered
  year-round.

### Open / planned (tracked in README "Weiterführende Planung")

- **Lightening the corpus — open, [ADR 0032](docs/adrs/0032-lightening-the-corpus-boards-hole-grid-or-windows.md)** (2026-11-13): boards are
  already cut to size on site. Options: hole grid (builder's preference) or
  windows in `S1/S2`, `R1` (hole grid only: sole wall against lateral racking,
  open front), optionally `B1`; `T1`, `F1/F2`, `M1/M2` stay solid. Saves
  ~1.5–6.5 kg; only worth it if the tenon reliefs/slots get CNC-milled on the
  existing blanks anyway. Don't change the model until the builder decides.
  **Update 2026-11-24:** the corpus is finished — the builder cut all tenons
  and slots by hand with a jigsaw (very exact, in their view). No corpus CNC
  job any more, so the CNC premise above is gone; lightening would now mean
  drilling/sawing the assembled boards by hand. Don't propose CNC for the corpus.
  `F1/F2` stay solid — decided by the builder 2026-11-13, don't propose
  lightening them again. (The ventilation holes of ADR 0035 are a different
  purpose, confirmed by the builder 2026-11-17 for `T1`, `F1`, `F2`.)

- ~~ADR 0013~~ — decided by [ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md) (2026-11-12): seat/table element =
  18 mm board on top of two cheeks (inverted U), runner screwed to the cheek
  (holes are on the runner's centre line). Amended by [ADR 0029](docs/adrs/0029-cheeks-sized-to-the-moving-runner-member-flush-seat-taller-middle-drawer.md)
  (2026-11-12) and [ADR 0031](docs/adrs/0031-boards-flush-with-the-middle-runner-member-minimal-cheeks.md)
  (2026-11-13): extended, only the lock lever, a 30 mm and a 55 mm telescope
  member stand out of the corpus, so board tops are flush with the 55 mm
  middle member (`hoehe_auszug`, centred, confirmed; `ueberstand_mittelteil`
  = 0, 10.5 mm under the runner top); the cheek ends exactly `rand_lochreihe`
  = 15 mm below the hole line (cheek 24.5 mm, element 42.5 mm); cheeks joined
  to the board by 5 vertical through-tenons each + glue (`wangenzapfen`, the
  builder wants tenons for stability; tenon parts flagged as intended
  overlaps). Variants with the board between the cheeks or flush with the
  30 mm member were eliminated (tenons/screws collide, less bearing).
  `D1/D2` 226.5 mm, `D3` 229.5 mm (`kasten_mitte_hoehe`, capped 3 mm under the
  `C3` cheeks, max 238). Table runner 5 mm under `T1`, table board 15.5 mm
  under `T1`. `C1`–`C3` (board + 2 cheeks each) are CNC-milled in the same job
  as the drawer boxes (builder, 2026-11-13): `modell/cnc.py` `brettelemente()`
  adds `c1-c2.dxf`, `c3.dxf`, `c1-c2-c3-wangen.dxf` to `docs/cnc/schubladen/`;
  the cheeks sit flush with the board edges, so the tenons go through open
  edge notches, not closed slots.
- **CNC job not placed yet** ([ADR 0023](docs/adrs/0023-cnc-dxf-export-with-dogbones.md)).
  Only the drawer/seat-board job (`docs/cnc/schubladen/`) is still needed —
  the corpus was finished by hand (2026-11-24). Candidate besides a service
  (2026-11-24): DIY workshop "die Urbanisten", Dortmund, CNC-Step High-Z
  S-1400/T-105 (travel 1400 × 1050 × 110 mm, only with 1:1 supervision, own
  material/prices/spindle not stated; inquiry e-mail sent by the builder 2026-11-24, link to the live `#cnc` tab, milled R2 edge break offered as optional; they declined, reported 2026-12-02: the router is not yet open to outsiders. Alternatives within 100 km of Duisburg: table "Makerspaces mit CNC-Fräse (Umkreis 100 km)" in `Einkaufsliste.md` §1, nobody contacted); bring 900 × 1250
  pieces (Fräsbett variant in `docs/plattenoptimum/`). Clear section widths of
  the hand-built corpus are not measured (builder may skip it, 2026-11-24) —
  drawer widths still come from the planned dimensions.
  **Booked: HRW FabLab Bottrop, first session 2026-12-09** (Holzbereich, open
  evening; further dates 2027-01-20, -01-27, -02-03). Answer from the lab's wood
  supervisor, received 2026-12-04: use with supervision yes, own material yes,
  no costs; 6 mm end mill available (own cutter welcome, but needs the article
  number to set it up), **no R2 rounding cutter** → R2 edge break by hand
  (ADR 0034 fallback); CAM is Autodesk Fusion (DXF imported as sketch,
  extruded, toolpaths there; tabs are set there); MDF spoil board with vacuum
  table, whole sheets need no screws; the first session goes to Fusion setup
  and probably only **one sheet** gets milled, total duration unknown. They
  "saw no dogbones" — the DXF do contain them (R3 arcs at every inner corner,
  verified 2026-12-04, also on the live site); the builder tells them not to
  add a second set. Machine per the lab's Fab Academy page: Versatil 2500 SB
  with automatic tool changer; EAS sells that changer for SK30 holders —
  collet type not confirmed, so the builder buys no cutter for now.
  Material for the sessions, **bought 2026-12-04** (193.51 €) via Hornbach's
  online cut service, pickup at Duisburg-Wanheimerort: 3 × 900 × 1190 in 18 mm +
  1 × 900 × 1190 in 12 mm, plus one 300 × 300 test piece per thickness (Hornbach
  trims the 2500 × 1220 sheet, max piece 2470 × 1190; the parts fit 900 × 1190
  like 900 × 1250; `docs/zuschnitt-baumarkt.md` is superseded); builder measures the real thickness with a caliper (slots
  assume 12 mm + 0.2) and asks for a quick test cut in the test pieces first.
  The `cnc` values in `modell/parameter.json`: cutter Ø 6 mm is now confirmed
  by the lab (2026-12-04); clearance 0.2 mm is still an assumption until the
  test cut.
  The builder is near Duisburg and wants to pick the parts up in person; the
  provider search (2026-11-07, websites only, nobody contacted) is in
  `Einkaufsliste.md` §1 "Option: CNC-Fräsen statt Zuschnitt", first candidate
  Brockmann Holz, Krefeld (superseded by the HRW FabLab booking above).
  Nesting decided by [ADR 0033](docs/adrs/0033-plate-count-estimate-shop-nests.md)
  (2026-11-17): the shop nests, `alle-teile.dxf` stays un-nested; `cnc.py`
  only estimates the plate count (grain along / rotated, `cnc.platte`) for the
  "DXF · CNC" tab. The drawer job needs 1 × 18 mm except the two `D3-S`
  (offcut from the corpus sheets) + 1 × 12 mm. Ask providers about offcuts.
- **Open findings from the overlap check** (red in the drawings; details in the
  "Statisch" tab report). Don't silently "fix" open ones in the model; each is
  a build decision for the user:
  - ~~Corner construction~~ — decided in
    [ADR 0018](docs/adrs/0018-continuous-bottom-and-lid-walls-in-grooves.md) and
    [ADR 0020](docs/adrs/0020-through-tenons-instead-of-routed-grooves.md):
    `B1` and `T1` continuous, walls join them with 18 × 50 mm through tenons
    (`eckausbildung: gezapft`, fallback `stumpf`; the routed grooves are gone,
    the builder has no router bit). Tenons are separate model boxes, flagged
    `gewollt` (green) and excluded from the problem count. Wall cut height is
    340 mm; `M1/M2` is cut to 900 mm including its rear tenon into `R1`. Assembly
    order is forced: `M1/M2`, then `R1` from behind, then `S1/S2`, then `T1`.
  - ~~Clear depth 882 mm < 900 mm rail length~~ — resolved by
    [ADR 0017](docs/adrs/0017-850-mm-runners-in-900-mm-corpus.md): 850 mm
    runners, corpus stays 900 mm. Runners ordered 2026-11-04 (2 × 170 kg + 4 × 80 kg; since ADR 0021 `C3` needs the 170 kg type → 3 + 3; the third 170 kg pair is ordered too, builder 2026-11-12). The 170 kg type is
    specified at 19.2 + 0.5 mm per side, which fits the planned 19 mm + 1 mm
    clearance. Delivered and measured 2026-11-12 ([ADR 0028](docs/adrs/0028-height-plan-board-on-cheeks-foolproof-runner-layout.md),
    datasheet `docs/runner-pdfs/heavy-runners.pdf`): both types 19 mm thick,
    heights 53 / 76 mm, lengths 850 mm (80 kg) and **870 mm** (170 kg), each
    plus a ~30 mm lock lever in front on the moving member; 170 kg holes are for
    **M6**, all holes on the runner's centre line. Hole spacing along the runner
    doesn't matter for the model (user, 2026-11-12). Runner length is per type
    (`schienen.typen.*.laenge`), the viewer extends each element by its own.
    Lock levers (~30 mm proud) vs. the tailgate: tested on the car
    2026-11-13, the tailgate closes, a perfect fit
    (`fahrzeug.hebel_heckklappe_geprueft`, `fahrzeug_pruefung()` → ok).
    Still open: hole size of the 80 kg runner. The 170 kg lock does
    hold when extended (builder, 2026-11-12).
    Drawer runners (user, 2026-11-12, "narrenkompatibel"): outer `D1/D2` runner
    as low as possible but ≥ 5 mm above the seat runner, computed without its shim (99–152, windows
    above), middle `D3` as high as possible but ≥ 5 mm under the `C3` runner
    (181–234, hole grid below; `abstand_gleiche_seite`), whole mm. On `M1/M2`
    the outer-section face has every runner below 134 mm
    above `B1`, the middle face every runner above 163 mm; `modell.py` asserts ≥ 10 mm to the opposite face, so the M6
    through-bolts (V9, M6 × 30) land on bare wall. Mounting table in §H1.
    Seat runners `C1/C2` sit 1 mm above `B1` (19–95) on a hard strip `V21` that stays in (ADR 0028
    amendment 2026-12-13, idea 0021, `elemente.unterlage_sitzschiene`; 0 = directly on `B1`). It lifts only the
    seat elements; `D1/D2` and all DXF stay, so 4 mm remain between `C` and `D` (`mindestluft_sitz_schublade`, asserted).
  - ~~Drawer fronts (inset vs. overlay) and the front-panel overlaps~~ —
    resolved by [ADR 0027](docs/adrs/0027-no-drawer-front-panels-box-front-with-grip-cut-out.md)
    (2026-11-12): no front panels at all; full-width panels would have blocked
    the 76 mm seat/table runners. The model now has 0 open overlaps.
- **Deliberately left open by the user** (2026-10-17) — don't push for a
  decision or plan them unless asked: mattress spec (1,100 mm is not a stock
  width, options in [Einkaufsliste.md](Einkaufsliste.md) §4), payload check
  against the registration document, 12V wiring / lighting, and ventilation /
  moisture protection (only relevant outside summer).

### TODOs

- Ventilation hole Ø 20 confirmed (builder, 2026-12-11: F1 drilled with a
  Forstner Ø 20 in the planned diagonal grid, worked well; F2 and T1 next).
  `R1` gets the same grid — done by idea 0012 (model, drawings, viewer). Grip holes in `S1/S2`: idea 0013 rejected by the builder (2026-12-11) — lift the box by
  reaching behind `R1` until the fingers are under it; the drawers are not easy to remove, so only 20 mm
  behind `S1/S2`. Forstner bits up to ~Ø 40 are available. Don't propose grip holes again unless asked.
- Check on the car whether the upright rear seat back clears the top hinge
  knuckle (~4 mm proud of the box at z 900, ~340 mm high) in Fahrmodus 2
  ([ADR 0037](docs/adrs/0037-strap-hinges-layout-plate-on-the-fixed-side.md)).
- The load-floor height above the ground (`fahrzeug.ladekante_hoehe` = 350) is
  not measured: first the Caddy 2K datasheet value 580, then set to 350 by the
  builder (2026-11-13). Front seats in the shell are placeholders, lowered by
  200 mm (seat cushion at 150 above the load floor) on the same day. The viewer uses it for the ground grid and placeholder underbody and
  wheels only.
- Vehicle measurements (2026-10-17) live in `modell/parameter.json` → `fahrzeug`
  and are checked by `modell.fahrzeug_pruefung()` (shown in the "Statisch" tab).
  The remaining shell placeholders (`CW`, `CH`, `CL`, wheel arches, seats,
  `doorOpenings`, tailgate length/angle) were explicitly **not** measured — the
  user chose to ignore them for now. Don't ask for them again unless a decision
  depends on one.
- F1 sits 10 mm above the folded seat backs (310 vs 320 mm); the shim is
  documented in §H4 (V16). F2 hangs from the headrests on two adjustable loops
  (V15); the user sets holes and loop length on the car — documented, otherwise
  out of scope.

### Possible viewer improvements (not requested yet — candidates only)

- Remove or actually use the empty `bankG` / `packG` groups in `index.html`
  (currently declared, toggled visible, but hold no geometry — see
  [ADR 0004](docs/adrs/0004-static-scene-graph-with-z-position-toggle.md)).
- Dimension/measurement overlay in the 3D tab (dimensions are now in the
  "Statisch" drawings, not in the 3D view).
- Exportable cut list generated from `modell.teile()`, so `List_of_Materials.md`
  can't drift from the model (the shared model makes this a small step now).
- Drawings for the sleeping boards `F1`/`F2` and exploded/part drawings of the
  drawer boxes once ADR 0013 and the open findings are decided.

## Architecture decisions

See [docs/adrs/](docs/adrs/) for the reasoning behind non-obvious choices (scale
factor, scene graph shape, rail simplification, section layout, joinery method,
hardware selection). Read the relevant ADR before changing the thing it covers;
add a new ADR for any future decision with real trade-offs instead of only
noting it in a commit message.

## Idea backlog and the runner agent

Ideas in `docs/ideas/` form a backlog that a separate **runner** session (second terminal,
`/runner`) implements ([ADR 0038](docs/adrs/0038-idea-backlog-with-runner-agent.md)). Full protocol: [docs/ideas/RUNNER.md](docs/ideas/RUNNER.md) — identical in every
project, master copy in `~/code/devland/_vorlage/`. In short:

- Each idea file has a header: `Status`, `Value` (0–10), `Quelle`, `Berührt`, `Konflikte`,
  `Hängt ab von`, and sections Idee / Akzeptanzkriterien / Offene Fragen / Umsetzung (German).
- `Value` and `Agent Ready` are set by the user or by the main session ([ADR 0039](docs/adrs/0039-main-session-directs-the-backlog.md): once criteria are
  complete and no question is open; otherwise it asks). The runner never sets them.
- The runner takes `Agent Ready` ideas by highest Value (tie: lower number), one after another (below 50 % 5-h usage also in parallel waves of up to 3 sub-agents with disjoint files, [ADR 0041](docs/adrs/0041-runner-parallel-waves-and-lock.md); only one runner at a time via `.runner/lock`), only while usage is below 80 % (5 h) and 60 % (week). It sets `Klärung nötig` instead
  of deciding, never writes ADRs, and rolls back + aborts the run when the self-test is red.
- **Main session** (conversation) is the **director, not a coder** ([ADR 0039](docs/adrs/0039-main-session-directs-the-backlog.md)): file and split ideas,
  write acceptance criteria, set Value / Agent Ready, ask when unclear, write ADRs on the user's
  decision. It never changes code or tests — only the runner implements. Do not edit files listed in
  `Berührt` of an idea that is `In Arbeit`.

### Runner settings

Read by `docs/ideas/RUNNER.md`. Keep them current.

| Setting | Value |
|---|---|
| ADR folder | `docs/adrs/` |
| Backlog ADRs | runner: [ADR 0038](docs/adrs/0038-idea-backlog-with-runner-agent.md), director: [ADR 0039](docs/adrs/0039-main-session-directs-the-backlog.md), parallel waves + lock: [ADR 0041](docs/adrs/0041-runner-parallel-waves-and-lock.md) |
| Safety net | git, branch `main`: the runner commits each finished idea (`Idee NNNN: …`), never pushes |
| Self-test | no test suite. `python3 modell/modell.py` must run; its overlap count is the closest thing to a test and must not go up. If drawings/CNC are affected, also `.venv/bin/python modell/zeichnungen.py` and `.venv/bin/python modell/cnc.py`. Viewer changes: open `index.html` in a browser. |

Files: `.claude/commands/runner.md` (`/runner`), `.claude/statusline.py` + `.claude/settings.json`
(status line, writes `.runner/limits.json`), `.runner/` (gitignored; usage + per-idea backup),
`CLAUDE.md` (imports this file).
