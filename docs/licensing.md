# Licensing notes for the emulator base

Status: draft, from a read of the PicoDrive fork (xenocide21/picodrive, cloned at HEAD 26ecb2b) on 2026-12-06. The submodules were not fetched, so their terms are unchecked.

## Top-level terms

PicoDrive's `COPYING` (the top-level license) allows redistribution and use with three conditions:

- Redistributions may not be sold, nor used in a commercial product or activity.
- Modified redistributions must include complete source, including the source of all components used by the binary.
- Redistributions must reproduce the copyright notice and disclaimer.

This matches the emulator policy in the platform spec: the emulator is free and not sold. It does not allow bundling the emulator into anything sold for profit.

## Bundled components

| Component | Path | Terms found | Commercial use |
|---|---|---|---|
| PicoDrive core and most code | repo root, `pico/`, `platform/` | Top-level `COPYING` above | Not allowed |
| Musashi 68000 core | `cpu/musashi/` | "may be freely used for non-commercial purposes" with notice kept | Not allowed |
| DrZ80 Z80 core | `cpu/DrZ80/` | GNU GPL v2 or later (header) | Allowed under GPL, with source obligations |
| CZ80 Z80 core | `cpu/cz80/` | "freely distributed and used for any non commercial project," with credit | Not allowed |
| SH-2 core (MAME-derived) | `cpu/sh2/mame/sh2.c` | "freeware for non-commercial purposes"; contact the author for commercial use | Not allowed without permission |
| Genesis Plus GX-derived CD code | `pico/cd/cdd.c`, `cdc.c`, `gfx.c` | Same no-sale clause as `COPYING` | Not allowed |
| SVP interpreter (ssp16) | `pico/carthw/svp/ssp16.c`, `ssp16.h` | BSD 3-clause | Allowed, with notice kept |
| zlib | `zlib/` | zlib 1.2.3 license (to confirm the text) | Allowed, with notice kept |
| libpicofe, cyclone68000, emu2413, libchdr, dr_libs | submodules | Not fetched | Unchecked |

## The conflict

The top-level no-sale clause and the non-commercial terms of the Musashi, CZ80, SH-2, and Genesis Plus GX-derived code all block selling anything built on this base. The SH-2 core is needed for 32X support, so it cannot be dropped without replacing the 32X path.

The conflict only matters if the emulator is sold or bundled into a product sold for profit. The project decision is not to sell the emulator, so the conflict does not block the free release. It does block the later plan to sell licensed software that runs on the platform, if that software is bundled with the emulator.

## Options (decision needed)

1. Keep the platform free and non-commercial. Ship the emulator under the current terms and never bundle it with paid software.
2. Replace the non-commercial cores (SH-2, 68000, Z80) with permissively licensed ones, so the emulator can be sold or bundled later. This is real engineering work and needs a new SH-2 core in particular.
3. Keep the free release and decide later, after the cores are checked.

## Required before publication

- Fetch the submodules and read their license files.
- Confirm the zlib license text.
- Trademark review of "Vector-32-DSP" (see spec section 6, naming notes).
- Keep all bundled notices in the release.
