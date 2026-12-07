# Vector-32-DSP Platform Spec v1.0 (frozen 2026-12-06)

Status: frozen as v1.0 on 2026-12-06. Emulation only. Designed as if the hardware could be built from period parts. Before publication, still open: the test runs in section 7 (no emulator build exists yet), the trademark review of the name (section 6), the Sega CD program RAM chip count (section 4), and the libpicofe build check (docs/licensing.md). Changes after this point go in a new version.

## 0. Scope and rules

- The platform is an emulated machine. Output is ROM and CD images for our emulator. No physical board is planned.
- Design target: the machine is specified as if it could be built. A future physical build is not planned, but the spec is written so one would be possible.
- Build A (stock-compatible): the MD + Sega CD + 32X build from the game's design doc. Runs on standard emulators.
- Build B (this spec): the Vector-32-DSP build, with the SVP added and a redesigned interconnect and memory. Runs only on our emulator.
- Design rule: every chip keeps its own rated limits, including its internal RAM and clock. Only the interconnect between chips, and external memory, may change.
- Period rule: every part, and every interconnect element, must be something a team could have bought, sourced, and wired in about 1994. Allowed: 74-series logic, PAL/GAL decoders, SRAM and mask ROM at period speeds, and the chips named in section 1. Not allowed: FPGAs, modern MCUs, new or faster processors, or any chip that did not exist then.

## 1. Fixed chip limits (kept in both builds)

| Part | Role | Limits kept |
|---|---|---|
| Motorola 68000 | Main CPU | 7.6 MHz (NTSC), stock instruction timing |
| Zilog Z80 | Sound CPU | 3.58 MHz |
| Sega VDP (Genesis) | Video | 64 KB VRAM, 4 palette lines of 16 colors, stock sprite limits (verify per line) |
| Sega Sub-CPU (Sega CD) | CD control | Stock clock and register set |
| SH-2 x2 (32X) | 32-bit CPUs | 23.01136 MHz, internal cache and timing |
| SVP (SSP1601 core) | DSP | Stock clock, instruction set, and internal RAM. Internal RAM does not change. |

Build B adds external memory (section 3.6 to 3.11). It does not change any chip's internal RAM.

Every change in section 3 must leave these numbers alone.

## 2. Cartridge connector

The Genesis cartridge connector has a fixed pin count. Build B keeps the same connector and counts every new signal against that budget. If a change needs a pin the connector doesn't have, it is out unless it uses a period-plausible route, such as bank latching on existing address lines (see 3.1).

## 3. Interconnect and memory redesign (Build B only)

Each change lists the reason and why a 1994 team could have built it.

### 3.1 Address decoding and hardware bank latch
- Stock: fixed decode, SVP and 32X share $A15000. Software banking, where the CPU runs several instructions to change a bank.
- Build B: a PAL decoder moves the SVP command register to a free window. A 74-series latch on existing address lines holds the bank bits. One bus write sets the bank, and the decoder uses it on the next access, with no extra instructions.
- Timing: the latch adds decode delay. At the 68000's 7.6 MHz this fits period parts. At the SH-2's 23 MHz, the latch may need wait states. Any wait states are logged in the deviation log.
- Period plausibility: PALs and 74-series latches were standard in cartridge and arcade boards of the time.

### 3.2 Save RAM path
- Stock: 68000 only, using the 32X RV-bit protocol.
- Build B: unchanged. The SH-2 does not reach cart SRAM directly (see section 6, decision 2).

### 3.3 Word RAM handoff
- Stock: ownership switches through a register handshake that stalls both CPUs.
- Build B: a dedicated arbiter PAL hands Word RAM between the 68000 and SH-2, with fixed handoff timing that both sides can see.
- Period plausibility: a PAL arbiter fits the chip count and speed of the day.

### 3.4 Mailbox and interrupts
- Stock: small shared register set, interrupt routing limited to stock lines.
- Build B: a larger shared mailbox (SRAM, period speed) and routed interrupts between the 68000, SH-2 pair, and SVP.
- Period plausibility: dual-port SRAM existed by 1994 and was used on multi-CPU boards.

