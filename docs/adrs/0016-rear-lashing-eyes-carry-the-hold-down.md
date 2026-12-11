# 0016: The rear lashing eyes (at the rear seats) carry the hold-down, fastened to `S1/S2`

Status: Accepted — amends [ADR 0012](0012-non-destructive-vehicle-tie-down.md)

## Context

ADR 0012 secures the corpus through the four factory lashing eyes with four
L-brackets screwed to the bottom plate `B1` from inside. It assumed all four eyes
lie under the corpus footprint.

Measured on the vehicle (2026-10-17):

- The two eyes **at the rear seats** (z ≈ 900, the far end of the corpus) sit
  **beside** the corpus, not under it — `B1` cannot reach them.
- The two eyes **at the tailgate** (z ≈ 0) are possibly under the corpus.

The load case that matters most is not sliding but **tipping in Bankmodus**: a
person sits on a board extended 900 mm out of the tailgate. The corpus then
pivots about its bottom edge at the tailgate (z = 0) and its far end (z = 900)
tries to lift. Rough check with 100 kg at the end of the extended board and
~60 kg of furniture centred in the box:

```
tipping:   1000 N × 0.90 m  ≈ 900 Nm
resisting:  600 N × 0.45 m  ≈ 270 Nm
hold-down at z = 900 m:  (900 − 270) / 0.90 ≈ 700 N  → ~350 N per rear eye
```

An anchor at the tailgate end sits on the pivot and contributes almost nothing
against tipping. The rear eyes have the full 900 mm lever arm. This matches the
builder's own assessment ("kritisch ist Sitzen und Hebeln — da sind die Ösen bei
den Rücksitzen wichtiger").

## Decision

- **Primary anchors: the two rear lashing eyes.** Each is connected to the
  **outer face of the side wall `S1/S2`** at its rear end with a steel bracket
  (screwed into face grain, never end grain) and an M8 bolt, washer and
  self-locking nut into the eye. The exact bracket shape (angle, or flat bar
  bent to reach the eye) is taken from the eye position on the car.
- `S1/S2` is the right place: it is the panel the outer rails are already screwed
  to (§H1, ADR 0014), so the hold-down force goes from the rails into the
  anchor through one panel instead of through a panel joint.
- **Tailgate eyes: optional.** If they turn out to be under the corpus, connect
  them to `B1` from inside as in ADR 0012 (location against sliding/rattle).
  They are not counted on for tipping.
- Unchanged from ADR 0012: no new holes in the body, two ratchet straps as a
  redundant path, anti-slip mat not counted as restraint.

## Consequences

- The four steel brackets and four M8 sets already on the shopping list stay;
  two of them move from `B1` (inside) to the outside of `S1/S2` (rear end).
- The rear of each `S1/S2` needs a clear outer face where the bracket sits. Between
  the wheel arches there are only 5–10 mm per side (1,130–1,140 mm measured vs.
  1,120 mm corpus) — too little for a bracket, so the brackets only work where
  the floor widens beyond the arches, i.e. behind them at the rear seats, which
  is where the eyes are.
- The corpus remains removable as one unit (ADR 0014): two nuts at the rear
  eyes, optionally two at the tailgate, plus the straps.
- The 700 N estimate is for sitting, not for a crash. As in ADR 0012, this is
  load securing, not a certified restraint.

## Amendment 2026-12-11: accessory cord and carabiner instead of steel brackets

The builder replaced the steel bracket at the rear eyes with a cord.

**How it is built**, on each side:
- Two Ø 20 holes go through `S1`/`S2` at the rear end, one above the other.
- A piece of accessory cord (Reepschnur, static) runs in through one hole and out
  through the other, so it loops around the wood between them.
- The cord is tied to a screwgate carabiner, which clips into the vehicle's
  lashing eye. The length is set with a knot on the car.

**Why the cord is better here than metal:**
- The cord pulls in a straight line from the wall to the eye, wherever the eye
  sits, so nothing is bent.
- A bracket has to match the eye position exactly. A few centimetres off and it
  is loaded in bending, which is where a 2 mm angle is weak.
- A bracket or a screw-on lashing point would also need a carabiner, and it is
  harder to adjust.
- The cord presses on the lower edge of the holes, so the load goes through the
  wall in compression into `B1`.
- The cord is short and static, so its stretch is negligible (builder).
- It needs no metal, and the box stays removable by unclipping it (ADR 0014).

**Load check, 2026-12-11.** Rough tipping moments about the bottom edge of the
box at the tailgate:
- The box with drawers retracted (~65 kg) plus half of `F1` resists about 335 Nm.
- One seated 80 kg person (~75 % of the weight on the board, about 0.65 m out)
  tips with about 380 Nm.
- Two people, one on each seat board, tip with about 770 Nm.

So the rear end lifts with two people, and possibly with one. The hold-down
needed is about (770 − 335) / 0.9 ≈ 480 N, about 250 N per side, roughly twice
that briefly when someone drops onto the board. That is small for an 8 mm
accessory cord, a climbing carabiner and the hole edge in 18 mm birch ply
(about 3 N/mm² at 1 kN). The rating of the vehicle's eyes is still unknown.

**Details:**
- **Hole position:** inside, the cord must not touch anything that moves. It
  runs vertically in the free strip behind the retracted drawer:
  - `D1`/`D3` end at z = 846.5.
  - The drawer runner ends at z = 850, the seat runner at z = 870 (up to 94 mm
    high).
  - `R1` starts at z = 882.

  Hole centres at z = 866, at **180 and 280 mm** above the load floor
  (y in world coordinates). The model checks the clearances (idea
  [0014](../ideas/0014-seil-verankerung-s1-s2.md)).
  - First planned at 115 and 215 mm. Changed by the builder on 2026-12-11,
    before any hole was drilled (idea
    [0017](../ideas/0017-seilloecher-hoeher.md)). At 115 the lower hole sat at
    the height of the drawer runner (y 99–152), only 6 mm behind its end
    (z 850). A runner mounted by hand a few millimetres further back would
    have run into the hole. With both holes above the runner (lower hole edge
    18 mm above it), the clearance no longer depends on where the runner sits
    lengthwise.
  - The height has no structural reason: the cord presses on the lower hole
    edge, and the wall carries that in compression into `B1` at any height.
    A higher hole only gives a slightly longer lever if the cord pulls
    sideways, which is negligible at about 250 N.
- **Hole edges:** broken well, about R3, inside and outside, against cord wear.
- **Corner angles (`V3`) inside the box** must stay out of that strip.
- **Tailgate eyes** stay as before: optional, a bracket on `B1`, not counted
  against tipping.
- **Parts:**
  - `V3` drops from 12 to 10.
  - `V10` drops from 4 to 2 sets (tailgate eyes only).
  - New: `V19` accessory cord and `V20` screwgate carabiner (`V18` is taken by
    the 5 × 16 runner screws, ADR 0028).
- **Limits, unchanged:** this is load securing against tipping while sitting,
  not a certified crash restraint. The ratchet straps (`V11`) stay the redundant
  path and the stop-gap.
