# MIDI box v3: two-board design brief

Input for the detailed design session. It records what András has decided,
what the next session has to work out, and what the single-board attempt
taught us. Board coordinates are in mm from the board outline's top-left
corner unless stated otherwise.

## 1. Decisions already made (do not re-decide)

| Decision | Detail |
|---|---|
| Two stacked boards | Connected by a pin header and standoffs. No enclosure: the stack is the product. |
| Top board: all SMD, assembled by JLCPCB | Economic PCBA, Basic parts preferred (each Extended part costs about $3 per order). |
| Bottom board: all through-hole, hand-soldered by András | No SMD parts on it at all. |
| One schematic for both boards | The netlist stays the single source of truth. Setup: see section 1a. |
| 2 layers on both boards | 4 layers was rejected as excessive for this circuit. |
| Pin reassignment is allowed | RP2040 GPIO choice for the UARTs and LED, and 74HCT14 gate assignment, may change to suit the layout. The firmware follows via the `hw-v3` cargo feature. |
| Board dimensions may change | The single-board outline (90 × 39 mm) is not a constraint any more. |
| Jacks stay on one edge | Jacks on two edges was rejected (awkward shape). |
| Circuit unchanged in function | 2 × MIDI in (TRS-A, opto-isolated), 5 × MIDI out (TRS-A, 74HCT14 5 V drivers), bare RP2040, W25Q16 flash, 12 MHz crystal, USB-C power and data, BOOTSEL and RESET buttons, SWD header, status LED. |

## 1a. Project structure: one schematic, both boards in one board file

KiCad 10 supports one board file per project, and design variants share
that one layout, so the split is done like this (chosen by András on
2026-11-07 over the Kicad-Multi-PCB plugin, whose hardlinked schematic git
does not preserve):

- One project: `midibox-v3.kicad_sch` and `midibox-v3.kicad_pcb`.
- The board file holds both boards side by side, each with its own closed
  Edge.Cuts outline. Every footprint sits inside its own board's outline.
- Signals between the boards stay single nets in the schematic (+5V, +3V3,
  GND, UART0_TX, UART0_RX, UART1_RX), connected through the top board's
  header and the bottom board's socket. In the board file each of these
  nets is split into two islands with no copper between them, so DRC
  reports one "unconnected items" violation per net. Those violations, and
  only those, are excluded; every other DRC item must be 0.
- Konnect and `kicad-cli` work on the combined file as before
  (schematic-to-board update, DRC with `--schematic-parity`).
- Before fabrication the combined file is split into `top.kicad_pcb` and
  `bottom.kicad_pcb` (KiKit 1.8+ `kikit separate`, installed into KiCad's
  bundled Python, or by copying the file and deleting the other board's
  parts). These are generated copies, never edited by hand.

## 1b. Frame, pin and part decisions (approved by András, 2026-11-07)

Coordinates in mm from the board's top-left corner; the jack edge is the
top edge (y = 0), the back edge is y = 50.

| Item | Decision |
|---|---|
| Board outlines | Both boards 90 × 50 mm, same outline, stacked |
| Standoffs | M3 holes at (3.5, 3.5), (86.5, 3.5), (3.5, 46.5), (86.5, 46.5); M3 × 11 mm hex standoffs |
| Stack height | 11 mm between the boards: 8.5 mm female socket + 2.5 mm male header plastic (typical heights, check the bought parts) |
| Jack row | Front edge, 10.76 mm pitch, J1 centre x = 12.72, order J1 J2 J5 J6 J7 J8 J9. PJ-3136-B body is 5.0 mm high (XKB drawing X-PJ-3136-B rev A1) |
| Opto | H11L1M in DIP-6 (U1, U2), supplied from +3V3 |
| Interconnect | 2 × 4, 2.54 mm: J10 socket on the bottom board, J11 header on the top board, centred at about (36, 40) |
| 74HCT14 (U3) | DIP-14 at rotation 0 behind J6/J7. Gate 1 buffers UART0_TX onto MIDI_TX. Drivers in left-to-right order: J5 ← pin 12, J6 ← pin 4, J7 ← pin 10, J8 ← pin 6, J9 ← pin 8 |
| USB-C | Back edge of the top board |
| U5 rotation | 180°: USB and QSPI side faces the back edge, GPIO0–11 side faces the header (+x) |
| RP2040 GPIOs | UART0 TX GPIO0 (pin 2), UART0 RX GPIO1 (pin 3), UART1 RX GPIO5 (pin 7), LED GPIO25 (pin 37) |

Header pin map (J10 and J11 identical; odd pins in the column nearer U5 on
the top board, rows numbered from the jack edge):

| Pin | Net | Pin | Net |
|---|---|---|---|
| 1 | UART1_RX | 2 | GND |
| 3 | UART0_RX | 4 | GND |
| 5 | UART0_TX | 6 | +3V3 |
| 7 | GND | 8 | +5V |

