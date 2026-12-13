# Multi-Layer Vehicle Safety System

**Project:** Multi-Layer Vehicle Safety System — Tracking, Speed Monitoring, Fire Detection, Ventilation and Auto-Extinguishing

An embedded-systems prototype designed to improve vehicle safety through environmental monitoring, motion sensing, location tracking, emergency communication and IoT-based status monitoring.

## System overview

The design brings together two microcontroller platforms:

- **ESP32-WROOM** — sensing, monitoring and IoT connectivity.
- **Arduino Uno** — sensor interfacing and local response functions.

The project component set includes:

- DHT11 temperature and humidity sensor
- MQ-2 smoke/gas sensor
- MPU6050 accelerometer and gyroscope
- Flame sensor
- GPS receiver and SIM900A GSM module
- LCD, buzzer and indicator LEDs
- Blynk IoT platform
- Fan and pump/solenoid response hardware

## Recorded trigger settings

| Parameter | Project setting |
|---|---:|
| Smoke/gas indication | >300 (recorded threshold) |
| Temperature | >60 °C |
| Impact | >3 g |
| Tilt angle | >45° |

These are prototype settings, not certified safety limits. MQ-2 readings require calibration before they can be expressed as gas concentration in ppm. Sensor thresholds and response behavior should be validated on the assembled hardware.

## Intended operating flow

1. Sensors monitor environmental and vehicle conditions.
2. The controllers evaluate sensor readings against configured trigger values.
3. Local indicators and the buzzer provide alerts.
4. GPS/GSM and IoT components support remote status and emergency communication.
5. Ventilation or suppression outputs are part of the proposed response design and must be verified against the final firmware and hardware before being described as operational.

## Repository structure

- `docs/` — project overview, architecture, operating concept, components, validation and safety notes.
- `firmware/arduino_uno/` — Arduino Uno firmware area.
- `firmware/esp32/` — ESP32 firmware area.
- `hardware/` — hardware notes and pin-mapping template.
- `media/` — project images and demonstration material.

## Engineering notes

This repository currently presents the system design and engineering documentation. Firmware, final wiring details and measured test evidence should be reviewed against the physical prototype before publishing implementation or performance claims.

## Safety

This is an educational prototype, not a certified automotive safety system. Do not connect experimental outputs to vehicle-critical controls. Test under supervision and verify power requirements, logic-level compatibility, actuator drivers and fail-safe behavior before energizing the hardware.
