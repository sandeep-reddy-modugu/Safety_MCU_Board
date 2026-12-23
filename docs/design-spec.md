# Safety MCU board: design spec

Sandeep Reddy Modugu · December 2026 · Status: design in progress

## Goal and key decisions

The board carries only the safety MCU and its connections. It exposes an SPI port so that an external Linux board (for example a Raspberry Pi) can act as the “smart” main processor, while the MCU on this board checks every message, runs its own distance channel and alone controls the safe outputs to the “robot” (a motor).

This is a demonstrator of the architecture, not a certifiable product. See [Limits](../README.md#limits-of-this-prototype).

**Key decisions (all open to change)**

| Decision | Choice | Reason |
| --- | --- | --- |
| Safety MCU | STM32G474 (Cortex-M4, LQFP64) | Hardware CRC unit, FDCAN, flash ECC, clock security system; ST’s free X-CUBE-STL self-test library supports IEC 61508 designs |
| Link to Linux board | SPI, Pi as master, MCU as slave, plus an interrupt line | Deterministic, fast, available on every Raspberry Pi header |
| Board power | Own 24 V input, independent of the Pi | Matches robot power and keeps the safety board alive if the Pi fails |
| Safe outputs | Two independent high-side switches with readback | Shows a two-channel (Category 3 style) output |
| Stack-up | 4 layers | Cheap at hobby fabs; good practice for return paths and EMC |
| Tools | KiCad, STM32CubeMX for pin planning | Free and widely used |

**Limit:** a real SIL 2 product would likely use a lockstep safety MCU (for example TI Hercules or Infineon AURIX) and a formal process. The G4 plus a self-test library is a reasonable stand-in for showing the architecture.

## Block diagram

![Block diagram: only the safety MCU can switch the motor on](block-diagram.svg)

The external Linux host only sends requests through the SPI port; the MCU checks them, adds its own distance limit and alone drives the two outputs, while the external supervisor can reset the MCU independently. The CAN transceiver and status LEDs are left out of the picture for clarity.

## Parts list

Suggested parts for each block. Check every part’s datasheet, stock and price before ordering; the part numbers are starting points, not verified selections.

| Block | Suggested part | Why |
| --- | --- | --- |
| Safety MCU | STM32G474RET6 (LQFP64) | Familiar; hand-solderable package; hardware CRC, FDCAN, ADCs |
| Main clock | 8 MHz crystal (HSE) | Lets the MCU cross-check its clock against the internal oscillator and use the clock security system |
| Reverse-polarity protection | AOD409 P-channel MOSFET, 60 V | Survives a swapped 24 V cable; rated above the 45.4 V surge clamp |
| Surge protection | SMBJ28A TVS diode | Clamps at 45.4 V, below the 48 V absolute maximum of the TPS1H100 (an SMBJ33A lets 53.3 V through) |
| 24 V to 5 V | TI LMR16006X buck converter (60 V input, 0.6 A, 0.7 MHz) | Wide input margin; small |
| 5 V to 3.3 V | TI TLV75733P LDO | Clean supply for MCU and sensors |
| Supervisor and window watchdog | TI TPS3850 (voltage supervisor with window watchdog) | Independent reset if 3.3 V drops or the firmware stops feeding it correctly |
| Safe outputs (two channels) | 2 × TI TPS1H100 high-side switch (40 V) | Each channel independently switches 24 V; diagnostic pin plus voltage readback |
| Output readback | Resistor divider and clamp per channel to an MCU ADC input | MCU verifies each output really is on or off |
| CAN | TI TCAN1042V transceiver (3.3 V I/O) | For a future robot or sensor bus; shows the FDCAN driver |
| SPI connector protection | ESD protection on all 6 signals (for example 2 × TI TPD4E05U06) and 33-ohm series resistors | Protects the MCU from cable ESD and dampens ringing |
| Distance sensor port | 4-pin JST-SH connector (Qwiic / STEMMA QT style, I2C) | Plug in a VL53L1X time-of-flight sensor directly |
| Debug | 10-pin Cortex SWD header (1.27 mm) and a 3-pin UART header | Programming, debugging, logging |
| User I/O | 2-channel reset input, 3–4 fault-injection buttons, status LEDs | Live demo of fault reactions |
| Test points | On every supply rail, SPI lines, outputs | Makes measuring reaction times easy |

The motor and its driver stay off-board: the two safe outputs switch the driver’s enable or supply.

## SPI connector to the Raspberry Pi

A 2×5 2.54 mm header on the board, wired by ribbon cable to the Pi’s 40-pin header. The Pi is the SPI master on SPI0; the MCU is the slave. Ground pins alternate with signals so each signal has a nearby return in the ribbon cable.

| Board pin | Signal | Direction | Raspberry Pi pin (GPIO) |
| --- | --- | --- | --- |
| 1 | GND | — | 6 |
| 2 | SCK | Pi → MCU | 23 (GPIO11) |
| 3 | GND | — | 9 |
| 4 | MOSI | Pi → MCU | 19 (GPIO10) |
| 5 | GND | — | 25 |
| 6 | MISO | MCU → Pi | 21 (GPIO9) |
| 7 | GND | — | 20 |
| 8 | NSS (chip select) | Pi → MCU | 24 (GPIO8, CE0) |
| 9 | IRQ (MCU has data or a fault) | MCU → Pi | 22 (GPIO25) |
| 10 | SAFE\_STATE (outputs off) | MCU → Pi | 18 (GPIO24) |

Check the Pi pin numbers against the official Raspberry Pi GPIO pinout for your model before wiring.

**Electrical notes**

- Both sides use 3.3 V logic, so no level shifting is needed. Never connect 3.3 V or 5 V between the boards: each board has its own supply, and only grounds are shared.
- 33-ohm series resistors near the driving side of SCK, MOSI and MISO dampen ringing on the ribbon cable; the ESD array sits at the connector.
- Start with SPI mode 0 and a 1–4 MHz clock on a cable under 20 cm; raise it only after checking signals on a scope.
- A pull-up on NSS keeps the MCU deselected if the cable is unplugged; a pull-down on IRQ keeps it inactive at reset.
- SAFE\_STATE is high when both outputs are off. A pull-up keeps it high while the MCU is in reset.
- An unplugged cable or a dead Pi must look like a communication timeout to the MCU, which then goes to the safe state. Test this explicitly.

**Why the Pi is master:** Linux exposes SPI master through `spidev` easily, while SPI slave mode on Linux is awkward. The MCU keeps its next reply preloaded in a DMA buffer and raises IRQ when it has a fault or new data, so the Pi doesn’t need to poll blindly.

## SPI message format and safety checks

Every transaction is a fixed 32-byte frame in each direction, protected black-channel style: the SPI link itself is not trusted, so every frame carries its own counter and CRC. Suggested starting rate: one frame every 10 ms; both sides treat 30 ms without a valid frame as a failure. These numbers are design choices to tune, not requirements.

**Request frame, Pi → MCU**

| Bytes | Field | Notes |
| --- | --- | --- |
| 0 | Start byte `0xA5` | Quick frame-alignment check |
| 1 | Frame type and version | Lets the format evolve |
| 2–3 | Sequence counter | Increments by exactly 1 per frame |
| 4–7 | Pi timestamp (ms) | For logging and latency measurement only; clocks are not synchronised |
| 8–9 | Speed request (0–1000 ‰) | What the smart channel asks for |
| 10–11 | Pi’s nearest distance (mm) | From the Pi’s own sensor, used for plausibility |
| 12 | Pi status flags | Sensor OK, perception OK, self-check OK |
| 13–27 | Reserved, zero | Must be zero; non-zero is rejected |
| 28–31 | CRC-32 over bytes 0–27 | Computed by the STM32’s hardware CRC unit |

**Reply frame, MCU → Pi** (clocked out during the same transaction, so it reflects the state after the previous request)

| Bytes | Field |
| --- | --- |
| 0 | Start byte `0x5A` |
| 1 | Frame type and version |
| 2–3 | MCU’s own sequence counter |
| 4–5 | Last valid sequence number received from the Pi |
| 6 | State: RUN, SLOW, STOP, FAULT |
| 7–8 | Allowed speed actually applied (‰) |
| 9–10 | MCU’s own measured distance (mm) |
| 11 | Fault code (first fault latched) |
| 12 | Output readback, channel A and B |
| 13–27 | Reserved, zero |
| 28–31 | CRC-32 |

**Checks the MCU runs on every request**

1. Start byte, type and reserved bytes correct.
2. CRC correct.
3. Sequence number is exactly the previous one plus 1. Detects lost, repeated and reordered frames. Suggested: tolerate one missing frame, stop on two in a row.
4. Timeout: no valid frame within 30 ms leads to STOP. Covers a crashed Pi, an unplugged cable and a stuck SPI driver.
5. Range: speed request 0–1000, distance within the sensor’s range.
6. Plausibility: if the Pi’s distance and the MCU’s own distance disagree by more than a threshold for several frames, raise a fault.
7. Decision: allowed speed = the lower of the Pi’s request and the MCU’s own distance-based limit.

Any failed check leads to STOP and a latched fault code. Only a deliberate reset input clears it, never the Pi alone.

The Pi runs the mirror checks on the replies (start byte, CRC, counter, timeout), so each side monitors the other.

**CRC detail to get right:** the STM32 CRC unit’s defaults (no bit reflection, no final XOR) differ from the common zlib CRC-32 used on Linux. Configure the STM32 CRC unit to match, and test both sides with the same known test vectors before integrating.

## Power, watchdog and safe outputs

Everything defaults to safe: with no firmware running, a reset held, or a rail out of range, both outputs are off.

**Power input (24 V)**

- 2-pin pluggable terminal block, then a 2 A slow-blow fuse (up to 1 A for the motor plus the board itself), reverse-polarity protection, the SMBJ28A TVS, and bulk capacitance (an electrolytic of a few tens of µF rated 50 V, plus ceramics).
- Buck converter to 5 V, laid out exactly as the datasheet’s reference layout: keep the input capacitor, switch node and inductor loop small, and keep the switch node away from the SPI connector and analogue inputs.
- LDO from 5 V to 3.3 V for the MCU, sensors and transceiver I/O.
- Test point and LED on each rail.

**Rail monitoring (two independent layers)**

- Hardware: the TPS3850 watches 3.3 V and holds the MCU in reset on undervoltage or overvoltage.
- Firmware: MCU ADC reads 24 V and 5 V through resistor dividers, and 3.3 V through its internal reference. Out-of-range values lead to STOP.

**Watchdogs (also two layers)**

- Internal: the STM32’s window watchdog (WWDG) or independent watchdog (IWDG).
- External: the TPS3850’s window watchdog, which has its own oscillator. A watchdog fault drives its separate WDO output, so WDO and RESET are both connected to the MCU reset. The window is 2.22 to 23.4 ms, so feed it every 10 ms, starting within 23.4 ms after reset. A jumper disables the watchdog for programming and debugging; change it only with the power off. Feed it only from the safety task, and only after every critical task has checked in. Feeding too early or too late both cause a reset.

**Safe outputs (two channels)**

- Two TPS1H100 high-side switches, each switching 24 V to the load and controlled by its own MCU pin, placed on different GPIO ports so a single port fault can’t hold both on.
- Pull-down resistors on both enable lines, so the outputs are off during reset, boot or if the MCU dies.
- Readback: each output’s voltage goes through a divider and clamp to an ADC input; the switch’s diagnostic pin goes to a GPIO (low = fault: overload, overheating, or output at 24 V while switched off). The MCU compares commanded and actual state every cycle.
- Test pulses: periodically switch each channel off for a very short time and confirm the readback drops. This detects an output that is stuck on or shorted to 24 V. Make sure the load filters these pulses. The motor driver’s input capacitors can hold channel B up during a pulse, so channel B has a discharge load and its pulse length is tuned during bring-up.
- Diverse paths for the demo: channel A enables the motor driver, channel B switches the driver’s supply. Either one alone stops the motor.
- Current limits: 0.75 A on channel A, 1.6 A on channel B. Each output has a 1.8 kΩ load, so a disconnected motor does not raise the fault signal.
- Output terminals: OUT\_A, GND, OUT\_B, GND, on one 4-pin pluggable connector.
- SAFE\_STATE line to the Pi mirrors the output state.

**Reset input (two channels)**

A button with one normally-open and one normally-closed contact, wired to two MCU inputs. Both contacts switch to ground: released, the normally-open input reads high and the normally-closed input reads low; pressed, the opposite. With no button connected both read high, which counts as a wiring fault. The MCU checks that they always disagree; if both read the same for longer than a short debounce time, that is a wiring fault. Releasing the button clears a latched fault only when all checks pass again. This demonstrates discrepancy monitoring, a standard technique for two-channel safety inputs.

## MCU pin plan, layout and fabrication

**Suggested pin plan.** A starting point only: confirm every pin, alternate function and ADC channel in STM32CubeMX for the exact part before drawing the schematic.

| Function | Suggested STM32G474 pins |
| --- | --- |
| SPI1 slave to the Pi (NSS, SCK, MISO, MOSI) | PA4, PA5, PA6, PA7 |
| I2C1 to the distance sensor (SCL, SDA) | PA15, PB9 (not PB8: it is also BOOT0, and the I2C pull-up could start the bootloader; PB8 is pulled low) |
| FDCAN1 (RX, TX) | PA11, PA12 |
| USART2 debug (TX, RX) | PA2, PA3 |
| SWD (SWDIO, SWCLK) and reset | PA13, PA14, NRST |
| 8 MHz crystal | PF0, PF1 |
| Safe output A enable / B enable (different ports) | PB0 / PC6 |
| Output readback A / B (ADC) | PA0 / PA1 |
| 24 V and 5 V rail sense (ADC) | PC0, PC1 |
| IRQ and SAFE\_STATE to the Pi | PB12, PB13 |
| Output fault signal A / B (from the output switches) | PC8 / PB15 |
| External watchdog feed (WDI) | PB14 |
| Two-channel reset input | PC2, PC3 |
| Fault-injection buttons | PC4, PC5, PB1 |
| Status LEDs | PB2, PB10, PB11 |

**Layout**

- 4 layers: top signals and parts, layer 2 solid ground, layer 3 power pours, bottom signals. Keep layer 2 unbroken under the MCU, SPI lines and analogue inputs.
- Group the board into zones: 24 V input and buck converter along one edge; MCU in the middle; SPI connector close to the MCU with short, direct traces; outputs and their terminals on the opposite edge from the SPI connector.
- A 100 nF capacitor at every MCU supply pin plus a few µF per rail; a filtered, quiet supply for VDDA.
- Crystal and its capacitors right next to the MCU pins, with a ground pour around them and no signals underneath.
- Readback dividers and rail-sense dividers away from the buck switch node.
- Mounting holes in the corners, clear silkscreen labels on every connector pin and test point.

**Fabrication**

- Run KiCad’s electrical rules check and design rules check with the fab’s rules loaded, then ask someone to review the schematic.
- Fabs: JLCPCB is cheapest; Aisler (Germany) ships faster within the EU. Expect holiday delays either way.
- Assembly: hand-soldering an LQFP64 and 0603 parts is realistic with a stencil and hot air. A fab’s assembly service saves time but costs more and limits part choice.
- Order a few extra boards; the first bring-up often damages one.

## Bring-up and fault-injection test plan

The fault table at the end is the main result of this project: each fault, how it is detected, and the measured time to a safe stop.

**Bring-up order**

1. Inspect the board; check 24 V, 5 V and 3.3 V for shorts with the board unpowered.
2. Power from a current-limited lab supply at 24 V; check each rail and the current draw.
3. Connect SWD, read the MCU ID, flash a blink program.
4. UART debug output; then clock: crystal running, clock security system enabled.
5. Outputs: confirm both are off at reset, then switch each and check its readback.
6. External watchdog: stop feeding it and confirm it resets the MCU.
7. I2C distance sensor.
8. SPI loopback with the Pi at a slow clock; check signals on a scope; then the full frame protocol with CRC.
9. Measure task timing and CPU load (cycle counter or GPIO toggles).

**Faults to inject and measure**

For each fault, measure with a logic analyser the time from the fault (button press or GPIO trigger) to both outputs off. Run each at least 100 times and record the worst case, not only the average.

| Fault injected | Expected detection | Expected reaction |
| --- | --- | --- |
| Pi process killed | Communication timeout | STOP, fault latched |
| SPI cable unplugged | Timeout | STOP |
| Corrupted frame (bit flip in a test build of the Pi code) | CRC check | Frame rejected; STOP if repeated |
| Repeated or skipped sequence number | Counter check | STOP |
| Pi requests full speed while an object is close | MCU’s own distance limit | Speed limited by the MCU |
| Pi and MCU distances disagree | Plausibility check | Fault after N frames |
| Distance sensor unplugged | I2C error or stale data | STOP |
| One output shorted to 24 V | Readback or test pulse | Other channel stops the motor; fault latched |
| Firmware stuck in a loop | Internal and external watchdog | Reset, outputs off |
| 24 V dropped below range | Rail monitoring | STOP |
| Reset button contacts both closed | Discrepancy check | Fault |

- [ ] Fill in the measured worst-case reaction time per fault.
- [ ] Record a 2-minute video showing three or four of these faults live.

## Open decisions and next steps

The firmware is developed first on development boards, so the system can be demonstrated before the custom board exists.

**Decide first**

- Linux host: Raspberry Pi (model to be fixed) or BeagleBone Black. The BeagleBone’s SPI pins differ; the connector table would change.

**Decided (December 2026)**

- 4 layers, 1 oz copper.
- PCBWay, hand assembly.
- No isolator: the Pi and the board share ground.
- Motor supply current through channel B: up to 1 A.

**Next steps, in order**

- [ ] Start the firmware now on an STM32 Nucleo-G474RE with the Pi, so the demo works before the custom board exists.
- [x] Pin plan in STM32CubeMX; fix the pin table above.
- [x] Schematic in KiCad, block by block: power, MCU core, SPI, outputs, sensors, debug.
- [ ] Layout, DRC, review, order.
- [ ] Bring-up and the fault table.
- [ ] Add the measured fault table to the README.