Reasoning: at U5 rotation 180° the GPIO side reads, from the jack edge
backwards, GPIO5 (pin 7), GPIO1 (pin 3), GPIO0 (pin 2), which is the order of
header pins 1, 3, 5, so the three UART lines reach the header without
crossing on the top board. Power (pins 6, 8) sits at the back end, where
USB-C and the LDO are. On the bottom board, through-hole pads let +3V3 and
UART0_TX change layer to reach the optos and U3. On the top board the male
header is mounted from below, so its footprint is mirrored: check at layout
that pad n of J11 lies exactly above pad n of J10.

## 2. Split between the boards

References are from the current schematic (`hardware-v3/midibox-v3.kicad_sch`).

### Top board (SMD, JLCPCB)

| Function | Parts |
|---|---|
| MCU core | U5 RP2040 (QFN-56), C7–C17 decoupling, Y1 12 MHz (ABM8-272-T3), C19/C20 15 pF, R9 1k (XOUT series) |
| Flash | U6 W25Q16JVSSIQ, C18, R11 10k (QSPI_SS pull-up) |
| USB and power | J3 USB-C (TYPE-C-31-M-12), R5/R6 5.1k (CC), R7/R8 22R (D-/D+), U4 XC6206P332MR, C3–C6 |
| User interface | SW1 BOOTSEL + R12 1k, SW2 RESET + R10 10k, D3 LED + R13 1k |
| Debug | J4 SWD 1×3 2.54 mm header (not fitted by default; through-hole, soldered by hand when needed) |
| Interconnect | Male pin header down to the bottom board (through-hole; András solders it) |

### Bottom board (through-hole, hand-soldered)

| Function | Parts (current SMD part -> through-hole equivalent) |
|---|---|
| Jacks | J1, J2 (in), J5–J9 (out): PJ-3136-B, already through-hole |
| Input stage ×2 | U1/U2 opto (SMDIP-6 -> H11L1M DIP-6), D1/D2 1N4148W -> 1N4148 (DO-35), R1/R2 220R, R3/R4 1k pull-up, C1/C2 100 nF |
| Output stage | U3 74HCT14 (SOIC-14 -> DIP-14, socket optional), C21 100 nF, R14–R18 220R (to tip), R19–R23 220R (+5V to ring) |
| Interconnect | Female socket for the top board's header |
| Mechanics | Standoff holes (the current board uses M3 at 3.5 mm from both edges) |

Resistors: axial, 0.25 W. Ceramic caps: 2.54 or 5.08 mm lead pitch. Pick
lead pitches that fit a standard 0.1 inch grid, for easy hand soldering.

### Signals between the boards

| Signal | Direction | Notes |
|---|---|---|
| +5V | top -> bottom | USB VBUS. Feeds U3 and R19–R23. Highest current on the header (~100 mA peak, estimated). |
| +3V3 | top -> bottom | Opto supply and R3/R4 pull-ups. |
| GND | — | At least 2 pins, one at each end of the header. |
| UART0_TX (MIDI out) | top -> bottom | Into U3 input 1. |
| UART0_RX (MIDI in 2, J2) | bottom -> top | Opto U2 output. |
| UART1_RX (MIDI in 1, J1) | bottom -> top | Opto U1 output. |

That is 7 pins; an 8-pin header (1×8 or 2×4, 2.54 mm) leaves one spare,
preferably a third GND. All signals are slow (31.25 kbaud).

## 3. Placement design procedure

Do these in order. Each step limits the next; skipping ahead is what made
the single board fail.

1. **Mechanical frame.** Board outlines, jack row position, standoff
   holes, stack height, where USB-C, the buttons, the SWD header and the
   LED must be reachable. Write down which edges are fixed.
2. **Block floorplan.** Draw rectangles for the blocks (bottom: input
   stage ×2, output stage, jacks, socket; top: MCU core, flash, USB and
   power, buttons, header). Arrange them along the signal flow. Count the
   connections between blocks and which edge each leaves from.
3. **Pin order.** For every group of signals between two parts, compare the
   order of the pins on the source edge with the order of their
   destinations. A reversed order forces crossings. Fix it now, for free,
   instead of later with vias.
4. **Schematic serves the layout.** Choose RP2040 GPIOs (section 5) and
   74HCT14 gates so that each group's pin order matches its destinations.
   Then choose U5's rotation: the side facing a destination carries that
   destination's pins.
