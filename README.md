# MYiR interface

[![The MYiR interface in 3D. Click to open.](outputs/preview.png)](https://j-mosco.github.io/myir-interface-hardware-dev/)

### 👉 [Open the 3D view](https://j-mosco.github.io/myir-interface-hardware-dev/)

Powers the [open source robot controller](https://github.com/ExcessiveOverkill/controller-hardware-dev) and holds its Z-Turn computer.

| | |
|---|---|
| Status | **Do not order yet.** The schematic is under review and is newer than the board file. The board needs *Update PCB from Schematic* and some new routing |
| Size | 81.4 × 100 mm, 4 layers |
| Parts | 110, $14.72 so far (1 has no price yet) |

## Files

**[source](source)**: what you edit
- `kicad/`: the design. Open `Modular MiYR interface.kicad_pro` in KiCad 10.
- `board.json`: the text in the 3D view

**[outputs](outputs)**: what comes out. These files are older than the schematic and will be rebuilt when it is finished.
- `gerbers.zip`: for a PCB factory
- `bom.csv`: parts list. 1 part has no order number yet.
- `assembly/`: for having a factory solder the parts on
- `3d-model.step`: the board, for CAD
- `schematic.pdf`: the schematic

## Changed from the original

- The order numbers of R30 to R37, R42 and R44 now match their values
- U6 is an INA281A2, because the old part only stands 26 V
- J1 to J5 have an order number

This repo uses the same layout as the [serial module](https://github.com/J-Mosco/serial-module-hardware-dev). The [tools](https://github.com/J-Mosco/myir-interface-hardware-dev/tree/gh-pages/tools) rebuild `outputs` and the 3D view from `source`.

Designed by [Excessive Overkill](https://github.com/ExcessiveOverkill). Copied from [controller-hardware-dev](https://github.com/ExcessiveOverkill/controller-hardware-dev), commit e2a2458. [License](license.md): CERN-OHL-W v2.
