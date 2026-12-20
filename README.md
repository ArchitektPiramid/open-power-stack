# Open Power Stack

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Hardware](https://img.shields.io/badge/hardware-experimental-yellow)
![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad)
![Platform](https://img.shields.io/badge/platform-STM32%20%7C%20ESP32-blue)
![Battery](https://img.shields.io/badge/battery-18650-green)

An open-source modular DC power and UPS platform based on stackable PCBs,
interchangeable battery packs and configurable power modules.

Each hardware module is developed independently, allowing individual
boards to be replaced, upgraded or redesigned as the platform evolves.


> [!WARNING]
> This project is experimental and under active development.
> Hardware designs have not yet been fully validated for Li-ion operation
> or unattended use. Electrical specifications, schematics, PCB layouts
> and mechanical interfaces are subject to change.


## Key Features

- Modular, stackable PCB architecture
- 18650 lithium-ion battery support
- Battery protection and cell balancing
- Buck-boost charging with power-path management
- Configurable DC output modules
- Low-power STM32 control unit
- Optional ESP32 wireless telemetry
- Hardware status and battery level indicators


## System architecture

| Layer | Module | Function |
|---|---|---|
| 04 | Controller | Monitoring and communication |
| 03 | Output | DC/DC converters and USB power |
| 02 | Charger | Charging and power-path management |
| 01 | BMS | Battery protection and monitoring |
| 00 | Battery | Interchangeable battery carrier |

## Hardware modules

| ID | Module | Status |
|---|---|---|
| BAT-040 | 18650 4S Battery Carrier | In developmen |
| BAT-060 | 18650 6S Battery Carrier | In development |
| BAT-080 | 18650 8S Battery Carrier | In development |
| BMS-140 | BQ76920 4S BMS | In development |
| BMS-160 | BQ76942 6S BMS | In development |
| CHG-240 | BQ25713 4S Charger | In development |
| MCU-400 | ESP32 Telemetry Controller | Planned |


## Design Targets

- DC input: 12–24 V
- Initial battery configuration: 4S Li-ion
- Future battery configurations: 6S and 8S
- Target DC outputs: 5 V, 12 V and 24 V
- Low standby power consumption
- Replaceable and independently developed hardware modules

## Status

**Work in progress — early hardware development.**

The current designs are experimental and have not yet been fully validated. Schematics, PCB layouts, component selection, and electrical specifications are subject to change.
