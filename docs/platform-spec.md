# Vector-32-DSP Platform Spec v0.2 (DRAFT, not frozen)

Status: draft for review. Emulation only. Designed as if the hardware could be built from period parts. Not frozen until the "verify" items in section 4 are checked.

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

Build B adds external memory (section 3.6 to 3.8). It does not change any chip's internal RAM.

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
- Build B: unchanged. The SH-2 does not reach cart SRAM directly (see section 6).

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

### 3.6 Expanded work RAM
- Stock: the 68000 and SH-2 use the console's and 32X's own RAM, which is small by modern standards.
- Build B: a shared external work RAM of 1 MB, built from two period 4 Mbit x8 SRAMs, is mapped to both CPU sides through the arbiter. The chips are not replaced or sped up; only the amount of external RAM grows.
- Period plausibility: 4 Mbit SRAM existed by the mid-1990s. Cost is a design concern, not a period-availability one. Speed grade: verify.

### 3.7 Expanded cartridge SRAM with a banked window
- Stock: 128 KB of save RAM at $3E0000–$3FFFFF, accessed from the 68000 only.
- Build B: 512 KB of cart SRAM, built from one period 4 Mbit x8 SRAM. The 68000 still sees the same 128 KB window at $3E0000–$3FFFFF. A bank latch (3.1) selects which 128 KB page is in the window. Games that save or load data use the same addresses as Build A.
- Period plausibility: bank-selected SRAM windows were a common cartridge technique.

### 3.8 SVP external memory path
- Stock: the SVP uses its external bus for cart memory. Its internal RAM is fixed.
- Build B: external RAM or banked ROM can be attached to the SVP's external bus through a decoder PAL. The SVP's internal RAM is unchanged.
- Period plausibility: adding external memory to a bus-attached DSP was a standard board-level technique. The exact SVP external-bus timing: verify against a datasheet.

## 4. Period parts check

Every part used by Build B must appear in a list with its date and speed grade. The list is part of this spec. Items marked "verify" need a datasheet check before v1.0.

- 4 Mbit x8 SRAM (512 KB), period speed grade: verify. Used for 3.6 (two parts) and 3.7 (one part).
- 128 KB SRAM for the stock cart window: verify.
- Bank latch: 74-series octal latch, standard.
- Decoder PALs (for example, 22V10-class): standard. Speed grade: verify.
- Dual-port or shared SRAM for the mailbox: verify.
- SVP external bus timing: verify.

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
| D-07 | 1 MB shared external work RAM | Chip speed unchanged | Two 4 Mbit SRAM | Large-world games |
| D-08 | 512 KB cart SRAM with banked 128 KB window | SRAM access time | Bank latch | Save and bulk-data games |
| D-09 | External RAM or ROM on SVP bus | SVP internal RAM | Decoder PAL | SVP games needing more data |

## 6. Decisions

1. **Bus timing:** stock bus timing everywhere. Any change to SH-2 timing is documented in the deviation log.
2. **SH-2 save access (D-03):** dropped for v1.0. The 68000 handles saves through the mailbox, which needs no SH-2 path to cart space. Revisit only if a game needs SH-2 save writes.
3. **Stock compatibility flag:** confirmed. The platform detects the ROM type from its header (MD, 32X, CD ISO, or SVP) and runs it on the stock map, with no 32X support for MD-only ROMs. Build B's custom map applies only to Vector-32-DSP ROMs.
4. **Name:** Vector-32-DSP. The spec is the Vector-32-DSP Architecture 1.0 specification, and the dev kit is the Vector SDK.
5. **Banking:** hardware bank latches are the default. Software banking is not used in Build B.
6. **Memory ceiling:** Build B uses the sizes in 3.6 and 3.7 as its memory target, to leave room for development. Larger sizes need a period-part check first.
7. **License and distribution:** the emulator is free and not sold. The base is PicoDrive under its non-commercial license, so the upstream LICENSE must be read before forking. Selling licensed software that runs on the platform is a separate decision for later.

Naming notes:
- "DSP" is used because the platform's DSP is the SVP. The spec names the SVP explicitly wherever the chip is meant.
- The name avoids Sega marks (Genesis, Mega Drive, 32X, Sega, Virtua). "32" on its own is a number, but next to a Mega Drive compatibility claim it may read as a 32X product. Get a trademark review before publishing.
- Refer to Sega's systems and chips by name only in compatibility statements, not in the platform name.

## 7. Test plan (initial)

- Stock baseline: Build A ROMs run unchanged on the emulator with the stock map.
- D-01: a 32X + SVP test ROM runs with the moved register.
- D-02: a ROM over 4 MB reads correctly through the latch, with no extra instructions for the bank switch.
- D-04: a Word RAM handoff test passes under the arbiter.
- D-07: a 1 MB work RAM test passes across both CPU sides.
- D-08: a save test reads and writes all four 128 KB pages of the banked SRAM.
- D-09: an SVP test reads and writes external RAM and leaves internal RAM unchanged.

## 8. Next steps

1. Verify the "verify" items in section 4 against datasheets.
2. Read the PicoDrive LICENSE and confirm the fork terms.
3. Confirm the publication scope in section 9.
4. Freeze v1.0, then start the emulator fork.

## 9. Publication scope (to confirm)

- Publish: the Vector-32-DSP Architecture 1.0 spec, the emulator platform definition, and the Vector SDK.
- Do not include Sega's ROMs, BIOS files, or other copyrighted material. Stock compatibility runs user-supplied ROMs and BIOS only.
- Describe the platform as emulated. Publishing "hardware" and "firmware" means the spec and firmware for the emulated machine, not a board anyone can build, unless that changes later.
