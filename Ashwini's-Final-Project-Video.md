# Overview
This page furnishes an outline of Ashwini's involvement in the AESD Final Project, centered on the creation of the Smart Bedroom Environment Monitoring System, completed independently by Ashwini.

# Video Outline
The video demonstrates:
* Project overview
* Project Block Diagram
* Buildroot Setup for the RPi4
* Integration of I2C sensor and data logging
* WiFi setup for enabling ssh and for the web server
* Integrating Apache-based web server
* Testing & Demonstration

# Video Link
Demo video link : [link](https://drive.google.com/file/d/1vc4i8b-GuSSDrOhM2RzF2VOA1ksmgxa-/view?usp=sharing)

# Challenges
My most difficult challenge when implementing this project were:
* WiFi Configuration: Experienced issues setting up WiFi for RPi4 post running build.sh, encountering errors and observing menuconfig package selections resetting to default. Resolved by executing clean.sh, redoing the setup, and rectifying errors.

* I2C Settings and Buildroot Image: Encountered booting issues after placing my application project folder in the buildroot directory and running build.sh. Resorted to using a previously functional image and transferred executables via ssh and scp commands due to unsuccessful solutions found online.

* Apache Server Setup: Faced errors during image building after adding Apache and PHP packages in menuconfig. Made minor alterations in crc32.c within the php-8.0.28/ext/standard/ directory to resolve errors, successfully generating a functional image.

# Lessons Learned
The most important topics I learned from this project were:
* Setting up Buildroot Image on RPi4: Configure and compile Buildroot tailored for the RPi4, then flash the image onto compatible storage.
* Integrating I2C-based Sensors: Enable I2C support in Buildroot, connect I2C sensors physically, and include necessary drivers in the Buildroot image.
* Logging Data and rootfs_overlay: Create a directory for additional files, add startup scripts or modifications for data logging, and integrate them into the root filesystem using Buildroot configuration.
* Including Application Code for BME280 Sensor: Integrate the BME280 sensor application code as an external package in Buildroot for inclusion and compilation into the final image.
* Wi-Fi Setup in the RPi4: Configure Buildroot with Wi-Fi support and set up Wi-Fi configuration files/scripts within the environment.
* Building Apache Web Server: Select the Apache package within Buildroot, configure if needed, and allow Buildroot to compile and include Apache in the RPi4 image.