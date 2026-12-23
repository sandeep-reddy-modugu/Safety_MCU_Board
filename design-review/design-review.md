# Design review: Safety_MCU_Board (routed board)

2026-12-23 · all parts placed, all tracks and copper areas drawn

## Summary
- **Board:** 100 x 80 mm, 4 layers (L1 signals and power, L2 GND, L3 3.3 V and 24 V, L4 signals), 159 parts and 4 mounting holes, all parts on top
- **Design rule check** (areas refilled, compared with the schematic): 0 errors, 23 warnings, 0 open connections, 0 differences
- **Electrical rules check:** 0 errors, 0 warnings
- **Verdict:** Ready for your own review. Don't order before the items under "Needs you" are done.

## How it was routed
- Drawn by script before the router ran: power copper areas, ground and power planes, buck converter, crystal, CAN pair, supply pins.
- PowerLab router: 130 of 132 remaining connections.
- Finished by script: the MCU reset line and the I2C clock, which meant rerouting some nearby lines; then ground stitching vias about every 5 mm.

## Needs you
| # | Where | What to check |
|---|---|---|
| N1 | Whole board | Look through the layout in KiCad: current paths, copper widths, connector pin order. This is a safety board, so a second person should review it too. |
| N2 | U2 (3.3 V regulator) | Its temperature is not confirmed. Compare the real 3.3 V current with the datasheet's thermal data. |
| N3 | Layer stack | The thicknesses are typical values. Compare them with PCBWay's 4-layer, 1 oz stack. |

## Open findings
| # | Where | Finding | Fix |
|---|---|---|---|
| F1 | J1, J4, J5, J7 | 23 warnings: the printed outlines reach the board edge. | None needed. The board maker trims them. |
| F2 | R10, R11, C11 to U3 pin 9 (5 V sensing) | The track takes a detour: 13 mm from the filter capacitor to the pin, 5.5 mm in a straight line. | Acceptable for a slow signal. Check the reading for noise at bring-up. |
| F3 | NRST | About 93 mm of track in total. Its capacitor C25 is 7.8 mm of track from the MCU pin. | Acceptable. Check for unwanted resets while the outputs switch. |
| F4 | +5V to the CAN chip | One end of the layer change has a single via, because there is no room for a second. | Acceptable: this branch feeds only the CAN chip and the 5 V sensing. |
| F5 | L3, 24 V strip | The strip that feeds output B narrows to about 2.3 mm (measured on the drawing). | Enough for 1 A. Check it again if the current goes up. |
| F6 | R19 at U5, R29 at U6, C32 and C33 at U10 | 1.0 to 1.7 mm from fine-pitch chips; the lab target is 2 mm. | Solder the chips first. |
| F7 | C10, C11, C14, C20, C25, C27, R30, SW2, SW3 | No room for the printed reference. | It is on the assembly drawing layer. |

The routing style check also lists 4 jogs of 0.1 mm or less, and two detours made on purpose: the CAN termination branch and the 3V3_A supply through its capacitors.

## Placement changes during routing
| Part | Change | Why |
|---|---|---|
| C10, C11 | 1.7 mm down | Room for tracks below the MCU |
| R8, R9, R10, R11 | 1.6 mm down | Room for tracks below the MCU |
| C13 | 1.2 mm down | Follows the row above |
| C19, C25 | 0.4 mm down | Room at the MCU pins |
| Y1 | 0.15 mm left, 0.2 mm down | Straight crystal tracks |

## Not checked
- No simulation, no temperature measurement, nothing built.
- The automated outputs (KiBot) have not been run. The template's drawing tables were made for a smaller board and may overlap this one.
- The 3D models of F1, U4 and SW1 to SW3 are missing in KiCad, so they show as bare pads.

## Views
![Placement](images/01-placement.png)
![3D top](images/02-3d-top.png)
![L1 top copper](images/03-top-copper.png)
![L2 ground plane](images/04-gnd-plane.png)
![L3 power plane](images/05-power-plane.png)
![L4 bottom copper](images/06-bottom-copper.png)