### 3.5 SVP to 32X link
- Stock: no link. The SVP is incompatible with the 32X (per public sources, unconfirmed mechanism).
- Build B: the SVP and 32X share a mailbox through the arbiter in 3.4. The SVP's bus protocol is not changed. Memory attached to that bus may change (3.8).
- Period plausibility: same as 3.4.

### 3.6 Main work RAM (68000 side)
- Stock: 64 KB of work RAM at $FF0000. No large external RAM.
- Build B: 4 MB of external main RAM, built from eight period 4 Mbit x8 SRAMs (512 KB each). It is mapped at $400000–$7FFFFF in the Vector map. That range is Sega CD expansion space in stock Mode 1, so the Vector map moves that window. Stock mode keeps it. The 64 KB work RAM at $FF0000 stays. The SH-2 accesses main RAM through arbitrated access (section 6, decision 9).
- Period plausibility: 4 Mbit SRAM existed by the mid-1990s. Cost is a design concern, not a period-availability one. Speed grade: verify.

### 3.7 Expanded cartridge SRAM with a banked window
- Stock: 128 KB of save RAM at $3E0000–$3FFFFF, accessed from the 68000 only.
- Build B: 512 KB of cart SRAM, built from one period 4 Mbit x8 SRAM. The 68000 still sees the same 128 KB window at $3E0000–$3FFFFF. A dedicated SRAM bank latch, separate from the ROM latch (3.1, 3.9), selects which 128 KB page is in the window. The window is reserved at $3E0000 (section 6, decision 8). Games that save or load data use the same addresses as Build A.
- Period plausibility: bank-selected SRAM windows were a common cartridge technique.

### 3.8 SVP external memory path
- Stock: the SVP uses its external bus for cart memory. Its internal RAM is fixed.
- Build B: external RAM or banked ROM can be attached to the SVP's external bus through a decoder PAL. The SVP's internal RAM is unchanged.
- Period plausibility: adding external memory to a bus-attached DSP was a standard board-level technique. The exact SVP external-bus timing: verify against a datasheet.

### 3.9 ROM capacity
- Stock: cart ROM at $000000–$3FFFFF, a 4 MB window.
- Build B: 8 MB default ROM, built from two period 32 Mbit mask ROMs. The 68000 still sees a 4 MB window at $000000–$3FFFFF, and the bank latch (3.1) selects which 4 MB page is in it. The top 128 KB of that window is the reserved save window (decision 8), so ROM banks use $000000–$3DFFFF. 16 MB is out of scope for v1.0 unless period mask ROM sizes and cost are checked.
- Period plausibility: the bank latch is standard. 32 Mbit mask ROMs and their cost are verify items.

### 3.10 VDP video memory
- Stock: 64 KB of VRAM in external DRAM chips (verified: two 64K x 4 parts on the Genesis board). The VDP's address width caps VRAM at 64 KB for any VDP (address width: verify).
- Build B: VRAM stays at 64 KB. More VRAM would need a different VDP address width, which the design rule forbids. The extra main RAM (3.6) is available to the CPUs. It reaches VRAM by CPU copy or DMA, as on stock hardware.
- Period plausibility: not applicable. The limit is the chip's address width. Verify the VDP address width and the external VRAM against the VDP reference.

### 3.11 Sega CD and 32X RAM expansion
- Stock: Sega CD sub-CPU program RAM 512 KB, Word RAM 256 KB, PCM RAM 64 KB. Official totals are 6 Mbit for program and Word RAM and 512 Kbit for PCM (verified). One parts list gives a different program RAM chip count (see section 4). 32X SH-2-side RAM at 256 KB.
- Build B: Sega CD program RAM expanded to 4 MB, built from eight period 4 Mbit x8 SRAMs and mapped in the sub-CPU's own address space, which has room for it. The main CPU still sees only its bank-selected window into this RAM (verify the stock window). 32X SH-2-side RAM expanded to 2 MB, built from period DRAM or SDRAM (verify). Word RAM and PCM RAM keep their stock sizes.
- Period plausibility: only the RAM chips change. The sub-CPU and SH-2 limits stay. SDRAM existed by 1993 (verify).

