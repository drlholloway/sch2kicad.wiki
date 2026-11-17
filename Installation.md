# Installation

## What you need

| | |
|---|---|
| **KiCad 10** | The tool calls `kicad-cli` to read netlists, run ERC and render sheets. |
| **[uv](https://docs.astral.sh/uv/)** | Installs the tool and its Python dependencies. |
| **The Pedal Division library** | Symbols and footprints come from your own KiCad library tables. Install [this fork](https://github.com/drlholloway/pedal-division-kicad-library), which has the parts the profiles name, and add it to KiCad's symbol and footprint library tables. |
| **Claude Code** | Only for the skill. The command line works without it. |
| **tesseract** (optional) | OCR anchors that help place references and values on image sources. |

## Install the tool

```sh
git clone https://github.com/drlholloway/sch2kicad.git
cd sch2kicad
uv tool install --editable .
```

That puts `sch2kicad` on your PATH. Check it:

```sh
sch2kicad profiles
```

```
smd    SMD (JLC assembly), Pedal Division library
tht    Through-hole, Pedal Division library
```

## Install the skill

Link the skill into your Claude Code skills folder so it is available in every
project:

```sh
ln -s "$PWD/.claude/skills/sch2kicad" ~/.claude/skills/sch2kicad
```

## Tell the skill about your setup

The skill needs three details that differ from person to person. They live in
`.claude/skills/sch2kicad/local.md`, which git ignores:

- **Source checkout**: where you cloned this repo.
- **Projects folder**: where finished KiCad projects go, one folder per circuit.
- **Design-block libraries**: your own KiCad design-block libraries, which the skill
  leaves alone unless you ask.

Copy `local.example.md` to `local.md` and fill it in. If you skip this, Claude asks
you for the details the first time and writes the file.

## Where the tool looks for KiCad

It finds `kicad-cli` and your library tables in KiCad's standard places. If yours
are somewhere else, set:

- `KICAD_CLI`: the path to `kicad-cli`.
- `KICAD_CONFIG_HOME`: KiCad's configuration folder. The tool looks inside its `10.0` folder for `sym-lib-table` and `fp-lib-table`.
- `KICAD_SHARED_SUPPORT`: KiCad's shared data folder, which holds the stock symbol libraries.

Next: [[Converting a schematic]].
