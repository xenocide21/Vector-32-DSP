# Licensing notes for the emulator base

Status: current as of 2026-12-06. Based on the PicoDrive fork (xenocide21/picodrive) and the libpicofe fork (xenocide21/libpicofe). The submodules cyclone68000, emu2413, libchdr, and dr_libs were not readable from the session, so their terms are unchecked.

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
| DrZ80 Z80 core | `cpu/DrZ80/` | Header says GNU GPL v2 or later; its readme says free for non-commercial use. Conflicting. | Off by default and not in the release build |
| FAME 68000 core | `cpu/fame/` | Distribution freely only in unmodified form; commercial use needs permission | Off by default. The tree copy is modified, so it is not in the release build. |
| Cyclone 68000 core (submodule, fork xenocide21/cyclone68000) | `cpu/cyclone/` | Dual-licensed GPL 2.0 or MAME License. The project uses the MAME License option. | Not allowed under the MAME option. ARM only, so not used on x86. |
| CZ80 Z80 core | `cpu/cz80/` | "freely distributed and used for any non commercial project," with credit | Not allowed |
| SH-2 core (MAME-derived) | `cpu/sh2/mame/sh2.c` | "freeware for non-commercial purposes"; contact the author for commercial use | Not allowed without permission |
| Genesis Plus GX-derived CD code | `pico/cd/cdd.c`, `cdc.c`, `gfx.c` | Same no-sale clause as `COPYING` | Not allowed |
| SVP interpreter (ssp16) | `pico/carthw/svp/ssp16.c`, `ssp16.h` | BSD 3-clause | Allowed, with notice kept |
| zlib | `zlib/` | zlib 1.2.3 license (to confirm the text) | Allowed, with notice kept |
| libpicofe (fork xenocide21/libpicofe) | `platform/libpicofe/` | Tri-licensed: GPL 2 or later, LGPL 2.1 or later, or MAME License. The project uses the MAME License option. | Not allowed under the MAME option |
| emu2413, libchdr, dr_libs | submodules | Not readable from the session | Unchecked |

## The conflict

The top-level no-sale clause and the non-commercial terms of the Musashi, CZ80, SH-2, and Genesis Plus GX-derived code all block selling anything built on this base. The SH-2 core is needed for 32X support, so it cannot be dropped without replacing the 32X path.

The conflict only matters if the emulator is sold or bundled into a product sold for profit. The project decision is not to sell the emulator, so the conflict does not block the free release. It does block the later plan to sell licensed software that runs on the platform, if that software is bundled with the emulator.

## Decision (2026-12-06)

The whole platform is free and non-commercial. That covers the emulator, the Vector SDK, and everything released to support the platform. The complete PicoDrive source ships with the emulator release, as its license requires. Nothing in the platform or its support releases is sold, and none of it is bundled into a paid product.

Action taken (branch `license-cz80-only` in xenocide21/picodrive, pending review):

- Z80: CZ80 is the default, and DrZ80 is off. DrZ80's header says GPL, but its readme says non-commercial, so the terms conflict either way.
- 68000 on x86: Musashi is the default, which is non-commercial with the notice kept. FAME is off, because its license allows distribution only in unmodified form and this tree's copy is modified.
- Cyclone 68000 is ARM-only, so it isn't used on x86. It is dual-licensed under GPL 2.0 or the MAME License, and the project holds it under the MAME option, whose text matches PicoDrive's COPYING. The ARM changes on the branch (commits 4d5c8aa, 1ad7231) are not needed for the x86 platform.

Consequences:

- The remaining non-commercial cores (Musashi, CZ80, the SH-2 core, and the Genesis Plus GX-derived CD code) stay. Their terms are compatible with a free, non-commercial release.
- Selling games that run on the platform is a separate later decision. Such games cannot ship with the emulator.

## Required before publication

Trademark review is done (2026-12-06). The name is Vector-32-DSP, and the emulator and console are named Vector 32 DSP.

- Read the license files of the submodules emu2413, libchdr, and dr_libs.
- Confirm the zlib license text.
- Keep all bundled notices in the release, including the MAME License text for Cyclone and libpicofe, and the complete PicoDrive source.
- Merge `license-cz80-only` in xenocide21/picodrive after a build test.
- Fetch libpicofe into the build so the x86 build can run. The fork is licensed under the MAME option (see below).
- Remove FAME from the release tree, or get the author's permission for a modified copy.
- Build test for the x86 defaults has not run.

## libpicofe

The libpicofe fork is tri-licensed under GPL 2 or later, LGPL 2.1 or later, and the MAME License. The project uses the MAME License option, so its terms match PicoDrive's COPYING.