### 3.12 RAM speed grades and PAL decoding
- Rule: each RAM's speed grade is chosen from the bus timing of the CPU that uses it. The fastest available part is not the default. A faster part gives no benefit to a CPU whose bus cycle is already longer than the part's access time.
- 68000 main RAM (3.6, 7.6 MHz): the bus cycle is about 0.5 µs, so a period 150 to 200 ns SRAM should run with no wait states. Stock cartridge ROM is mostly 200 ns parts, which matches this range (verified). The exact timing margin is a verify item.
- Sega CD sub-CPU RAM (3.11): the sub-CPU runs at 12.5 MHz (verified), so period SRAM at 150 ns or faster should run with no wait states.
- SH-2 RAM (3.11, 23 MHz): this is the case where faster RAM matters. Use the fastest period SDRAM or SRAM that meets the SH-2 bus timing. The 32X's SDRAM takes about 12 cycles per burst read and 2 cycles per write, and writes do not burst (per 32X hardware notes), so use burst reads for bulk data. Any wait states are logged as D-06.
- Cart SRAM (3.7): a period part at the 68000's timing is enough. Save data is not speed-critical.
- PAL and 74-series decoders: use PAL 22V10-class or faster parts for chip-select and bank decoding on the critical path. A slow decoder adds delay on every access, so decode speed matters more than RAM speed for the latched windows (3.1, 3.9).
- Period plausibility: period SRAM and SDRAM existed in these speed grades. Speed grade for each part is a verify item in section 4.

## 4. Period parts check

Every part used by Build B must appear in a list with its date and speed grade. The list is part of this spec. Items marked "verify" need a datasheet check before v1.0.

- 4 Mbit x8 SRAM (512 KB), period speed grade: verify. Used for 3.6 (eight parts), 3.7 (one part), and 3.11 (eight parts). Period existence is not yet checked against a datasheet.
- 32 Mbit mask ROM: period availability verified (a 40 Mbit Genesis cartridge, Super Street Fighter II, shipped in 1994). Cost: verify. Used for 3.9 (two parts).
- 32X SDRAM: the 32X's own 256 KB of SDRAM is verified. The 2 MB expansion for 3.11 is verify. Speed grade must meet the SH-2 burst timing (3.12).
- VDP VRAM: external DRAM verified (3.10). Size verified at 64 KB, held in two 64K x 4 DRAM chips on a 16-bit bus. The VDP address register is 14 bits, which covers 64 KB in word addresses. The VDP address width is verified.
- Sega CD RAM: totals verified (512 KB program, 256 KB Word RAM, 64 KB PCM). One parts list shows eight 64K x 4 program RAM chips (256 KB total), which conflicts with the 512 KB total. The official totals take precedence. Verify the chip count before v1.0. Checked 2026-12-06: Sega Retro and Retrosix give 512 KB program RAM built from one 256K x 16 part or four 256K x 4 parts. A retrotechcollection parts list gives eight 64K x 4 chips (256 KB), so that source conflicts. Still open: confirm the chip count from a board scan.
- Sega CD sub-CPU clock: 12.5 MHz verified.
- Sega CD official RAM totals (Sega Retro, pasted by the owner 2026-12-06): program RAM 512 KB, Word RAM 256 KB (VRAM 2 Mbit), PCM 64 KB, CD cache 16 KB, backup RAM 8 KB, boot ROM 128 KB, memory card 128 KB, system total 856 KB. This settles the program RAM size as 512 KB. The chip count is still open.
- Sega CD sub-CPU RAM: a Sega Retro bandwidth note lists the 512 KB program RAM as 16-bit FPM DRAM at 12.5 MHz. Decision 3.12 assumes fast SRAM, so this conflicts. Decision 11: fast SRAM on the sub-CPU bus. Speed grade still to be checked for the chosen part.
- Sega CD CD-ROM speed: the original drive is 1x (150 KB/s). An 8x drive (1,200 KB/s) appeared around 1996, after the 1994 part window. A double-speed (2x) drive dates from 1993. The decoder (Sanyo LC8951) speed limit has not been confirmed from a public datasheet. Decision 10: 4x (see section 6).
- Speed grades for every RAM and decoder part: verify (3.12).
- Cart SRAM window (128 KB at $3E0000): a mapping, not a chip. The 512 KB part is listed above (3.7).
- Bank latch: 74-series octal latch, standard.
- Decoder PALs (for example, 22V10-class): standard. Speed grade: verify.
- Dual-port SRAM for the mailbox: decided (decision 14), IDT7134 x2. Datasheets (IDT, 1996 and 1998 revisions) confirm 4K x 8 at 55 ns. Period availability in 1994 is not confirmed. The Sega CD gate array already uses dual-ported Word RAM, which shows the technique existed in 1992.
- SVP external bus timing: decided (decision 12). Confirm with test D-09.

