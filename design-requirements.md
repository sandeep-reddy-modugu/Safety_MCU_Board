# Safety_MCU_Board design requirements

Status: agreed 2026-12-23. Lines marked assumed are still open to change.

Each line is marked **given** (from the user or their files) or **assumed** (a default, open to change). Details are in [docs/design-spec.md](docs/design-spec.md).

## 1. Function and electrical
- Safety MCU that checks a Linux host's requests and alone controls two 24 V outputs: **given**
- Input 24 V DC through a 2-pin pluggable terminal: **given**. Working range 20 to 28 V: **assumed**
- Motor current through output channel B: up to 1 A: **given**
- Supplies: 5 V (buck) and 3.3 V (LDO): **given**
- STM32G474RET6, SPI slave to a Raspberry Pi on a 2x5 header, CAN, I2C distance sensor port, SWD, UART: **given**
- No isolator between the Pi and the board: **given**

## 2. Size and outline
- 100 x 80 mm with 1 mm corner radius: **given** (block plan approved 2026-12-23). No enclosure to fit: **assumed**

## 3. Layers and layout
- 4 layers: signals, solid GND, power, signals: **given**. 1 oz copper: **assumed**
- Parts on the top side only: **assumed**
- 24 V input and buck along one edge, MCU in the middle, SPI connector near the MCU, outputs on the edge opposite the SPI connector: **given**

## 4. Temperature
- Indoor, 0 to 40 °C around the board: **assumed**

## 5. Cost, quantity, fab and assembly
- A few prototypes at PCBWay standard price, hand-soldered: **given** (PCBWay suggested by Claude, accepted by the user)
- Parts at 0603 or larger, no pads hidden under packages where avoidable: **assumed**

## 6. Mechanics
- Four M3 mounting holes at the corners, not plated and not connected: **given** (block plan). 1.6 mm board: **assumed**

## 7. Environment and standards
- Normal indoor use. A demonstrator, not a certified product: **given**

## 8. User notes and files
- "Whatever you're writing, please write within this repository."
- "It should be a production grade repository."
- Files: `docs/design-spec.md`, `docs/block-diagram.svg`, README text

## 9. Design decisions
- Surge clamp SMBJ28A (45.4 V at 13.3 A): below the 48 V absolute maximum of the TPS1H100 and the 60/65 V limits of Q1 and U1.
- 28 V standoff means the supply must stay below 28 V in normal use.
- Reverse polarity: AOD409 (60 V, 40 mohm) with a 12 V Zener limiting its gate voltage (limit 20 V).
- 5 V buck: LMR16006X at 0.7 MHz with the datasheet's 5 V divider (54.9 k / 10 k). 33 uH instead of its 22 uH example, because the input is 24 V instead of 12 V.
- LDO heat: about 0.2 W at an estimated 120 mA, about 46 °C rise on a small board. Check again when all 3.3 V loads are known.
- Rail sensing: 24 V through 100 k / 7.5 k (1.67 V at 24 V, 3.17 V at the surge clamp), 5 V through 10 k / 10 k.
- Symbols and footprints come from KiCad's own libraries: the lab library's files are not installed on this PC, and its online copy has no STM32G474, LMR16006, TLV757 or 28 V TVS.
- The TPS3850 is not in KiCad's libraries, so its symbol is in `lib/Safety_MCU_Board.kicad_sym`. Pins follow TI datasheet SBVS301B.
- Supervisor: TPS3850H33, which resets the MCU when 3.3 V is more than 7 % off. Watchdog window 2.22 to 23.4 ms (CWD open, SET0 = 0, SET1 = 1), reset time about 200 ms (CRST open).
- Crystal: YXC X32258MOB4SI, 8 MHz, 12 pF load, -40 to 85 C, with 15 pF capacitors (assumes about 5 pF of stray capacitance). Values from the LCSC catalogue: check them against the maker's datasheet.
- Datasheets are kept in `docs/datasheets/`, which git ignores.
- Output switches: TPS1H100A (digital fault output), symbol and footprint in `lib/`. The footprint follows TI drawing PWP0014K; KiCad's own has a larger solder mask opening.
- Output current limits: A 0.75 A (3.3 k), B 1.6 A (1.5 k), from 1.233 V x 2000 / R. B stays below the 2 A input fuse.
- Each output has a 1.8 k, 1 W load: 13 mA and 0.32 W at 24 V, 11 mA at 20 V. The TPS1H100A can report a false open load below 10 mA. Side effect: a disconnected motor is not detected by the fault signal.
- Output readback: 100 k / 7.5 k, 1 nF, clamped to 3.3 V. The clamp protects the MCU pin if the 7.5 k resistor fails open.
- Output connector: one 4-pin terminal (Phoenix 1757268), so the 2-pin 24 V plug does not fit it.
- Thermal vias under U4, U5 and U6 are added at layout with 0.3 mm holes. KiCad's ready-made versions use 0.2 mm, below this board's limit.
- Host connector: shrouded 2x5 header with a key, pinout from the design spec. 33 ohm in series on all six signals.
- A powered host does not damage an unpowered board: the STM32G474 datasheet allows up to 4.0 V on these pins whatever the supply voltage.
- SAFE_STATE is high when both outputs are off, and a pull-up keeps it high while the MCU is in reset: **assumed**
- ESD protection: TPD4E05U06 on the host, sensor and reset connectors, NUP2105L on CAN.
- CAN: TCAN1042V, always in normal mode (STB to GND). 120 ohm termination on jumper JP2. Symbol in `lib/`.
- CAN connector: 3-pin terminal (Phoenix 1757255). The 24 V, CAN and output plugs have 2, 3 and 4 pins, so they cannot be swapped.
- Reset button: external, one normally open and one normally closed contact, on a 4-pin JST XH connector. About 1.5 mA through each closed contact. **assumed**
- The board does not leave the safe state without a reset button connected: both inputs then read high, which is a wiring fault.
- Board stackup: 1 signals and parts, 2 GND, 3 power, 4 signals. 1 oz copper, lead-free HASL. The layer thicknesses are typical values: check them against PCBWay's stackup.
- R42 to R44, R46, R47 and TP11 to TP13 sit at the MCU, not in the Pi link block, because these resistors belong at the driving end.
- Test points are left out of the parts list. TP1 to TP7 are 1 mm holes for optional test loops (Keystone 5000 series).
