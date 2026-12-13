# Testing and Validation

Enter measured results only. Do not present targets or estimates as completed tests.

| ID | Test | Evidence to record | Status |
|---|---|---|---|
| T01 | Power-on and reset | Supply voltage, boot logs, reset behavior | Not verified |
| T02 | DHT11 | Readings compared with a reference thermometer | Not verified |
| T03 | MQ-2 | Warm-up, baseline, calibrated response and test conditions | Not verified |
| T04 | Flame sensor | Output under a controlled safe test | Not verified |
| T05 | MPU6050 baseline | Raw axes, offsets and stationary stability | Not verified |
| T06 | Impact threshold | Controlled test data around >3 g | Not verified |
| T07 | Tilt threshold | Reference angle and calculated output around >45° | Not verified |
| T08 | GPS | Valid-fix status and time-to-fix | Not verified |
| T09 | GSM | AT logs and message delivery confirmation | Not verified |
| T10 | Blynk | Datastream mapping and dashboard evidence | Not verified |
| T11 | Fan / pump output | Driver, current, interlocks and safe-state behavior | Not verified |
| T12 | Integrated operation | Repeated test logs and observed failures | Not verified |

For each test, record date, hardware revision, firmware commit, supply voltage, raw sensor readings, configured threshold, expected/observed result, repetitions and supporting evidence.

Do not claim detection accuracy, response time, reliability or successful emergency delivery without repeatable measurements and a documented method.