## 5. Deviation log

Every change from stock is logged here with:
- the chip limit it keeps,
- the interconnect or memory element it changes,
- the period-plausibility note,
- the games or features it affects.

| ID | Change | Limit kept | Plausibility | Affects |
|---|---|---|---|---|
| D-01 | SVP command register moved from $A15000 | SVP clock and ISA | PAL decode | SVP + 32X ROMs |
| D-02 | Hardware bank latch above 4 MB (replaces software banking) | Mask ROM access time | 74-series latch | Large ROMs |
| D-03 | SH-2 access to cart SRAM | SRAM access time | PAL arbiter | Dropped for v1.0 |
| D-04 | Word RAM arbiter | 68000/SH-2 bus timing | PAL arbiter | CD + 32X games |
| D-05 | Mailbox and interrupt routing | Interrupt timing | Dual-port SRAM | Multi-CPU games |
| D-06 | Latch wait states at SH-2 speed (if needed) | SH-2 timing | Wait-state logic | SH-2 games using banked ROM |
| D-07 | Withdrawn: superseded by D-10 (main RAM is 4 MB, not 1 MB) | – | – | – |
| D-08 | 512 KB cart SRAM with banked 128 KB window | SRAM access time | Bank latch | Save and bulk-data games |
| D-09 | External RAM or ROM on SVP bus | SVP internal RAM | Decoder PAL | SVP games needing more data |
| D-10 | 4 MB main RAM at $400000–$7FFFFF (Vector map only) | 68000 bus timing | Eight 4 Mbit SRAM | Large-world games |
| D-11 | 8 MB ROM via bank latch | Mask ROM access time | Two 32 Mbit mask ROMs | Large ROM games |
| D-12 | Sega CD program RAM expanded to 4 MB, and 32X RAM to 2 MB | Sub-CPU and SH-2 limits | SRAM and DRAM/SDRAM | Large CD and 32X games |
| D-13 | SH-2 arbitrated access to main RAM via 68000 bus grant | 68000 bus timing outside grants | Arbiter PAL, bus request/grant | Shared-data and bulk-transfer games |

## 6. Decisions

1. **Bus timing:** stock bus timing everywhere. Any change to SH-2 timing is documented in the deviation log.
2. **SH-2 save access (D-03):** dropped for v1.0. The 68000 handles saves through the mailbox, which needs no SH-2 path to cart space. Revisit only if a game needs SH-2 save writes.
3. **Stock compatibility flag:** confirmed. The platform detects the ROM type from its header (MD, 32X, CD ISO, or SVP) and runs it on the stock map, with no 32X support for MD-only ROMs. Build B's custom map applies only to Vector-32-DSP ROMs.
4. **Name:** Vector-32-DSP. The spec is the Vector-32-DSP Architecture 1.0 specification, and the dev kit is the Vector SDK.
5. **Banking:** hardware bank latches are the default. Software banking is not used in Build B.
6. **Memory ceiling:** Build B uses the sizes in 3.6, 3.7, 3.9, and 3.11 as its memory target, to leave room for development. VRAM stays at 64 KB (3.10). Larger sizes need a period-part check first.
7. **License and distribution:** the emulator is free and not sold. PicoDrive's top-level COPYING forbids sale and commercial use. Several bundled cores carry their own non-commercial terms: Musashi (68000), CZ80 (Z80), the MAME-derived SH-2 core, and the Genesis Plus GX-derived CD code. DrZ80 is GPL v2 or later, and the SVP interpreter is BSD 3-clause. The SH-2 core is needed for 32X support, so the clash cannot be fixed by dropping it. Full table and options: docs/licensing.md. Decision (2026-12-06): the whole platform, including the emulator, the Vector SDK, and all support releases, is free and non-commercial. The non-commercial cores stay. Open item: DrZ80 is GPL, which conflicts with the non-commercial terms in a combined binary, so it must be replaced or the binary relicensed before publication. Selling licensed software that runs on the platform is a separate decision for later.

