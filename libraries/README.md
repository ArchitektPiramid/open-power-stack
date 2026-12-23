# Open Power Stack - KiCad libraries

Shared symbols, footprints and 3D models for the battery carriers, BMS and charger boards. This catalog lists the target library names

## Schematic symbols

Library nickname `project_library` - File `project_symbols.kicad_sym`

| Symbol | Ref | Function | Footprint ID | Source |
| --- | --- | --- | --- | --- |
| `BatteryHolder_1x18650` | BT | Single 18650 cell holder | BAT1 or BAT2 | Generic, select by mounting style |
| `JACK-C-PC-10A-RA(R)` | J | Right-angle 5.5 × 2.1 mm DC input jack | DC1 | [GlobTek](https://en.globtek.com/pdf/JACK-C-PC-10A-RA%28R%29-RevE-Effective%2001_09_2021%2004_21.pdf) |
| `BQ25713RSNT` | U | 1–4S I²C NVDC buck-boost charge controller | IC1 | [Texas Instruments](https://www.ti.com/lit/ds/symlink/bq25713.pdf) |
| `BQ76942PFBR` | U | 3–10S battery monitor and protector with cell balancing | IC2 | [Texas Instruments](https://www.ti.com/lit/ds/symlink/bq76942.pdf) |
| `ISO1640BDR` | U | Bidirectional I²C isolator | Pending review, SOIC-8 (D) | [Texas Instruments](https://www.ti.com/product/ISO1640/part-details/ISO1640BDR) |

## PCB footprints

Library nickname `project_footprints` - Directory `project_footprints.pretty/`

IDs below are table references only. In KiCad use `project_footprints:<footprint name>`.

| ID | Footprint name | Mount | Checks |
| --- | --- | --- | --- |
| BAT1 | `BatteryHolder_1x18650_SMD_TypeA` | SMD | Match P/N polarity and locating holes |
| BAT2 | `BatteryHolder_1x18650_THT_TypeA` | THT | Match P/N polarity and plated slots |
| DC1 | `BarrelJack_GlobTek_JACK-C-PC-10A-RA-R_Horizontal` | THT | Check board edge, slots and P1–P4 connectivity |
| IC1 | `TI_RSN0032B_WQFN-32-1EP_4x4mm_P0.4mm` | SMD | 32 perimeter pads, exposed pad 33. Check paste apertures against TI RSN0032B |
| IC2 | `TI_PFB0048A_TQFP-48_7x7mm_P0.5mm` | SMD | 7 × 7 mm body, 9 × 9 mm overall, 48 leads. Check pin 1 against TI PFB0048A |


---

## Project setup

For projects in `hardware/<category>/<board>/`, keep both library tables beside the KiCad project file.

| Table | Nickname | URI |
| --- | --- | --- |
| `sym-lib-table` | `project_library` | `${KIPRJMOD}/../../../libraries/project_symbols.kicad_sym` |
| `fp-lib-table` | `project_footprints` | `${KIPRJMOD}/../../../libraries/project_footprints.pretty` |

