# 0042: Folding leg under the seat boards: self-locking folding-leg bracket

Status: Accepted (2026-12-11). Expected values only: this is a later
modification, nothing is bought yet. Idea:
[0015](../ideas/0015-klappbein-sitzbretter.md). Related:
[ADR 0016](0016-rear-lashing-eyes-carry-the-hold-down.md) (tipping in
Bankmodus, rear hold-down), [ADR 0031](0031-boards-flush-with-the-middle-runner-member-minimal-cheeks.md)
(seat element = board on two cheeks).

## Context

The seat boards `C1`/`C2` extend about 870 mm out of the tailgate. A person
sitting near the outer end acts as a lever on the runners and tips the box
about its bottom edge at the tailgate. Two people produce about 770 Nm against
about 335 Nm of resisting moment (ADR 0016, amendment 2026-12-11).

A leg at the outer end of each seat board carries that weight straight to the
ground:
- It unloads the 170 kg runners.
- It removes most of the tipping moment.
- The cord hold-down at the rear eyes stays as a backup in case the leg isn't
  used.

The table board `C3` gets no leg (builder). The leg length must be adjustable
for uneven ground.

**Space.** The folded leg lies under the board between the two cheeks. That
space is about 236 mm wide and 47.5 mm high, measured from the board's underside
down to the top of `B1`. The space runs the whole 870 mm length of the board.

**Where the leg can fail.** Once it stands upright under vertical load, the leg
is a simple column. The danger is a shove along the runner: someone slides onto
the board, or the board is pushed in. That shove folds the leg inward, which is
also the direction it folds away.

## Decision

- **Self-locking folding-leg bracket for table legs, 38 × 38 mm**, one per
  seat board, screwed under the board near its outer end.
  - It snaps into place at 90° by itself, so the lock cannot be forgotten.
  - It is released with a one-hand lever.
  - It blocks exactly the inward fold.
  - The vertical load runs through the leg into the ground; the bracket only
    holds the leg's position.
- **Leg:** wood, 38 × 38, made of two strips. The lower strip has a slot and
  is clamped with a star-knob bolt. That gives about 100 mm of stepless
  adjustment, with a rubber foot at the bottom.
- Screws into the 18 mm board are at most 15–16 mm long.
- **Folded:** the bracket only locks when open, so the folded leg needs its own
  catch against rattling while driving, such as a magnetic catch or a Velcro
  strip.
- **Use:**
  - Set the leg so it just touches the ground unloaded, then sit down. A leg
    that is too long pushes the board end up and strains the runner.
  - Fold the leg before pushing the board in.
- **Fit not yet verified.** Folded brackets of this type are roughly 42 mm
  high. **Bracket and leg folded together** must fit into the 47.5 mm, with at
  least 5 mm clearance to `B1`. The builder will check this on the real part
  before mounting. Until then the dimensions in the model are expected values.

## Alternatives considered

- **Hinge with a stop, leg set 3–5° past vertical outward, plus a sliding
  bolt.** The load presses the leg against the stop. It is flatter and cheaper,
  but the bolt must be closed by hand on every setup, and without it a shove
  folds the leg. Kept as the fallback if the bracket does not fit the height.
- **Telescopic tube Ø 25–30 with a push button.** No folding bracket for that
  tube size with a clear fit specification was found (search 2026-12-11).

## Consequences

- In the model the leg stays a simple box (`C1-K`/`C2-K`, idea 0015). The
  bracket itself is not modelled.
- Bracket, strips, star knob and rubber foot go on the shopping list when the
  modification is due. They get the next free `V` codes at that point.
- `fahrzeug.ladekante_hoehe` (350, not measured) sets the computed leg length.
  Measure it before buying.

## Amendment 2026-12-11: 3D-printed pivoting foot

The builder wants a 3D-printed foot at the bottom of the leg: a flat plate
underneath, two arms going up on either side of the leg, joined to the leg by
an axle. The foot follows the ground, so the ground does not have to be level
or flat.

- **Axle parallel to x**, the same direction as the fold axis. The foot then
  tilts along the runner (z). That is the mismatch that matters:
  - On a sideways slope the car, the box, the board and the leg all tilt
    together, so the foot stays roughly parallel to the ground.
  - What differs locally is the fore-aft profile: the leg stands about 1 m
    behind the rear wheels, on a kerb, a driveway edge or gravel.

  A second axis (ball joint) is not needed.
- **The foot must fold with the leg.** Folded, the leg is horizontal, and a
  free foot swings into line with it. The plate then stands on edge, and its
  depth along z becomes its height under the board. Therefore:
  - The plate is narrow along z: at most the leg section, 38 mm, including the
    rubber pad.
  - It may be wide along x, about 120–150 mm, which is less than the 236 mm
    between the cheeks. That width also gives sideways stability.
  - The arms stay short.
- **Tilt stops** at about ±20°, so the foot cannot flip over when the leg is
  set down. Light friction (a wave or friction washer) keeps it from flopping.
- **Axle:** steel bolt M6/M8 with a lock nut through the lower leg strip, not
  printed. The arms are printed lying flat, so the layers carry the load along
  their length and are not pulled apart. Walls and infill high.
- **Material:** PETG or ASA, not PLA. A parked car gets well above 60 °C
  inside, and PLA creeps under load at that temperature.
- **Rubber pad** glued underneath, against slipping.
- The leg length in the model (415.5 mm, idea 0015) is measured to the ground
  and already includes the foot. The axle position is a detail of the later
  build, not of the model.
