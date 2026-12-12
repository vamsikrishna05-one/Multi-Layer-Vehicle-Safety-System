# Project Overview

## Purpose

The Multi-Layer Vehicle Safety System is an embedded-systems prototype concept intended to combine several sensing channels into a single monitoring and alerting workflow. Rather than relying on one sensor, it considers temperature, smoke/gas, motion/impact and vehicle orientation as separate inputs.

## Project objectives

1. Read data from the selected environmental and motion sensors.
2. Evaluate sensor readings against documented thresholds.
3. Provide local indication using a buzzer, LEDs and display.
4. Explore remote telemetry through ESP32/Blynk connectivity.
5. Explore emergency messaging and location sharing through GSM and GPS modules.
6. Keep the design modular so each sensor channel can be tested independently.

## Identified components

| Component | Intended role | Notes to complete |
|---|---|---|
| ESP32-WROOM | Main sensing / IoT controller | Confirm exact board and firmware responsibilities |
| Arduino Uno | Secondary controller / interface | Confirm which sensors and outputs are connected |
| DHT11 | Temperature and humidity | Record sampling interval and calibration limitations |
| MQ-2 | Smoke / combustible-gas response | Requires warm-up and calibration; not a certified detector |
| MPU6050 | Acceleration and angular-rate measurements | Document filtering, orientation calculation and impact logic |
| GPS receiver | Position information | Record model, baud rate and fix handling |
| SIM900A | GSM messaging / communication | Confirm network compatibility, power supply and command handling |
| LCD, buzzer, LEDs | Local user feedback | Record display type and pin mapping |
| Blynk IoT | Remote dashboard / telemetry | Document template/datastream setup without exposing tokens |

A flame sensor is also mentioned in project notes; include it in the final bill of materials only after confirming the actual module and implementation.

## Scope boundaries

The repository currently documents the architecture and intended behavior. It does not yet contain original firmware or test records. Features such as automatic suppression, fan actuation, vehicle shutdown, speed monitoring or emergency-exit activation must not be represented as operational until supported by source code, wiring and repeatable test evidence.

## Deliverables to add

- Original ESP32 and Uno source files
- Exact bill of materials and module variants
- Verified circuit/block diagrams
- Pin map and power budget
- Sensor calibration procedure
- Test cases, logs and photographs
- Blynk dashboard screenshots with credentials hidden
