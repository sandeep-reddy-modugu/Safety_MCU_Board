# Order files

Made on 2026-12-23 from `Safety_MCU_Board.kicad_pcb`, revision 0.1. If the board changes, make these files again.

| File | Use |
|---|---|
| `Fabrication/Safety_MCU_Board-GERBERS.zip` | Upload this to the board maker |
| `Fabrication/Gerbers/` | The same files, unpacked |
| `Assembly/Safety_MCU_Board-bom.csv` | Parts for one board |
| `Assembly/Safety_MCU_Board-assembly-top.pdf` | Where each part goes |

## PCBWay settings

| Setting | Value |
|---|---|
| Size | 100 x 80 mm, single pieces |
| Layers | 4: L1 top, L2 GND, L3 power, L4 bottom |
| Material, thickness | FR-4, 1.6 mm |
| Copper | 1 oz outside **and inside** |
| Smallest track / gap | 6 / 6 mil |
| Smallest hole | 0.3 mm |
| Solder mask | Green, vias tented (covered) |
| Printing | White |
| Surface finish | Lead-free HASL |
| Stencil | Order one, top side only |

The inside copper matters: the 24 V feed to the motor output runs on L3.

## Also order

These are not in the parts list:

- Plugs for the green terminals, 5.08 mm pitch: Phoenix MSTB 2,5/2-ST-5,08 (24 V), 2,5/3-ST-5,08 (CAN), 2,5/4-ST-5,08 (outputs). Check that they fit the headers before ordering.
- Two 2.54 mm jumper caps, for JP1 and JP2.
- Cables for J6 (4-pin JST SH), J8 (4-pin JST XH) and J5 (2x5 ribbon).

J1, J3, J4, J7, JP1 and JP2 have no LCSC number. Buy them elsewhere by maker number or description.

## Before you order

- [ ] The open items in [the design review](../design-review/design-review.md) are done.
- [ ] A second person has reviewed the schematic and the layout.
- [ ] The layer thicknesses match PCBWay's 4-layer stack.
- [ ] The pictures in PCBWay's Gerber viewer look like those in the design review.
- [ ] Every part is in stock.