8. **Save window vs banked ROM (3.7, 3.9):** the top 128 KB of the 4 MB ROM window, $3E0000–$3FFFFF, is reserved for save RAM. ROM banks use $000000–$3DFFFF on every page. The save window keeps its stock address, so the header and Build A saves are unchanged. The save window has its own enable, with priority over the ROM latch, so a write there can never reach a ROM bank. Cost: about 256 KB of ROM capacity, leaving about 7.75 MB usable from 8 MB.
9. **SH-2 access to main RAM (3.6):** arbitrated access. The SH-2 gets read and write access to a defined block of main RAM, granted by the arbiter, which holds the 68000 on its bus request line only during the grant. Shared data uses the SH-2's cache-through address range to avoid stale copies. The mailbox (3.4) stays for commands and signals. The grant length is logged as D-13.

10. **Sega CD drive speed:** 4x. It existed in the period but was expensive, so it is a plausible choice for a 1994-era build. The decoder must support 4x. The LC8951 limit is still unverified, and the quad-speed LC89513K's date needs checking.
11. **Sega CD sub-CPU program RAM:** fast SRAM, not period DRAM. SRAM existed in the period but cost more, so it is a plausible choice. The 512 KB stock size is kept on the sub-CPU bus, and the larger Vector map (3.11) goes on top of it.

12. **SVP external bus timing:** the SVP's external RAM uses the SSP1601's own bus timing, with glue logic adding no extra wait states. The SVP runs at about 23 MHz, the value the MAME SVP driver uses, and external RAM uses SRAM fast enough for that clock. Source: the SVP documentation was reverse-engineered and only partly checked on hardware, so test D-09 must confirm this on the emulator.
13. **2 MB SDRAM expansion (32X):** one 16 Mbit SDRAM (2 MB x 8 layout to match the 32X bus width). The 16 Mbit SDRAM was first mass-produced in 1993, so the part is period-correct. Speed grade: at least 23 MHz, which covers the SH-2 clock. The 66 MHz grade shipped later, so it is not used.
14. **Mailbox dual-port:** IDT7134 (4K x 8, 55 ns), two in parallel for a 4K x 16 mailbox. 55 ns covers the 68000 bus at 7.67 MHz. Part availability was taken from the period parts list and not re-checked this session.
15. **32 Mbit ROM:** 32 Mbit mask ROM for the 8 MB ROM window (two parts, 3.9). A 40 Mbit cartridge shipped in 1994, so the size is period-correct. Cost is a production question and does not change the emulator design.

Naming notes:
- "DSP" is used because the platform's DSP is the SVP. The spec names the SVP explicitly wherever the chip is meant.
- The name avoids Sega marks (Genesis, Mega Drive, 32X, Sega, Virtua). "32" on its own is a number, but next to a Mega Drive compatibility claim it may read as a 32X product. Get a trademark review before publishing.
- Refer to Sega's systems and chips by name only in compatibility statements, not in the platform name.

## 7. Test plan (initial)

- Stock baseline: Build A ROMs run unchanged on the emulator with the stock map.
- D-01: a 32X + SVP test ROM runs with the moved register.
- D-02: a ROM over 4 MB reads correctly through the latch, with no extra instructions for the bank switch.
- D-04: a Word RAM handoff test passes under the arbiter.
- D-08: a save test reads and writes all four 128 KB pages of the banked SRAM.
- D-09: an SVP test reads and writes external RAM and leaves internal RAM unchanged.
- D-10: a 4 MB main RAM test passes across the full range in the Vector map.
- D-11: an 8 MB ROM test reads every 4 MB page through the latch.
- D-12: a Sega CD and 32X RAM test passes across the expanded ranges.
- D-13: the SH-2 reads and writes a shared main RAM block through the grant, and 68000 timing is unchanged outside grants.
- Save window: ROM bank reads stop at $3DFFFF, and save reads and writes at $3E0000 are unaffected by bank selection.

