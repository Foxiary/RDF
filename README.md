# RDF - Reine des Fleurs (Switch, JP ROM) mod tools

Tools for patching the Vietnamese fan mod of *Reine des Fleurs* (Rendfleur), Switch, title id
`0100B5800C0E4000`, JP ROM v0. They fix what the mod left rough: text size, letter spacing,
leftover Japanese and English labels, and the name-entry screen.

No game data and no mod files are in this repo. Every tool reads the files from your own dump and the
mod folder, writes in place (or to a new file) and, with `--install` / `--backup-dir`, saves the old
file first. Close Ryujinx before installing.

## Tools

| folder | what it does |
|---|---|
| [`scripts/reine-font`](scripts/reine-font) | Vietnamese font at the size of the JP text: `set_scale.py` changes the `#Scale` tag that shrinks almost every dialogue block, `vn_alias.py` points the mod's stand-in code points at the real glyphs |
| [`scripts/reine-text-step`](scripts/reine-text-step) | `text_step.py`: patches the exe so UI text is spaced by each letter's own advance (no more `C à i  đ ặ t`) |
| [`scripts/reine-option-text`](scripts/reine-option-text) | `option_text.py`: trims the Option-screen labels that were padded or ran into their neighbours (skip type, BGM, ON/OFF glosses, OK) |
| [`scripts/reine-save-text`](scripts/reine-save-text) | `save_text.py`: English chapter titles and empty-slot label on the Save/Load screen |
| [`scripts/rendfleur-name-entry`](scripts/rendfleur-name-entry) | Latin name-entry keyboard, default name, and a name field that steps one underscore per letter |

Each folder has its own README with the exact command lines, what is changed and how to undo it.

## Setup

The tools use the CPK, GBNL and FFU readers of [VE-ES](https://github.com/Foxiary/VE-ES), kept as a
submodule at `engines/otomate`:

    git clone --recursive https://github.com/Foxiary/RDF.git

Python 3 is enough, there is nothing to install. Tests, from the repo root:

    python scripts/test_reine_savetext.py
    python scripts/test_reine_setscale.py
    python scripts/test_reine_textstep.py
    python scripts/test_rendfleur_namefield.py

## Notes

* Several tools rewrite `SYSTEM.cpk`, `STORY.cpk` or `exefs/main` of the mod. Rebuilding one of those
  files from scratch (for example with a new font) undoes the patch: run the tool again.
* The tools were written against the Vietnamese mod from 2023 and the JP ROM v0 (a tool that does not
  recognise the build refuses to patch it).

## License

MIT, see [LICENSE](LICENSE).
