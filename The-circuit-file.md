# The circuit file

`circuit.json` is the reading of a schematic. Claude writes it, and you can edit it
by hand. Coordinates are pixels of the work directory's `source.png`, with the origin
at the top left and y running down.

This page is an overview. The full reference is
[circuit-format.md](https://github.com/drlholloway/sch2kicad/blob/main/.claude/skills/sch2kicad/references/circuit-format.md), and the checklist for reading
different drawing styles is [reading-schematics.md](https://github.com/drlholloway/sch2kicad/blob/main/.claude/skills/sch2kicad/references/reading-schematics.md).

## A small example

```json
{
  "schema": "sch2kicad/circuit@1",
  "name": "Example Fuzz",
  "source": {"file": "example.png", "image": "source.png", "width": 1396, "height": 809},
  "nets": {
    "GND": {"kind": "ground"},
    "VCC": {"kind": "power", "draw": "wire"}
  },
  "parts": [
    {"ref": "R5", "type": "resistor", "value": "10K",
     "pins": {"1": ["VCC", 339, 130], "2": ["Q1_C", 339, 175]}},
    {"ref": "Q1", "type": "npn", "part": "2N5089",
     "pins": {"B": ["Q1_B", 313, 274], "C": ["Q1_C", 339, 250], "E": ["Q1_E", 339, 298]}},
    {"ref": "VR1", "type": "pot", "value": "C10K", "label": "FUZZ",
     "pins": {"cw": ["Q1_E", 339, 318], "wiper": ["FUZZ_W", 352, 338], "ccw": ["GND", 339, 358]}}
  ],
  "ports": [{"name": "INPUT", "net": "IN", "at": [127, 274]}],
  "notes": ["Q2 & Q3 are installed upside-down (emitter & collector swapped)."],
  "blocks": [{"name": "Q1 fuzz stage", "parts": ["R5", "Q1", "VR1"],
              "description": "2N5089 common-emitter stage; FUZZ sets the emitter bypass."}],
  "uncertain": [{"note": "C4 value could be 1uF or 10uF — smudged", "refs": ["C4"], "at": [515, 245]}]
}
```

## Pins

Each pin is `[net, x, y]`: the net it joins, and where the wire meets the part in the
source. The positions decide how the symbol is turned and mirrored, so the relative
positions must be right. A few pixels off is fine. A pin on net `"NC"` is left
unconnected on purpose and gets a no-connect flag.

| Type | Pins |
|---|---|
| `resistor`, `capacitor`, `inductor`, `ldr`, `switch_spst` | `1`, `2` |
| `capacitor_polarized` | `+`, `-` |
| `diode`, `led`, `zener`, `schottky` | `A`, `K` |
| `pot`, `trimmer` | `cw`, `wiper`, `ccw` |
| `npn`, `pnp` | `B`, `C`, `E` |
| `njfet`, `pjfet`, `nmos`, `pmos` | `G`, `D`, `S` |
| `opamp_dual`, `opamp_quad` | `+`, `-`, `out` per unit, with `unit` set |
| `opamp_single` | `+`, `-`, `out` |
| `ic`, `lm386` | pin numbers, or the symbol's pin names |
| `switch_spdt`, `switch_dpdt` | `com`, `a`, `b` (per pole) |
| `switch_2p3t` | `com`, `1`, `2`, `3` per pole |

## Fields worth knowing

- **`value`** stays as the source writes it: `4.7K`, `3.3nF`, `A100K`. The taper
  letter is part of a pot's value.
- **`label`** is a knob or switch name. It shows on the sheet.
- **`part`** is the part number (`2N5089`, `TL072`).
- **`pinout`** is a transistor's lead order on the board, such as `"EBC"`. Set it only
  once you know. It overrides the tool's table.
- **`action`** is a toggle's action: `on/on`, `on/off/on` or `on/on/on`.
- **`supply`** maps an IC's power pins to nets: `{"V+": "VCC", "V-": "GND"}`.
- **`dnp`** marks a part that is optional or not populated.

## Nets

Nets you do not list are signals. List only the ones that need a kind:

- `"kind": "ground"` is drawn as a ground flag at each pin.
- `"kind": "power"` is a supply rail. `"draw": "flag"` (the default) puts a flag at
  each pin, and `"draw": "wire"` routes it as wire.
- `"draw": "label"` joins a signal net by net labels instead of a wire, for one that
  crosses the sheet between blocks.

Give nets that leave a block a meaningful name (`TONE_IN`, not `N7`). They become the
labels in the block schematics.

## The rest

- **`ports`**: off-board connections such as IN, OUT and +9V.
- **`true_bypass`**: `false` when no 3PDT switches the jacks.
- **`texts`**: annotations that are not nets, such as measured voltages.
- **`notes`**: the drawing's notes, one string each. Notes can change the circuit
  ("Q2 is installed upside-down"), so act on those.
- **`blocks`**: functional groups. Each part belongs to at most one.
- **`uncertain`**: anything not read with confidence. Each entry puts a red `?` on
  the sheet and keeps the build NOT READY until you remove it.
- **`bom`** and **`bom_accept`**: the document's parts list, and the differences you
  have looked at and accepted.