## 8. Next steps

1. Run the test plan (section 7) on the emulator build.
2. Confirm the Sega CD program RAM chip count from a board scan.
3. Do the trademark review of "Vector-32-DSP" before publication.
4. Confirm the publication scope in section 9.

## 9. Publication scope (to confirm)

- Publish: the Vector-32-DSP Architecture 1.0 spec, the emulator platform definition, and the Vector SDK.
- Do not include Sega's ROMs, BIOS files, or other copyrighted material. Stock compatibility runs user-supplied ROMs and BIOS only.
- Describe the platform as emulated. Publishing "hardware" and "firmware" means the spec and firmware for the emulated machine, not a board anyone can build, unless that changes later.

## 10. Post-freeze notes (2026-12-06)

These notes record evidence and confirmations after the v1.0 freeze. They do not change any decision above. Changes to decisions go in a new version.

- **Name:** the trademark check is done, and the name is Vector-32-DSP. The check found many unrelated "Vector" marks, mostly dead or cancelled. The owner has decided to use the full name for the platform and the SDK. The spelling with hyphens matches the repo and this spec. The owner may prefer "Vector 32 DSP" with spaces, which is a naming decision for later.
- **Stock Sega CD board (Model 2 scan, 2026-12-06):** the board supports these period parts for the open items:
  - Program RAM: one Panasonic 256K x 16 DRAM (fast page mode). This settles the program RAM chip count as one part, 512 KB. Stock sub-CPU RAM is DRAM, so decision 11 (SRAM) is a deliberate Build B choice, not a copy of the stock design.
  - Word RAM: two Toshiba TC511664 parts, 256 KB total, which matches the 256 KB Word RAM total.
  - PCM sample RAM: two Sharp LH5P832 parts, 32K x 8 pseudo-static RAM, 64 KB total, which matches the 64 KB PCM total.
  - Backup RAM: one MB8464A part, 8K x 8, which matches the 8 KB backup total.
  - CD-ROM decoder: Sanyo LC89515. Its datasheet describes it as an improved LC8951 with error correction for high speed. Its speed grade for 4x is not confirmed from the datasheet excerpt, so decision 10 still needs that check.
  - Sub-CPU: MC68HC000 marked "12," consistent with the 12.5 MHz clock in section 3.11.
- **Mailbox dual-port (decision 14):** the IDT7134 datasheets confirm 4K x 8 at 55 ns. Period availability in 1994 is still unconfirmed.
- **Licensing:** libpicofe is tri-licensed under GPL 2 or later, LGPL 2.1 or later, and the MAME License. The project uses the MAME License option, which matches the platform's terms. See docs/licensing.md.

- **Naming (owner decision, 2026-12-06):** the repository and this spec use "Vector-32-DSP" with hyphens. The name of the emulator and the console has no hyphens: "Vector 32 DSP". The SDK is the "Vector SDK".
- **Decision 10 detail (4x decoder, updated 2026-12-06):** the owner chose the Sanyo LC89512W, a quad-speed CD-ROM error correction LSI with a built-in SCSI interface. This is later than the 1994 window. The Build B era now runs to a late Genesis build, and this is recorded as a deliberate deviation. The LC89512W datasheet gives operating frequencies of 16.9344 MHz (up to double speed) and 33.8688 MHz (quad speed), and says <cite-free>SRAM (70 ns) must be used</cite-free> at quad speed. Build B uses a 33.8688 MHz decoder clock and 70 ns SRAM for the decoder buffer.
- **Open risk (LC89512W):** the excerpts describe a SCSI host interface and do not show that its CPU register interface matches the LC8951 that the Sega CD software expects. The owner's custom boot ROM (decision in the Orion MD BIOS plan) controls that software, so this is a board-design question. The fallback is the LC89513K, which is documented as using the same CPU interface as the LC8951 and supports quad speed at 33.8688 MHz. Confirm the host interface before v1.0 is final.
- LC89515 (board scan): its excerpts list host transfers of up to 2.3 MB/s and do not state its disc speed, so it is not the chosen part for 4x.
