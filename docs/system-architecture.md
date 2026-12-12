# System Architecture

## High-level data flow

```mermaid
flowchart TD
    A[Temperature / humidity: DHT11] --> C[Sensor acquisition]
    B[Smoke / gas response: MQ-2] --> C
    D[Motion: MPU6050] --> C
    E[Optional flame sensor] --> C
    C --> F[Controller logic: ESP32 / Arduino Uno]
    F --> G[Threshold checks and event classification]
    G --> H[Local alerts: LCD / buzzer / LEDs]
    G --> I[IoT telemetry: ESP32 to Blynk]
    G --> J[GPS position data]
    J --> K[GSM communication: SIM900A]
    K --> L[Remote alert recipient]
```

This is a **conceptual architecture**, not a verified wiring diagram. The final division of responsibilities between the ESP32 and Arduino Uno must be documented from the actual build.

## Functional layers

### 1. Sensing layer
Collect temperature/humidity, gas/smoke response and motion/orientation measurements. Each sensor should have its own acquisition and validity checks.

### 2. Processing layer
Convert raw readings into meaningful values where calibration is available. Apply threshold checks, filtering, debounce/time qualification and sensor-fault detection.

### 3. Local alert layer
Present the event category and sensor reading through the LCD, buzzer and indicator LEDs. Define clear alert priorities and reset behavior.

### 4. Connectivity layer
Where configured, publish selected telemetry to Blynk and use GPS/GSM modules for remote event messages. Connectivity loss must not stop local sensing and warnings.

## Design questions to resolve from the actual implementation

- Which controller reads each sensor?
- How do the two controllers exchange data, if both are used?
- Which UART is assigned to GPS and SIM900A?
- What is the LCD interface (I2C or parallel)?
- How are sensor faults and missing GPS fixes handled?
- Are notifications sent once per event or repeatedly?
- How are alerts acknowledged and reset?

Do not infer pin numbers or communication protocols from this conceptual diagram.
