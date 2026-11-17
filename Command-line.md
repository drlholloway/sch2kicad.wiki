# Command line

Every step the skill runs is a command you can run yourself.

```sh
sch2kicad ingest doc.pdf                      # list pages, suggest the schematic
sch2kicad ingest doc.pdf --page 3             # extract that page
sch2kicad build circuit.json -o out -p tht    # build the project, then verify it
sch2kicad verify out/Name.kicad_sch           # check a built schematic again
sch2kicad crosscheck circuit.json             # check the reading against the drawing
sch2kicad compare out/Name.kicad_sch --open   # source and KiCad side by side
sch2kicad blocks circuit.json -o out/blocks   # each block as its own schematic
sch2kicad vero board.json                     # a stripboard reading: its nets, checked
sch2kicad pinout 2N5089 J201                  # transistor lead order
sch2kicad profiles                            # list the footprint profiles
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | built and READY, or the command worked |
| 1 | built but NOT READY, or the work failed |
| 2 | the command was typed wrong |

## ingest

Prepares an image or a build-document PDF for reading.

```sh
sch2kicad ingest INPUT [-o OUT] [--page N] [--list] [--turn {0,90,180,270}]
```

| Option | |
|---|---|
| `-o`, `--out` | Work directory. Default: `<input>.sch2kicad/` |
| `--page N` | The PDF page holding the schematic, counting from 1 |
| `--list` | Only list the PDF's pages |
| `--turn` | Turn the drawing this many degrees clockwise instead of guessing |

The work directory holds:

| File | |
|---|---|
| `source.png` | The page. Every coordinate in `circuit.json` is a pixel of this image |
| `grid.png` | The whole circuit with a grid, for an overview |
| `tiles/` | Zoomed, overlapping tiles for reading |
| `ocr.json`, `text.json` | Text and where it sits. Vector PDFs give exact text |
| `dots.json` | Junction dots. A crossing with no dot is not a connection |
| `bom.json` | The parts list, when the document prints one as a table |
| `circuit.json` | A skeleton to fill in |

Ingest turns a sideways drawing upright by reading its text. A circuit drawn
sideways on an upright page fools that, so use `--turn 270` or `--turn 90`. A sheet
drawn light on dark is inverted onto white.

## build

Builds a KiCad project from `circuit.json`, then verifies it.

```sh
sch2kicad build CIRCUIT [-o OUT] [-p PROFILE] [-n NAME] [--spacing S] [--no-verify]
```

| Option | |
|---|---|
| `-o`, `--out` | Output directory. Default: `kicad/` next to `circuit.json` |
| `-p`, `--profile` | `tht` (default), `smd`, or the path to a profile `.toml` |
| `-n`, `--name` | Project name. Default: the circuit's name |
| `--spacing` | Layout spread factor. Default 1.15 |
| `--no-verify` | Build only |

## verify

Checks a built schematic against its `circuit.json`. See [[Reading the report]].

```sh
sch2kicad verify SCHEMATIC [--no-render]
```

## crosscheck

Reads the drawing a second time, from the PDF's vectors where the page has them and
from the pixels otherwise, and compares the nets it finds with `circuit.json`. Every
`verify` runs it too.

```sh
sch2kicad crosscheck CIRCUIT [--doc PDF]
```

It needs the work directory beside `circuit.json`. Use `--doc` if the PDF has moved.

## compare

Puts the source and the KiCad render in one image.

```sh
sch2kicad compare SCHEMATIC [--layout {side,stacked}] [--height PX] [--dpi N] [--open]
```

Use `--layout stacked` for very wide sheets. `--open` opens the image when done.

## blocks

Saves each block of a circuit as its own schematic, with a global label on every net
that leaves the block.

```sh
sch2kicad blocks CIRCUIT [-o OUT] [-p PROFILE] [-b BLOCK]
```

`-b` builds only the named block, and can be repeated. `blocks` does not verify, so
run `sch2kicad verify` on each file.

## vero

Works out the nets of a stripboard reading and checks it against the layout image.
See [[Stripboard layouts]].

```sh
sch2kicad vero BOARD [--skeleton CIRCUIT] [--force]
```

`--skeleton` writes a `circuit.json` with every part and net, ready to draw.
`--force` replaces an existing skeleton file.

## pinout

Looks up transistor lead order.

```sh
sch2kicad pinout 2N5089 J201 BF245
```

```
2N5089: E-B-C
J201: D-S-G
BF245: ASK — BF245A/B/C lead order differs between makers
```

## profiles

Lists the footprint profiles. See [[Profiles and house style]].
