# SmartHome 

SmartHome Nexus is an advanced smart home automation and monitoring system designed in KiCad. It uses an ESP32-S3-WROOM-1 as the main controller and has six independently controlled relay channels for managing different appliances. The board includes temperature and humidity, pressure, light and motion sensors, along with door and water-leak monitoring inputs. It also has an INA226 power monitoring circuit for tracking voltage, current and energy consumption, and a DS3231 real-time clock for accurate timekeeping.

The project includes a 1.54-inch OLED display, six relay control buttons, a rotary encoder, an RGB LED and a buzzer for physical interaction and system notifications. It also supports microSD storage for saving sensor readings, energy data and system events. For communication, the board uses the ESP32-S3's built-in Wi-Fi and Bluetooth capabilities, along with an RS-485 interface and additional expansion connectors for connecting external devices.

The PCB is designed as a single integrated board with a 12V DC input, 5V and 3.3V power regulation, USB-C programming, protection circuits and multiple communication interfaces. The design also includes provisions for future features such as Home Assistant integration, MQTT communication, appliance scheduling, energy reports, remote monitoring and automated control.

The project is designed as a complete smart home controller with a focus on combining appliance control, environmental monitoring, security, energy tracking and data logging into one board.

## Components used

- ESP32-S3-WROOM-1-N8
- SC16IS752 I2C to Dual UART
- TCA9554 I/O Expander
- THVD1400 RS-485 Transceiver
- DS3231 Real-Time Clock
- SHT31-D Temperature and Humidity Sensor
- BMP280 Pressure Sensor
- BH1750 Ambient Light Sensor
- INA226 Power Monitor
- Six 5V SPDT Relays
- 1.54-inch OLED Display
- microSD Card Socket
- Rotary Encoder and Tactile Buttons
- RGB LED and Buzzer
- USB-C Programming Connector
- Power Regulators and Protection Components
- Various resistors, capacitors, connectors and supporting components

## PCB Details

- PCB Design: KiCad
- PCB Layers: 4
- PCB Dimensions: 209.5 × 153.5 mm
- Main Controller: ESP32-S3-WROOM-1
- Input Supply: 12V DC
- Relay Channels: 6
- Communication: Wi-Fi, Bluetooth, I2C, SPI, UART and RS-485

## Estimated Cost

- Components and PCB: $161.07
- PCB Assembly: $16.00
- Extended Part Loading Fee: $107.45

**Total Estimated Cost: $284.52**

The project is designed to be expandable, with additional interfaces and hardware provisions for adding more sensors and automation features in the future.
