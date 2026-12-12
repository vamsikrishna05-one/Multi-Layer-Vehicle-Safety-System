# Multi-Layer Vehicle Safety System

An embedded systems project exploring multi-sensor vehicle safety monitoring, local alerts, location-aware emergency communication, and IoT telemetry.

> **Project status:** Documentation scaffold. The repository is being organized from the project information currently available. Original controller firmware, verified wiring diagrams, calibration records, and test evidence have not yet been supplied here. The documentation therefore distinguishes the proposed system design from features that still need implementation evidence.

## Overview

The concept combines sensor inputs and embedded controllers to monitor selected vehicle/environmental conditions. When a configured threshold is crossed, the system is intended to provide local warnings and, where configured, send remote notifications and location information.

### Hardware and modules identified for the project

- ESP32-WROOM development board
- Arduino Uno
- DHT11 temperature/humidity sensor
- MQ-2 gas/smoke sensor
- MPU6050 accelerometer/gyroscope
- GPS receiver (exact model to be documented)
- SIM900A GSM module
- LCD, buzzer and indicator LEDs
- Blynk IoT platform

The project notes also mention a flame sensor and response devices such as a fan and pump/solenoid. Their final wiring, control logic and implementation status must be confirmed before they are described as completed features.

## Thresholds recorded in the project notes

| Parameter | Recorded threshold | Important note |
|---|---:|---|
| Temperature | > 60 °C | DHT11 measurement range/accuracy must be considered |
| Smoke / gas | > 300 ppm | MQ-2 requires calibration; an uncalibrated analog reading is not a reliable ppm value |
| Acceleration / impact | > 3 g | Confirm sensor range, axis handling and filtering |
| Tilt | > 45° | Confirm orientation reference and angle calculation |

These are **project-configured reference thresholds**, not certified vehicle safety limits. Confirm the values against the final firmware and test setup.

## Repository layout

```text
.
├── docs/                  # Project design, operation and validation notes
├── firmware/
│   ├── arduino_uno/       # Uno firmware (to be added)
│   └── esp32/             # ESP32 firmware (to be added)
├── hardware/
│   ├── diagrams/          # Verified schematics and block diagrams
│   └── pin-mapping-template.csv
├── media/                 # Project photographs and screenshots (to be added)
├── .gitignore
└── LICENSE
```

## Getting started

1. Read [the project overview](docs/project-overview.md) and [system architecture](docs/system-architecture.md).
2. Check the exact board/module variants and voltage requirements.
3. Add the original firmware to the relevant controller folder.
4. Record actual pin assignments in `hardware/pin-mapping-template.csv`.
5. Add clear, labelled photographs and diagrams under `media/` and `hardware/diagrams/`.
6. Follow the validation checklist before claiming a feature works.

No firmware is included yet; the controller folders contain guidance only.

## Safety

This is an educational prototype, not a certified automotive safety device. Do not connect prototype outputs to a vehicle's critical control, braking, steering, engine shutdown, passenger exit, or fire-suppression systems. Test using an isolated bench setup and suitable supervision.

See [Safety and limitations](docs/safety-and-limitations.md).

## Contributions / project records

When adding code or evidence, include:
- board and module model numbers;
- library and toolchain versions;
- wiring/pin map;
- test setup and observed results;
- known limitations.

Do not commit Wi-Fi passwords, Blynk authentication tokens, phone numbers, API keys, or other secrets.

## Author

**Bollu Vamsi Krishna** — Electronics and Communication Engineering graduate.

