# Boot ROMs and BIOS for Vector 32 DSP

Source for the Vector boot ROMs and BIOS is the Orion BIOS collection (xenocide21/orion-bios, MIT, commit 3e820a0). Orion's collection already has a boot screen that starts the game after the Orion logo. Vector's Sega-side BIOS builds on it.

## Scope

- Mega Drive / Genesis boot ROM with the stock-compatible map.
- Sega CD (Mega CD) boot ROM: the custom boot ROM replaces the stock 128 KB boot ROM and carries the Orion logo and sound. It must not contain Sega code.
- 32X boot ROM for the SH-2 pair.
- Vector-specific firmware for the expanded map (3.6 to 3.11 in the spec).

## Licenses

- Orion code is MIT (see the orion-bios LICENSE). Vector boot ROM source will use the same terms.
- The Vector BIOS is a separate file from the emulator. Its MIT license is compatible with the emulator's free, non-commercial terms.
- Do not include Sega's ROMs or BIOS files. Stock compatibility runs user-supplied BIOS only (see spec section 9).

## Status

Not started on the Vector BIOS. The orion-bios repo has folders for other systems but none yet for Genesis, Sega CD, or 32X.
