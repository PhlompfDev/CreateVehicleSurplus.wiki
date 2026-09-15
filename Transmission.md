# Transmission

An inline gearbox for a vehicle's driveline: rotation goes in one shaft end and comes out the other at the current gear. 

<img width="558" height="474" alt="java_ddQH6sPRYb" src="https://github.com/user-attachments/assets/eb8cd6a8-1c17-4d5a-80f6-144bdd07c1ac" />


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
- Either end can be the input. 
- Goggles show the gear, both speeds and what is in control.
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

### Analog strengths

| Strength | 1–2 | 3–5 | 6–8 | 9–11 | 12–13 | 14–15 |
|---|---|---|---|---|---|---|
| Gear | R | N | 1/4 | 1/2 | 3/4 | 1:1 |

### Priority

A held Neutral signal beats everything. Otherwise, while the Analog face has a signal, it sets the gear and Up/Down pulses and computers are refused. Releasing Neutral hands control to Analog if it has a signal, or stays in Neutral.

## Frequencies

Every face has two built-in Redstone Link slots.

Put a Redstone Link or a Linked Controller on the same frequency pair to control that face. For example, two Linked Controller buttons tuned to the Up and Down faces make a paddle shifter.

Wired redstone into a face works too. If a face gets both, the stronger signal counts.

## Computers

With CC: Tweaked installed, the Transmission is a `transmission` peripheral. See [[ComputerCraft]].

## Recipe

Shapeless: Brass Casing, Gearshift, Redstone Link, Large Cogwheel.
