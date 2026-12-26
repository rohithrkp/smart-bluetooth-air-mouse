# Smart Wireless Bluetooth Air Mouse

An ESP32-based air mouse that converts hand tilt into wireless cursor movement. An MPU6050 motion sensor supplies accelerometer and gyroscope data over I²C. The ESP32 estimates device orientation, filters unwanted motion, and sends standard Bluetooth Low Energy HID mouse reports to a paired host.

## Features

- Surface-free cursor control using hand tilt
- MPU6050 six-axis motion sensing over I²C
- Gyroscope and accelerometer fusion using a complementary filter
- Startup neutral-position and gyroscope-bias calibration
- Low-pass motion smoothing and a configurable dead zone
- Configurable cursor gain and maximum cursor speed
- Bluetooth HID left-click and right-click
- Button debouncing using GPIO internal pull-ups
- Direct register-level MPU6050 driver without an additional sensor library

## Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 development board with Bluetooth LE | 1 | Main controller and Bluetooth HID device |
| MPU6050 module | 1 | Accelerometer and gyroscope |
| Push button | 2 | Left and right mouse clicks |
| USB cable or regulated 5 V supply | 1 | Power |
| Jumper wires | As required | Interconnections |

## Wiring

### MPU6050 to ESP32

| MPU6050 | ESP32 | Function |
|---|---|---|
| VCC | 3V3 | Sensor power |
| GND | GND | Common ground |
| SDA | GPIO21 | I²C data |
| SCL | GPIO22 | I²C clock |
| AD0 | GND | Selects I²C address `0x68` |

## Circuit Diagram

![Smart Bluetooth Air Mouse Circuit Diagram](C:\Users\Rohith Kannan\OneDrive\Pictures\Screenshots\Screenshot 2026-12-26 203653.png)

### Push buttons

| Button | ESP32 connection | Other terminal |
|---|---|---|
| Left click | GPIO18 | GND |
| Right click | GPIO19 | GND |

The firmware configures both button pins as `INPUT_PULLUP`, so each button is active-LOW. The course report's pin table specifies the MPU6050 connections but does not list the button GPIO numbers. GPIO18 and GPIO19 are the defaults selected in this reconstruction. Confirm them against the assembled board and change `LEFT_BUTTON_PIN` or `RIGHT_BUTTON_PIN` in `config.h` if the physical wiring uses different pins.

Power the ESP32 board through its USB input or a regulated 5 V input supported by the board. Power the MPU6050 from the ESP32 3.3 V rail. Connect all grounds together.

## Software requirements

- Arduino IDE 2.x
- Espressif ESP32 Arduino board package **2.0.17**
- **ESP32 BLE Mouse** library by T-vK, version **0.3.1**
- A Bluetooth-capable ESP32 board based on the original ESP32 family

The firmware uses the `BleMouse.h` API documented by the upstream library. The upstream repository has reports of compatibility problems with some ESP32 Arduino Core 3.x releases, including reproducible crashes on 3.3.7. This project therefore documents Core 2.0.17 as its baseline rather than assuming Core 3.x compatibility.

## Build and upload

1. Install Arduino IDE 2.x.
2. Open Boards Manager and install `esp32 by Espressif Systems` version `2.0.17`.
3. Open Library Manager and install `ESP32 BLE Mouse` by T-vK. If Library Manager does not offer the required version, install release `0.3.1` from the upstream repository.
4. Open `firmware/SmartBluetoothAirMouse/SmartBluetoothAirMouse.ino`.
5. Select the correct ESP32 board, serial port, and upload settings.
6. Connect the ESP32 and upload the sketch.
7. Open Serial Monitor at `115200` baud.

The MPU6050 is checked during startup. Keep the device still while the firmware collects its calibration samples. The Bluetooth device advertises as **Smart Air Mouse** after calibration completes.

## Pairing and operation

1. Power on the ESP32.
2. Wait for the startup calibration to finish.
3. Open Bluetooth settings on the host computer.
4. Pair with **Smart Air Mouse**.
5. Tilt the device to move the cursor. The left and right buttons send their corresponding mouse-button reports.

Calibration establishes the device's orientation at startup as the neutral position. Keep the mouse in its intended resting orientation during calibration. Restart the board to recalibrate.

## Firmware structure

```text
firmware/SmartBluetoothAirMouse/
├── SmartBluetoothAirMouse.ino
├── config.h
├── Mpu6050.h
├── Mpu6050.cpp
├── MotionProcessor.h
├── MotionProcessor.cpp
├── DebouncedButton.h
└── DebouncedButton.cpp
```

- `SmartBluetoothAirMouse.ino` coordinates sensor sampling, Bluetooth connection state, cursor reports, and click events.
- `Mpu6050` configures the sensor registers and reads the six motion axes over I²C.
- `MotionProcessor` performs startup calibration, complementary filtering, angle smoothing, dead-zone handling, and cursor scaling.
- `DebouncedButton` provides stable active-LOW button state transitions.
- `config.h` contains hardware pin assignments and motion-tuning parameters.

## Tuning

Edit the constants in `config.h` and upload again:

| Parameter | Effect |
|---|---|
| `CURSOR_GAIN` | Higher values make the cursor move faster for the same tilt |
| `MOTION_DEAD_ZONE_DEG` | Higher values ignore more small movements and sensor noise |
| `MOTION_SMOOTHING` | Higher values make the filtered response settle faster; lower values smooth more strongly |
| `MAX_CURSOR_SPEED` | Limits the maximum mapped cursor velocity |
| `LEFT_BUTTON_PIN` | Changes the left-click GPIO |
| `RIGHT_BUTTON_PIN` | Changes the right-click GPIO |

If horizontal or vertical movement is reversed for the way the sensor is mounted, adjust the signs of `velocityX` or `velocityY` in `MotionProcessor.cpp`.

## Design notes

The MPU6050 is configured for ±2 g acceleration and ±250 °/s angular velocity. The sample rate is configured to 100 Hz with the digital low-pass filter enabled. The complementary filter uses gyro integration for short-term response and accelerometer tilt estimates to limit long-term gyro drift. A separate smoothing stage and dead zone reduce cursor jitter. Fractional cursor movement is accumulated so small movements are not discarded at every sample.

This repository is a clean firmware reconstruction based on the course project's documented circuit, components, and intended behavior. The original source code was not available with the report. The implementation and pin assignments should be validated on the physical prototype before claiming specific measured performance or exact reproduction of the original firmware.

## References

- [T-vK ESP32 BLE Mouse library](https://github.com/T-vK/ESP32-BLE-Mouse)
- [T-vK BLE Mouse library API](https://github.com/T-vK/ESP32-BLE-Mouse/blob/master/BleMouse.h)
- [MPU-6000/MPU-6050 Register Map and Descriptions](https://www.olimex.com/Products/Modules/Sensors/MOD-MPU6050/resources/RM-MPU-60xxA_rev_4.pdf)
- [Espressif Arduino-ESP32 documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
