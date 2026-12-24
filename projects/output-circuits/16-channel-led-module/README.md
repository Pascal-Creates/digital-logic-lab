# 16-Channel LED Module

A 16-channel LED output module featuring 16 independent LEDs. Each LED is connected to its corresponding input pin through an individual 1 kΩ current-limiting resistor. All LEDs share a common GND connection.

## Overview

This project demonstrates a simple way to visualize digital output signals using LEDs.

Each LED represents one independent channel and indicates the logic state of its corresponding input signal.

When a channel is driven HIGH, current flows through the corresponding resistor and LED to GND, causing the LED to illuminate. When the channel is LOW, the LED remains off.

Each of the 16 input pins controls one LED independently.

## Electrical Specifications

Unless otherwise specified, this module operates with 5V DC logic signals.

- Logic Voltage: 5V DC
- Number of Channels: 16
- Number of LEDs: 16
- Current-Limiting Resistance: 1 kΩ per LED
- LED Configuration: Common GND
- Input States: LOW (0) / HIGH (1)
- Input Pins: 16

## Components

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| LED1–LED16 | LED | | 16 |
| R1–R16 | Resistor | 1 kΩ | 16 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Input State | LED State |
|:---:|:---:|
| LOW (0) | OFF |
| HIGH (1) | ON |

## Design

The schematic was created using KiCad.

The module consists of 16 independent LED circuits. Each input pin is connected to its corresponding LED through an individual 1 kΩ current-limiting resistor.

The cathode of each LED is connected to a common GND connection.

Each of the 16 input channels controls one LED independently. This allows 16 digital output signals to be visually monitored simultaneously.

Project files are located in the [`design/`](design/) directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="600" alt="16-channel LED module schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Detail 1</th>
    <th>Circuit Detail 2</th>
  </tr>
  <tr>
    <td><img src="images/circuit-detail-1.jpg" width="250" alt="LED module circuit detail 1"></td>
    <td><img src="images/circuit-detail-2.jpg" width="250" alt="LED module circuit detail 2"></td>
  </tr>
</table>

## Status

**Completed** – The module has been built and provides 16 independent LED indicators for visualizing digital output signals.