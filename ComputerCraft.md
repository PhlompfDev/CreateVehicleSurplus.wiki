# ComputerCraft

With CC: Tweaked installed, a [[Transmission]] next to a computer, or on a wired modem, is a `transmission` peripheral.

## Methods

| Method | Returns |
|---|---|
| `getGear()` | the current gear: `"R"`, `"N"`, `"1/4"`, `"1/2"`, `"3/4"` or `"1"` |
| `getGears()` | all gear labels, lowest first |
| `setGear(label)` | `true`, or `false` and a reason |
| `shiftUp()`, `shiftDown()` | `true`, or `false` and a reason |
| `getRatio()` | output speed ÷ input speed, e.g. `0.5` (`-1` in reverse) |
| `getInputSpeed()`, `getOutputSpeed()` | RPM |
| `getControl()` | `"free"`, `"analog"` or `"neutral_hold"` |

Refusal reasons:

| Reason | Meaning |
|---|---|
| `cooldown` | the last shift was less than 4 ticks ago |
| `neutral_hold` | the Neutral face is held |
| `analog_override` | the Analog face has a signal |
| `limit` | already in the lowest or highest gear |

`setGear` with an unknown label raises an error. Asking for the current gear returns `true`.

## Example

```lua
local t = peripheral.find("transmission")
local ok, reason = t.setGear("1/2")
if not ok then print("refused: " .. reason) end
print(t.getGear(), t.getOutputSpeed() .. " RPM")
```
