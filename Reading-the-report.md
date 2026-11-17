# Reading the report

`sch2kicad build` and `sch2kicad verify` print a report that ends in READY or NOT
READY.

```
Name.kicad_sch: 44 parts, 31 nets
  netlist:    matches circuit.json pin for pin  OK
  ERC:        0 errors, 0 warnings
  footprints: all resolve  OK
  drawing:    132 of 168 pins traced through 468 conductors, the reading agrees  OK
  parts list: 63 of 63 agree with the drawing
notes:
  note: Q2: 2N2222 assumed E-B-C for through-hole — TO-92 parts also come as C-B-E ...
READY
```

## What "verified" means

Verify never trusts the code that wrote the file. It asks KiCad for the netlist of
the finished schematic and compares it, pin for pin, with `circuit.json`. It runs
KiCad's ERC, and it looks up every footprint in your `fp-lib-table`.

## The three kinds of line

| Line | Blocks READY? | What to do |
|---|---|---|
| `problem:` | Yes | Fix it |
| `warning:` | No | Open the drawing and look |
| `note:` | No | Read it; it records an assumption or a choice |

## The checks

**netlist.** KiCad's own netlist against `circuit.json`. A difference is a bug in the
build, not in your reading.

**ERC.** KiCad's electrical rules check.

**footprints.** Every footprint must exist in your library tables. See
[[Troubleshooting]] if one is not found.

**drawing.** The tool reads the source again and joins wires the way a schematic
joins them, then compares the nets with the reading. Two words matter:

- **split**: "X is 2 separate things in the drawing". The reading joins what the
  drawing keeps apart. On a board that is a short.
- **joined**: the reverse. The reading leaves out a connection the drawing has.

Either one is fatal if it is real, and either one can be the checker being fooled,
so go and look. A note about pins with no wire under them is not a fault. It tells
you which part of the reading nothing checked, so check those by eye.

**parts list.** When the build document prints a parts list, every value KiCad
reports is compared with it. A value that differs, or a listed part missing from the
drawing, is a problem. Usually it is a misread. If the drawing and the list really
disagree, decide which is right and record it in `"bom_accept"`:

```json
"bom_accept": {"R5": "drawing is right, the list has a typo"}
```

Knobs named differently on the drawing and in the list, and parts the list leaves
out, are warnings.

**board.** For a stripboard conversion, the schematic is compared with the board's
own nets. This check is exact, so any difference is a problem.

## What keeps a build NOT READY

- A transistor whose lead order is unknown. Set `"pinout"` on the part once you know.
- Anything left in `"uncertain"`. Remove the entry once you have looked.
- A disagreement with the parts list that has not been fixed or accepted.
- A footprint that does not resolve.
- ERC errors, or a netlist that does not match.

## Standing assumptions

Through-hole 2N2222 and 2N2907 are assumed E-B-C. They also ship C-B-E, and every
report says so. Check yours.

## What no check can do

The comparison image puts the source above the KiCad sheet. Go through it part by
part: every value, every polarity mark, every junction. Nothing in verify knows that
4.7K was read as 47K.
