## hrs spent: 1.25
# date: 23/12
### Journal0:
in this part,added the ESP32-S3-WROOM-1 as the main controller and planned the power supply section with a 12v dc input, protection components, and buck converters to generate the required 5V and 3.3v outputs.i also worked on the usb c programming connection with esd protection, along with the reset and boot buttons and power indicator leds.the main focus of this phase was to set up a stable power system and the basic controller connections so that the other modules can be added in the upcoming phases.i also considered keeping the usb c power separate from the main board supply.
<img width="785" height="622" alt="image" src="https://github.com/user-attachments/assets/9a15eceb-e50d-4c01-ba50-30f36dc757b9" />
<img width="581" height="281" alt="image" src="https://github.com/user-attachments/assets/d794eef0-2fd3-44d1-83e0-63186d5c17cc" />
<img width="1047" height="656" alt="image" src="https://github.com/user-attachments/assets/c586e55e-dbc0-4433-91f0-f625caf06fea" />
## hrs spent: 1
# date: 23/12
### Journal1:
In this phase, I worked on the six-channel relay control section of the project. I added the circuit design for controlling six different appliances independently using relays connected to the ESP32-S3. I also worked on the relay driver circuits, flyback protection, and status LEDs to indicate which relays are active. The design includes manual override controls and properly labelled output connectors for each channel. I also focused on making sure the relays stay in a safe default state during startup or when the controller resets. This phase mainly focused on building the appliance control section and connecting it with the main controller so that each channel can be controlled independently.
<img width="1751" height="782" alt="image" src="https://github.com/user-attachments/assets/8965352b-674a-4788-9476-1e97683d583e" />
<img width="948" height="792" alt="image" src="https://github.com/user-attachments/assets/53347549-1aa7-4096-ac6c-1a2ff711af0b" />
## hrs spent: 1
# date: 23/12
### Journal2:
in this part,i worked on adding the environmental and security sensors to theproject.i included the sht31-d for temperature and humidity, bmp280 for pressure, BH1750 for ambient light, and a PIR sensor for motion detection. I also added inputs for monitoring doors and windows using a magnetic reed switch and detecting water leaks. I worked on connecting the I2C sensors to the ESP32-S3 and adding the required supporting components like pull-up resistors, capacitors and protection circuits.i also checked the gpio assignments to avoid conflicts with the existing relay and controller sections.
<img width="1365" height="785" alt="image" src="https://github.com/user-attachments/assets/e4aba513-0076-47f6-b2bd-07add09b49aa" />
<img width="1476" height="513" alt="image" src="https://github.com/user-attachments/assets/895d0d48-8d74-4295-b1f2-e80b02f9f9c4" />
## hrs spent: 1.25
# date: 23/12
### Journal3:
in this part,i worked on adding the advanced energy monitoring and real time clock section project.i focused on using an ina226 based monitoring circuit to measure voltage,current and power consumption, along with tracking accumulated energy usage.i also planned features like overcurrent and undervoltage alerts, and detecting unusual power consumption.i added the DS3231 real time clock with a backup battery so the system can maintain accurate time even when the main power is disconnected.i also prepared the design for future features like energy reports, appliance runtime tracking, scheduled automation and historical data logging.
<img width="992" height="386" alt="image" src="https://github.com/user-attachments/assets/66995afe-77af-4899-9c7d-9951bf3734db" />
<img width="561" height="337" alt="image" src="https://github.com/user-attachments/assets/9021345d-85df-4990-a82f-1e052fb75cbf" />
## hrs spent: 1.25
# date: 23/12
### Journal4:
i worked on adding the display and physical control interface to the .i included an OLED display to show important information like relay states, sensor readings, energy consumption, date and time, and network status.i also added 6 dedicated buttons for controlling the relays, along with a rotary encoder for navigating through the menus. apart from that,i worked on adding a buzzer and an rgb status led for alerts and system feedback.i also planned the interface to support features like energy monitoring, scheduling, sensor information, security alerts and system settings. 
<img width="665" height="806" alt="image" src="https://github.com/user-attachments/assets/640d1f44-bfaa-48cb-9fe0-1cdee4585a15" />
<img width="1113" height="506" alt="image" src="https://github.com/user-attachments/assets/e6bcee49-059b-488b-905e-c3d4ecb91137" />
<img width="546" height="633" alt="image" src="https://github.com/user-attachments/assets/b280841d-1215-4f43-8235-0273c4b1504a" />
## hrs spent: 2
# date: 24/12
### Journal5:
in this part,i worked on adding the storage and communication interfaces ,i included a microsd card circuit for storing sensor readings, energy consumption data, relay activity and security events with timestamps.i also worked on preparing the existing esp32 wifi and ble features for remote monitoring and future Home assisstant integration. along with that,i added an rs485 communication interface and expansion connectors for connecting external sensors and other devices.i also considered adding proper esd protection, debugging connections and protected power outputs to make the board more reliable and expandable.
<img width="973" height="356" alt="image" src="https://github.com/user-attachments/assets/36cd2956-5022-49a3-90db-6fb46cb5b594" />
<img width="926" height="292" alt="image" src="https://github.com/user-attachments/assets/4c30d08d-373f-4681-a92e-9a286bbd13fa" />
<img width="1011" height="752" alt="image" src="https://github.com/user-attachments/assets/b1552ba1-8dae-4da0-8f34-a952ee575ec2" />
<img width="521" height="245" alt="image" src="https://github.com/user-attachments/assets/f2550351-c8fe-4c13-b0f0-12330bfa5b75" />
## hrs spent: 2
# date: 24/12
### Journal6:
In this phase, I worked on integrating all the different sections of the SmartHome Nexus project into one complete schematic. I reviewed the ESP32-S3 controller, six-channel relay circuit, sensors, energy monitoring, RTC, display, storage and communication interfaces to make sure everything was properly connected. I also checked the GPIO assignments, I2C, SPI and UART connections to identify any conflicts. Along with that, I reviewed the power distribution, component ratings, protection circuits and current requirements of the different sections. I also worked on cleaning up the schematic, organizing the components and checking the ERC warnings in KiCad. The main focus of this phase was to bring the entire design together, fix possible connection issues and make sure the schematic was properly prepared for the final PCB layout.
