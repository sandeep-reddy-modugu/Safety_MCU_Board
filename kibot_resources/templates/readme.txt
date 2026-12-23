# Safety MCU board

An independent safety supervisor for a robot-style system. A Linux host (for example a Raspberry Pi) acts as the "smart" processor and can only *request* a speed over SPI. A safety microcontroller on this board checks every request, runs its own distance channel, and alone controls the outputs that let a motor run.

Status: design in progress, not yet built or tested. Firmware is being developed on an STM32 Nucleo-G474RE first; the custom board follows.

![Block diagram: only the safety MCU can switch the motor on](docs/block-diagram.svg)

## How it works

**Start-up**
- Both outputs are off by hardware default (pull-downs on the enable lines).
- The MCU runs self-tests: RAM, flash CRC, CPU registers, clock cross-check, supply voltages, output readback.
- The motor can only start once valid frames arrive from the host and the MCU's own distance reading is valid.

**Normal cycle (about every 10 ms)**
1. The host sends a fixed 32-byte frame: sequence counter, speed request, its own distance reading, status, CRC-32.
2. The MCU checks the frame: CRC, sequence counter exactly +1, arrival within the timeout, values in range.
3. The MCU reads its own time-of-flight sensor and derives a distance-based speed limit.
4. Allowed speed = the lower of the host's request and the MCU's own limit.
5. The MCU drives both output channels and reads them back.
6. The MCU replies with its state, the applied speed and any fault code.
7. The external window watchdog is fed only if every task checked in on time.

**On any fault**
A bad CRC, a missing or repeated frame, a timeout, disagreeing distances, a sensor error, an output mismatch or a supply out of range switches both outputs off and latches the fault. A firmware hang is caught by the internal and external watchdogs, and the outputs fall back to off.

**Recovery**
Only a deliberate press of the two-channel reset button clears a latched fault, and only when all checks pass again. The host can never restart the motor on its own.

## Safety principles demonstrated

- **Independence:** the smart side can only request; the safety MCU decides.
- **Black-channel communication:** the SPI link is not trusted; every frame carries a counter and CRC, with a timeout.
- **Redundancy:** two output channels with readback and test pulses; two independent watchdogs.
- **Fail-safe defaults:** no power, no firmware or no valid message all mean stop.
- **Latching and deliberate reset:** no automatic restart after a fault.

## Limits of this prototype

This is a demonstrator of the architecture, not a certifiable product. A product targeting IEC 61508 SIL 2 / ISO 13849 PL d would additionally need:

- Redundant or safety-rated sensing (the single VL53L1X here is a consumer part).
- A justified MCU choice under the vendor's safety manual, often a lockstep safety MCU.
- Hazard and risk analysis, safety requirements, FMEDA and common-cause failure analysis.
- A development process to IEC 61508-3: traceability, reviews, coverage-measured testing.
- EMC, environmental and timing validation, and independent assessment.

## Hardware

| | |
| --- | --- |
| Input | 24 V DC, 2 A slow-blow fuse, reverse-polarity and surge protection |
| Supplies | 5 V (LMR16006X buck), 3.3 V (TLV757P LDO) |
| Safety MCU | STM32G474RET6 |
| Outputs | 2 independent 24 V high-side channels with readback, up to 1 A for the motor |
| Host link | SPI, 2×5 header to a Raspberry Pi |
| Board | 4 layers, 1 oz copper, made at PCBWay standard price, hand-soldered |

Progress: the schematic is complete and passes KiCad's electrical rules check. The 100 x 80 mm, 4-layer board is placed and routed and passes the design rule check. It still needs a human review before ordering.

## Documents

- [Design spec](docs/design-spec.md): decisions, parts, SPI pinout and frame format, power and output design, pin plan, layout, bring-up and fault-injection plan.
- [Design requirements](design-requirements.md): what the board must meet, and the choices that follow from it.
- [Order files](Manufacturing/README.md): Gerbers, parts list and PCBWay settings.
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md): branches, checks and releases.

## Repository structure

```
Safety_MCU_Board.kicad_pro   KiCad 10 project: open this file
*.kicad_sch                  Schematic sheets
Manufacturing/               Order files for the board maker
lib/                         Symbols and footprints missing from the KiCad libraries
Safety_MCU_Board.kicad_dru   PCB design rules for PCBWay
docs/                        Design spec and block diagram
Templates/                   Drawing sheets
kibot_yaml/                  Settings for the generated documents
kibot_resources/             Fonts, colours, scripts and text templates
.github/workflows/           Automated checks and document generation
firmware/                    Planned: STM32G474 safety firmware
host/                        Planned: Linux-side SPI client and test tools
```

## Opening the project

Open `Safety_MCU_Board.kicad_pro` in KiCad 10. The colour theme and fonts used for the generated PDFs are in `kibot_resources/`.

## Licence

MIT, see [LICENSE](LICENSE). The project structure and KiBot setup come from the [KDT_Hierarchical_KiBot](https://github.com/nguyen-v/KDT_Hierarchical_KiBot) template by Nguyen Vincent.
