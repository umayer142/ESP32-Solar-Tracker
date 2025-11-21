# ESP32-Solar-Tracker

This project is a 1-axis solar tracker using an ESP32. It automatically positions a solar panel towards the sun using two LDRs (Light Dependent Resistors) and a servo motor. It also monitors power output using an INA219 sensor and provides remote control and telemetry via Blynk IoT. Two relays are included for switching external loads, like pumps or appliances.

1. Hardware Components & Functions

ESP32 Microcontroller
Controls the servo, reads sensors, communicates with Blynk, and handles logic.

Servo Motor
Moves the solar panel. Controlled from GPIO18 via the ESP32Servo library.

LDR Sensors (Left & Right)
Connected to GPIO34 and GPIO35 (analog inputs). Measure sunlight intensity. The servo adjusts the panel towards the brighter LDR.

INA219 Sensor (I2C)
Measures panel/load voltage, current, and calculates power. Uses SDA=GPIO21, SCL=GPIO22.

Relays (2x)
Controlled via GPIO25 and GPIO26. Can switch external devices. Relays are active-low, so LOW turns them on.

Blynk IoT
Sends telemetry: voltage, current, power, servo position. Allows remote enabling/disabling of the tracker and controlling relays.

2. Software Logic
LDR-based Tracking

Read analog values from left (L) and right (R) LDR sensors.

Compute difference diff = L - R.

If abs(diff) > diffThreshold (to ignore small variations/noise):

If diff > 0, move servo left.

If diff < 0, move servo right.

Servo position is clamped between servoMin and servoMax.

Updated position is sent to Blynk (V8).

Power Telemetry

Read voltage (V) and current (I) from INA219.

Calculate power = V × I.

Send readings to Blynk (V5=Voltage, V6=Current, V7=Power).

Relay Control

Relay-1: Controlled via Blynk virtual pin V0.

Relay-2: Controlled via Blynk virtual pin V1.

Active-low logic: writing HIGH turns relay off, LOW turns it on.

Tracker Enable/Disable

Virtual pin V9 toggles tracker movement (trackerEnabled).

3. Timers

trackSun() runs every 500ms to adjust the panel.

pushPowerStats() runs every 1s to update power readings.

4. Pin Summary
Component	ESP32 Pin
LDR Left	34
LDR Right	35
Servo	18
Relay 1	25
Relay 2	26
INA219 SDA	21
INA219 SCL	22
5. Optional Features

Adjust stepSize for smoother or faster movement.

Adjust diffThreshold to ignore small sensor noise.

Servo limits (servoMin, servoMax) prevent mechanical collisions.
