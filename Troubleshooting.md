# Troubleshooting

## `footprint ... not found in your fp-lib-table`

The profile names a footprint your KiCad does not have. Check that:

- the [Pedal Division library](https://github.com/drlholloway/pedal-division-kicad-library) is in KiCad's footprint library table
  (*Preferences → Manage Footprint Libraries*), under the library names the profile
  uses, such as `2025_PedalDivision_OpAmps`;
- your copy of the library is up to date. Footprints get renamed, and the profiles
  follow the current names.

If you use a different library, write your own profile. See
[[Profiles and house style]].

## `sch2kicad: command not found`

Reinstall from your checkout:

```sh
uv tool install --editable /path/to/sch2kicad
```

## `kicad-cli` is not found

Install KiCad 10. If it is in an unusual place, set `KICAD_CLI` to the path of
`kicad-cli`, and `KICAD_CONFIG_HOME` to KiCad's configuration folder (the one that
contains the `10.0` folder with your library tables).

## NOT READY: a pinout is unknown

The tool will not guess a transistor's lead order. Look it up:

```sh
sch2kicad pinout BF245
```

If the answer is ASK, find out what your own parts are (the datasheet for the maker
you bought), then set `"pinout": "DSG"` (or the right order) on the part in
`circuit.json` and rebuild.

## NOT READY: something is uncertain

Each entry in `"uncertain"` marks a place the reading was not sure of, shown as a red
`?` on the sheet. Look at the source, fix the reading, and remove the entry.

## A value disagrees with the parts list

Usually it is a misread, so zoom in on that part first. If the drawing and the list
really disagree, decide which is right and record it in `"bom_accept"`. See
[[Reading the report]].

## A `split` or `joined` warning

The second reading of the drawing found different nets from `circuit.json`. Open the
drawing at the pins the warning names. It is either a real misread, such as a crossing
taken for a junction, or the checker fooled by the drawing, such as text touching a
wire. Fix the first kind. The second kind you can leave, once you have looked.

## The drawing came out sideways or upside down

Ingest turns a drawing by reading its text. Override it:

```sh
sch2kicad ingest doc.pdf --page 3 --turn 270
```

## The wrong PDF page was picked

List the pages, then name the one you want:

```sh
sch2kicad ingest doc.pdf --list
sch2kicad ingest doc.pdf --page 4
```

## `crosscheck` cannot find the source

It needs the work directory (`ingest.json`, `source.png`) beside `circuit.json`. Build
from the copy in the work directory, or pass `--doc` with the PDF's new path.

## `note: joined with net labels instead of wires`

A net had no clean route, so it was joined by labels. The connection is correct. You
can redraw it as wire in KiCad if you prefer.

## `note: drawn touching`

Two parts were left with no space between them. Pull them apart in KiCad.

## Tests are skipped in a fresh clone

Most end-to-end tests run on readings of published circuits. Those are other people's
work and are not in the repository, so the tests that need them are skipped.

## Something else

Open an [issue](https://github.com/drlholloway/sch2kicad/issues).
