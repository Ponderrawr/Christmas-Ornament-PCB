# Christmas Ornament PCB

A solderable LED ornament I designed for my university's IEEE student branch holiday soldering event. One 80 mm circular PCB supports **two LED layout configurations** (DA and DC), each with its own set of footprint positions. Students populate one configuration, solder the components, and screw on a 3D-printed wreath faceplate.

<!-- assembled ornament photo -->
![Assembled ornament](docs/images/assembled_front.jpg)

## Two configurations, one board

The PCB has 12 LED footprints on 6 charlieplex addresses. Each address has two physical footprint positions:

- **DA (wreath):** DA1, DAC2, DA3, DA4, DAC5, DA6. LEDs arranged in a ring around the perimeter. This is the **primary and tested configuration** with a matching wreath faceplate.
- **DC (center):** DC1, DC3, DC4, DC6 plus the shared DAC2 and DAC5 sites. LEDs arranged toward the center of the board. This layout was explored but did not produce good results and is not recommended.

**Use one configuration only. Do not mix DA and DC positions.** The firmware works with either configuration since an empty footprint is just an open circuit.

<!-- bare PCB front showing DA and DC positions labeled -->
![PCB front](docs/images/pcb_front.jpg)

## Highlights

- **Single PCB, two designs:** 12 LED footprints but only **3 MCU pins**. Each charlieplex address has two footprints (one per design region), so either layout works with the same firmware.
- **ATtiny85 at 1 MHz** on two parallel CR2032 coin cells, with peripherals disabled and a true **power-down off mode (~0.1 uA)**.
- **Four modes on one button:** all-on, organic fade, wreath shimmer, off. The last lit mode is saved in EEPROM.
- **Software PWM over charlieplexing:** 32 brightness levels per LED, and only one LED is ever on at a time, which keeps peak current low.
- **Parametric 3D-printed front plate:** a Python script turns the board's LED and screw coordinates into a watertight STL with light-tuned thickness, back-side light pockets, and through-hole "berries."
- **Full assembly guide:** an 11-page illustrated step-by-step guide for students with no prior soldering experience (see `docs/assembly-guide.pdf`).

<!-- lit ornament in the dark showing LED glow through the plate -->
![Ornament lit](docs/images/assembled_lit.jpg)

## Repository layout

```
docs/
    01-design-decisions.md   Why charlieplexing, why ATtiny, power budget
    02-hardware.md           Schematic notes, charlieplex table, BOM, mechanical
    03-firmware.md           Architecture, modes, tuning knobs
    04-front-plates.md       Plate options explored, light-transmission design
    05-build-and-program.md  Assembly steps, flashing with a FabISP
    06-lessons-learned.md    Bugs hit during bring-up and how they were fixed
    assembly-guide.pdf       Illustrated student assembly guide (wreath/DA config)
    images/
firmware/                    PlatformIO project (VS Code)
hardware/                    Altium sources, Gerbers, BOM
plates/                      STL files + Python generators
```

## Quick start

1. **Order the PCB** using the Gerbers in `hardware/gerbers/`.
2. **Assemble** following `docs/assembly-guide.pdf` or `docs/05-build-and-program.md`.
3. **Flash the firmware:** open `firmware/` in VS Code with PlatformIO, connect a USBtiny-compatible programmer (I used a FabISP), and click Upload.
4. **Print a front plate** from `plates/` (100% infill, 0.12 mm layers, face up).

## Bill of materials (per board)

| Ref | Part | Description | Qty |
|---|---|---|---|
| -- | ATTINY85-20PU | 8-bit AVR MCU, DIP-8 | 1 |
| U0 | 8-pin DIP socket | IC socket for U0 | 1 |
| C0 | 100 nF ceramic | Decoupling cap, 5.08 mm pitch, THT | 1 |
| R1-R3 | CFM12JT240R | 240 ohm, 1/2 W resistor | 3 |
| SW0 | B3F-1000 | Tactile switch, SPST-NO, THT | 1 |
| DA* | WP7113ID | Red LED, 30 mA, THT (6 per config) | 6 |
| BT0, BT1 | 1059 | Coin cell holder, 20 mm, THT | 2 |
| -- | CR2032 | 3 V lithium coin cell | 2 |
| -- | 29311 | M3 pan head screw, slotted | 4 |
| -- | MHNZ-003 | M3 hex nut, zinc-plated | 4 |
| -- | Custom | 3D-printed wreath faceplate | 1 |

## Status

| Item | Status |
|---|---|
| PCB | Fabricated and working |
| Firmware (4 modes, sleep) | Working on hardware |
| Wreath plate (DA config) | Printed and used at event |
| DC config plate | Explored, not pursued |
| Assembly guide | Complete, 11 pages with photos |
| Event | Held at IEEE Penn State Harrisburg |

<!-- event photo showing students soldering -->
![Event](docs/images/event.jpg)

## Skills demonstrated

Schematic capture and PCB layout (Altium), low-power embedded C on bare AVR registers, charlieplex multiplexing, interrupt-driven input, hardware bring-up and debugging, DFM for hand assembly, parametric CAD in Python, BOM management and costing for a production run, writing a step-by-step assembly guide, and running the event.

## License

Firmware and scripts: MIT (see `LICENSE`). Hardware design files: CC BY-SA 4.0.
