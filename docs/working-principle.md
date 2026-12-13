# Working Principle

The system is intended to combine environmental sensing, vehicle-condition monitoring, local alarms, remote notification and location reporting. This describes the intended workflow, not verified firmware behavior.

## Monitoring channels
- DHT11: temperature and humidity.
- MQ-2: smoke / combustible-gas response. Raw ADC values are not ppm; calibration is required.
- Flame sensor: flame indication; exact module and polarity must be confirmed.
- MPU6050: acceleration and orientation for impact and tilt logic.
- GPS: location data, used only when a valid fix is available.

## Recorded trigger values
The project notes record smoke >300 ppm, temperature >60 °C, impact >3 g and tilt >45°. These are recorded project settings, not certified safety limits. Confirm exact comparison logic and calibration in the original source.

## Notification and response
The project context identifies LCD, buzzer, LEDs, SIM900A GSM and Blynk. A fan and pump/solenoid are also mentioned as intended response devices. Actual triggering logic, wiring, interlocks and successful operation are not yet verified. Vehicle stop and exit activation were also mentioned, but must not be represented as implemented until source code and test evidence confirm them.
