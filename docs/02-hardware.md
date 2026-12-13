# 2. Hardware

![Schematic](images/schematic.png)

## Overview
- 80 mm diameter circular PCB with a hanging tab at 12 o'clock
- ATtiny85-20PU (DIP-8) in an 8-pin DIP socket
- Two coin cell holders (BT0, BT1) for CR2032 cells in parallel, with a 100 nF decoupling cap (C0) on VCC
- 12 LED footprints (WP7113ID, red) on 6 charlieplex addresses across two layout configurations (DA and DC)
- R1-R3: 240 ohm (CFM12JT240R, 1/2 W), one series resistor per charlieplex pin
- SW0: B3F-1000 tactile switch on PB3, active low with internal pullup
- 4x M3 mounting holes for the front plate (29311 pan head screws + MHNZ-003 hex nuts)

## LED configurations

The board has two sets of LED positions. Use one set only.

| Config | Positions | Layout | Status |
|---|---|---|---|
| **DA (wreath)** | DA1, DAC2, DA3, DA4, DAC5, DA6 | Ring around the perimeter | Primary, tested, faceplate available |
| DC | DC1, DC3, DC4, DC6 + shared DAC2, DAC5 | Toward the center | Explored, not recommended |

DAC2 and DAC5 are shared between both configurations.

## Pinout
| ATtiny85 pin | Port | Function |
|---|---|---|
| 5 | PB0 | Charlieplex line 0 (also ISP MOSI) |
| 6 | PB1 | Charlieplex line 1 (also ISP MISO) |
| 7 | PB2 | Charlieplex line 2 (also ISP SCK) |
| 2 | PB3 | Mode button (internal pullup, active low) |
| 1 | PB5 | RESET (ISP) |
| 8 / 4 | VCC / GND | Coin cells (parallel) |

## Charlieplex address table
| LED | HIGH | LOW | Hi-Z |
|---|---|---|---|
| 0 | PB0 | PB1 | PB2 |
| 1 | PB1 | PB0 | PB2 |
| 2 | PB1 | PB2 | PB0 |
| 3 | PB2 | PB1 | PB0 |
| 4 | PB0 | PB2 | PB1 |
| 5 | PB2 | PB0 | PB1 |

## Mechanical coordinates (origin = board center, mm)
**Wreath LEDs (DA config):** (16.256, 19.939), (28.575, -0.762), (16.129, -22.987), (-16.383, -22.987), (-28.575, -1.016), (-16.129, 20.066)

**Mounting holes (M3):** (-25.781, 25.654), (-25.781, -25.781), (25.654, 25.654), (25.527, -25.781)

How the board center was recovered after the reference circle got deleted: I took three points on the board outline and intersected the perpendicular bisectors, which gave a radius of 39.944 mm that agreed from all three points.

## Bill of materials (per board)

| Ref | Part Number | Description | Qty |
|---|---|---|---|
| U0 | ATTINY85-20PU | 8-bit AVR MCU, 8 KB flash, DIP-8 | 1 |
| -- | 8-pin DIP socket | IC socket for U0 | 1 |
| C0 | 100 nF ceramic | Decoupling cap, 5.08 mm pitch, THT | 1 |
| R1-R3 | CFM12JT240R | 240 ohm, 1/2 W resistor | 3 |
| SW0 | B3F-1000 | Tactile switch, SPST-NO, 50 mA, 24 V, THT | 1 |
| DA* / DC* | WP7113ID | Red LED, 30 mA, 80 mW, THT | 6 |
| BT0, BT1 | 1059 | Coin cell holder, 20 mm, THT | 2 |
| -- | CR2032 | 3 V lithium coin cell | 2 |
| -- | 29311 | M3 pan head screw, slotted | 4 |
| -- | MHNZ-003 | M3 hex nut, zinc-plated | 4 |
| -- | Custom | 3D-printed wreath faceplate | 1 |
