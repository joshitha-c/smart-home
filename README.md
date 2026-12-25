# SmartHome controller

this is a customised smart home automation system designed using kicad. it has a single integrated pcb that combines the main controller, power management, relay control, sensor circuits, energy monitoring and communication interfaces. the board uses an ESP32-S3 as the main controller and includes six independent relay channels for controlling connected appliances. it also includes temperature, humidity, pressure, light, motion, door and water leak sensing.

the system has wifi and Bluetooth connectivity, along with rs 485 communication for wired connections. it also includes an oled display, rotary encoder, physical control buttons, a buzzer and an  rgb led for user interaction. a microsd card interface is included for storing sensor readings, energy data and system events. the design brings the main smart home electronics together on one pcb.

## main features

- ESP32-S3-WROOM-1-N8 main controller
- six independent 5V relay channels
- 12V DC power input
- 5V and 3.3V regulated power supplies
- Wi-Fi and Bluetooth connectivity
- SHT31-D temperature and humidity sensor
- BMP280 pressure sensor
- BH1750 ambient light sensor
- PIR motion sensor input
- reed switch door and window monitoring
- water leak detection input
- INA226 energy monitoring
- DS3231 real-time clock
- 1.54-inch OLED display
- rotary encoder and physical control buttons
- RGB status LED and buzzer
- microSD card storage
- RS-485 communication using THVD1400
- USB-C programming interface
- expansion and debugging connectors
# Bill of Materials
# SmartHome Nexus BOM

