
# SignalEdge – Smart Wearable IoT Device

**PCBMentor | Open Source Hardware Academy**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Hardware](https://img.shields.io/badge/Hardware-Open%20Source-blue)
![MCU](https://img.shields.io/badge/MCU-ESP32--C6-red)
![EDA](https://img.shields.io/badge/EDA-KiCad%2010-purple)
![Version](https://img.shields.io/badge/Version-1.0-orange)

<p align="center">
  <img src="SignalEdge/Images/3df.png" width="48%" alt="SignalEdge Front View">
  <img src="SignalEdge/Images/3db.png" width="48%" alt="SignalEdge Back View">
</p>

## Project Overview

SignalEdge is an open-source smart wearable hardware platform designed for personal wellness monitoring, movement tracking, environmental sensing, and temperature measurement.

Built around the ESP32-C6 microcontroller, SignalEdge integrates a six-axis inertial measurement unit, an advanced environmental gas sensor, a non-contact infrared temperature sensor, wireless communication, and a rechargeable battery management system into a compact wearable hardware design.

The device provides a flexible foundation for developing intelligent wearable electronics, connected sensing applications, and personal environmental monitoring solutions.

SignalEdge was developed as a practical hardware product design project for the 2026 PCBMentor Hardware Product Design Bootcamp, demonstrating the complete process of transforming a product concept into a functional hardware design.

## Key Features

- ESP32-C6 microcontroller
- Bluetooth Low Energy connectivity
- 2.4 GHz Wi-Fi 6 support
- IEEE 802.15.4 support for Thread and Zigbee
- Six-axis movement and motion sensing
- Environmental gas and air quality sensing
- Temperature, humidity, and atmospheric pressure sensing
- Non-contact infrared temperature measurement
- Rechargeable lithium-ion battery support
- Integrated battery charging and power-path management
- Low-power pushbutton power control
- Regulated 3.3V power supply
- USB Type-C connectivity
- USB-to-UART programming and debugging
- Automatic firmware programming circuitry
- LED status indicators
- Compact wearable PCB design

## Major Hardware Components

| Reference | Component | Part Number | Function |
|---|---|---|---|
| U1 | Microcontroller Module | ESP32-C6-MINI-1 | Processing and wireless communication |
| IC1 | Environmental Sensor | BME690 | Gas, temperature, humidity and pressure sensing |
| IC2 | Inertial Measurement Unit | BMI323 | Six-axis motion sensing |
| U4 | Infrared Temperature Sensor | MLX90632SLD-DCB-000-RE | Non-contact temperature measurement |
| U5 | Battery Charging IC | BQ24075RGT | Battery charging and power-path management |
| U3 | Power Control IC | MAX16150 | Low-power pushbutton on/off control |
| U6 | USB-to-UART Converter | CP2102N | Firmware programming and serial communication |
| U7 | Voltage Regulator | 3.3V LDO | System voltage regulation |
| J2 | USB Connector | USB Type-C | Power input and USB communication |

## Technical Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | ESP32-C6 |
| Processor Architecture | 32-bit RISC-V |
| Wireless Connectivity | Wi-Fi 6, BLE and IEEE 802.15.4 |
| System Operating Voltage | 3.3V |
| Environmental Sensor | Bosch BME690 |
| Motion Sensor | Bosch BMI323 |
| Motion Sensing | Three-axis accelerometer and gyroscope |
| Temperature Sensor | Melexis MLX90632 |
| Sensor Communication | I2C |
| Programming Interface | UART |
| USB Interface | USB Type-C |
| Power Source | Single-cell rechargeable lithium-ion battery |
| Battery Charger | BQ24075 |
| Power Control | MAX16150 |
| PCB Design Software | KiCad 10 |
| Hardware Revision | V1.0 |
| Design Year | 2026 |

## System Architecture

SignalEdge integrates six major hardware subsystems.

### 1. Processing and Wireless Communication

The ESP32-C6 serves as the central processing unit, responsible for collecting sensor measurements, processing information, managing system operation, and communicating wirelessly with external devices.

Bluetooth Low Energy provides a suitable communication interface for wearable applications, while Wi-Fi and IEEE 802.15.4 enable additional IoT connectivity options.

### 2. Environmental Monitoring

The Bosch BME690 integrates gas sensing, temperature, humidity, and atmospheric pressure measurement.

The sensor provides environmental data that can be used to develop personal air quality monitoring and environmental awareness applications with appropriate firmware and calibration.

### 3. Motion and Activity Monitoring

The BMI323 is a six-axis inertial measurement unit incorporating a three-axis accelerometer and a three-axis gyroscope.

It provides motion data for developing activity tracking, movement detection, inactivity monitoring, and orientation estimation applications.

### 4. Infrared Temperature Sensing

The MLX90632 is a miniature infrared temperature sensor designed for non-contact temperature measurement.

Its compact form factor makes it suitable for wearable temperature sensing applications, subject to appropriate mechanical integration, calibration, and system-level validation.

### 5. Battery and Power Management

The BQ24075 battery charging IC provides single-cell battery charging and integrated power-path management.

The MAX16150 provides low-power pushbutton-controlled system activation, while the 3.3V voltage regulator supplies the microcontroller and sensing circuitry.

This architecture provides a foundation for portable, battery-powered wearable electronics.

### 6. Programming and Debugging

The CP2102N USB-to-UART converter enables firmware uploading, serial communication, and software debugging through the USB Type-C interface.

The board also incorporates boot and reset switches alongside an automatic programming circuit.

## Schematic Design

The schematic is organized into functional blocks, covering the microcontroller, sensing interfaces, battery charging, power management, USB connectivity, and programming circuitry.

<p align="center">
  <img src="SignalEdge/Images/sch.png" width="1000" alt="SignalEdge Schematic Design">
</p>

## PCB Layout

The PCB layout integrates environmental, motion, temperature, wireless communication, and power management subsystems into a compact wearable hardware platform.

The design provides practical exposure to component placement, power distribution, RF considerations, grounding, signal routing, and mechanical constraints associated with wearable electronics.

<p align="center">
  <img src="SignalEdge/Images/layout.png" width="800" alt="SignalEdge PCB Layout">
</p>

## Potential Applications

- Personal wellness monitoring
- Wearable IoT devices
- Physical activity and movement tracking
- Inactivity detection
- Personal environmental monitoring
- Air quality awareness
- Non-contact temperature sensing
- Smart accessories
- Wireless sensor systems
- Wearable electronics research and development

## Educational Background

SignalEdge was developed as the practical hardware project for the 2026 PCBMentor Hardware Product Design Bootcamp.

The project introduces learners to the engineering principles, design decisions, and technical challenges involved in developing modern wearable electronic products.

It demonstrates how multiple electronic subsystems can be integrated into a complete hardware design while considering functionality, power consumption, physical dimensions, connectivity, and manufacturability.

## Learning Objectives

By studying and working with this project, learners can develop practical knowledge in:

- Hardware product development
- Wearable electronics design
- Hardware system architecture
- Electronic component selection
- Datasheet and reference design interpretation
- ESP32-based IoT hardware design
- Low-power system design
- Lithium-ion battery charging
- Power-path management
- Environmental and infrared sensor integration
- Inertial measurement units
- I2C and UART communication
- USB Type-C interface design
- RF PCB design considerations
- Compact PCB layout techniques
- Design for manufacturing and assembly
- Hardware prototyping and validation

## Hardware Design Files

The original hardware design files are available for educational purposes, further development, and hardware design exploration.

[Access SignalEdge Hardware Design Files](./SignalEdge/)

## Getting Started

1. Clone or download this repository.
2. Open the hardware design files using KiCad.
3. Review the system architecture and schematic.
4. Study the component datasheets and design requirements.
5. Explore the PCB layout and component placement.
6. Develop firmware for sensor acquisition and wireless communication.
7. Modify and improve the hardware for your intended application.

## Design and Validation Notes

SignalEdge is an experimental wearable hardware reference design intended for engineering education, research, and prototyping.

Before manufacturing or deploying the hardware, verify:

- Electrical characteristics and component ratings
- Sensor interface configurations
- Battery compatibility and charging requirements
- Battery protection and thermal safety
- Power consumption and battery life
- RF performance
- Sensor calibration and measurement accuracy
- Mechanical enclosure and sensor positioning

SignalEdge is not a clinically validated or certified medical device and is not intended for medical diagnosis, treatment, or safety-critical monitoring.

## About PCBMentor

PCBMentor is an Open Source Hardware Academy dedicated to making electronics, PCB design, and hardware engineering education accessible to everyone.

Our mission is to bridge the gap between theoretical knowledge and practical engineering skills through open-source hardware projects, structured learning resources, practical training, and community-driven education.

We believe that access to quality hardware engineering education should not be limited by financial or geographical barriers.

## Contributing

Contributions from students, engineers, researchers, and embedded systems developers are welcome.

You can contribute by:

- Improving the hardware design
- Developing embedded firmware
- Optimizing system power consumption
- Developing sensor processing algorithms
- Creating additional documentation
- Reporting design issues
- Submitting pull requests

## License

Copyright (c) 2026 Joseph Ogbonna | PCBMentor

This project is licensed under the MIT License.

You are free to use, modify, and distribute the design files for educational, personal, and commercial purposes, subject to the license terms.

See the [LICENSE](LICENSE) file for full details.

## Support PCBMentor

If you find this project valuable:

- Star this repository
- Share it with other engineers and students
- Contribute to the project
- Support open-source hardware education

Together, we can make practical hardware engineering education accessible to everyone.

---

**Designed by [Joseph Ogbonna](https://github.com/Ogbonna-Joseph)**

**PCBMentor – Open Source Hardware Academy**

*Learn. Design. Build. Share.*
