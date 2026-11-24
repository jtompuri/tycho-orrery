# Tychonic Orrery: Build Specification

Build a working brass orrery of Tycho Brahe's world system (1588) that runs in a web browser. The Earth sits still at the center. The Sun circles the Earth once a year, and the five planets circle the Sun. Seen from the Earth, the planets trace looping paths, and the model draws those paths.

Mechanically, one hand-cranked drive shaft turns six gear pairs. Five of them turn nested tubes for the planets. The sixth turns a carrier arm that holds the Sun. On the carrier, a small gear train for each planet passes its tube's rotation out to the Sun, where the planet's arm turns. Nothing moves unless the drive shaft moves.

The numbers in this file are final. Do not redesign, round, or "improve" them. How you build it (libraries, structure, rendering technique, code organisation) is your decision.

## 1. Deliverable

- One file, `index.html`, that works when opened directly from disk.
- You may load any JavaScript or CSS libraries from public CDNs such as cdnjs, jsDelivr, unpkg or esm.sh, in any version, as classic scripts or ES modules.
- No downloaded textures, images, 3D models or fonts: create visual assets in code.
- Handle window resizing, cap the device pixel ratio at 2, and produce no console errors.

## 2. World convention and motion

Y is up. Positions are (x, y, z), or (x, z) on the floor plan. Angles are measured in the XZ plane from +X toward +Z. A part "at angle A" has been turned about its vertical axis so that its reference direction points at angle A. A gear's reference direction is its tooth 0.

The drive angle `a` is the only animated mechanical value. Play, reverse, the speed slider, and the crank all change it. Every other angle is computed from it each frame. Nothing has its own clock, period, or speed variable.

- At speed 1x, `a` advances `2 * PI / 88` radians per second.
- Speed slider: logarithmic from 0.25x to 32x, default 2x.

## 3. Main gearbox

Module `m = 0.02`. Pitch radius is `m * teeth / 2`. Every pair totals 144 teeth, so every center distance is `1.44`. Gear thickness is `0.07`.

The central axis is at `(0, 0)`. The drive shaft is at `(-1.44, 0)`. Drive gears are on the drive shaft; tube gears are on the central axis.

| Layer | Drives | Drive teeth | Tube teeth | Gear center Y | Tube inner r | Tube outer r | Tube top Y |
|---|---|---:|---:|---:|---:|---:|---:|
| 0 | Mercury | 132 | 12 | 0.45 | 0.04 | 0.06 | 1.84 |
| 1 | Venus | 117 | 27 | 0.59 | 0.07 | 0.09 | 1.76 |
| 2 | Mars | 84 | 60 | 0.73 | 0.10 | 0.12 | 1.68 |
| 3 | Jupiter | 26 | 118 | 0.87 | 0.13 | 0.15 | 1.60 |
| 4 | Saturn | 12 | 132 | 1.01 | 0.16 | 0.18 | 1.52 |
| 5 | Sun carrier | 105 | 39 | 1.15 | 0.19 | 0.21 | 1.44 |

Each tube runs from its gear's center Y up to its top Y. A fixed post (radius 0.03) runs inside all of them, from the base to the Earth.

```text
tubeAngle(k) = -(driveTeeth / tubeTeeth) * a + PI - PI / tubeTeeth
```

A drive gear has tooth 0 at angle `a`. A tube gear has tooth 0 at `tubeAngle(k)`. With this formula the main pairs mesh.

### Tooth profile (every gear in the model)

Use exactly this profile. Tooth `j` is centered at angle `2 * PI * j / N` in the gear's own frame.

```text
pitchStep = 2 * PI / N
rPitch = m * N / 2
rTip   = rPitch + 1.00 * m
rRoot  = rPitch - 1.25 * m
halfPitch = 0.38 * pitchStep / 2
halfTip   = 0.55 * halfPitch
halfRoot  = halfPitch + (halfPitch - halfTip) * 1.25
```

Each tooth outline runs through these polar points, then along the root circle to the next tooth:

```text
(rRoot, -halfRoot) (rPitch, -halfPitch) (rTip, -halfTip) (rTip, +halfTip) (rPitch, +halfPitch) (rRoot, +halfRoot)
```

Gears are flat solids of that outline, with no bevel. Gears with more than 50 teeth have 4 to 6 cut-out spokes, leaving a solid rim and hub.

