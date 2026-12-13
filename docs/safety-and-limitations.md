# Safety and Limitations

- This is an educational prototype, not a certified automotive or life-safety system.
- Do not connect experimental outputs to real vehicle brakes, ignition, fuel, steering, doors or other critical controls.
- Use safe, supervised sensor tests. Never create an uncontrolled fire or expose people to hazardous smoke.
- MQ-2 sensors require warm-up and calibration; raw analog output is not directly a ppm measurement.
- GSM modules can draw high-current bursts and require a suitable regulated supply.
- ESP32 GPIO is not 5 V tolerant. Verify voltage compatibility before connecting Arduino signals.
- Use appropriate drivers and protection for fans, pumps, motors and solenoids; never drive inductive loads directly from GPIO.
- Define safe states for power loss, controller reset, disconnected sensors, invalid GPS fix and network failure.
- A GSM send command does not prove message delivery. GPS coordinates may be unavailable indoors or before a valid fix.
- The recorded trigger values are project settings, not certified safety thresholds.

## Claims requiring evidence
The accessible project context does not currently substantiate detection accuracy, response time, automatic suppression effectiveness, vehicle shutdown, exit activation or continuous cloud telemetry. Keep such claims out of the documentation until verified by source code and test records.