5. **MCU core as one fixed unit.** Plan every pin's escape first (where its
   trace leaves the pin row and in which direction), then fit the
   decoupling caps around those paths. Copy the pattern of a proven layout
   (Raspberry Pi's minimal RP2040 design). Place the finished core as a
   block.
6. **Reserve routing channels, then place passives.** Mark corridors (SWD,
   the MIDI output bus, +5V, QSPI, crystal) and keep passives out of them.
7. **Check with numbers at every step.** Blocked pin escapes, crossings,
   channel widths, cap distances. Never judge routability from a render.

## 4. Lessons from the single-board attempt (apply to the top board)

These were found the hard way. Each is a check, not a suggestion.

- **Decoupling caps closer than ~0.5 mm to the pins block about 3 pin
  exits each** (0402 pad 0.62 mm + 0.2 mm clearance each side, at 0.4 mm
  pitch). Place caps 1.2–1.5 mm out so traces pass between the pins and
  the caps and vias fit. Target pad edge to pin ≤ 1.5 mm, 2.0 mm accepted
  where needed for a trace exit.
- **Every cap's power pad needs an onward exit** to the rest of its rail.
  Twice a cap was boxed in by its neighbours and the pin row.
- **+1V1 (pins 45 -> 23, 50) cannot connect on F.Cu**: pin 45 and pin 50 sit
  on either side of the USB pins 46/47, and pin 23 is on the opposite side
  of the chip. It needs vias and a short B.Cu link under U5 (allowed). Plan
  the via sites (0.6 mm via, 0.2 mm clearance) at the cap-placement stage.
- **Pins 48/49 (+3V3) and 50 (+1V1) sit between the USB pair and the QSPI
  lines.** With QSPI leaving in a staircase, the strip under them is only
  1.0 mm wide. On the single board this forced C16 out to 2.24 mm and a
  0.15 mm neck on pin 50's trace. Choose U5's rotation and the QSPI
  direction so this strip is not boxed in.
- **USB pair:** needs a straight channel ≥ 1.0 mm wide (0.2 traces,
  0.2 gap, 0.2 clearance) from pins 46/47 for at least 2 mm. R7/R8 in line,
  each with its U5-side pad facing U5. J3's front face 0.5 mm in from the
  board edge. The USB-C footprint's DP/DM pads alternate (DM-DP-DM-DP), so
  one short B.Cu hop is unavoidable for the second pad pair.
- **Crystal:** XIN is pin 20, XOUT pin 21. They leave the pin row next to
  each other; place Y1 so XIN goes to Y1.1 and XOUT (through R9) to Y1.3
  without crossing or looping around Y1. R9's U5-side pad (R9.2) faces U5,
  C19 next to Y1.1, C20 next to Y1.3. Nothing but GND under Y1/C19/C20/R9
  on B.Cu. Keep XIN/XOUT under ~10 mm.
- **QSPI:** U5 pins 51 SD3, 52 SCLK, 53 SD0, 54 SD2, 55 SD1, 56 SS, in that
  order along one edge. W25Q16 pins: 1 SS, 2 SD1, 3 SD2, 4 GND, 5 SD0,
  6 SCLK, 7 SD3, 8 VCC. Six 0.4 mm-pitch traces cannot leave at 45° in
  parallel (too close); they leave straight and turn in a staircase. R11
  and R12 must hang off QSPI_SS without SS crossing the other QSPI lines
  (R12 was oriented the wrong way twice).
- **SWD/RUN:** pins 24 SWCLK, 25 SWDIO, 26 RUN leave in that order; it decides
  where J4 and SW2 can go without crossings.
- **74HCT14:** outputs 4, 6, 8, 10, 12 are split across both pin rows and
  inputs interleave with them. The output order must match the jack order,
  or the tracks cross. Use gate reassignment (any gate can drive any jack;
  all inputs except the TX buffer's are tied to MIDI_TX). This now applies
  to the bottom board.
- **No copper of any net except GND between U5's pin ring and its exposed
  pad on F.Cu.** B.Cu stays as solid a GND plane as possible.
- **Power before signals was a mistake.** Plan signal channels first, route
  power after.
- **Freerouting gave an unusable result** (62 vias, +5V splitting the B.Cu
  plane). Hand-route the U5 core and the critical nets; an autorouter only
  for what is left, if at all.

Track widths (2 layers, 1 oz copper; current is not the limit here):
+5V trunk 0.4–0.5 mm, +3V3 trunk 0.4 mm narrowing to 0.2 mm for the last
0.5–1 mm into U5, +1V1 0.3 mm where it fits, signals 0.2–0.25 mm, GND as
pours with a via next to every cap's GND pad. JLCPCB limits are in
`hardware-v3/midibox-v3.kicad_dru` (track 0.127 mm, track-to-pad 0.2 mm).

## 5. RP2040 pin assignment (top board)

Fixed by the chip: USB 46/47, QSPI 51–56, XIN/XOUT 20/21, SWD 24/25, RUN 26,
TESTEN 19 (GND), power pins. Free: which GPIOs carry the two UART RX lines,
the UART TX line and the LED.

Chosen (section 1b) and in the firmware under `hw-v3`: UART0 TX GPIO0,
UART0 RX GPIO1, UART1 RX GPIO5. The LED is on GPIO25.

UART functions per GPIO (QFN-56 pin number in brackets). The RP2040 picks the
function per pin, so TX and RX need not be a pair. Check this table against
the RP2040 datasheet GPIO function table before relying on it.

| Function | GPIO (QFN pin) |
|---|---|
| UART0 TX | 0 (2), 12 (15), 16 (27), 28 (40) |
| UART0 RX | 1 (3), 13 (16), 17 (28), 29 (41) |
| UART1 TX (unused) | 4 (6), 8 (11), 20 (31), 24 (36) |
| UART1 RX | 5 (7), 9 (12), 21 (32), 25 (37) |
| LED | any free GPIO |

QFN-56 sides at footprint rotation 0 (KiCad): pins 1–14 left, 15–28 bottom,
29–42 right, 43–56 top. GPIO0–11 (pins 2–9, 11–14) were entirely unused on
the single board. They are a good candidate for the UART lines once the
header's position is known: pick the side of U5 that faces the header.

## 6. Open questions for the detailed design session

| # | Question | Notes |
|---|---|---|
| 1 | How to do one schematic for two boards in KiCad 10 | Answered: section 1a. |
| 2 | Opto part | Answered: H11L1M in DIP-6 (section 1b). |
| 3 | Stack height | Answered: 11 mm (section 1b). |
| 4 | Top board size | Answered: full size, 90 × 50 mm on the 4 shared corner standoffs. |
| 5 | Access | USB-C on the back edge (answered). Still open: buttons on the top face, SWD header on an edge, LED visible from above; settled at top-board placement. |
| 6 | Header position and pin order | Answered: section 1b. |
| 7 | Jack row | Answered: 10.76 mm pitch kept (section 1b). |
| 8 | Carried-over electrical items | XC6206 has a 6.0 V absolute maximum input on USB 5 V (thin margin; a newer datasheet revision reportedly says 7 V, not verified). No ESD protection on USB or the jacks, no fuse on VBUS. |

## 7. Tools and rules

- Every change to `.kicad_sch`, `.kicad_pcb` or `.kicad_mod` goes through the
  Konnect MCP; never edit those files as text. Load the `konnect` skill first.
- Konnect PCB tools need pcbnew open on the exact board file. One Konnect
  call at a time, never in parallel. If KiCad answers AS_BUSY, stop and ask
  András.
- Known Konnect limits: cannot delete vias, cannot move U1/U2 (ReferencePoint
  item), cannot edit reference text, cannot swap footprint library IDs
  (`update_pcb_from_schematic` reports a conflict; András runs F8 in the
  GUI), `add_design_rule` does not write `.kicad_dru`. Its Specctra export
  refuses boards with roundrect pads.
- Read-only checks with kicad-cli (`/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli`):
  `pcb export pos`, `pcb drc --schematic-parity --format json --severity-all`,
  `sch export netlist --format kicadsexpr`, `pcb export svg` plus
  `qlmanage -t` for renders.
- Pin-escape checking: the single-board review used small Python scripts
  that parse the saved board, compute absolute pad positions and test, for
  every U5 pin, whether a 0.2 mm trace can leave straight or at 45° with
  0.2 mm clearance, plus cap gaps, channel widths and via sites. Rebuild
  or reuse that check for the top board at steps 5–7.

## 8. What happens to the existing work

- `hardware-v3/midibox-v3.kicad_sch` (ERC clean at eac5750) is the starting
  point for the shared schematic. Its circuit stays; footprints of the
  bottom-board parts change to through-hole, the interconnect header is
  added, and pins may be reassigned (section 5).
- `hardware-v3/midibox-v3.kicad_pcb`: the single-board placement (including
  the respaced U5 decoupling ring and the routing plan logged on kata vss0)
  is reference material for the top board's MCU core, not a layout to keep.
- `hardware/` (rev 2.1, Pico based) stays untouched.
- Firmware: the `hw-v3` cargo feature takes the new pin map.

## 9. Suggested order for the next session

1. Answer open question 1 (one schematic, two boards in KiCad 10) and set up
   the project structure.
2. Bottom board: mechanical frame (step 1), then floorplan and gate
   assignment (steps 2–4).
3. Fix the header position and pin order, then the RP2040 GPIO assignment
   and U5's rotation (steps 3–4 for the top board). Update the schematic and
   the firmware pin map.
4. Top board: MCU core as a unit (step 5), channels and passives (step 6),
   numeric checks (step 7). Review with András before routing.
5. Route both boards, DRC to 0, then the fabrication package.
