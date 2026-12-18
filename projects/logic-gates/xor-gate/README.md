# XOR Gate

A XOR gate built using discrete NPN transistors and resistors, consisting of four NOR gates and one NOT gate.

## Overview

This project demonstrates the basic function of an XOR gate using discrete electronic components.

The output is HIGH only when the two inputs have different logic states. If both inputs have the same logic state, the output is LOW.

The physical board contains two identical XOR gate circuits. Both are visible in the circuit images, while this documentation describes the design and function of one XOR gate.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

## Components

| Reference | Component | Value | Quantity |
|---|---|---|---:|
| Q1–Q5 | NPN Transistor | General-purpose NPN | 5 |
| R1–R5 | Resistor | 1 kΩ | 5 |
| R6–R14 | Resistor | 10 kΩ | 9 |

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Input A | Input B | Output Y | LED |
|:---:|:---:|:---:|:---:|
| LOW (0) | LOW (0) | LOW (0) | OFF |
| LOW (0) | HIGH (1) | HIGH (1) | ON |
| HIGH (1) | LOW (0) | HIGH (1) | ON |
| HIGH (1) | HIGH (1) | LOW (0) | OFF |

## Boolean Expression

Y = A XOR B

## Design

The schematic was created using KiCad.

The XOR gate consists of four NOR gates and one NOT gate.

Project files are located in the [`design/`](design/) directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="400" alt="XOR gate schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Detail 1</th>
    <th>Circuit Detail 2</th>
  </tr>
  <tr>
    <td><img src="images/circuit-detail-1.jpg" width="200" alt="XOR gate circuit detail 1"></td>
    <td><img src="images/circuit-detail-2.jpg" width="200" alt="XOR gate circuit detail 2"></td>
  </tr>
  <tr>
    <th>Inputs Equal – Output LOW</th>
    <th>Inputs Different – Output HIGH</th>
  </tr>
  <tr>
    <td><img src="images/output-low.jpg" width="200" alt="XOR gate with equal inputs and LOW output"></td>
    <td><img src="images/output-high.jpg" width="200" alt="XOR gate with different inputs and HIGH output"></td>
  </tr>
</table>

## Status

**Completed** – The circuit has been built and its XOR gate behavior has been demonstrated using an LED.