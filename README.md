# Multi-Layer Vehicle Safety System

**Project title:** Multi-Layer Vehicle Safety System: Tracking, Speed Monitoring, Fire Detection, Ventilation and Auto-Extinguishing

An embedded-systems prototype intended to combine environmental sensing, vehicle-condition monitoring, location-aware emergency communication, local alerts and IoT telemetry.

> **Source integrity note:** The original Arduino Uno and ESP32 firmware, report, research paper, circuit diagram and prototype photo were reported as shared in an earlier conversation. Their raw contents were not retrievable from the currently accessible files/context during this update. This repository documents recoverable project information and clearly marks unverified implementation details; it does not replace the original firmware with guessed code.

## Hardware identified in project history

- ESP32-WROOM and Arduino Uno
- DHT11 temperature/humidity sensor
- MQ-2 smoke/gas sensor
- MPU6050 accelerometer/gyroscope
- Flame sensor
- GPS receiver and SIM900A GSM module
- LCD, buzzer and indicator LEDs
- Blynk IoT platform
- Fan and pump/solenoid are mentioned as intended response devices; actual implementation needs verification.

## Recorded trigger values

| Condition | Recorded setting | Qualification |
|---|---:|---|
| Smoke | >300 ppm | MQ-2 requires calibration; raw ADC readings are not ppm. |
| Temperature | >60 °C | Verify sensor placement and calibration. |
| Impact | >3 g | Verify MPU6050 range and calculation. |
| Tilt | >45° | Verify reference orientation and angle calculation. |

These are project-record values, not certified safety limits.

## Repository guide

- [Project overview](docs/project-overview.md)
- [System architecture](docs/system-architecture.md)
- [Working principle](docs/working-principle.md)
- [Components and thresholds](docs/components-and-thresholds.md)
- [Testing and validation](docs/testing-and-validation.md)
- [Safety and limitations](docs/safety-and-limitations.md)
- [Repository status and remaining evidence](docs/repository-status.md)
- [Arduino Uno firmware folder](firmware/arduino_uno/)
- [ESP32 firmware folder](firmware/esp32/)
- [Hardware documentation and pin-map template](hardware/)
- [Project media folder](media/)

## Current status

Documentation has been expanded from recoverable project notes. The original firmware, verified pin map/circuit, project report, research paper, prototype photo and measured validation results remain outstanding. Do not claim performance metrics or actuator functions as implemented until supported by source and test evidence.

## Safety

This is an educational prototype, not a certified automotive safety system. Do not connect experimental outputs to real vehicle critical controls. Use supervised, controlled testing and verify power, voltage levels, drivers and fail-safe behavior before energizing hardware.
