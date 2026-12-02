# Autonomous Robot – Embedded C++ on AVR

Firmware for a small autonomous robot built on an **ATmega324PA microcontroller (8 MHz)**, written in bare-metal C++ with no OS and no Arduino libraries. The robot scans its surroundings with an infrared distance sensor, finds the posts placed around it, computes the **convex hull** of their positions, and sends a drawing of the result as an **SVG file over UART/USB** to a PC.

Built in a team of two.

<p align="center">
  <img src="exec/3536.svg" width="600" alt="SVG map produced by the robot: detected posts, their convex hull and its area"/>
  <br/><sub>Actual output: the map the robot drew and sent over UART (posts found, convex hull in green, enclosed area).</sub>
</p>

## Features

- **Post detection**: reads the IR distance sensor through the on-chip ADC while rotating and moving in orthogonal and diagonal directions (state machine: `ORTHOGONAL → DIAGONAL → FOUND / LOST → WAIT`)
- **Geometry on the microcontroller**: stores post coordinates, computes their convex hull with the **Jarvis march (gift wrapping)** and the enclosed area with the shoelace formula, all on-device
- **Persistence**: saves the map to external **I²C EEPROM** so it survives a power cycle
- **PC transfer**: generates an SVG and streams it over **UART** with start/end bytes and a CRC check; a Python script on the PC rebuilds the `.svg` file
- **Feedback**: bicolor LED states and PWM-generated sounds; two push buttons handled with **external interrupts**

## Hardware abstraction library (`lib_dir/`)

A reusable static library written from scratch, one class per peripheral:

| Class | Responsibility |
|---|---|
| `Wheel` / `Navigation` | PWM motor control, turning and straight-line moves |
| `Timer` | Timer1 compare-match interrupts for timing and blinking |
| `Communication` | UART init and transmit/receive |
| `Led`, `Sound`, `Button` | LED colors, PWM tones, interrupt-driven buttons |
| `Interpretor` / `InstructionUploader` | Small bytecode interpreter: load a program into EEPROM over UART and run it |
| `Point` | 2-D position/orientation tracking |

## Build & flash

Requires `avr-gcc`, `avr-libc` and `avrdude`.

```bash
cd lib_dir && make          # build the static library
cd ../exec && make install  # compile and flash the robot
python3 reception_svg.py <TEAM_NUMBER>   # on the PC: receive the drawing
```

---
C++ · AVR · bare-metal · interrupts · PWM · ADC · UART · I²C
