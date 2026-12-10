# Configurable Clock

A configurable clock generator built using discrete electronic components, allowing the output frequency to be adjusted and the clock signal to be enabled or disabled.

## Overview

This project demonstrates the operation of a configurable clock generator constructed entirely from discrete electronic components.

The clock generator produces a clock signal with an adjustable output frequency. A potentiometer allows the clock speed to be varied, while a slide switch controls whether the clock signal is enabled or disabled.

The circuit has two power connections and one output:

**Power Connections:**
- **+5V:** Positive supply voltage.
- **GND:** Ground connection.

**Output:**
- **ClockOutput:** Generated clock signal.

The output frequency can be adjusted using the 10 kΩ potentiometer. The SPDT slide switch allows the clock signal to be enabled or disabled.

The circuit is implemented using three NPN transistors, resistors, a potentiometer, and an electrolytic capacitor.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

- **Supply Voltage:** 5V DC
- **Frequency Control:** 10 kΩ potentiometer
- **Clock Control:** SPDT slide switch (ON-ON)
- **Output:** Clock signal (CLK_OUT)

## Components

| Reference | Component                    | Value     | Quantity |
| --------- | ---------------------------- | --------- | -------: |
| Q1–Q3     | NPN Transistor               | BC549     |        3 |
| R1–R6     | Resistor                     | 1 kΩ      |        6 |
| R7        | Resistor                     | 10 kΩ     |        1 |
| RV1       | Potentiometer                | 10 kΩ     |        1 |
| C1        | Aluminum Electrolytic Capacitor | 100 µF / 35 V |     1 |
| SW1       | SPDT Slide Switch            | ON-ON     |        1 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Functionality

The clock generator produces a continuous clock signal with an adjustable frequency.

The potentiometer controls the timing of the circuit, allowing the output frequency to be varied.

The slide switch controls the clock operation, allowing the signal to be enabled or disabled.

## Design

The configurable clock is constructed using three BC549 NPN transistors and supporting passive components.

The potentiometer and capacitor form part of the timing network, allowing the clock frequency to be adjusted.

The SPDT slide switch provides control over the clock operation.

The schematic was created using KiCad.

Project files are located in the `design/` directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="600" alt="Configurable clock schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Overview</th>
    <th>Circuit Detail 1</th>
    <th>Circuit Detail 2</th>
    <th>Circuit Detail 3</th>
  </tr>
  <tr>
    <td><img src="images/circuit-overview.jpg" width="200" alt="Configurable clock overview"></td>
    <td><img src="images/circuit-detail-1.jpg" width="200" alt="Configurable clock detail 1"></td>
    <td><img src="images/circuit-detail-2.jpg" width="200" alt="Configurable clock detail 2"></td>
    <td><img src="images/circuit-detail-3.jpg" width="200" alt="Configurable clock detail 3"></td>
  </tr>
</table>

## Videos

The following GIFs demonstrate the clock generator operating at different output frequencies.

<table>
  <tr>
    <th>Fast Clock</th>
    <th>Slow Clock</th>
  </tr>
  <tr>
    <td align="center">
      <img src="videos/clock-fast-loop.gif" width="180" alt="Clock operating at a high frequency">
    </td>
    <td align="center">
      <img src="videos/clock-slow-loop.gif" width="180" alt="Clock operating at a low frequency">
    </td>
  </tr>
</table>

**Note:** The GIF recordings may have reduced visual quality due to the conversion process.

## Status

**Completed** – The configurable clock generator demonstrates adjustable clock frequency and manual clock control using discrete electronic components.</>