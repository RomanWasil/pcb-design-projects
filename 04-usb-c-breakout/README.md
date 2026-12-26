# USB-C power breakout board

A 30 x 20 mm two-layer KiCad board that takes 5 V from a USB-C charger or port and brings it out on a 2-pin header, with a resettable fuse and a TVS diode for protection. Project 4 in a series of practice boards leading up to the [machine health node](https://github.com/RomanWasil/machine-health-node).

![3D view](3d-view.png)

## Circuit

The charger does not switch on 5 V until it sees a 5.1 kOhm resistor from a CC pin to ground. Then power flows from VBUS through the fuse to the header.

![Schematic](schematic.png)

| Ref | Part | Footprint |
|-----|------|-----------|
| J1 | USB-C receptacle, power only | USB_C_Receptacle_GCT_USB4125-xx-x_6P_TopMnt_Horizontal |
| R1, R2 | 5.1 kOhm, CC pull-downs | R_0805, hand solder |
| F1 | 500 mA resettable fuse (polyfuse) | Fuse_1206, hand solder |
| D1 | 5 V TVS diode, bidirectional symbol | D_SMA |
| J2 | 2-pin header: pin 1 is 5 V, pin 2 is GND | PinHeader_1x02_P2.54mm_Vertical |

## Design decisions

- **One resistor per CC pin.** The plug can go in either way up, and sharing a resistor can stop the charger from detecting the board correctly.
- **TVS after the fuse.** A lasting overvoltage draws its current through the fuse, which then limits it. The tradeoff is that the TVS sits further from the connector.
- **B9 to A9 on the back layer.** The two VBUS pads sit either side of the CC traces, so they are joined through two vias.
- **Ground pour on both layers.**

## Trace width

VBUS and 5V use a "Power" net class at 0.5 mm; the CC traces use the 0.2 mm default. The fuse is rated to hold 500 mA. The IPC-2221 estimate for an outer 1 oz trace at 500 mA with a 10 C temperature rise is about 0.12 mm, so 0.5 mm has plenty of margin. 1.0 mm was the first choice but was too wide for the narrow connector pads.

![Top copper and silkscreen from the exported Gerbers](layout.png)

## Checks

- ERC: 0 errors, 0 warnings
- DRC: 0 errors, 0 warnings, 0 unconnected items, 0 schematic parity problems
- Top copper and silkscreen rendered from the Gerbers, and drill files read through
- Not fabricated, not tested

## Known limitations

- The exact fuse and TVS part numbers are not chosen, so their footprints and ratings need checking against datasheets before ordering.
- The board does not read how much current the source offers. Treat it as a 500 mA supply.
- A polyfuse reacts slowly and its trip current is well above its hold current.
- No power LED and no mounting holes.

Made with KiCad 10.
