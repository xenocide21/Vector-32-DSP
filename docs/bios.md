# Boot ROMs and BIOS for Vector 32 DSP

## What has a BIOS

- **Sega CD (Mega CD):** has a boot ROM, 128 KB, which runs before a disc loads. This is the only Sega-side BIOS in the platform. It is the target for Orion-CD-Bios.
- **Mega Drive / Genesis:** no BIOS in the sense used here. It has no boot ROM that a user loads or replaces.
- **32X:** no BIOS of its own. The SH-2 pair starts from its cartridge or the CD boot path.

## Orion-CD-Bios

Orion-CD-Bios is an open source Sega CD boot ROM that replaces the stock one. It must:

- Run on a real Sega CD after the ROM is flashed or replaced. It is not an emulator-only file.
- Contain no Sega code. The boot ROM is written from public hardware information, with clean-room code.
- Include the boot animation and boot audio from the Orion project, modeled on the PS1 BIOS approach in the orion-bios repo (ps1/, MIT, OpenBIOS based).
- Fit the stock boot ROM size. The Sega CD boot ROM is 128 KB, and the board's socket takes a 27C1024 or 27C210 class part (Retrosix lists these). Keep the image at 128 KB.

The orion-bios repo already holds the PS1 layout and build approach (xenocide21/orion-bios, MIT, commit 3e820a0). Orion-CD-Bios lives in the orion-bios repo under `genesis/` (xenocide21/orion-bios, commit 8fec4bd, planned, not started). The owner chose this location, so it is not a separate repo.

## Licenses

- Orion-CD-Bios: MIT, like the other Orion BIOS files.
- It is a separate file from the emulator. Its MIT license does not conflict with the emulator's free, non-commercial terms.
- No Sega ROMs, BIOS files, or copyrighted material are included (spec section 9).

## Status

Not started. The next step is the hardware requirements for the boot ROM (sub-CPU start, Word RAM handoff, CD-ROM decoder access through the LC8951-compatible interface, and disc header checks), from public sources.
