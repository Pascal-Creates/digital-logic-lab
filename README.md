# Digital Logic Lab

A collection of digital electronics projects, experiments, and learning resources.

## About

Digital Logic Lab is a personal electronics project focused on exploring digital logic and computer architecture from the ground up.

The goal is to understand how digital systems work by designing and building circuits from individual electronic components, especially transistors.

The projects range from basic logic gates and arithmetic circuits to timing and sequential logic, with the long-term goal of building a computer from discrete transistors.

## Electrical Specifications

Unless otherwise specified, all circuits and projects operate at a supply voltage of 5V DC.

## Projects

The repository currently includes the following projects:

### Logic Gates

- [NOR Gate](projects/logic-gates/nor-gate/README.md)
- [NOT Gate](projects/logic-gates/not-gate/README.md)
- [XOR Gate](projects/logic-gates/xor-gate/README.md)

### Arithmetic Circuits

- [Full Adder](projects/arithmetic-circuits/full-adder/README.md)
- [4-Bit Ripple-Carry Adder](projects/arithmetic-circuits/4bit-ripple-carry-adder/README.md)

### Timing Circuits

- [Configurable Clock](projects/timing-circuits/configurable-clock/README.md)

### Input Circuits

- [16-Channel Switch Module](projects/input-circuits/16-channel-switch-module/README.md)

### Output Circuits

- [16-Channel LED Module](projects/output-circuits/16-channel-led-module/README.md)

More projects will be added as development progresses.

## Documentation

Projects may include:

- Circuit schematics
- Logical explanations and Boolean expressions
- Truth tables
- Component lists
- Simulation results
- Measurements and test results
- Photos of physical implementations
- Pin assignments and connection diagrams
- Animated demonstrations (GIFs)

The available documentation depends on the individual project.

## Tools & Technologies

- KiCad – circuit design and schematics
- Git – version control
- Additional simulation and development tools as needed

## Repository Structure

```text
digital-logic-lab/
├── README.md
├── .gitignore
├── LICENSE-HARDWARE
├── LICENSE-DOCUMENTATION
├── LICENSE-CODE
└── projects/
    ├── logic-gates/
    │   ├── nor-gate/
    │   ├── not-gate/
    │   └── xor-gate/
    │
    ├── arithmetic-circuits/
    │   ├── full-adder/
    │   └── 4bit-ripple-carry-adder/
    │
    ├── timing-circuits/
    │   └── configurable-clock/
    │
    ├── input-circuits/
    │   └── 16-channel-switch-module/
    │
    └── output-circuits/
        └── 16-channel-led-module/
```

## Project Status

This repository is continuously evolving.

Projects may be in different stages of development, from initial experiments to completed and tested circuits.

## Future Goals

Some planned areas of exploration include:

- More complex combinational logic
- Sequential logic circuits
- Registers and memory
- Control and signal routing circuits
- Arithmetic Logic Unit (ALU)
- A transistor-based 4-bit computer

These are future goals and are not necessarily implemented yet.

## License

Different parts of this repository are distributed under different licenses:

- Hardware designs (schematics, PCB layouts and related design files): CERN-OHL-P-2.0 (`LICENSE-HARDWARE`)
- Documentation and media (explanatory text, photos and documentation graphics): CC BY 4.0 (`LICENSE-DOCUMENTATION`)
- Software and source code: MIT License (`LICENSE-CODE`)

Each license applies only to the respective content created by the repository contributors.

Third-party materials may be subject to their own licenses. Their original license terms and attribution requirements must be respected.