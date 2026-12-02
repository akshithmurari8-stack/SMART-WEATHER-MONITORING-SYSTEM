# IoT-Based Smart Environmental Monitoring and Alert System Using ESP32

## Overview
The Smart Environmental Monitoring and Alert System is an IoT-based project developed using the ESP32 microcontroller. It monitors environmental parameters such as temperature, atmospheric pressure, rainfall, and air quality using multiple sensors.

The ESP32 collects sensor data and transmits it to the Blynk IoT cloud platform through Wi-Fi. Users can monitor live sensor readings through a web or mobile dashboard and receive alerts when predefined environmental thresholds are exceeded.

## Features
- Real-time temperature monitoring
- Atmospheric pressure monitoring
- Rain and water detection
- Air-quality indication using the MQ-135 sensor
- Wireless data transmission using ESP32 Wi-Fi
- Live monitoring through the Blynk IoT dashboard
- Alerts for high temperature, rain detection, and poor air-quality indications

## Components Used
- ESP32 DevKit V1
- BMP280 / BME280 sensor
- Rain sensor module
- MQ-135 gas sensor
- Breadboard
- Jumper wires
- USB cable

## Technologies Used
- Arduino IDE
- Embedded C/C++
- ESP32 Wi-Fi
- Blynk IoT Cloud
- Sensor interfacing and analog data acquisition

## Working Principle
1. The sensors collect environmental data.
2. The ESP32 reads and processes the sensor values.
3. The collected data is transmitted to Blynk Cloud through Wi-Fi.
4. The Blynk dashboard displays the sensor readings in real time.
5. The system checks readings against predefined thresholds.
6. When an alert condition is detected, the ESP32 sends an event to Blynk.

## Alert Conditions
- **High Temperature:** Triggered when temperature exceeds the configured threshold.
- **Rain Detected:** Triggered when the rain sensor reading indicates wetness.
- **Poor Air Quality:** Triggered when the MQ-135 analog reading exceeds the configured threshold.

## Applications
- Smart home environmental monitoring
- Indoor air-quality indication
- Weather observation
- Agricultural monitoring
- Remote environmental monitoring

## Future Improvements
- Add humidity monitoring using BME280.
- Integrate a calibrated air-quality measurement system.
- Add data logging and historical graphs.
- Develop a standalone mobile application.
- Add automatic ventilation or other response mechanisms.

## Note
The BMP280 measures temperature and atmospheric pressure but does not measure humidity. The BME280 supports humidity measurement. The MQ-135 provides a gas-sensor response and requires calibration for meaningful air-quality estimates.

## Author
Developed as a college mini-project to demonstrate IoT-based environmental monitoring using ESP32 and Blynk.
