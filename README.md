# RDF - Reine des Fleurs (Switch, JP ROM) mod tools

Tools for patching the Vietnamese fan mod of *Reine des Fleurs* (Rendfleur), Switch, title id
`0100B5800C0E4000`, JP ROM v0. They fix what the mod left rough: text size, letter spacing,
leftover Japanese and English labels, the choice screens, and the name-entry screen.

No game data and no mod files are in the source tree. Every tool reads the files from your own dump and
the mod folder, writes in place (or to a new file) and, with `--install` / `--backup-dir`, saves the old
file first. Close Ryujinx before installing. The built patch (the Vietnamese text of the translators'
sheet plus all the fixes below) is a separate download, see [Releases](#releases).

## Tools

| folder | what it does |
|---|---|
| [`scripts/reine-font`](scripts/reine-font) | Vietnamese font at the size of the JP text: `set_scale.py` changes the `#Scale` tag that shrinks almost every dialogue block (`--strip` then cuts the tag off so the Save/Load slot does not print it), `vn_alias.py` points the mod's stand-in code points at the real glyphs |
| [`scripts/reine-text-step`](scripts/reine-text-step) | `text_step.py`: patches the exe so UI text is spaced by each letter's own advance (no more `C à i  đ ặ t`) |
| [`scripts/reine-option-text`](scripts/reine-option-text) | `option_text.py`: trims the Option-screen labels that were padded or ran into their neighbours (skip type, BGM, ON/OFF glosses, OK); `option_layout.py` moves the slider words (Chậm / Nhanh, Nhạt / Đậm) to the left |
| [`scripts/reine-save-text`](scripts/reine-save-text) | `save_text.py`: English chapter titles and empty-slot label on the Save/Load screen; `saves` also fixes the title and the size tag in save files that already exist |
| [`scripts/reine-question-text`](scripts/reine-question-text) | `question_text.py` puts a Vietnamese question on the black bar of the "who do you want to hear from" screens; `help_text.py` / `help_art.py` retranslate their Help window (text and the painted title bar); `target_conf.py` puts the man's name after the "start his story?" question; `confirm_text.py` writes "Xác nhận" instead of "Quyết định" on the confirm labels |
| [`scripts/reine-bubble-scale`](scripts/reine-bubble-scale) | `bubble_scale.py`: sizes the text of the A / B choice bubbles (timed choices) by its length so it stays inside the egg (a model fitted to one photo, not yet confirmed in game); `bubble_layout.py` writes the bubble text across instead of down |
| [`scripts/reine-chapter-cards`](scripts/reine-chapter-cards) | `chapter_cards.py`: redraws the 117 painted chapter-title cards in `GAME.cpk` in Vietnamese |
| [`scripts/rendfleur-name-entry`](scripts/rendfleur-name-entry) | Latin name-entry keyboard, default name, and a name field that steps one underscore per letter |

Each folder has its own README with the exact command lines, what is changed and how to undo it.

## Setup

The tools use the CPK, GBNL and FFU readers of [VE-ES](https://github.com/Foxiary/VE-ES), kept as a
submodule at `engines/otomate`:

    git clone --recursive https://github.com/Foxiary/RDF.git

Python 3 is enough, there is nothing to install. Tests, from the repo root:

    python scripts/test_reine_savetext.py
    python scripts/test_reine_setscale.py
    python scripts/test_reine_question.py
    python scripts/test_reine_help.py
    python scripts/test_reine_bubble.py
    python scripts/test_reine_bubble_layout.py
    python scripts/test_reine_option.py
    python scripts/test_reine_textstep.py
    python scripts/test_reine_chaptercards.py
    python scripts/test_rendfleur_namefield.py

## Releases

The release zip is a Switch (Atmosphere) layout, `atmosphere/contents/0100B5800C0E4000/` with
`exefs/main`, `romfs/CONTENTS/STORY.cpk`, `romfs/CONTENTS/SYSTEM.cpk` and `romfs/SaveUtil/`, plus the
exe patch under `atmosphere/exefs_patches/`, and a Vietnamese `README_CAI_DAT.txt` with the install steps
for Switch and Ryujinx. The dialogue is the translators' sheet (column Note, else column Vietnamese)
with the pronoun, quote and spelling rules of [the editing notes](Reine_des_fleurs_editing_notes.md).

`GAME.cpk` (4.6 GB) is **not** in the zip: GitHub caps a release file at 2 GiB. The chapter-title cards
in it are redrawn by [`chapter_cards.py`](scripts/reine-chapter-cards) on your own copy.

## Notes

* Several tools rewrite `SYSTEM.cpk`, `STORY.cpk` or `exefs/main` of the mod. Rebuilding one of those
  files from scratch (for example with a new font) undoes the patch: run the tool again.
* The tools were written against the Vietnamese mod from 2023 and the JP ROM v0 (a tool that does not
  recognise the build refuses to patch it).

## License

MIT, see [LICENSE](LICENSE).
