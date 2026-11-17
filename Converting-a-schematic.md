# Converting a schematic

This is the usual way to use sch2kicad: ask Claude Code, and the skill runs the
tool for you.

## Ask

In Claude Code, say what you want converted and point at the file:

> convert `~/Downloads/fuzz-build-doc.pdf` to KiCad

The skill also triggers when you ask to redraw or import a schematic, to copy a
block out of a published circuit, or to make a schematic from a stripboard layout.

## What happens

**1. Two questions.** Claude asks whether you want through-hole or SMD parts, and
confirms where the project goes. Through-hole is the default.

**2. Ingest.** The tool prepares the source. For a PDF it lists the pages and picks
out the schematic. It writes a work directory beside the input (`<input>.sch2kicad/`)
holding the page image, a gridded overview, zoomed tiles, OCR text, the junction dots
it found, and the parts list if the document prints one.

**3. Reading.** Claude reads every tile and writes `circuit.json`: each part, its
value, and where each pin's wire meets it. This is the slow step, and the one that
matters. See [[The circuit file]].

**4. Build and verify.** The tool builds the KiCad project and checks it. The report
ends in READY or NOT READY. See [[Reading the report]].

**5. Compare.** Claude compares the KiCad sheet with the source, part by part, and
opens a side-by-side image for you to look at as well.

**6. Blocks.** Each functional block is saved as its own schematic.

**7. Report.** Claude tells you whether it is READY, what it had to ask or flag, and
where the files are.

## What Claude will ask you

The skill is built to ask and not guess. Expect questions about:

- **Transistor lead order** when a part is not in the tool's table, or comes in more
  than one order (germanium parts, BF245). A wrong guess is a dead board.
- **Anything it could not read**: a smudged value, a wire that may or may not join.
  These are marked on the sheet with a red `?` until you have looked.
- **A drawing that disagrees with its parts list.** You decide which is right.
- **A toggle with no action marked** (on/on, on/off/on, on/on/on).

## Your part

The tool proves the KiCad file matches `circuit.json` exactly. It cannot prove that
`circuit.json` matches the source: nothing in it knows that 4.7K was read as 47K. So
look at the side-by-side image yourself, and check values, polarity marks and part
numbers.

## After it is READY

Open the project in KiCad. When you start the board, use *Update PCB from Schematic*
with **Group footprints based on symbol groups** turned on. The footprints then come
in grouped by block.

## Stripboard layouts

A vero layout works differently, because it shows holes and cuts and no schematic.
See [[Stripboard layouts]].