| Name | Quantity | Unit Price | Total Cost | Link | Distributor |
|---|---:|---:|---:|---|---|
| ESP32-S3-WROOM-1-N8 module | 1 | 4.4128 | 4.41 | [Link](https://www.lcsc.com/product-detail/C2913198.html) | LCSC |
| SC16IS752IPW I2C to dual UART | 1 | 6.0757 | 6.08 | [Link](https://www.lcsc.com/product-detail/C57156.html) | LCSC |
| TCA9554PWR I/O expander | 1 | 0.9491 | 0.95 | [Link](https://www.lcsc.com/product-detail/C477924.html) | LCSC |
| THVD1400DR RS-485 transceiver | 1 | 0.5006 | 0.50 | [Link](https://www.lcsc.com/product-detail/C3235232.html) | LCSC |
| DS3231SN real time clock | 1 | 6.9688 | 6.97 | [Link](https://www.lcsc.com/product-detail/C9866.html) | LCSC |
| SHT31-DIS temperature and humidity sensor | 1 | 4.5844 | 4.58 | [Link](https://jlcpcb.com/partdetail/C80862) | JLCPCB |
| BMP280 pressure sensor | 1 | 13.1478 | 13.15 | [Link](https://www.lcsc.com/product-detail/C83291.html) | LCSC |
| BH1750FVI light sensor | 1 | 0.9336 | 0.93 | [Link](https://www.lcsc.com/product-detail/C78960.html) | LCSC |
| INA226 power monitor | 1 | 0.6700 | 0.67 | [Link](https://www.lcsc.com/product-detail/C49851.html) | LCSC |
| AP63205WU-7 5V buck converter | 1 | 0.4653 | 0.47 | [Link](https://www.lcsc.com/product-detail/C2071056.html) | LCSC |
| AP63203WU-7 3.3V buck converter | 1 | 0.9300 | 0.93 | [Link](https://www.digikey.com/en/products/detail/diodes-incorporated/AP63203WU-7/9858426) | DigiKey |
| AP2112K-3.3 LDO | 1 | 0.1675 | 0.17 | [Link](https://www.lcsc.com/product-detail/C51118.html) | LCSC |
| TPS2553DBVR-1 current limit switch | 1 | 0.5699 | 0.57 | [Link](https://www.lcsc.com/product-detail/C111738.html) | LCSC |
| USBLC6-2SC6 USB ESD protection | 1 | 0.1636 | 0.16 | [Link](https://www.lcsc.com/product-detail/C7519.html) | LCSC |
| FDS9435A P-MOSFET | 1 | 0.3475 | 0.35 | [Link](https://www.lcsc.com/product-detail/C87670.html) | LCSC |
| AO3400A N-MOSFET | 8 | 0.0788 | 0.63 | [Link](https://www.lcsc.com/product-detail/C20917.html) | LCSC |
| HS154L03W2C01 OLED 1.54in | 1 | 7.0273 | 7.03 | [Link](https://www.lcsc.com/product-detail/C7465999.html) | LCSC |
| Relay Hongfa JQC-3FF 5V SPDT | 6 | 0.9232 | 5.54 | [Link](https://www.lcsc.com/product-detail/C9221.html) | LCSC |
| EC11E18244AU rotary encoder | 1 | 2.3900 | 2.39 | [Link](https://www.lcsc.com/product-detail/C202365.html) | LCSC |
| TS-1187A tactile switch | 10 | 0.0198 | 0.20 | [Link](https://www.lcsc.com/product-detail/C318884.html) | LCSC |
| DSHP03TSGER 3-way DIP switch | 1 | 0.5861 | 0.59 | [Link](https://www.lcsc.com/product-detail/C3293143.html) | LCSC |
| PKLCS1212E4001-R1 buzzer | 1 | 1.0407 | 1.04 | [Link](https://www.lcsc.com/product-detail/C113159.html) | LCSC |
| CR2032 battery holder MYOUNG BS-07-A1BJ001 | 1 | 0.4018 | 0.40 | [Link](https://www.lcsc.com/product-detail/C2979167.html) | LCSC |
| USB-C 16P HRO TYPE-C-31-M-12 | 1 | 0.1888 | 0.19 | [Link](https://www.lcsc.com/product-detail/C165948.html) | LCSC |
| microSD socket Hirose DM3AT-SF-PEJM5 | 1 | 1.3999 | 1.40 | [Link](https://www.lcsc.com/product-detail/C114218.html) | LCSC |
| Phoenix 1715734 screw terminal 3-pin 5.08mm | 7 | 0.7509 | 5.26 | [Link](https://www.lcsc.com/product-detail/C480520.html) | LCSC |
| Phoenix 1715721 screw terminal 2-pin 5.08mm | 1 | 0.5114 | 0.51 | [Link](https://www.lcsc.com/product-detail/C480516.html) | LCSC |
| JST SH 4-pin SM04B-SRSS-TB | 2 | 0.2286 | 0.46 | [Link](https://www.lcsc.com/product-detail/C160404.html) | LCSC |
| JST XH 4-pin B4B-XH-A | 1 | 0.0505 | 0.05 | [Link](https://www.lcsc.com/product-detail/C144395.html) | LCSC |
| JST XH 3-pin B3B-XH-A | 1 | 0.0484 | 0.05 | [Link](https://www.lcsc.com/product-detail/C144394.html) | LCSC |
| JST XH 2-pin B2B-XH-A | 3 | 0.0376 | 0.11 | [Link](https://www.lcsc.com/product-detail/C158012.html) | LCSC |
| IDC box header 2x5 2.54mm | 1 | 0.1044 | 0.10 | [Link](https://www.lcsc.com/product-detail/C5665.html) | LCSC |
| Pin header 1x6 2.54mm | 1 | 0.0421 | 0.04 | [Link](https://www.lcsc.com/product-detail/C37208.html) | LCSC |
| Littelfuse 0154003.DR 3A fuse with holder | 1 | 1.7061 | 1.71 | [Link](https://www.lcsc.com/product-detail/C206912.html) | LCSC |
| SMD1206P020TF 200mA resettable fuse | 2 | 0.0925 | 0.19 | [Link](https://www.lcsc.com/product-detail/C20984.html) | LCSC |
| SWPA6045S4R7MT 4.7uH inductor | 1 | 0.0721 | 0.07 | [Link](https://jlcpcb.com/partdetail/C78804) | JLCPCB |
| SWPA8040S3R9MT 3.9uH inductor | 1 | 0.1141 | 0.11 | [Link](https://jlcpcb.com/partdetail/C316349) | JLCPCB |
| SMBJ14A TVS diode | 1 | 0.1344 | 0.13 | [Link](https://www.lcsc.com/product-detail/C493202.html) | LCSC |
| SMBJ30CA TVS diode | 6 | 0.0522 | 0.31 | [Link](https://www.lcsc.com/product-detail/C113999.html) | LCSC |
| SM712-02HTG RS-485 TVS diode | 1 | 0.3125 | 0.31 | [Link](https://www.lcsc.com/product-detail/C172881.html) | LCSC |
| SRV05-4 ESD diode array | 5 | 0.2046 | 1.02 | [Link](https://www.lcsc.com/product-detail/C85364.html) | LCSC |
| PESD24VL1BA ESD diode | 3 | 0.0748 | 0.22 | [Link](https://www.lcsc.com/product-detail/C69324.html) | LCSC |
| BAT54S Schottky diode | 3 | 0.0130 | 0.04 | [Link](https://www.lcsc.com/product-detail/C7420333.html) | LCSC |
| 1N4148W diode | 7 | 0.0123 | 0.09 | [Link](https://www.lcsc.com/product-detail/C81598.html) | LCSC |
| WS2812B-B/T RGB LED | 1 | 0.1182 | 0.12 | [Link](https://www.lcsc.com/product-detail/C2761795.html) | LCSC |
| Red LED 0603 | 9 | 0.0077 | 0.07 | [Link](https://www.lcsc.com/product-detail/C2286.html) | LCSC |
| Crystal 14.7456MHz 3225 | 1 | 0.0922 | 0.09 | [Link](https://www.lcsc.com/product-detail/C19711732.html) | LCSC |
| 20mOhm 2512 shunt resistor | 1 | 0.0716 | 0.07 | [Link](https://www.lcsc.com/product-detail/C105360.html) | LCSC |
| 10k resistors 0603 | 36 | 0.0014 | 0.05 | [Link](https://www.lcsc.com/product-detail/C25804.html) | LCSC |
| 1k resistors 0603 | 12 | 0.0015 | 0.02 | [Link](https://www.lcsc.com/product-detail/C21190.html) | LCSC |
| 100 ohm resistors 0603 | 8 | 0.0014 | 0.01 | [Link](https://www.lcsc.com/product-detail/C22775.html) | LCSC |
| 4.7k resistors 0603 | 5 | 0.0014 | 0.01 | [Link](https://www.lcsc.com/product-detail/C23162.html) | LCSC |
| 22 ohm resistors 0603 | 4 | 0.0014 | 0.01 | [Link](https://www.lcsc.com/product-detail/C23345.html) | LCSC |
| 10 ohm resistors 0603 | 4 | 0.0014 | 0.01 | [Link](https://www.lcsc.com/product-detail/C22859.html) | LCSC |
| 499 ohm resistors 0603 | 3 | 0.0043 | 0.01 | [Link](https://www.lcsc.com/product-detail/C844788.html) | LCSC |
| 100k resistors 0603 | 2 | 0.0016 | 0.01 | [Link](https://www.lcsc.com/product-detail/C25803.html) | LCSC |
| 47k resistors 0603 | 2 | 0.0034 | 0.01 | [Link](https://www.lcsc.com/product-detail/C25819.html) | LCSC |
| 5.1k resistors 0603 | 2 | 0.0015 | 0.01 | [Link](https://www.lcsc.com/product-detail/C23186.html) | LCSC |
| 1.5k resistors 0603 | 2 | 0.0015 | 0.01 | [Link](https://www.lcsc.com/product-detail/C22843.html) | LCSC |
| 390 ohm resistors 0603 | 2 | 0.0016 | 0.01 | [Link](https://www.lcsc.com/product-detail/C23151.html) | LCSC |
| 120 ohm resistor 1206 | 1 | 0.0043 | 0.01 | [Link](https://www.lcsc.com/product-detail/C17909.html) | LCSC |
| 330 ohm resistor array 4x0603 | 2 | 0.0214 | 0.04 | [Link](https://www.lcsc.com/product-detail/C12018.html) | LCSC |
| 100nF capacitors 0603 | 36 | 0.0043 | 0.15 | [Link](https://www.lcsc.com/product-detail/C14663.html) | LCSC |
| 10uF capacitors 1206 | 8 | 0.0729 | 0.58 | [Link](https://www.lcsc.com/product-detail/C13585.html) | LCSC |
| 22uF capacitors 1206 | 5 | 0.0632 | 0.32 | [Link](https://www.lcsc.com/product-detail/C12891.html) | LCSC |
| 1uF capacitors 0603 | 3 | 0.0087 | 0.03 | [Link](https://www.lcsc.com/product-detail/C15849.html) | LCSC |
| 10nF capacitors 0603 | 2 | 0.0033 | 0.01 | [Link](https://www.lcsc.com/product-detail/C100042.html) | LCSC |
| 15pF capacitors 0603 | 2 | 0.0112 | 0.02 | [Link](https://www.lcsc.com/product-detail/C1644.html) | LCSC |
| 100uF capacitor electrolytic | 1 | 0.1047 | 0.10 | [Link](https://www.lcsc.com/product-detail/C7442639.html) | LCSC |
| PCB 4-layer 209.5x153.5mm | 5 | 17.6420 | 88.21 | [Link](https://cart.jlcpcb.com/quote) | JLCPCB |
| PCB assembly | 1 | 16.00 | 16.00 | [Link](https://jlcpcb.com/help/article/pcb-assembly-price) | JLCPCB |
| Extended part loading fee | 35 | 3.0700 | 107.45 | [Link](https://jlcpcb.com/help/article/pcb-assembly-price) | JLCPCB |
| **TOTAL** | | | **284.52** | | |
## pcb design

the complete circuit is designed in KiCad with separate sections for the main controller, power management, relay control, sensors, energy monitoring, display, storage and communication. all these sections are planned to work together on a single PCB.

the project is designed around a 12V DC power supply with six relay channels for controlling connected devices. the PCB will also be used as the basis for creating a custom enclosure in Fusion 360. the initial design is intended for low-voltage DC applications, with mains operation requiring additional safety and isolation design.
# Schematic
<img width="1643" height="827" alt="758686834-f984d818-b096-4799-82d8-c1424c810ed8" src="https://github.com/user-attachments/assets/68ba29ed-7257-4dcf-bbaa-7d0d4f0be172" />
# PCB
<img width="844" height="570" alt="758963692-b27355d4-3bf6-4b2c-8bfa-ed6c07c78449" src="https://github.com/user-attachments/assets/5c537cd9-7b00-4fce-92ca-8f5c9c75bf35" />

# 3D View
<img width="1040" height="715" alt="image" src="https://github.com/user-attachments/assets/529c4660-24bd-4c3d-a737-8d4d947b436c" />
