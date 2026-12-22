# gps-clock-pcb

KiCad PCB design for a 5-digit IV-9 Numitron / VFD tube GPS clock powered by an RP2040.

- Firmware repository: [saitenntaisei/gps-clock](https://github.com/saitenntaisei/gps-clock)

## Board Preview (CAD)

Both the controller board (72 × 29 mm) and the tube display board (72 × 25 mm) are laid out on a single 72 × 55 mm breakaway panel connected via an 11-pin header.

| Top | Bottom (mirrored view) |
| --- | --- |
| ![Board Top View](images/board-top.png) | ![Board Bottom View](images/board-bottom.png) |

## PCB Layout (CAD)

2-layer routing composite (`F.Cu` red, `B.Cu` blue, `F.SilkS` white, `Edge.Cuts` yellow).

![PCB Layout](images/pcb-layout.png)

## Hardware Overview

| Item | Details |
| --- | --- |
| Layers / Size | 2-layer PCB, 72 × 55 mm breakaway panel (controller 72 × 29 mm + display 72 × 25 mm) |
| MCU & Memory | RP2040 (`U1`), W25Q128JVS 16 MB QSPI flash (`U3`), 12 MHz crystal (`Y1`) |
| Display | 5× IV-9 Numitron tubes (`U7`, `U9`, `U12`, `U15`, `U18`) driven by 5× 74HC595 shift registers (`U4`, `U6`, `U10`, `U13`, `U16`) and 6× ULN2003A Darlington arrays (`U5`, `U8`, `U11`, `U14`, `U17`, `U20`) |
| Power | USB-C 5 V (`J1`) with fuse (`F2`) and AZ1117-3.3 3.3 V LDO (`U2`); CR2032 battery holder (`BT1`) |
| Interfaces | 2×4 (2.0 mm) GPS module header (`U19`), 10-pin ARM SWD debug header (`J5`), 3× push buttons (`SW1`–`SW3`), status LEDs (`D1`, `D3`, `D4`) |

## Repository Structure

```text
.
├── clock_gps.kicad_pro       # KiCad 8 project file
├── clock_gps.kicad_pcb       # PCB layout
├── clock_gps.kicad_sch       # Top-level schematic (display & drivers)
├── controller.kicad_sch      # RP2040 controller schematic
├── power.kicad_sch           # Power supply schematic
├── fabrication-toolkit-options.json
└── production/
    ├── clock_gps.zip         # Gerber & drill fabrication archive
    └── netlist.ipc           # IPC-D-356 netlist
```

## Related Repositories

- Firmware (Rust / `rp2040-hal`): [saitenntaisei/gps-clock](https://github.com/saitenntaisei/gps-clock)
