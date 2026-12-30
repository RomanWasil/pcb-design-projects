# IMU breakout board (LSM6DSO)

A 20 x 18 mm two-layer KiCad board that brings an LSM6DSO accelerometer and gyroscope out to a 5-pin header over I2C. Project 5 in a series of practice boards leading up to the [machine health node](https://github.com/RomanWasil/machine-health-node).

![3D view](3d-view.png)

## Circuit

![Schematic](schematic.png)

| Ref | Part | Footprint |
|-----|------|-----------|
| U1 | LSM6DSO 6-axis IMU | LGA-14, 3 x 2.5 mm, 0.5 mm pitch |
| C1, C2 | 100 nF decoupling, one each for VDDIO and VDD | C_0603 |
| R1, R2 | 4.7 kOhm I2C pull-ups on SDA and SCL | R_0603 |
| J1 | 5-pin header: 3V3, GND, SDA, SCL, INT1 | PinHeader_1x05_P2.54mm_Vertical |

## Design decisions

- **I2C mode.** CS is tied to 3V3.
- **Address 0x6A.** SDO/SA0 is tied to ground.
- **Unused pins.** SDx and SCx go to ground. OCS_Aux, SDO_Aux and INT2 are left unconnected.
- **Decoupling.** A capacitor sits next to each power pin.
- **SCL on the back layer.** A via takes it under the SDA track.
- **Ground pour on both layers**, with vias at the ground pins.
- **Clearance rule 0.15 mm.** The footprint's own pads are 0.15 to 0.175 mm apart, so the 0.2 mm default flagged them. 0.15 mm is above JLCPCB's 5 mil (0.127 mm) spacing for 1 oz two-layer boards.

![Layout](layout.png)

## Checks

- ERC: 0 errors (warnings on the grounded SDO/SA0 and SDx pins)
- DRC: 0 errors, 0 warnings, 0 unconnected items, 0 schematic parity problems
- Not fabricated, not tested

## Known limitations

- The schematic symbol is KiCad's LSM6DSM (same pin layout) with the value set to LSM6DSO. The footprint still needs checking against the LSM6DSO datasheet before ordering.
- No level shifting, so it is for 3.3 V logic only.
- No mounting holes. Board stress and mounting affect vibration readings, so a version for real measurements should add them.

Made with KiCad 10.
