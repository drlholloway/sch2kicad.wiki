# sch2kicad

sch2kicad turns a schematic image or a guitar-pedal build document into a KiCad 10
schematic that is ready for PCB layout. It also saves each functional block (tone
stack, gain stage, buffer and so on) as its own schematic, to copy into other designs.

It comes in two parts that work together:

- **A Claude Code skill.** Claude reads the drawing: every part, value, pin and
  junction.
- **A command-line tool.** It does everything that has to be exact (preparing the
  image, building the KiCad files, checking them), and it checks the result with
  KiCad itself.

```
image / PDF ──ingest──▶ tiles + OCR + junction dots ──Claude reads──▶ circuit.json
circuit.json ──build──▶ .kicad_sch / .kicad_pro ──verify (kicad-cli)──▶ READY / NOT READY
circuit.json ──blocks──▶ one schematic per block
vero layout ──Claude reads──▶ board.json ──vero──▶ nets + skeleton ──Claude draws──▶ circuit.json
```

## What it reads

- A schematic as a PNG or JPG.
- A PDF build document. Sheets from PedalPCB, Aion FX, Parasit Studio and many
  hand-drawn and CAD-drawn sources have been converted.
- A stripboard (vero) layout image, which has no schematic at all.

## What you get

- A KiCad 10 project with parts placed where the source drew them, wired, with power
  flags, footprints assigned and the title block filled in.
- A report that says READY or NOT READY, and why.
- A side-by-side image of the source and the KiCad sheet, for the check only a
  person can do.
- One schematic per functional block.

## Pages

- [[Installation]]
- [[Converting a schematic]]: the usual way to use it, through Claude Code
- [[Command line]]: every command and option
- [[Reading the report]]: what READY means and what each line tells you
- [[The circuit file]]: `circuit.json`
- [[Stripboard layouts]]
- [[Profiles and house style]]
- [[Troubleshooting]]

## A word on other people's circuits

A published schematic is someone's work, and some publishers ask that their
documents not be reposted. Keep your conversions private unless the designer says
otherwise. No third-party drawings or readings are in the repository.

## License

sch2kicad is under the [PolyForm Shield License 1.0.0](https://github.com/drlholloway/sch2kicad/blob/main/LICENSE.md).
