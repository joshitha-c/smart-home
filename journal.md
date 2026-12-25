<img width="1647" height="882" alt="image" src="https://github.com/user-attachments/assets/74306315-6115-4b61-bf5e-c468038556ca" />## hrs spent: 1.25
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
## hrs spent: 1.5
# date: 25/12
### Journal6:
i worked on integrating all the different sections of the project into one complete schematic. i reviewed the esp32 s3 controller,6 channel relay circuit, sensors, energy monitoring, rtc, display, storage and communication interfaces to make sure everything was properly connected.i also checked the gpios assignments,i2c, spi and uart connections to identify any conflicts.along with that,i reviewed the power distribution,component ratings, protection circuits and current requirements of the different sections.i also worked on cleaning up the schematic, organizing the components and checking the ERC warnings in KiCad.
<img width="1643" height="827" alt="image" src="https://github.com/user-attachments/assets/f984d818-b096-4799-82d8-c1424c810ed8" />
<img width="715" height="677" alt="image" src="https://github.com/user-attachments/assets/d9b50b41-4039-409c-b021-5f90696208d2" />
## hrs spent: 0.5
# date: 25/12
### Journal7:
i had added all the footprints to the parts needed by verifyng it throught the lscs website
<img width="1650" height="882" alt="image" src="https://github.com/user-attachments/assets/d4c1ca67-7e45-4d4a-8ffd-d18d4d79278d" />
<img width="1647" height="882" alt="image" src="https://github.com/user-attachments/assets/ec023c6f-a70f-444f-8a03-400e7830c157" />
<img width="1636" height="871" alt="image" src="https://github.com/user-attachments/assets/64a12131-1e2e-4e74-bb92-44bb9eefe22a" />
## hrs spent: 0.5
# date: 25/12
### Journal8:
i had updated the schematics from the pcb and then i had arranged it in the proper layout
<img width="748" height="793" alt="image" src="https://github.com/user-attachments/assets/9a599c6f-483c-450c-9d5f-1d730041b30b" />
<img width="1086" height="796" alt="image" src="https://github.com/user-attachments/assets/7c5db36a-31b6-4f14-8fa2-44e47252c212" />
## hrs spent:2
# date: 25/12
### Journal9:
power was routed first because it carries the most current and needs the widest tracks.i covered the 12v input, the 5v and 3.3v supplies, ground, the relay coils and the six relay outputs.one inner layer is all ground and the other is all 3.3v, so parts reach them through a short via.the relay output tracks are mostly 3 mm wide, with short narrower spots near the diodes. relay 2 has the narrowest at 1.25 mm, so it should stay at about 2 to 3 A.
<img width="938" height="633" alt="image" src="https://github.com/user-attachments/assets/2ee27d88-379a-4a8a-90c3-5143a03f4179" />
<img width="488" height="323" alt="image" src="https://github.com/user-attachments/assets/f310e152-9a6f-4a38-9438-6f130c6bc144" />
<img width="488" height="323" alt="image" src="https://github.com/user-attachments/assets/52b863a1-65bc-40a0-a503-a5b77b9fa839" />
## hrs spent:2
# date: 25/12
### Journal10:
with power done, the thinner signal tracks went in around it  usb,sd card, screen, buttons, sensors, rs485 and the relay control lines.they run on the top and bottom layers and change sides through vias.the empty space on both sides was then filled with ground copper.and then i had completed most of the routing now i should just check drc
<img width="844" height="570" alt="image" src="https://github.com/user-attachments/assets/b27355d4-3bf6-4b2c-8bfa-ed6c07c78449" />
<img width="488" height="323" alt="image" src="https://github.com/user-attachments/assets/d2516ab2-f2a6-40d0-84bd-1aad591d6593" />
<img width="488" height="323" alt="image" src="https://github.com/user-attachments/assets/c97dcf6d-4904-4ea1-8be9-d7879304b540" />
## hrs spent:1.25
# date: 25/12
### Journal11:
i did design rule check and it showed 252 errors.they all had one cause the four large copper areas had been flipped off the board by accident, which disconnected the ground and 3.3v pads.putting them back cleared every error, and they are now locked in place.and then i had exported all the files to github and wrote the bom
<img width="938" height="633" alt="image" src="https://github.com/user-attachments/assets/ab7922b8-47ef-4573-9c2b-b6b9ea5b1ad2" />
<img width="488" height="467" alt="image" src="https://github.com/user-attachments/assets/4db83bd7-c4af-48b7-9f2e-04c32d9fd5ba" />
<img width="488" height="467" alt="image" src="https://github.com/user-attachments/assets/6420ec16-c880-4e93-931b-065e2f36d1c3" />
