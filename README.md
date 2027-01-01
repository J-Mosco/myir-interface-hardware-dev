# MYiR interface

[![The MYiR interface in 3D. Click to open.](outputs/preview.png)](https://j-mosco.github.io/myir-interface-hardware-dev/)

### 👉 [Open the 3D view](https://j-mosco.github.io/myir-interface-hardware-dev/)

Powers the [open source robot controller](https://github.com/ExcessiveOverkill/controller-hardware-dev) and holds its Z-Turn computer.

| | |
|---|---|
| Status | **Do not order yet.** The schematic is under review and is newer than the board file. The board needs *Update PCB from Schematic* and some new routing |
| Size | 81.4 × 100 mm, 4 layers |
| Parts | 118 including five cables, $26.06 at 31 December 2026 unit prices, before order minimums |

## Files

**[source](source)**: what you edit
- `kicad/`: the design. Open `Modular MiYR interface.kicad_pro` in KiCad 10.
- `board.json`: the text in the 3D view

**[outputs](outputs)**: what comes out. Only the parts list reflects the current schematic. The other outputs predate this review.
- `gerbers.zip`: for a PCB factory
- `bom.csv`: parts list including four type B signal cables and one type A power cable.
- `assembly/`: for having a factory solder the parts on
- `3d-model.step`: the board, for CAD
- `schematic.pdf`: the schematic

## Z-turn and cable connections

The full interface requires the Z-turn V2 7020. A 7010 lacks the twelve Bank 13 lines used for L_48, L_49 and R_40 through R_49.

Use 50-way, 0.5 mm pitch cables. The BOM assumes 150 mm length. Verify length and continuity with power off. **Reversing J5 can short the supply rails.**

| Cable | Interface | Backplane | Contacts | Required continuity | LCSC |
|---|---|---|---|---|---|
| W1 | J1 | J4 | B, opposite sides | 1 to 1 | C2857761 |
| W2 | J2 | J6 | B, opposite sides | 1 to 1 | C2857761 |
| W3 | J3 | J5 | B, opposite sides | 1 to 1 | C2857761 |
| W4 | J4 | J7 | B, opposite sides | 1 to 1 | C2857761 |
| W5 | J5 | J3 | A, same side | 1 to 50 | C2857546 |

## Changed from the original

- The order numbers of R30 to R37, R42 and R44 now match their values
- U6 is an INA281A2, because the old part only stands 26 V
- J1 to J5 have an order number

This repo uses the same layout as the [serial module](https://github.com/J-Mosco/serial-module-hardware-dev). The [tools](https://github.com/J-Mosco/myir-interface-hardware-dev/tree/gh-pages/tools) rebuild `outputs` and the 3D view from `source`.

Designed by [Excessive Overkill](https://github.com/ExcessiveOverkill). Copied from [controller-hardware-dev](https://github.com/ExcessiveOverkill/controller-hardware-dev), commit e2a2458. [License](license.md): CERN-OHL-W v2.
