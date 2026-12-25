# Licence and source notes

Open licence facts across BPSS and the Solar desktop projects, written down for the owner to
resolve. Facts only: nothing here chooses a licence.

## BPSS

- **river.jpg** — removed from `suite`, `bpss-writer`, and `bpss-slides` (2026-12-25). The default
  backdrop is now grey; users can still choose any local picture or glass in Options.
- **Writer's `handwriting.json` and `prior.json` (CROHME)** — removed along with
  `tools/build_ink_handwriting.py`, `tools/ink_eval.py`, and `docs/ink-handwriting.md`
  (2026-12-25) so Writer stays white-room. Ink Equation uses only `share/inkmath/templates.json`
  (Hershey vector fonts, public domain).
- **Slides' copyright file** (`bpss-slides/packaging/root/usr/share/doc/bpss-slides/copyright`)
  now correctly names `usr/share/bpss-slides/iconset/*`.

## Solar desktop projects

- **Orrery** (`~/src/orrery/LICENSE`), **SolarBase** (`~/src/solarbase/LICENSE`), and
  **Software Library** (`~/src/software-library/LICENSE`, local-only) now carry MIT `LICENSE`
  files (`Copyright (c) 2026 Akeilan`). Their package `copyright` files still need a matching
  wording pass; `solarbase`'s GTK app theme derives from Mint-L-Dark-Purple (GPL-3+).