## 4. The Sun carrier

The carrier is a rigid brass cage fixed to the top of the Sun-carrier tube. It points at the Sun:

```text
sunAngle = tubeAngle(5) + 70 degrees
```

The Sun's center is at distance `1.00` from the central axis, at angle `sunAngle`, at `Y = 2.30`. It circles the Earth once per Earth year.

The cage has two flat bars along the carrier direction, from the central axis to just past the Sun's pivot: a lower bar at Y `1.44` to `1.47` and an upper bar at Y `1.88` to `1.91`, joined by short posts. It holds three vertical axes:

| Axis | Distance from center along the carrier | Holds |
|---|---:|---|
| Central | 0.00 | five central gears, one on top of each planet tube |
| Idler stud | 0.50 | five idler gears, each turning freely on the fixed stud |
| Pivot | 1.00 | five pivot gears on nested pivot tubes, and the Sun |

Each planet has its own layer on the cage, with three gears in a line: a central gear of 24 teeth, an idler of 26 teeth, and a pivot gear of 24 teeth. Thickness `0.05`.

| Planet | Layer gear center Y |
|---|---:|
| Saturn | 1.52 |
| Jupiter | 1.60 |
| Mars | 1.68 |
| Venus | 1.76 |
| Mercury | 1.84 |

Because the central and pivot gears have the same tooth count and the idler keeps the direction, each pivot gear turns at exactly the same world rate as its planet tube, whatever the carrier does. Tooth phases, using angles relative to the carrier (`x' = x - sunAngle`):

```text
central gear:  c' = tubeAngle(k) - sunAngle
idler:         i' = -(24 / 26) * c' + PI - PI / 26
pivot gear:    p' = c' + PI - (26 / 24) * PI
```

The central gear is fixed to its planet tube. The idler and pivot gear turn about their own axes on the carrier.

## 5. Pivot, Sun, Earth, and planets

At the pivot, five nested tubes rise from the pivot gears through the Sun to the planet arms. A fixed sleeve (radius 0.19 to 0.21) rises from the upper bar to the bottom of the Sun and holds it.

| Planet | Pivot tube inner r | Pivot tube outer r | Arm Y | Orbit radius around the Sun | Planet radius | Arm offset (deg) | Real period (days) | Real synodic period (days) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Mercury | 0.16 | 0.18 | 2.72 | 0.45 | 0.05 | 20 | 87.969 | 115.88 |
| Venus | 0.13 | 0.15 | 2.80 | 0.75 | 0.085 | 135 | 224.701 | 583.92 |
| Mars | 0.10 | 0.12 | 2.88 | 1.30 | 0.07 | 320 | 686.980 | 779.94 |
| Jupiter | 0.07 | 0.09 | 2.96 | 1.70 | 0.19 | 75 | 4332.59 | 398.88 |
| Saturn | 0.04 | 0.06 | 3.04 | 2.40 | 0.16 | 200 | 10759.22 | 378.09 |

Each pivot tube runs from its layer's gear Y up to its arm Y.

- **Arm:** a flat brass bar, thickness `0.025`, width `0.05`, fixed to the top of its pivot tube with a hub (radius `tubeOuter + 0.02`, height `0.025`). It points at world angle `armAngle(k) = tubeAngle(k) + armOffset(k)` and reaches the orbit radius. The arm offset is a fixed part of the arm, so it is not part of any gear's tooth phase.
- **Dropper:** a vertical rod, radius `0.012`, hanging from the arm tip down to the planet.
- **Planet:** centered at `Y = 2.30`, at distance "orbit radius" from the Sun's center, at angle `armAngle(k)`.

All arms run above the Earth and the Sun, so the outer planets' arms pass over the Earth without touching it. Mars's circle around the Sun crosses the Sun's circle around the Earth, as in Tycho's system.

- **Sun:** radius `0.30`, center at the pivot, `Y = 2.30`. It glows and its surface moves (cosmetic, may use real time). The pivot tubes pass through it.
- **Earth:** radius `0.10`, center `(0, 2.30, 0)`, on top of the fixed post (post top at `Y = 2.20`). It never moves along a path. It may turn slowly about its own axis for looks.
- **Saturn's ring:** flat, textured, inner radius `0.21`, outer radius `0.30`, tilted 20 degrees.

