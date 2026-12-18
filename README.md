# STM32 + MPU-6050 PCB (Altium, imported to KiCad)

A 4-layer STM32 development board designed in Altium Designer by following a YouTube STM32 PCB design tutorial, completed as a hands-on PCB design learning project. The Altium project was later imported into KiCad so the design can be viewed and shared without an Altium licence.

Tutorial followed: https://www.youtube.com/watch?v=PMEpQZ90f34

## Board

![Board, angled 3D view](docs/images/board-3d-angled.png)

![Board, top 3D view](docs/images/board-3d.png)

![PCB layout](docs/images/pcb-layout.png)

![Schematic](docs/images/schematic.png)

Full schematic PDF: [docs/Altium_STM32_PCB.pdf](docs/Altium_STM32_PCB.pdf)

## Features

- STM32F411CEU6 microcontroller with 24 MHz crystal oscillator
- MPU-6050 6-axis IMU (accelerometer + gyroscope) on I2C
- USB connector for power and communication
- SWD debug header for programming and debugging
- GPIO header broken out for expansion
- 3.3 V voltage regulator with decoupling capacitors
- Power and status LEDs
- Mounting holes and custom silkscreen logo

## PCB details

- 4-layer stackup: L1 Signal, L2 GND, L3 GND, L4 Signal
- Fully routed: 206 pads, 62 vias, 381 track segments, 27 nets, 0 unrouted
- Designed in Altium Designer, imported to KiCad 10 for viewing and sharing
- Gerber and drill files included in the `gerbers` folder

## What I learned

- Schematic capture for an STM32 system: power, crystal, reset, boot, SWD, USB
- Component placement and 4-layer routing with dedicated ground planes
- Decoupling capacitor placement close to MCU and sensor power pins
- Silkscreen, mounting holes, and board outline for a manufacturable board
- Importing an Altium project into KiCad, including layer mapping

## Notes

This was a learning project following the tutorial linked above, not a commercial product. A few 3D component models did not carry over in the Altium to KiCad import, so some parts show as plain blocks in the 3D view.
