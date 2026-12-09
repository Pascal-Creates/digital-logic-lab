# 4-Bit Ripple-Carry Adder

A 4-bit ripple-carry adder built using four full adders constructed entirely from discrete electronic components.

## Overview

This project demonstrates the operation of a 4-bit ripple-carry adder constructed using four cascaded full adders.

A ripple-carry adder is a combinational logic circuit that adds two 4-bit binary numbers. Each full adder processes one bit position and passes its carry-out to the next full adder.

The circuit has nine inputs and five outputs:

**Inputs:**
- **A1–A4:** First 4-bit operand.
- **B1–B4:** Second 4-bit operand.
- **Cin:** Initial carry-in.

**Outputs:**
- **S1–S4:** 4-bit sum.
- **Cout:** Final carry-out.

The carry-out of each full adder is connected to the carry-in of the next stage, allowing the circuit to perform multi-bit binary addition.

The circuit is implemented entirely using discrete components, with each full adder constructed from nine NOR gates.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

## Components

| Reference | Component      | Value               | Quantity |
| --------- | -------------- | ------------------- | -------: |
| Q1–Q36    | NPN Transistor | General-purpose NPN |       36 |
| R1–R36    | Resistor       | 1 kΩ                |       36 |
| R37–R108  | Resistor       | 10 kΩ               |       72 |

The 4-bit ripple-carry adder consists of four full adders, each containing nine NOR gates.

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic

The circuit performs the following binary addition:

**A + B + Cin = S + Cout**

Each full adder calculates one bit of the result and generates a carry for the next stage.

The outputs are defined by the following Boolean expressions:

**Sum:**

S = A XOR B XOR Cin

**Carry-Out:**

Cout = (A AND B) OR (Cin AND (A XOR B))

These expressions are applied independently at each bit position, with the carry propagating from the least significant bit (LSB) to the most significant bit (MSB).

## Design

The 4-bit ripple-carry adder is constructed from four full adders connected in series.

Each full adder consists of nine NOR gates implemented using discrete electronic components, based on the design of the [Full Adder](../full-adder/README.md).

The carry-out of each stage is connected to the carry-in of the following stage.

The schematic was created using KiCad.

Project files are located in the `design/` directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="600" alt="4-bit ripple-carry adder schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Overview</th>
    <th>Circuit Detail 1</th>
    <th>Circuit Detail 2</th>
  </tr>
  <tr>
    <td><img src="images/circuit-overview.jpg" width="200" alt="4-bit ripple-carry adder overview"></td>
    <td><img src="images/circuit-detail-1.jpg" width="200" alt="4-bit ripple-carry adder detail 1"></td>
    <td><img src="images/circuit-detail-2.jpg" width="200" alt="4-bit ripple-carry adder detail 2"></td>
  </tr>
</table>

## Example Calculations

The following examples demonstrate the ripple-carry adder's behavior with different 4-bit binary input combinations, including their decimal equivalents.

### Example 1: 9 + 3

<p align="center">
  <img src="images/example-9-plus-3.jpg" width="350" alt="4-bit ripple-carry adder example calculating 9 plus 3">
</p>

**Binary addition:**

1001₂ + 0011₂ = 1100₂

**Decimal equivalent:**

9 + 3 = 12

**Output:**
- Sum (S) = 1100
- Carry-Out (Cout) = 0

### Example 2: 5 + 2

<p align="center">
  <img src="images/example-5-plus-2.jpg" width="350" alt="4-bit ripple-carry adder example calculating 5 plus 2">
</p>

**Binary addition:**

0101₂ + 0010₂ = 0111₂

**Decimal equivalent:**

5 + 2 = 7

**Output:**
- Sum (S) = 0111
- Carry-Out (Cout) = 0

### Example 3: 15 + 1

<p align="center">
  <img src="images/example-15-plus-1.jpg" width="350" alt="4-bit ripple-carry adder example calculating 15 plus 1">
</p>

**Binary addition:**

1111₂ + 0001₂ = 1 0000₂

**Decimal equivalent:**

15 + 1 = 16

**Output:**
- Sum (S) = 0000
- Carry-Out (Cout) = 1

## Related Projects

- [Full Adder](../full-adder/README.md) – The 1-bit full adder used as the building block for this 4-bit ripple-carry adder.

## Status

**Completed** – The 4-bit ripple-carry adder consists of four cascaded full adders and demonstrates multi-bit binary addition using discrete electronic components.