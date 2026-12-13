# 1. Design decisions

## Goals
- A fun, ~10-minute solder build for students, with the satisfying payoff of LEDs lighting up when they finish
- One PCB that supports two layout themes via separate footprint positions
- A long, quiet twinkle on coin cells (no sound)
- As few student-soldered SMD parts as possible

## Analog vs. microcontroller
I started out wanting a fully analog circuit: a fast 555 as a PWM carrier, with slow per-LED RC networks biasing a transistor on each LED to make independent fades. I rejected it because:

| | Analog (555 + RC per LED) | ATtiny85 |
|---|---|---|
| Parts per LED | ~5 (NPN, 2R, C, LED) | 1 LED (plus 1 shared R per pin) |
| Idle current | 555 always running, ~100-300 uA | Power-down sleep ~0.1 uA |
| Effects | Fixed by component values | Any pattern, changeable in firmware |
| Off mode | Needs a switch | Sleep on a button press |

The ATtiny85 wins on part count, b# 1. Design decisions

## Goals
- A fun, ~10-minute solder build for students, with the satisfying payoff of LEDs lighting up when they finish
- One PCB that supports two layout themes via separate footprint positions
- A long, quiet twinkle on coin cells (no sound)
- As few student-soldered SMD parts as possible

## Analog vs. microcontroller
I started out wanting a fully analog circuit: a fast 555 as a PWM carrier, with slow per-LED RC networks biasing a transistor on each LED to make independent fades. I rejected it because:

| | Analog (555 + RC per LED) | ATtiny85 |
|---|---|---|
| Parts per LED | ~5 (NPN, 2R, C, LED) | 1 LED (plus 1 shared R per pin) |
| Idle current | 555 always running, ~100-300 uA | Power-down sleep ~0.1 uA |
| Effects | Fixed by component values | Any pattern, changeable in firmware |
| Off mode | Needs a switch | Sleep on a button press |

The ATtiny85 wins on part count, battery life, and flexibility. Students never see the MCU; they solder LEDs and a button.

## Charlieplexing on 3 pins
3 pins give 3 x 2 = **6 independently addressable LEDs**. Each address has **two footprints** on the PCB (one DA, one DC), which is how one board supports two configurations. Students populate only the 6 positions for their chosen layout, and an empty footprint is just an open circuit, so the firmware doesn't need to know which configuration is fitted.

The DA (wreath) configuration places LEDs around the perimeter: DA1, DAC2, DA3, DA4, DAC5, DA6. The DC configuration places LEDs toward the center: DC1, DC3, DC4, DC6 plus the shared DAC2 and DAC5. The DA wreath is the primary and tested configuration. The DC layout was explored but did not produce satisfactory results.

Considered and rejected: 4 pins (12 LEDs, which would need a 4th pin and blur together on an 80 mm ornament) and a CD4017 counter (incompatible with fast PWM fading).

That leaves PB3 for the mode button, and PB4 and PB5 (RESET) free.

## Current limiting
Every charlieplex path is HIGH pin -> R -> LED -> R -> LOW pin, so the resistance is split across two resistors with one per pin.

Actual resistor used: **240 ohm per pin** (CFM12JT240R, 1/2 W). Total path resistance is 480 ohm.

Design calculation (red LED, Vf ~ 1.8 V, 3.0 V cell):

```
I = (3.0 - 1.8) / 480 ohm = 2.5 mA per LED
```

This is lower than the original 5 mA target, which extends battery life. As the cells sag toward ~2.2 V, the current falls but red LEDs keep glowing. Blue and white LEDs (Vf ~ 3 V) would go dark, which is why this design uses red LEDs.

## Power budget
- MCU active at 1 MHz: roughly 0.3-0.5 mA (estimate)
- LEDs: only one is ever on at a time, at ~2.5 mA peak. The average depends on mode and brightness, estimated at 1-2.5 mA in all-on mode
- Off mode: ~0.1 uA, so shelf life is effectively the battery's own shelf life
- Two CR2032 cells in parallel (~450 mAh combined capacity)

With two cells in parallel the continuous all-on runtime is estimated in the range of several days. The off mode makes this a non-issue for an ornament that gets switched on in the evenings.

Current draw was not measured with a meter. The estimates above are based on datasheet values and the duty cycle of the software PWM.attery life, and flexibility. Students never see the MCU; they solder LEDs and a button.

## Charlieplexing on 3 pins
3 pins give 3 x 2 = **6 independently addressable LEDs**. Each address has **two footprints** on the PCB (one DA, one DC), which is how one board supports two configurations. Students populate only the 6 positions for their chosen layout, and an empty footprint is just an open circuit, so the firmware doesn't need to know which configuration is fitted.

The DA (wreath) configuration places LEDs around the perimeter: DA1, DAC2, DA3, DA4, DAC5, DA6. The DC configuration places LEDs toward the center: DC1, DC3, DC4, DC6 plus the shared DAC2 and DAC5. The DA wreath is the primary and tested configuration. The DC layout was explored but did not produce satisfactory results.

Considered and rejected: 4 pins (12 LEDs, which would need a 4th pin and blur together on an 80 mm ornament) and a CD4017 counter (incompatible with fast PWM fading).

That leaves PB3 for the mode button, and PB4 and PB5 (RESET) free.

## Current limiting
Every charlieplex path is HIGH pin -> R -> LED -> R -> LOW pin, so the resistance is split across two resistors with one per pin.

Actual resistor used: **240 ohm per pin** (CFM12JT240R, 1/2 W). Total path resistance is 480 ohm.

Design calculation (red LED, Vf ~ 1.8 V, 3.0 V cell):

```
I = (3.0 - 1.8) / 480 ohm = 2.5 mA per LED
```

This is lower than the original 5 mA target, which extends battery life. As the cells sag toward ~2.2 V, the current falls but red LEDs keep glowing. Blue and white LEDs (Vf ~ 3 V) would go dark, which is why this design uses red LEDs.

## Power budget
- MCU active at 1 MHz: roughly 0.3-0.5 mA (estimate)
- LEDs: only one is ever on at a time, at ~2.5 mA peak. The average depends on mode and brightness, estimated at 1-2.5 mA in all-on mode
- Off mode: ~0.1 uA, so shelf life is effectively the battery's own shelf life
- Two CR2032 cells in parallel (~450 mAh combined capacity)

With two cells in parallel the continuous all-on runtime is estimated in the range of several days. The off mode makes this a non-issue for an ornament that gets switched on in the evenings.

Current draw was not measured with a meter. The estimates above are based on datasheet values and the duty cycle of the software PWM.
