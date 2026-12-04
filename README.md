# dsPIC33CK Nano

An open-hardware breadboard board for the Microchip **dsPIC33CK256MC005**
(100 MIPS dsPIC DSC), with an **Arduino-compatible core** and a **38-lab course**
(30 main labs + 8 peripheral labs), in English and Thai.

<p align="center">
  <img src="docs/images/board_photo_top.jpg" width="80%" alt="dsPIC33CK Nano prototype, top view: dsPIC33CK256MC005 in the middle, USB-C on the left, RESET and USER buttons, ICSP and UART headers on the right">
</p>
<p align="center">
  <img src="docs/images/board_photo_angle_right.jpg" width="49%" alt="dsPIC33CK Nano prototype seen from the USB-C end">
  <img src="docs/images/board_photo_angle_left.jpg" width="49%" alt="dsPIC33CK Nano prototype seen from the header end, with the ICSP and UART pins">
</p>
<p align="center"><sub>The first rev A prototype, built and tested with the labs.</sub></p>

## 📘 Lab manuals

**Start here → [microchipthailand.github.io/dspic33ck-nano](https://microchipthailand.github.io/dspic33ck-nano/)**: all manuals on one page.

| Manual | English | ภาษาไทย |
|---|---|---|
| 🆕 **Peripheral labs 31-38**: the special hardware of the dsPIC33CK256MC005 | [**Open the peripheral labs**](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html) | [**เปิดคู่มือ peripheral ภาษาไทย**](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs_TH.html) |
| **Main labs 01-30**: Basics, Advanced, Application | [**Open the lab manual**](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Labs.html) | [**เปิดคู่มือภาษาไทย**](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Labs_TH.html) |
| **Board pinout**: every pin and Arduino function | [Pinout page](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Pinout.html) | |

### 🆕 New in v1.0.3: tested on the first prototype board

- Lab 12 (UART interrupts): 64-byte ring buffers, as tested on the board.
- Lab 13 (software serial): fixed a stop bit that was too short when bytes were sent back to back.
- Schematic: wider dsPIC33CK256MC005 symbol, no overlapping text.
- Photos of the board, and how to upload over J5 (see Quick start).

### New in v1.0.2: peripheral labs 31-38

| Lab | Topic | What you build |
|---|---|---|
| [Lab 31](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab31) | Analog comparator | CMP1 + DAC threshold, hysteresis, edge counter, a SAR ADC built from DAC + comparator |
| [Lab 32](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab32) | Peripheral Pin Select | move a PWM and an interrupt input between pins at run time, virtual pins, IOLOCK |
| [Lab 33](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab33) | Peripheral Trigger Generator | a step program that blinks the LED, reacts to the button and makes 1 kHz with zero CPU time |
| [Lab 34](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab34) | CRC engine | CRC-8/16/32 self-test, speed against software, Modbus frame check, flash fingerprint |
| [Lab 35](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab35) | Deadman Timer | instruction-count watchdog with a window: too late, too early and wrong key are caught |
| [Lab 36](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab36) | DSP math | Q15, 40-bit accumulators, MAC, FIR benchmark, RMS, Goertzel DTMF decoder |
| [Lab 37](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab37) | Six-channel PWM | 6 independent channels at 2.5 ns plus dithering, 6-phase interleave, breathing LEDs |
| [Lab 38](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Peripheral_Labs.html#lab38) | Advanced 12-bit ADC | all 22 channels, 6-12 bit, timer/PWM triggers, compare window, oversampling, AVDD from the band gap |

Each peripheral lab keeps the hardware driver in its own `.h` tab, so the `.ino` stays short.
In the Arduino IDE, find them under *File → Examples → dsPIC33CK_Nano_Peripherals*.

<p align="center">
  <img src="docs/images/top3d.png" height="360" alt="Top view">
  <img src="docs/images/bot3d.png" height="360" alt="Bottom view">
</p>

### All labs

The main labs go from *Basics* (Blink, Serial, ADC, PWM, I2C, SPI) through *Advanced*
(interrupts, timers, DMA, DAC, flash EEPROM, RTOS, watchdog) to *Application*
(data logger, GPS, WS2812B, OLED, Modbus RS485, LIN, CAN, 10BASE-T1S, line-follower
robot, PID temperature control). The *peripheral labs* 31-38 then cover the
hardware that makes this chip special: analog comparator, Peripheral Pin Select,
Peripheral Trigger Generator, CRC engine, Deadman Timer, DSP math, six-channel PWM
and the full 12-bit ADC. Every lab has objectives, background theory, a
parts list, a wiring diagram, steps, expected output, a code walk-through,
exercises and troubleshooting.

<sub>If the links above do not open, the pages are also in the repo:
[`arduino/dsPIC33CK_Nano_Labs.html`](arduino/dsPIC33CK_Nano_Labs.html) ·
[`arduino/dsPIC33CK_Nano_Labs_TH.html`](arduino/dsPIC33CK_Nano_Labs_TH.html) ·
[`arduino/dsPIC33CK_Nano_Peripheral_Labs.html`](arduino/dsPIC33CK_Nano_Peripheral_Labs.html) ·
[`arduino/dsPIC33CK_Nano_Peripheral_Labs_TH.html`](arduino/dsPIC33CK_Nano_Peripheral_Labs_TH.html) ·
[`arduino/dsPIC33CK_Nano_Pinout.html`](arduino/dsPIC33CK_Nano_Pinout.html)
(download, then open in a browser).</sub>

## 📌 Board pinout

<p align="center">
  <img src="docs/images/pinout.png" width="100%" alt="dsPIC33CK Nano pinout: J2 on the left, J3 on the right, USB-C at the top">
</p>

Left header **J2**, right header **J3**, both numbered from the USB-C end. The rows
are 0.9" apart, so the board straddles a standard breadboard. Use the Arduino
names (`D5`, `A2`, ...) in sketches.

| Function | Arduino pin | Chip pin | Header |
|---|---|---|---|
| Power out | 3V3 (250 mA) / 5V (USB) | – | J3-1 / J2-1 |
| GND | – | – | J2-2, J3-2 |
| `LED_BUILTIN` (active low) | D34 | RC13 | J2-11 |
| `BUTTON_BUILTIN` (LOW = pressed) | D33 | RC12 | J2-10 |
| `Serial` TX / RX (115200) | D31 / D32 | RC10 / RC11 | J3-4 / J3-3, and UART header J5 |
| I2C `Wire` SDA / SCL | D14 / D13 | RB9 / RB8 | J3-7 / J3-8 |
| SPI SCK / MOSI / MISO / SS | D25 / D26 / D29 / D30 | RC4 / RC5 / RC8 / RC9 | J3-6 / J3-5 / J3-14 / J3-13 |
| `analogWrite()` PWM | D5 / D6 / D7 / D8 | RB0 / RB1 / RB2 / RB3 | J3-21 / J3-20 / J3-17 / J3-16 |
| Analog inputs A0–A4 | A0–A4 (D0–D4) | RA0–RA4 | J2-15 … J2-19 |
| Programming (PICkit / SNAP) | – | MCLR, PGD3 = RB5, PGC3 = RB6 | ICSP header J4 |

All I/O is 3.3 V. Full table with every pin and alternate function: [pinout page](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Pinout.html).

| | |
|---|---|
| MCU | dsPIC33CK256MC005-I/PT, 256 KB flash, 24 KB RAM, internal FRC + PLL (no crystal) |
| Power | USB-C (power only) → MCP1703A 3.3 V LDO |
| Board | 31.4 × 74.5 mm, 2 layers, 2 × 22-pin headers 0.9" apart (fits a breadboard) |
| I/O | user LED RC13, user button RC12, reset button, ICSP header J4 (PICkit/SNAP), UART header J5 |
| Software | Arduino IDE / arduino-cli platform, serial bootloader, 38 example labs (30 + 8 peripheral labs) |

> **Status:** ERC/DRC clean, Gerbers generated, all labs compile and many were
> checked in the MPLAB simulator. **The board has not been built or tested on
> real hardware yet.**

## Repository layout

```
arduino/                       Arduino-compatible platform + labs + docs
  hardware/dspicnano/dspic33ck/  copy this into <sketchbook>/hardware/
  dsPIC33CK_Nano_Labs.html       step-by-step lab guide with wiring diagrams (Labs 01-30)
  dsPIC33CK_Nano_Peripheral_Labs.html  peripheral lab guide (Labs 31-38), _TH = Thai
  dsPIC33CK_Nano_Pinout.html     pinout page
  tools/                         doc / wiring-diagram generators and checks
pcb/
  kicad/                         KiCad 10 project (schematic, routed PCB, BOM, reports)
  scripts/                       Python generators (design.py = parts and nets)
  fabrication/                   Gerbers + drill (zip ready for the fab), BOM, pick-and-place, PDFs
bootloader-host/                Windows GUI + CLI to program MPLAB X / VS Code builds over the J5 serial bootloader
docs/images/                   renders and pinout image used in this README
LICENSE  NOTICE.md  LICENSES/  licensing and third-party notices
```

## Quick start (Arduino)

1. Install **MPLAB XC-DSC v4.00+** (the free edition is enough) and **MPLAB X**
   (it provides IPE for PICkit uploads) from microchip.com.
2. In the Arduino IDE, open *File → Preferences → Additional boards manager URLs*
   and add:
   ```
   https://raw.githubusercontent.com/microchipthailand/dspic33ck-nano/main/package_dspicnano_index.json
   ```
3. Open *Tools → Board → Boards Manager*, search **dsPIC33CK Nano**, and click
   **Install**. The dsPIC33CK device packs are installed with it.
   (If you are developing the core, copy `arduino/hardware/` into your sketchbook
   instead. Do not use both methods at once.)
4. Pick *Tools → Board → dsPIC33CK Nano (dsPIC33CK256MC005)*, then open
   *File → Examples → dsPIC33CK_Nano → Lab01_Blink* and upload it over a PICkit on J4.
5. **Upload over J5 (no PICkit).** Once the bootloader is burned (*Tools → Burn Bootloader*
   with a PICkit on J4, one time only), sketches can be uploaded through a 3.3 V USB-serial
   adapter on **J5**: adapter RX → J5-2, adapter TX → J5-3, GND → J5-4.
   In *Tools*, set **Bootloader: Serial over J5 (UART 115200)**,
   **Programmer: Serial Bootloader (UART)** and the adapter's **Port**, then click Upload.

<p align="center">
  <img src="docs/images/fw_upload_ide_settings.png" width="62%" alt="Arduino IDE Tools menu: Board dsPIC33CK Nano (dsPIC33CK256MC005), Port COM9, Bootloader Serial over J5 (UART 115200), Clock 100 MIPS, Programmer Serial Bootloader (UART)">
  <img src="docs/images/fw_upload_j5_wiring.jpg" width="33%" alt="dsPIC33CK Nano connected to a USB-serial adapter through the J5 UART header">
</p>
<p align="center"><sub>Left: Arduino IDE settings for serial upload. Right: the board on a USB-serial adapter through J5.</sub></p>

More detail: [`arduino/README.md`](arduino/README.md) and the [lab manual](https://microchipthailand.github.io/dspic33ck-nano/arduino/dsPIC33CK_Nano_Labs.html).

## MPLAB X / VS Code (no Arduino)

[`bootloader-host/`](bootloader-host/README.md) lets you program applications built in
**MPLAB X** or **VS Code** (XC-DSC) through the same serial bootloader on **J5**, with no PICkit after
the first bootloader burn. It has a Windows GUI (`NanoBootloader.exe`) and a command-line tool
(`nanobl.exe`) for the MPLAB X post-build step and VS Code tasks. It also has the app linker script,
a soft-entry helper and the ready template project `examples/NanoBlink_BL.X`. Nothing has to be installed: it
runs on the .NET Framework that comes with Windows.

## Ordering the PCB

Upload `pcb/fabrication/dspic33ck_nano_gerbers.zip` to any PCB fab. Use these
settings: 2 layers, 1.6 mm, red mask, HASL. The full spec is in
[`pcb/fabrication/README.txt`](pcb/fabrication/README.txt).

> The top silkscreen has a Microchip logo. Remove it before selling boards; see
> [`NOTICE.md`](NOTICE.md).

## License

- This repository (Arduino core, variant, bootloader, labs, docs, PCB design):
  **MIT**, see [`LICENSE`](LICENSE).
- Microchip linker scripts: Apache-2.0 ([`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)).

## Trademarks

This is an independent, Arduino-compatible project. It is not affiliated with or
endorsed by Arduino SA. "Arduino" is a trademark of Arduino SA. Microchip,
dsPIC, MPLAB, PICkit and Curiosity are trademarks of Microchip Technology Inc.
