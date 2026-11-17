# Profiles and house style

A profile decides which symbol and footprint each part gets. Choose one with
`-p` on `build` and `blocks`.

```sh
sch2kicad profiles
```

Both profiles use the [Pedal Division library](https://github.com/drlholloway/pedal-division-kicad-library), which must be in your KiCad
library tables.

## tht (the default)

Through-hole parts:

- 1/4 W resistors, film capacitors and radial electrolytics.
- 16 mm Alpha-style pots, with the knob name in the `Label` field.
- TO-92 transistors: NPN and PNP as E-B-C, JFETs as D-S-G. A transistor in another
  lead order gets the stock KiCad symbol for that order on the same TO-92 footprint,
  so the board is right without bending leads.
- Dual and quad op-amps in DIP. The quad has V+ on pin 4 and V- on pin 11, the
  TL074 and LM324 order.
- Other ICs (single op-amps, 4000-series logic) on the stock KiCad symbol and a DIP
  package picked by pin count.
- The 3PDT pad array for IN, OUT and GND, and loose pads for everything else.

## smd

0805 passives, SMD electrolytics, SOT-23 transistors on symbols in SOT-23 lead order
(not TO-92 order) and SOIC op-amps. Panel parts stay through-hole.

## Parts the tool brings itself

A few chips come from the tool's own symbol library, which is copied into the built
project so they still resolve when you open it: the CD4517, the NE570 compandor, the
CD4007 and the LM13700.

## Your own profile

A profile is a TOML file. The shipped ones are in
[`src/sch2kicad/data/profiles/`](https://github.com/drlholloway/sch2kicad/tree/main/src/sch2kicad/data/profiles). Copy
one, change the symbols and footprints to your library's, and pass its path:

```sh
sch2kicad build circuit.json -o out -p my-profile.toml
```

The transistor lead-order table is
[`pinouts.toml`](https://github.com/drlholloway/sch2kicad/blob/main/src/sch2kicad/data/pinouts.toml).

## House style

Write `circuit.json` as the drawing names things. The build renames on the sheet
only, and says what it changed in a `house references:` note:

- **Knobs and toggles** become `VR1`, `VR2`... and `SW1`, `SW2`..., in `circuit.json`
  order. The knob's name stays visible in `Label`.
- **The supply** is numbered from 100: `D100` is the reverse-polarity diode, `D101`
  the status LED and `R100` its resistor, then the supply's series parts,
  electrolytics and regulator in the order the supply runs through them.
- **A status LED** is added to a sheet with a 3PDT and no LED of its own, and a note
  says so.
- **The power corner**: the LED row sits above the power row at the top left, with
  the jack sockets under the power socket.
- **Pot values** come in 1K, 2K, 5K, 10K, 20K, 25K, 50K, 100K, 250K, 500K, 1M and
  2M. A drawn value outside that list gets a note naming the nearest one.

The parts-list check still finds a renamed part by the drawing's reference.

## Circuits with no true bypass

Set `"true_bypass": false` when no 3PDT switches the jacks, as in a buffered or
JFET-switched bypass. IN and OUT then come in on jack sockets, with no 3PDT array.
