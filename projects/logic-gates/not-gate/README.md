# NOT Gate

A simple NOT gate built using a general-purpose NPN transistor and two resistors.

## Overview

This project demonstrates the basic function of a NOT gate using discrete electronic components.

The output is always the opposite of the input.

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

## Design

The schematic was created using KiCad.

Project files are located in the [`design/`](design/) directory.

## Images

### Circuit Detail
![Circuit detail](images/circuit-detail.jpg)

### Input LOW – Output HIGH
![Input LOW, output HIGH](images/output-high.jpg)

### Input HIGH – Output LOW
![Input HIGH, output LOW](images/output-low.jpg)

## Status

**Completed** – The circuit has been built and its NOT gate behavior has been demonstrated using an LED.