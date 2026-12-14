# Alco Russian Roulette

An open-source DIY electromechanical project aimed at designing and building an automated device for an alcoholic Russian roulette-style party game, inspired by the mechanics of the video game **Drunken Goddess Reflux**.

The device combines mechanical engineering, electronics, embedded programming and automated beverage dispensing to create a randomized drinking game.

## Project Overview

The device consists of a rotating holder for six shot glasses, at least two beverage dispensing systems, an enclosed housing and an electromechanical control system.

Its primary purpose is to automatically prepare six drinks with randomized alcoholic and non-alcoholic contents, conceal the preparation process, and allow players to select glasses without knowing their individual contents.

The system is designed around the following main subsystems:

- **Rotary drum:** A cylindrical carousel holding six shot glasses, allowing precise positioning under the dispensing assembly.
- **Dispensing system:** At least two independent beverage dispensing channels for alcoholic and non-alcoholic liquids.
- **Enclosure:** An opaque housing concealing the preparation and mixing process.
- **Drive system:** A stepper motor and indexing mechanism controlling the rotation and positioning of the drum.
- **Control electronics:** A microcontroller coordinating the mechanical, electrical and dispensing subsystems.
- **User interface:** An LCD screen and physical buttons for controlling the device and managing game sessions.

## Game Mechanics

Each game session involves six shot glasses containing different combinations of alcoholic and non-alcoholic beverages.

The device randomly assigns a beverage ratio to each glass from a predefined set of possible combinations:

| Configuration | Alcohol | Non-alcoholic beverage |
|---|---:|---:|
| 2:2 | 2 parts | 2 parts |
| 3:1 | 3 parts | 1 part |
| 1:3 | 1 part | 3 parts |
| 0:4 | 0 parts | 4 parts |
| 4:0 | 4 parts | 0 parts |

The exact contents and alcohol proportions of individual glasses remain concealed from participants throughout the preparation process.

The preparation sequence follows a batch-based approach:

1. A new game session is initiated.
2. The system generates a randomized configuration for all six glasses.
3. The dispensing system prepares the drinks according to the generated configuration.
4. The rotary drum changes position to mix up the arrangement of the glasses.
5. The preparation process is completed and the enclosure is opened.
6. Players select their glasses without knowing their individual contents.

The element of uncertainty regarding the alcohol content of each glass is an essential part of the intended game mechanics.

Participation is voluntary. Players are informed beforehand that individual glasses may contain different amounts of alcohol, including undiluted alcohol. Participation does not require consuming a selected drink, and players may leave the game at any time.

## Design Objectives

- Six-position rotary carousel.
- At least two independent beverage dispensing systems.
- Stationary dispensing assembly.
- Automated positioning of individual glasses.
- Accurate and repeatable liquid dispensing.
- Randomized batch-based preparation.
- Concealed beverage preparation process.
- Randomized glass arrangement.
- Modular mechanical and electronic architecture.
- Removable components for cleaning and maintenance.
- Open-source hardware and software design.

## Technology Stack

| Area | Software / Technology |
|---|---|
| Mechanical CAD | FreeCAD |
| Electronic CAD | KiCad |
| Microcontroller | Raspberry Pi Pico W |
| MCU | RP2040 |
| Firmware | C / C++ |
| Embedded SDK | Raspberry Pi Pico SDK |
| Build system | CMake / Ninja |
| Firmware development | VS Code / VSCodium |
| Compiler | GNU Arm Embedded Toolchain |
| Numerical computing | Python |
| Version control | Git |
| Repository hosting | GitHub |
| 3D printing | PrusaSlicer |

## Hardware Architecture

The planned hardware architecture includes the following components:

| Component | Purpose |
|---|---|
| Raspberry Pi Pico W | Main controller |
| RP2040 | Microcontroller |
| NEMA 17 stepper motor | Rotary drum drive |
| TMC2209 | Stepper motor driver |
| Hall-effect sensor | Position reference |
| Beverage dispensing pumps | Liquid dispensing |
| MOSFET driver modules | Peripheral switching |
| LCD display | User interface |
| Physical buttons | User input |
| DC power supply | System power |

Component selection and specifications are subject to change during prototyping.

## Software Architecture

The firmware will be developed using C++ and the official Raspberry Pi Pico SDK.

The software is intended to be modular, with separate components responsible for:

- **MotorController:** Stepper motor control and drum positioning.
- **DispensingController:** Beverage dispensing control.
- **SensorManager:** Reading position and enclosure sensors.
- **SafetyManager:** Monitoring system status and handling faults.
- **GameManager:** Game session management and randomized configurations.
- **DisplayManager:** LCD interface and status information.
- **StateMachine:** Managing the operating states and transitions of the device.

The firmware will use a state-machine-based architecture to coordinate the operation of individual subsystems.

## Repository Structure

```text
Alco_Russian_Roulette/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── mechanical/
│   ├── freecad/
│   ├── drawings/
│   └── exports/
│
├── electronics/
│   └── kicad/
│
├── firmware/
│   ├── include/
│   ├── src/
│   └── test/
│
├── simulations/
│
├── documentation/
│
└── manufacturing/
    └── 3d-printing/
```

## Development Status

**Current phase: Initial mechanical design and firmware environment setup.**

- [x] GitHub repository created.
- [x] Initial repository structure established.
- [x] FreeCAD development environment installed.
- [x] Raspberry Pi Pico W selected as the main controller.
- [ ] Initial rotary drum CAD model.
- [ ] Mechanical assembly design.
- [ ] Dispensing system design.
- [ ] Electronic schematic.
- [ ] PCB design.
- [ ] Raspberry Pi Pico W firmware implementation.
- [ ] User interface implementation.
- [ ] Mechanical prototype.
- [ ] System integration and testing.

## Design Philosophy

The project follows a modular development approach. Mechanical components, electronics and firmware are designed independently and integrated progressively.

The design prioritizes:

- Modularity.
- Maintainability.
- Reproducibility.
- Open-source tools.
- Parametric CAD models.
- Accurate and repeatable operation.
- Documented engineering decisions.

## Safety and Maintenance

The device is an experimental engineering project involving beverage handling and electromechanical components.

The design will account for:

- Food-contact-safe materials in all beverage-contact components.
- Removable and cleanable beverage pathways.
- Leak detection and electrical isolation.
- Safe motor operation and enclosure interlocks.
- Controlled dispensing volumes.
- Clear information about possible alcohol content before participation.
- Voluntary participation and the availability of non-alcoholic alternatives.

The system is not intended to encourage excessive alcohol consumption or compulsory drinking.

## License

Hardware designs and software licensing will be specified separately as the project develops.

The intended approach is to publish the hardware and software designs under open-source licenses.

## Disclaimer

This project is developed for educational, engineering and experimental purposes. Its implementation requires appropriate electrical, mechanical and food-contact safety considerations.

Alcohol consumption carries health risks. The device must not be used to pressure participants into drinking or to conceal the general possibility of alcohol consumption.
