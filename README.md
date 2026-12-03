# ESP32-CAM Temperature Monitoring System

![Language](https://img.shields.io/badge/Language-C-blue)
![Framework](https://img.shields.io/badge/Framework-ESP--IDF-red)
![Platform](https://img.shields.io/badge/Platform-ESP32--CAM-orange)
![Sensor](https://img.shields.io/badge/Sensor-BME280-green)

An embedded temperature monitoring and alert system built using the ESP32-CAM and BME280 sensor. The system displays temperature readings and status on a 16x2 I2C LCD and uses red and green LEDs as visual indicators.

Developed in C using Espressif's ESP-IDF framework and FreeRTOS, with direct I2C register communication and temperature compensation.

## Features

- Continuous temperature monitoring in degrees Celsius
- 16x2 I2C LCD displaying temperature and system status
- Green LED for normal temperature and red LED for high temperature
- Temperature hysteresis to prevent rapid switching between alert states
- Automatic detection of common LCD I2C addresses
- BME280 chip identification and factory calibration compensation
- Serial logging and sensor error handling
- Standalone operation without Wi-Fi or internet access

## Hardware Requirements

- ESP32-CAM development board
- BME280 temperature sensor module
- 16x2 LCD with PCF8574 I2C backpack
- Red and green LEDs
- Current-limiting resistors for the LEDs
- Jumper wires and suitable power supply
- USB-to-UART programmer or ESP32-CAM programming board
- I2C pull-ups and level shifter if required by the modules

## Pin Configuration

| Component | Signal | ESP32-CAM GPIO |
| --- | --- | --- |
| BME280 and LCD | SDA | GPIO 13 |
| BME280 and LCD | SCL | GPIO 14 |
| Green LED | Output | GPIO 2 |
| Red LED | Output | GPIO 15 |

The BME280 and LCD share an I2C bus operating at 100 kHz. The sensor address is `0x76`; the LCD driver checks `0x27` and `0x3F` first, then scans other compatible addresses.

**Hardware note:** Use a common ground and ensure that I2C signals are safe for the ESP32's 3.3 V GPIO. A 5 V LCD backpack may require a bidirectional level shifter. GPIO 2 and GPIO 15 are boot-strapping pins, and the selected GPIOs overlap with the microSD interface on common ESP32-CAM boards. Verify wiring before powering or flashing the board.

## Temperature Alert Logic

| Temperature | System behavior |
| --- | --- |
| At or above 28.0 °C | HIGH — red LED on |
| At or below 25.5 °C | NORMAL — green LED on |
| Between 25.5 °C and 28.0 °C | Retains previous status |

The hysteresis band prevents repeated LED switching when the temperature fluctuates near the upper threshold. The system starts in the normal state and updates readings approximately once per second.

Thresholds can be modified in `main/main.c`:

```c
#define HIGH_THRESHOLD   28.0f
#define NORMAL_THRESHOLD 25.5f
```

## Software and Tools

- C programming language
- Espressif ESP-IDF v5.5.6 (original project configuration)
- FreeRTOS
- CMake
- ESP-IDF I2C and GPIO drivers

## Build and Flash

Install [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/) and open an ESP-IDF terminal in the project directory.

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```

Replace `PORT` with your serial port (for example, `COM3` on Windows or `/dev/ttyUSB0` on Linux). Put the ESP32-CAM into download mode if required by your programmer.

## Project Structure

```text
esp32cam-temperature-monitor/
├── main/
│   ├── main.c
│   └── CMakeLists.txt
├── CMakeLists.txt
├── sdkconfig
├── .gitignore
└── README.md
```

## Example Display

Normal temperature:

```text
Temp: 25.20 C
STATUS: NORMAL
```

High temperature:

```text
Temp: 29.10 C
STATUS: HIGH
```

## Future Improvements

- Humidity and atmospheric pressure monitoring
- Wi-Fi-based remote monitoring
- Temperature data logging
- Configurable alert thresholds
- Camera integration for visual monitoring

## Project Scope

This project demonstrates embedded C programming, I2C communication, sensor calibration, GPIO control, LCD interfacing, and FreeRTOS timing. The ESP32-CAM is used as the microcontroller platform; camera functionality is not implemented in the current firmware.
