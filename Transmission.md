# Transmission

An inline gearbox for a vehicle's driveline: rotation goes in one shaft end and comes out the other at the current gear. It is made to sit out of the way under the vehicle and be shifted remotely.

## Gears

| Gear | Wheel shows | Ratio | Output at 192 RPM in |
|---|---|---|---|
| Reverse | R | -1 | -192 |
| Neutral | N | 0 (disconnected) | 0 |
| 1/4 | 1 | 0.25 | 48 |
| 1/2 | 2 | 0.5 | 96 |
| 3/4 | 3 | 0.75 | 144 |
| 1:1 | 4 | 1 | 192 |

- Every gear is a reduction, so shifting can never push the driveline over Create's speed limit.
- Either end can be the input. A new Transmission starts in Neutral.
- A wheel on each face shows the current gear. Goggles show the gear, both speeds and what is in control.
- No stress impact.

## Faces

Each long face has a role, marked on it:

| Mark | Role | A signal on it |
|---|---|---|
| ▲ | Up | shifts up one gear per pulse |
| ▼ | Down | shifts down one gear per pulse |
| A | Analog | picks the gear by signal strength (below) |
| N | Neutral | shifts to Neutral; while held, keeps it there |

- Up is opposite Down, and Analog opposite Neutral.
- When placed on a horizontal shaft, Up faces the sky; on a vertical shaft, it faces you.
- Wrench a shaft end to turn the roles a quarter turn around the shaft. Wrench a long face to change the axis.

### Analog strengths

| Strength | 1–2 | 3–5 | 6–8 | 9–11 | 12–13 | 14–15 |
|---|---|---|---|---|---|---|
| Gear | R | N | 1/4 | 1/2 | 3/4 | 1:1 |

### Priority

A held Neutral signal beats everything. Otherwise, while the Analog face has a signal, it sets the gear and Up/Down pulses and computers are refused. Releasing Neutral hands control to Analog if it has a signal, or stays in Neutral.

Shifts are at least 4 ticks apart. A refused shift grinds and puffs smoke.

## Frequencies

Every face has two built-in Redstone Link slots, stacked like a Redstone Link's: first frequency on top, second below. Right-click a slot with an item to set it; right-click with an empty hand to clear it.

Put a Redstone Link or a Linked Controller on the same frequency pair to control that face. For example, two Linked Controller buttons tuned to the Up and Down faces make a paddle shifter.

Wired redstone into a face works too. If a face gets both, the stronger signal counts.

## Computers

With CC: Tweaked installed, the Transmission is a `transmission` peripheral. See [[ComputerCraft]].

## Recipe

Shapeless: Brass Casing, Gearshift, Redstone Link, Large Cogwheel.
