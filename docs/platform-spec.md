# Vector-32-DSP Platform Spec v0.1 (DRAFT, not committed)

Status: draft for review. Emulation only. Not frozen.

## 0. Scope and rules

- The platform is an emulated machine. Output is ROM and CD images for our emulator. No physical board is planned.
- Build A (stock-compatible): the MD + Sega CD + 32X build from design.md. Runs on standard emulators.
- Build B (this spec): the platform build with the SVP added and a redesigned interconnect. Runs only on our emulator.
- Design rule: every chip keeps its own rated limits. Only the interconnect between chips may change.
- Period rule: every part, and every interconnect element, must be something a team could have bought, sourced, and wired in about 1994. Examples: 74-series logic, PAL/GAL decoders, SRAM and mask ROM at period speeds, and the chips named below. Not allowed: FPGAs, modern MCUs, DRAM or SRAM faster than period parts, or any chip that did not exist then.

## 1. Fixed chip limits (kept in both builds)

| Part | Role | Limits kept |
|---|---|---|
| Motorola 68000 | Main CPU | 7.6 MHz (NTSC), stock instruction timing |
| Zilog Z80 | Sound CPU | 3.58 MHz |
| Sega VDP (Genesis) | Video | 64 KB VRAM, 4 palette lines of 16 colors, stock sprite limits (verify per line) |
| Sega Sub-CPU (Sega CD) | CD control | Stock clock and register set |
| SH-2 x2 (32X) | 32-bit CPUs | 23.01136 MHz, internal cache and timing |
| SVP (SSP1601 core) | DSP | Stock clock, instruction set, and internal RAM size |
| Cart SRAM | Save | Up to 128 KB (period parts available, see section 4) |

Every change in section 3 must leave these numbers alone.

## 2. Cartridge connector

The Genesis cartridge connector has a fixed pin count. Build B keeps the same connector and counts every new signal against that budget. If a change needs a pin the connector doesn't have, it is out unless it uses a period-plausible route, such as bank latching on existing address lines (see 3.1).

## 3. Interconnect redesign (Build B only)

Each change lists the reason and why a 1994 team could have built it.

### 3.1 Address decoding and bank latch
- Stock: fixed decode, SVP and 32X share $A15000.
- Build B: a PAL decoder moves the SVP command register to a free window. A 74-series latch on existing address lines selects ROM banks above 4 MB.
- Period plausibility: PALs and 74-series latches were standard in cartridge and arcade boards of the time.

### 3.2 Save RAM path
- Stock: 68000 only, using the 32X RV-bit protocol.
- Build B: the SH-2 can reach cart SRAM through a direct, arbitrated path. A PAL controls access and locks out the 68000 during the access.
- Period plausibility: shared-RAM arbitration on dual-CPU boards was common. Dropped for v1.0 (see section 6); the 68000 handles saves through the mailbox.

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
- Build B: the SVP and 32X share a mailbox through the arbiter in 3.4. The SVP's own bus is not changed.
- Period plausibility: same as 3.4.

## 4. Period parts check

Every part used by Build B must appear in a list with its date and speed grade. The list is part of this spec. Items marked "verify" need a datasheet check before v1.0.

- SRAM 128 KB (1 Mbit x8, period speed): verify.
- Bank latch and decoder PALs: standard.
- Dual-port or shared SRAM for the mailbox: verify.

## 5. Deviation log

Every change from stock is logged here with:
- the chip limit it keeps,
- the interconnect element it changes,
- the period-plausibility note,
- the games or features it affects.

| ID | Change | Limit kept | Plausibility | Affects |
|---|---|---|---|---|
| D-01 | SVP command register moved from $A15000 | SVP clock and ISA | PAL decode | SVP + 32X ROMs |
| D-02 | Bank latch above 4 MB | Mask ROM access time | 74-series latch | Large ROMs |
| D-03 | SH-2 access to cart SRAM | SRAM access time | PAL arbiter | Dropped for v1.0 |
| D-04 | Word RAM arbiter | 68000/SH-2 bus timing | PAL arbiter | CD + 32X games |
| D-05 | Mailbox and interrupt routing | Interrupt timing | Dual-port SRAM | Multi-CPU games |

## 6. Decisions (resolved)

1. **Bus timing:** stock bus timing everywhere. Any change to SH-2 timing is documented in the deviation log.
2. **SH-2 save access (D-03):** dropped for v1.0. The 68000 handles saves through the mailbox, which needs no SH-2 path to cart space. Revisit only if a game needs SH-2 save writes.
3. **Stock compatibility flag:** confirmed. The platform detects the ROM type from its header (MD, 32X, CD ISO, or SVP) and runs it on the stock map, with no 32X support for MD-only ROMs. Build B's custom map applies only to VECTOR-32X ROMs.
4. **Name:** Vector-32-DSP. The spec is the Vector-32-DSP Architecture 1.0 specification, and the dev kit is the Vector SDK.

Naming notes:
- "DSP" is used because the platform's DSP is the SVP. The spec names the SVP explicitly wherever the chip is meant.
- The name avoids Sega marks (Genesis, Mega Drive, 32X, Sega, Virtua). "32" on its own is a number, but next to a Mega Drive compatibility claim it may read as a 32X product. Get a trademark review before publishing.
- Refer to Sega's systems and chips by name only in compatibility statements, not in the platform name.

## 7. Test plan (initial)

- Stock baseline: Build A ROMs run unchanged on the emulator with the stock map.
- D-01: a 32X + SVP test ROM runs with the moved register.
- D-02: a ROM over 4 MB reads correctly through the latch.
- D-04: a Word RAM handoff test passes under the arbiter.

## 8. Next steps

1. Verify the "verify" items in section 4 against datasheets.
2. Confirm the publication scope in section 9.
3. Freeze v1.0, then start the emulator fork.

## 9. Publication scope (to confirm)

- Publish: the Vector-32-DSP Architecture 1.0 spec, the emulator platform definition, and the Vector SDK.
- Do not include Sega's ROMs, BIOS files, or other copyrighted material. Stock compatibility runs user-supplied ROMs and BIOS only.
- Describe the platform as emulated. Publishing "hardware" and "firmware" means the spec and firmware for the emulated machine, not a board anyone can build, unless that changes later.
