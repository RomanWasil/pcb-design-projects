# PCB Design Projects

Small KiCad boards built as practice for my [machine health node](https://github.com/RomanWasil/machine-health-node), a 4-layer FPGA board for monitoring machine vibration. Each folder covers one skill I needed for the main board and has its own README with the design decisions.

| # | Project | What I practiced | Status |
|---|---------|------------------|--------|
| 1 | [LED board](01-led-board/) | Full flow: schematic, ERC, footprints, layout, routing, DRC, 3D view | Done, ERC and DRC clean |
| 2 | [555 timer blinker](02-555-blinker/) | Passive footprints, power flags, ground pour, silkscreen, Gerber and drill export | Done, ERC and DRC clean, Gerbers checked |
| 3 | [5 V buck converter](03-buck-converter/) | Reading a datasheet to pick parts, net classes for power traces, ground plane with stitching vias, Gerber and drill export | Done, ERC clean, DRC 0 errors, Gerbers checked, not built yet |
| 4 | [USB-C power breakout](04-usb-c-breakout/) | USB-C CC resistors, fuse and TVS protection, power net class, a via bridge, ground pour | Done, ERC and DRC clean, not built yet |
| 5 | [IMU breakout](05-imu-breakout/) | I2C pull-ups, decoupling placement, LGA footprint, design rules | Done, ERC and DRC clean, not built yet |

## Larger projects

| Project | What it is | Status |
|---------|------------|--------|
| [ESP32-C3 USB-C dev board](https://github.com/RomanWasil/esp32-c3-dev-board) | 2-layer dev board with USB-C, regulator, buttons and headers | Schematic done, ERC clean, layout next |
| [Machine health node](https://github.com/RomanWasil/machine-health-node) | 4-layer FPGA board for machine vibration monitoring | In progress: parts placed, routing not done |

Videos from the 25-day challenge are in [videos](videos/).
