# 5. Build and program

A full illustrated assembly guide for the wreath (DA) configuration is available in `docs/assembly-guide.pdf`. The guide covers kit check, LED placement, soldering technique, component installation, testing, and final assembly with photos for every step.

## Assembly summary (wreath / DA config)

1. **Check your kit:** PCB, 2 battery holders, 6 red LEDs, 1 IC socket, 1 pushbutton, 1 ATtiny85 (pre-programmed), 3 resistors (240 ohm), 2 CR2032 cells, 4 screws and 4 nuts, wreath faceplate
2. **Populate the DA positions only:** DA1 (upper right), DAC2 (right), DA3 (lower right), DA4 (lower left), DAC5 (left), DA6 (upper left). Leave DC1, DC3, DC4, DC6 empty. Do not mix DA and DC.
3. **LED polarity:** long lead (anode) goes in the square pad marked +. Check each position since charlieplexed LEDs face different directions.
4. **Solder LEDs** from the reverse side. Seat each LED flush, tack one lead, check alignment, solder the second lead, then trim.
5. **Install IC socket** (U0) on the component side. Align the notch toward C0.
6. **Install battery holders** (BT0, BT1) on the component side, + at the top.
7. **Install pushbutton** (SW0) on the component side.
8. **Install resistors** R1, R2, R3 (240 ohm, no polarity).
9. **Insert ATtiny85** into the socket. Align the notch and pin-1 dot with the socket notch (toward C0, upper left with hanging hole at top).
10. **Trim the LED face** so the faceplate sits flat.
11. **Install coin cells:** CR2032, positive (+) side up in each holder.
12. **Test:** press the pushbutton. All six perimeter LEDs should light or cycle.
13. **Attach faceplate** with four M3 screws and nuts.

## Flashing the ATtiny85
**Tools:** VS Code + PlatformIO extension, and a FabISP (USBtiny firmware) programmer.

1. **Driver (Windows):** run [Zadig](https://zadig.akeo.ie/), enable *Options > List All Devices*, select **FabISP**, and install **libusb-win32**
2. Open the `firmware/` folder in VS Code. PlatformIO detects `platformio.ini`
3. Wire ISP: MOSI to PB0, MISO to PB1, SCK to PB2, RST to PB5, VCC, GND
4. Click **Upload**. USBtiny doesn't use a COM port
5. If you get "initialization failed," uncomment `upload_flags = -B32` in `platformio.ini`

Take the coin cells out if the programmer supplies 5 V to the target. LEDs on PB0-PB2 flickering during programming is normal.
