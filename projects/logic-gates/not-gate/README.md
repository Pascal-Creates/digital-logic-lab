# NOT Gate

A simple NOT gate built using a general-purpose NPN transistor and two resistors.

## Overview

This project demonstrates the basic function of a NOT gate using discrete electronic components.

The output is always the opposite of the input.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

## Components

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| Q1 | NPN Transistor | General-purpose NPN | 1 |
| R1 | Resistor | 1 kΩ | 1 |
| R2 | Resistor | 10 kΩ | 1 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Input A | Output Y | LED |
|:---:|:---:|:---:|
| LOW (0) | HIGH (1) | ON |
| HIGH (1) | LOW (0) | OFF |

## Boolean Expression

Y = NOT A

## Design

The schematic was created using KiCad.

Project files are located in the [`design/`](design/) directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="400" alt="NOT gate schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Detail</th>
    <th>Input LOW – Output HIGH</th>
    <th>Input HIGH – Output LOW</th>
  </tr>
  <tr>
    <td><img src="images/circuit-detail.jpg" width="150" alt="NOT gate circuit detail"></td>
    <td><img src="images/output-high.jpg" width="250" alt="NOT gate with input LOW and output HIGH"></td>
    <td><img src="images/output-low.jpg" width="250" alt="NOT gate with input HIGH and output LOW"></td>
  </tr>
</table>

## Status

**Completed** – The circuit has been built and its NOT gate behavior has been demonstrated using an LED.
