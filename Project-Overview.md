# Smart Bedroom Environment Monitoring System

# Overview
The objective of this project is to design and develop a monitoring system that can measure and keep a track of various environmental parameters like temperature, pressure & humidity level in a bedroom. Sleep issues, especially insomnia, are a widespread health concern. In the U.S., 20-30% of adults face insomnia symptoms, with 6% diagnosed with insomnia disorder (NIH). Factors like lifestyle and stress contribute. Monitoring systems, like the one being developed, aim to address environmental factors impacting sleep. In this project, BME280 sensor will be interfaced with Raspberry Pi 4 board. Further, it will send the all the sensor data to the web application which will allow users to view real-time data of each environmental parameter to monitor the condition of bedroom if it is suitable for sleep or not. 
## Goals
* Customizing an embedded Linux image on a Raspberry Pi 4 involves utilizing Buildroot for image creation.
* Implementing I2C interfacing for the BME280 sensor enables the acquisition of temperature, humidity, and pressure data, with the integration of the corresponding I2C driver.
* Interfacing of ESP8266 Wi-Fi module and building of HTML based webserver to display real-time sensor values OR building an Apache webserver to display real-time sensor values
## Motivation
The primary motivation is to deploy a custom embedded Linux image on the Raspberry Pi 4 hardware using Buildroot. This endeavor serves as a valuable opportunity to delve into both I2C driver implementation and understanding WiFi protocols. The project's core concept revolves around the significance of monitoring environmental parameters - specifically, temperature, humidity, and pressure - in a bedroom. The aim is to enhance sleep quality and prevent sleep disorders, emphasizing the crucial role of a conducive sleep environment for overall mental and physical well-being.

## Block Diagram
![image](https://github.com/cu-ecen-aeld/final-project-AshwiniCUB/assets/123501535/f1987cb9-495a-4e95-99ed-cca213a1b9cc)

# Target Build System
The project will leverage the Buildroot build system for implementation.

# Hardware Platform
* Raspberry PI 4 -
I have borrowed it from E store

* BME280 Sensor -
I will buy it by myself

* ESP8266 Module -
I already have it.

# Open Source Projects Used
* [i2c example](https://github.com/shenki/linux-i2c-example/tree/master)
* [RPi and BME280](https://github.com/andreiva/raspberry-pi-bme280/tree/master)
* [rpi-buildroot](https://github.com/BrianSidebotham/rpi-buildroot)
* [Apache Web Server](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Adding-a-web-server-to-your-Buildroot-project)
* [Wifi Configuration](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Wifi-Configuration)
* [I2C configuration for RaspberryPi](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c)
* [RPi and BME280 interfacing](https://github.com/davebm1/c-bme280-pi)

I will add more references as per project progress.

# Previously Discussed Content
* Buildroot implementation to build custom Linux image in an assignment 4, 5, 7, 8 and 9

* Linux Device Drivers development in an assignment 7, 8 and 9

# New Content
* Buildroot configuration on Raspberry Pi 4
* Implementing the I2C protocol for serial communication within the Buildroot environment.
* Interfacing of ESP8266 module using UART and building of webserver
OR
* Building an Apache webserver

# Shared Material
* [RPi hardware support](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

# Source Code Organization
* Buildroot Repository will be hosted at [Buildroot code](https://github.com/cu-ecen-aeld/final-project-AshwiniCUB.git)
* Application code will be hosted at [Application code](https://github.com/AshwiniCUB/final-project-aesd.git)

# Schedule Page
* Schedule Page is [Schedule](https://github.com/users/AshwiniCUB/projects/1)

# Group Overview
The implementation of the project will be completed by Ashwini Patil.

# Demo Video
Demo Wiki page can be found [here](https://github.com/cu-ecen-aeld/final-project-AshwiniCUB/wiki/Ashwini's-Final-Project-Video)