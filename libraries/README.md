# KiCad libraries

## Components

| Symbol | Part | Footprint |
| --- | --- | --- |
| `BatteryHolder_1x18650` | Keystone 1042, 4S / 6S / 8S | `BatteryHolder_1x18650_SMD_TypeA` |
| `BatteryHolder_1x18650` | Through-hole holder | `BatteryHolder_1x18650_THT_TypeA` |
| `JACK-C-PC-10A-RA(R)` | GlobTek DC jack, 5.5 × 2.1 mm | `BarrelJack_GlobTek_JACK-C-PC-10A-RA-R_Horizontal` |
| `BQ25713RSNT` | Battery charger | `TI_RSN0032B_WQFN-32-1EP_4x4mm_P0.4mm` |
| `BQ76942PFBR` | Battery monitor and protector | `Package_QFP:TQFP-48_7x7mm_P0.5mm` |
| `ISO1640BDR` | I²C isolator | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` |

Unprefixed footprints are in `project_footprints`. 

## Battery carrier contacts

| Footprint | Use |
| --- | --- |
| `EdgeTab_Power_Positive` | B+ |
| `EdgeTab_Power_Negative` | B− |
| `EdgeTab_Signal` | One per cell tap B1–B7 |
| `EdgeBridge_7x_P4mm` | One shared board outline for signal contacts |

## BMS 6S contacts

| Footprint | Use |
| --- | --- |
| `EdgeReceiver_Power_Positive`, `EdgeReceiver_Power_Negative` | B+ and B− |
| `EdgeReceiver_Signal` | One per tap position, including unused contacts |
| `EdgeSlot_Power_7.6x2.2mm` | One cutout per power contact |
| `EdgeSlot_Signal_28.6x2.2mm` | Shared cutout for all seven taps |

## Project setup

Keep both library tables beside the `.kicad_pro` file.

| Library | Path |
| --- | --- |
| `project_library` | `${KIPRJMOD}/../../../libraries/project_symbols.kicad_sym` |
| `project_footprints` | `${KIPRJMOD}/../../../libraries/project_footprints.pretty` |
