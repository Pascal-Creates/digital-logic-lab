# Full Adder

A full adder built entirely from nine NOR gates using discrete electronic components.

## Overview

This project demonstrates the operation of a 1-bit full adder constructed using nine NOR gates.

A full adder is a combinational logic circuit that adds three binary input bits: A, B and Carry-In (Cin).

It produces two outputs:

- **Sum (S):** The result bit of the addition.
- **Carry-Out (Cout):** The carry bit passed to the next binary position.

The circuit is implemented entirely using discrete components, with each NOR gate built from an NPN transistor and three resistors.

## Electrical Specifications

Unless otherwise specified, this circuit operates at a supply voltage of 5V DC.

## Components

| Reference | Component      | Value               | Quantity |
| --------- | -------------- | ------------------- | -------: |
| Q1–Q9     | NPN Transistor | General-purpose NPN |        9 |
| R1–R9     | Resistor       | 1 kΩ                |        9 |
| R10–R27   | Resistor       | 10 kΩ               |       18 |

The full adder consists of nine NOR gates.

See [`bom/components.csv`](bom/components.csv) for the bill of materials.

## Logic Table

| Input A | Input B | Carry-In (Cin) | Sum (S) | Carry-Out (Cout) |
| :-----: | :-----: | :------------: | :-----: | :--------------: |
|    0    |    0    |        0       |    0    |         0        |
|    0    |    0    |        1       |    1    |         0        |
|    0    |    1    |        0       |    1    |         0        |
|    1    |    0    |        0       |    1    |         0        |
|    0    |    1    |        1       |    0    |         1        |
|    1    |    0    |        1       |    0    |         1        |
|    1    |    1    |        0       |    0    |         1        |
|    1    |    1    |        1       |    1    |         1        |

## Boolean Expressions

The outputs of a full adder are defined by the following Boolean expressions:

**Sum:**

S = A XOR B XOR Cin

**Carry-Out:**

Cout = (A AND B) OR (Cin AND (A XOR B))

## Design

The full adder is constructed from nine NOR gates.

Each NOR gate is implemented using discrete electronic components, based on the design of the [NOR Gate](../../logic-gates/nor-gate/README.md).

The schematic was created using KiCad.

Project files are located in the `design/` directory.

## Schematic

<p align="center">
  <img src="images/schematic.png" width="600" alt="Full adder schematic">
</p>

## Images

<table>
  <tr>
    <th>Circuit Detail 1</th>
    <th>Circuit Detail 2</th>
    <th>Circuit Detail 3</th>
  </tr>
  <tr>
    <td><img src="images/circuit-detail-1.jpg" width="200" alt="Full adder circuit detail 1"></td>
    <td><img src="images/circuit-detail-2.jpg" width="200" alt="Full adder circuit detail 2"></td>
    <td><img src="images/circuit-detail-3.jpg" width="200" alt="Full adder circuit detail 3"></td>
  </tr>
</table>

## Example Calculations

The following examples demonstrate the full adder's behavior with different binary input combinations, including their decimal equivalents.

### Example 1: 1 + 1 + 0

<p align="center">
  <img src="images/example-1-plus-1-plus-0.jpg" width="350" alt="Full adder example with inputs 1, 1 and 0">
</p>

**Binary addition:**

1 + 1 + 0 = 10₂

**Decimal equivalent:**

1 + 1 + 0 = 2₁₀

- Sum (S) = 0
- Carry-Out (Cout) = 1

### Example 2: 1 + 1 + 1

<p align="center">
  <img src="images/example-1-plus-1-plus-1.jpg" width="350" alt="Full adder example with inputs 1, 1 and 1">
</p>

**Binary addition:**

1 + 1 + 1 = 11₂

**Decimal equivalent:**

1 + 1 + 1 = 3₁₀

- Sum (S) = 1
- Carry-Out (Cout) = 1

## Related Projects

- [NOR Gate](../../logic-gates/nor-gate/) – The basic logic gate used to construct this full adder.

## Status

**Completed** – The full adder has been constructed using nine NOR gates and its functionality has been demonstrated using different binary input combinations.
