# 16-Channel Switch Module

A 16-channel digital input module featuring 16 independent SPDT switches. Each channel provides a manually selectable logic state (LOW or HIGH) through its corresponding output pins.

## Overview

This project demonstrates a simple way to manually configure digital input signals using mechanical switches.

Each switch provides an independent channel that can be set to either LOW (0) or HIGH (1).

In one position, the common (COM) terminal is connected to GND through a 9.53 kΩ resistor. In the other position, it is connected directly to +5V.

The COM terminal of each switch is routed to its corresponding channel (1–16). Each channel is brought out through three separate pins, labeled A, B and C (e.g. 1A, 1B, 1C). This results in a total of 48 output pins.

## Electrical Specifications

Unless otherwise specified, this module operates at a supply voltage of 5V DC.

- Supply Voltage: 5V DC
- Number of Switches: 16
- Switch Type: SPDT
- Pull-down Resistance: 9.53 kΩ per channel
- Logic States: LOW (0) / HIGH (1)
- Number of Channels: 16
- Output Pins: 48 (A, B and C per channel)

**Note:** A resistor value of 9.53 kΩ was used because 10 kΩ resistors were not available. A standard 10 kΩ resistor can also be used without any practical issue for this application.

## Components

| Reference | Component   | Value   | Quantity |
| --------- | ----------- | ------- | -------: |
| SW1–SW16  | SPDT Switch |         |       16 |
| R1–R16    | Resistor    | 9.53 kΩ |       16 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Switch Position |    COM Connection   | Output State |
| :-------------: | :-----------------: | :----------: |
|    Position 1   | GND through 9.53 kΩ |    LOW (0)   |
|    Position 2   |         +5V         |   HIGH (1)   |

## Design

The schematic was created using KiCad.

The module consists of 16 independent SPDT switches. Each switch connects its common (COM) terminal to either GND through a 9.53 kΩ resistor or directly to +5V.

The COM terminal serves as the output of each switch and is routed to its corresponding channel.

Each of the 16 channels is connected to three separate output pins, labeled A, B and C. This provides 48 output connections in total.

This design allows 16 independent digital input signals to be manually configured as LOW or HIGH and made available through the corresponding output pins.

Project files are located in the [`design/`](design/) directory.

## Schematic

\<p align="center">   \<img src="images/schematic.png" width="600" alt="16-channel switch module schematic"> \</p>

## Images

\<table>   \<tr>     \<th>Circuit Detail 1\</th>     \<th>Circuit Detail 2\</th>   \</tr>   \<tr>     \<td>\<img src="images/circuit-detail-1.jpg" width="250" alt="Switch module circuit detail 1">\</td>     \<td>\<img src="images/circuit-detail-2.jpg" width="250" alt="Switch module circuit detail 2">\</td>   \</tr> \</table>

## Status

**Completed** – The module has been built and provides 16 independent manually configurable digital input channels with 48 output pins.
