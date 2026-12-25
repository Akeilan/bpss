# Licence and source notes

Open licence facts across BPSS and the Solar desktop projects, written down for the owner to
resolve. Facts only: nothing here chooses a licence.

## BPSS

- **river.jpg** (1920×1080 JPEG, one identical file in three places):
  `suite/shared/backdrops/river.jpg`, `bpss-writer/share/backdrops/river.jpg` and
  `bpss-slides/share/backdrops/river.jpg`. It is the default backdrop (`shared/backdrop.py`).
  No source, author or licence is recorded for it: not in the commit that added it
  (suite `915a0fd`, Writer `aae82b3`, 2026-12-17), not in any NOTICE or copyright file, and the
  file carries no author or copyright metadata. No matching file was found elsewhere under
  `~/src` or `~/Pictures`.
- **Writer's `share/inkmath/handwriting.json`** (2,414 shapes for 95 symbols) is learnt by
  `bpss-writer/tools/build_ink_handwriting.py` from the CROHME 2011–2013 training data
  (`bpss-writer/docs/ink-handwriting.md`). The CROHME data is not in the repository, but the
  learnt shapes are shipped in the .deb. The CROHME data's terms are non-commercial; check them
  before BPSS or Solar is sold.
- **Writer's `share/inkmath/prior.json`** has no build script. It was added with
  `handwriting.json` in Writer commit `bba7773` (2026-10-27), and no script in the repository writes
  it (`build_ink_handwriting.py` writes only `handwriting.json`). What the file shows: 120
  symbols, each with a value that is −ln(the symbol's relative frequency). The frequencies add up
  to 1.001, and rare symbols are floored at 11.51 (= −ln 0.00001). So it is a table of symbol
  frequencies from some body of expressions. Which one is not recorded. If it is CROHME's labels,
  the note above covers it too. `inkmath.py` uses it only to break ties (common symbols just
  ahead of rare look-alikes) and falls back to 12.0 when it is missing.
- **Slides' copyright file** (`bpss-slides/packaging/root/usr/share/doc/bpss-slides/copyright`)
  has a `Files: usr/share/bpss-video/iconset/*` stanza, which names a Video path, not a Slides one.

## Solar desktop projects

- **Orrery** (`~/src/orrery/debian/copyright`, also shipped as solar-installer's copyright file):
  "No licence has been chosen for Orrery yet. Until one is, all rights are reserved by the
  authors."
- **orrery-default-session** is a binary package built from the Orrery source. It has no
  copyright file of its own, so the same "no licence chosen" statement covers it.
- **Software Library** (`~/src/software-library/packaging/doc/copyright`): "No licence has
  been chosen for Software Library yet."
- **solarbase** (`~/src/solarbase`) has no LICENSE file at the top of the repository. Its packages'
  copyright files (`package/solarbase/copyright` and the others) say the artwork was made for the
  project and that the GTK app theme is GPL-3+, because it is derived from Mint-L-Dark-Purple.
  They name no licence for the project's own work.
