# ESP32-Solar-Tracker

Single-axis ESP32 solar tracker: two LDRs steer a servo-mounted panel toward the brighter side, an INA219 measures voltage, current and power, and Blynk IoT gives remote control of the tracker and two relays.

## Features

- **Single-axis LDR tracking:** compares a left and a right LDR every 500 ms and turns the servo 5° toward the brighter one.
- **Noise gate:** no movement while the LDR difference is under 120 ADC counts.
- **Servo limits:** position is kept between 10° and 170° to protect the mechanics.
- **Power monitoring:** INA219 bus voltage, current and calculated power, sent to Blynk every second.
- **Two relay outputs:** switch external loads from the Blynk app (active-LOW relay modules).
- **Remote enable/disable:** turn tracking on or off from Blynk.

## Hardware

| Part | Purpose | Notes |
|---|---|---|
| ESP32 dev board | Main controller | Exact board: TODO |
| Servo motor | Rotates the panel | Pulse range 500–2500 µs. Model: TODO |
| 2 × LDR (with divider resistors) | Light sensing, left and right | Resistor values: TODO |
| INA219 current/voltage sensor | Power telemetry | I2C |
| 2-channel relay module | Switching external loads | Active LOW |
| Solar panel | Power source | Rating: TODO |
| Power supply | Power for ESP32, servo and relays | TODO |

## Wiring

| ESP32 pin | Connected to |
|---|---|
| 3V3 | LDR dividers, INA219 VCC |
| 5V | Relay module (if it needs 5 V) |
| GND | All grounds |
| GPIO 34 | LDR left |
| GPIO 35 | LDR right |
| GPIO 18 | Servo signal |
| GPIO 25 | Relay 1 IN |
| GPIO 26 | Relay 2 IN |
| GPIO 21 | INA219 SDA |
| GPIO 22 | INA219 SCL |

Servo power wiring: TODO (not shown in `diagram.txt`).

### Blynk virtual pins

| Pin | Direction | Data |
|---|---|---|
| V0 | App → ESP32 | Relay 1 on/off |
| V1 | App → ESP32 | Relay 2 on/off |
| V5 | ESP32 → App | Voltage (V) |
| V6 | ESP32 → App | Current (A) |
| V7 | ESP32 → App | Power (W) |
| V8 | ESP32 → App | Servo position (°) |
| V9 | App → ESP32 | Tracker enable/disable |

## Build and upload

1. Install the ESP32 board package in the Arduino IDE (or use PlatformIO with an `esp32dev`-type environment).
2. Install these libraries:
   - Blynk
   - Adafruit INA219
   - ESP32Servo
3. Open `smart_solar_tracker.ino` and fill in your own `BLYNK_TEMPLATE_ID`, `BLYNK_AUTH_TOKEN`, Wi-Fi SSID and password.
4. Adjust `servoMin`, `servoMax`, `stepSize` and `diffThreshold` for your mount if needed.
5. Select your ESP32 board and port, then upload. Serial Monitor runs at 115200 baud.

## Demo

![demo](docs/demo.gif)

## License

Released under the [MIT License](LICENSE).
