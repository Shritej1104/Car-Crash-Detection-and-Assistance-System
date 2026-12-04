# Car Crash Detection and Assistance System

Arduino-based vehicle crash detector that sends an SMS with a Google Maps link and places a call to an emergency contact, with a 30-second cancel window to suppress false alarms.

B.E. Electronics major project, Vidyalankar Institute of Technology, Mumbai (2023–2024). Team: Shritej Magare, Meet Limbani, Sahil Sharma, Bhargav Rane; guide: Dr. Nayana Mahajan. Paper submitted to the International Conference on Advances in Technology and Management (ICATM 2024).

<p align="center"><img src="docs/connections.svg" width="760" alt="Connections: accelerometer on A1 to A3, LCD on A4 and A5, buzzer and button on D12 and D11, GPS on D8 and D9, GSM on D2 and D3"></p>

## How it works

1. Every 2 ms the Arduino reads the three analogue axes of a GY-61 (ADXL335) accelerometer.
2. It computes the change since the previous reading: `magnitude = sqrt(dx² + dy² + dz²)` (ADC units).
3. If `magnitude ≥ sensitivity` (default 20), it flags an impact, sounds the buzzer, shows "Crash Detected" on the LCD and reads the GPS position. A de-bounce counter ignores further vibration for 75 cycles.
4. If the driver does not press the cancel button within 30 s, the SIM800L calls the emergency number and sends an SMS with a `maps.google.com` link to the last GPS fix.
5. Sending the SMS command `get gps` to the device returns its current location, so it also works as a simple tracker.

No internet connection is needed — only a GSM SIM card.

## Hardware

| Part | Role | Connection |
|---|---|---|
| Arduino Nano (ATmega328P) | Controller | — |
| GY-61 / ADXL335 accelerometer | Impact sensing | X/Y/Z → A1/A2/A3 |
| SIM800L GSM module | SMS and call | SoftwareSerial D2/D3; powered from a 3.7 V Li-ion cell |
| NEO-6M GPS module | Location | AltSoftSerial D8/D9 |
| 16×2 LCD with I2C backpack | Status display | SDA/SCL → A4/A5 |
| Buzzer, push button | Alert, cancel | D12, D11 |

## Repository layout

```
firmware/accident-alert-gsm/   main sketch: impact detection, GPS, SMS + call, cancel button, SMS commands
firmware/algorithm-test/       accelerometer-only sketch for tuning the sensitivity threshold
firmware/i2c-scanner/          finds the LCD's I2C address
firmware/lcd-test/             checks the LCD wiring
docs/                          connection diagram, project paper
```

## Build and flash

1. Install the Arduino IDE and, from the Library Manager: **LiquidCrystal I2C**, **AltSoftSerial** (Paul Stoffregen), **TinyGPSPlus** (Mikal Hart).
2. Run `i2c-scanner` and set the LCD address in the main sketch (default `0x27`).
3. Run `algorithm-test` with the device mounted, and tune `sensitivity` so that normal driving bumps stay below it.
4. Set `EMERGENCY_PHONE` (with country code) in `accident-alert-gsm.ino` and flash it to the Nano.

## Results and limitations

- No test results are recorded in the project files: no detection rate, false-alarm rate or alert latency. **[Add what was actually tested, e.g. drop tests on the bench, number of trials, SMS delivery time.]**
- A fixed threshold on raw ADC change cannot tell a crash from a pothole at speed; the 30-second cancel button is the safeguard.
- No severity estimate, no data logging, and no tamper protection for the emergency number.

## Credits

The main sketch matches the structure of a widely shared open-source Arduino "Accident Alert System" design (SIM800L + NEO-6M + ADXL335). **[If it was adapted from a tutorial or repository, link it here, and state what the team changed or built: hardware assembly, threshold tuning, testing, paper.]**

## Possible next steps

- Log accelerometer data during normal driving to set the threshold from measurements.
- Replace the analogue ADXL335 with a digital IMU (e.g. MPU-6050) and detect crashes from acceleration in g rather than ADC change.
