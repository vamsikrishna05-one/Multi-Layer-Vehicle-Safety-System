# Components and Recorded Thresholds

| Component | Intended role | Verification required |
|---|---|---|
| ESP32-WROOM | Controller / IoT connectivity | Exact role, board version, power |
| Arduino Uno | Local control / sensor interface | Exact pin allocation and role |
| DHT11 | Temperature / humidity | Placement, sampling and accuracy |
| MQ-2 | Smoke / gas response | Warm-up, load circuit and calibration |
| Flame sensor | Flame indication | Module type, polarity and test method |
| MPU6050 | Acceleration / orientation | I2C address, range, offsets and filtering |
| SIM900A | GSM communication | Supply-current capability, network and AT logic |
| GPS receiver | Location | Exact model, baud rate and fix validation |
| LCD | Local display | Interface, address and wiring |
| Buzzer / LEDs | Local alerts | Driver and current limits |
| Fan | Ventilation response | Driver and activation logic |
| Pump / solenoid | Extinguishing response mentioned in notes | Actual device, driver, fluid path and safety |
| Blynk | IoT dashboard | Template, datastreams and virtual-pin mapping |

## Recorded trigger values

| Condition | Recorded value | Qualification |
|---|---:|---|
| Smoke | >300 ppm | MQ-2 raw analog readings are not ppm without calibration. |
| Temperature | >60 °C | Verify sensor placement and calibration. |
| Impact | >3 g | Verify MPU6050 range and acceleration calculation. |
| Tilt | >45° | Verify reference orientation and angle calculation. |

These are project-record values, not independently validated specifications.

## Pin mapping
No verified pin map is available in the recovered project context. Fill the hardware pin-mapping template only from the original sketch or physical wiring.