The planet position follows from the parts above. Written out:

```text
sunPos    = (1.00 * cos(sunAngle), 2.30, 1.00 * sin(sunAngle))
planetPos = sunPos + orbitRadius * (cos(armAngle), 0, sin(armAngle))
```

## 6. Fixed structure

| Part | Y range or Y | Radius or position |
|---|---|---|
| Base (dark wood with brass trim) | -0.35 to 0.00 | wood to radius 4.85, brass trim ring 4.85 to 4.95 |
| Bevel gears and crank input shaft | 0.30 | bevel radius 0.06 |
| Bottom plate (open frame) | 0.375 to 0.405 | radius 3.00, center bore 0.24, drive bore 0.09 |
| Top plate (open frame) | 1.25 to 1.29 | radius 3.00, center bore 0.24, drive bore 0.09 |
| Six frame pillars | 0.00 to 1.25 | radius 0.04, at distance 2.92, angles 30, 90, 150, 210, 270, 330 degrees |
| Drive shaft | 0.30 to 1.27 | radius 0.07, at (-1.44, 0) |
| Glass dome (upper hemisphere) | center Y 0 | radius 4.80 |

No two surfaces may lie on top of each other at the same height (they flicker).

Each plate is an open brass frame, never a solid disc, so the gears stay visible: a rim annulus (radius 2.80 to 3.00), a center bearing annulus (0.24 to 0.42), a drive bearing annulus (0.09 to 0.17, centered at (-1.44, 0)), six flat spokes (width 0.10, radius 0.40 to 2.82) at the six pillar angles, and a drive bar (width 0.10, along the X axis at Z = 0, from x = -0.40 to -1.29 and from -1.59 to -2.82).

## 7. Hand crank

A horizontal input shaft runs along -X at `Y = 0.30`, from the drive shaft to `x = -3.70`. A pair of 1:1 bevel gears at the bottom of the drive shaft connects them. At the outer end is a crank arm of length `0.24` with a turned wooden knob. The crank angle equals the drive angle.

Dragging the knob turns the crank and pauses auto-play while dragging. It must change only the drive angle.

## 8. Paths from the Earth

Each planet draws its path as seen from the Earth: a thin glowing line in the plane `Y = 2.30`, in that planet's color, bright at the planet and fading toward its oldest end. The Sun's path is a faint circle.

Compute each path from the drive angle, not by recording positions over time: sample `planetPos` for drive angles from `a - W` to `a`, where `W` is the trail length converted to drive radians (one Earth year is `2 * PI * 39 / 105` drive radians). Then the paths stay correct when the drive runs backwards, jumps, or is cranked by hand.

A trail slider sets the length from 0 to 8 Earth years, default 3. The paths show the loops: Mercury and Venus loop around the Sun, and the outer planets make a backward loop about once a year as the Sun's circle overtakes them.

## 9. Interface

A compact, elegant panel with:

- Play/pause (`id="orrery-play"`), reverse (`id="orrery-reverse"`), and the speed slider (`id="orrery-speed"`, an `<input type="range">`)
- The trail slider (`id="orrery-trails"`, an `<input type="range">`)
- A readout (`id="orrery-readout"`) of the drive-shaft turns and the elapsed Earth years
- A small engraved plaque in the scene or the panel: "Tycho Brahe, 1588"

Camera: drag to orbit, wheel to zoom, and the camera stays above the base. The default view shows the whole base and dome.

**Click to trace:** clicking a planet highlights its whole drive chain (main gear pair, planet tube, central gear, idler, pivot gear, pivot tube, arm, dropper) and its path, and dims the other mechanisms. A label (`id="orrery-label"`) shows the planet's name, the main gear pair and ratio, the real period, and the real synodic period. Clicking the Sun highlights the carrier and its gear pair. Clicking empty space clears it.

## 10. Look

Polished brass under soft studio light, on a dark seamless background, with believable reflections. The Earth is a small detailed globe. Each planet looks distinct. The glass dome keeps the mechanism clearly visible and looks clean, without streaks or bands. Any glow is subtle and does not wash out the gears. No asteroid belt, no Moon, no piston.

## 11. Verification

No browser is available while you work. How you check your work is up to you. The result will be judged by opening `index.html` in a desktop browser: by how it looks, and by whether the mechanism, crank, paths, controls, and click to trace work as specified.
