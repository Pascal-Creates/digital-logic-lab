# NOR Gate

A simple NOR gate built using a general-purpose NPN transistor and three resistors.

## Overview

This project demonstrates the basic function of a NOR gate using discrete electronic components.

The output is HIGH only when both inputs are LOW. If at least one input is HIGH, the output is LOW.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

## Components

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| Q1 | NPN Transistor | General-purpose NPN | 1 |
| R1 | Resistor | 1 kΩ | 1 |
| R2–R3 | Resistor | 10 kΩ | 2 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Input A | Input B | Output Y | LED |
|:---:|:---:|:---:|:---:|
| LOW (0) | LOW (0) | HIGH (1) | ON |
| LOW (0) | HIGH (1) | LOW (0) | OFF |
| HIGH (1) | LOW (0) | LOW (0) | OFF |
| HIGH (1) | HIGH (1) | LOW (0) | OFF |

## Boolean Expression

Y = NOT (A OR B)

## Design

The schematic was created using KiCad.

Project files are located in the [`design/`](design/) directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="400" alt="NOR gate schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Detail</th>
    <th>Both Inputs LOW – Output HIGH</th>
    <th>At Least One Input HIGH – Output LOW</th>
  </tr>
  <tr>
    <td><img src="images/circuit-detail.jpg" width="150" alt="NOR gate circuit detail"></td>
    <td><img src="images/output-high.jpg" width="250" alt="NOR gate with both inputs LOW and output HIGH"></td>
    <td><img src="images/output-low.jpg" width="250" alt="NOR gate with at least one input HIGH and output LOW"></td>
  </tr>
</table>

## Status

**Completed** – The circuit has been built and its NOR gate behavior has been demonstrated using an LED.
