# ESP32 Temperature and Humidity Monitoring System

## Project Overview
This project is an ESP32-based temperature and humidity monitoring system developed using the Wokwi simulator.

It uses a DHT22 sensor to measure temperature and humidity and displays the readings on a 16x2 I2C LCD.

## Components Used
- ESP32 Microcontroller
- DHT22 Temperature and Humidity Sensor
- 16x2 I2C LCD
- Red LED
- 220 Ohm Resistor

## Software Used
- Wokwi Simulator
- Arduino IDE
- Embedded C++

## Working Principle
1. The DHT22 sensor measures temperature and humidity.
2. ESP32 reads the sensor values.
3. The LCD displays temperature and humidity readings.
4. If temperature exceeds 30°C, the red LED turns ON.
5. If temperature is 30°C or below, the red LED turns OFF.

## Test Results
- At 32.6°C: Red LED ON.
- At 25.1°C: Red LED OFF.

## Applications
- Environmental monitoring
- Indoor temperature monitoring
- Smart home systems
- Weather monitoring systems

## Simulation
Developed and tested using Wokwi.

## Wokwi Simulation
[Click here to view the project](https://wokwi.com/projects/482760889751451649)

## Author
Shalini M K
