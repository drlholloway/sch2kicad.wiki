# Stripboard layouts

A stripboard (vero) layout shows which hole each lead goes in, where the strips are
cut and where links jump between strips. Every connection is there, but there is no
drawing of the circuit. So a vero conversion is two files:

- **`board.json`**: what the layout shows, hole by hole. Nobody traces a strip by
  eye. `sch2kicad vero` works the nets out from the strips, cuts and links.
- **`circuit.json`**: the schematic drawn from those nets, with
  `"board": "board.json"`. Verify then proves the schematic connects exactly the pins
  the board does.

The full reference, including the drawing styles seen so far, is
[vero-format.md](https://github.com/drlholloway/sch2kicad/blob/main/.claude/skills/sch2kicad/references/vero-format.md).

## Workflow

1. Choose through-hole or SMD and where the project goes, as for any conversion.
2. Put the layout image beside a new `board.json` and read the board. Every lead end
   is a hole.
3. Run `sch2kicad vero board.json`. It prints the nets, and:
   - **problems**: a lead or link in a cut hole, cut or link counts that differ from
     the ones the layout prints, two jacks on one strip;
   - **warnings**: a lead alone on its strip, two leads in one hole, and places where
     the image disagrees with the reading about cuts and links;
   - **notes**: a chip's spare pins.

   It also writes `board.overlay.png`, the reading drawn over the layout. Compare
   them part by part.
4. Fix the reading until there are no problems and each warning is explained.
5. Run `sch2kicad vero board.json --skeleton circuit.json`. It writes every part, pin
   and net, with no positions.
6. Draw the schematic: give every pin a position, signal left to right, and rename
   the `N_xx` nets to meaningful names. Keep `IN`, `OUT`, `GND` and `+9V` as they are.
7. Run `sch2kicad build circuit.json -o ... -p tht`. Besides the usual checks it
   prints `board: N pins on the ... layout, the schematic agrees OK`. A difference
   there is a problem, not a warning, because this check is exact.

## board.json

```json
{
  "schema": "sch2kicad/vero@1",
  "name": "Example Fuzz",
  "source": {"file": "layout.png", "image": "layout.png"},
  "board": {"rows": 16, "cols": 17, "strips": "rows"},
  "stated": {"cuts": 19, "links": 8},
  "cuts": ["A3", "B8", "D2/D3"],
  "links": [["A7", "C7"], ["G8", "P8"]],
  "wires": [{"name": "Input", "at": "J1"}, {"name": "9v", "at": "B17"},
            {"name": "Gain 1", "at": "M1"}],
  "parts": [
    {"ref": "R1", "type": "resistor", "value": "330", "pins": {"1": "L2", "2": "O2"}},
    {"ref": "Q2", "type": "pnp", "part": "2N3906", "pins": {"C": "C5", "B": "D5", "E": "E5"}},
    {"ref": "GAIN", "type": "pot", "value": "B100K", "label": "Gain",
     "pins": {"1": "Gain 1", "2": "Gain 2", "3": "Gain 3"}}
  ]
}
```

- **Holes** are a row letter and a column number, as printed on the board (`D6`).
- **`strips`** is `"rows"` when the copper runs along a lettered row, or `"cols"`.
- **`stated`** holds the counts the layout prints. Always copy them: they catch a
  missed cut.
- **`cuts`**: `"A3"` is a cut at a hole. `"D2/D3"` is a cut between two neighboring
  holes.
- **`links`**: a wire joining two holes.
- **`wires`**: off-board wires, at the hole where they are soldered. `Input`,
  `Output`, `Ground` and `9v` become `IN`, `OUT`, `GND` and `+9V`.
- **Off-board parts** such as pots and switches go in `parts`, with their lugs on
  wire names.

## Find the designer's schematic

Layout posts often link the schematic they were drawn from. It is an independent
check of the whole reading, and it gives the references the layout leaves out. Where
the layout departs from it, the board is what gets built, so keep the board's version
and say so in `notes`.
