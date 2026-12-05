# ESP32-Based IoT Crowd Monitoring and Emergency Exit System

An embedded-IoT project concept focused on early detection of abnormal crowd movement and faster emergency response.

## Overview

The proposed system uses an ESP32 as the central controller. Vibration sensors monitor abnormal movement patterns near crowded areas. When readings cross a configurable threshold, the controller can actuate a servo-driven emergency-exit model and publish status or alert information to a cloud dashboard.

## System Architecture

- **Controller:** ESP32
- **Sensing:** Vibration sensors
- **Actuation:** Servo motor for an emergency-exit demonstration
- **Connectivity:** Wi-Fi
- **IoT dashboard:** Blynk
- **Firmware environment:** Arduino IDE / ESP32 toolchain

## Functional Flow

1. Read vibration-sensor values.
2. Filter or evaluate readings against a configured threshold.
3. Trigger an alert condition when abnormal activity is detected.
4. Command the servo-based exit model to its configured open position.
5. Publish monitoring information to the IoT dashboard.

## Current Project Scope

This repository documents the proposed embedded architecture and implementation direction. The project is not presented as a certified life-safety system or as a validated real-world crowd-density detector. Sensor calibration, false-alarm handling, fail-safe actuation, hardware testing, and controlled validation are important next steps.

## Future Work

- Add sensor calibration and noise filtering.
- Implement threshold adaptation and event logging.
- Add robust network-loss and controller-fault handling.
- Validate servo actuation on a physical prototype.
- Evaluate detection performance under controlled test conditions.

## Author

Padmaja Naramshetti

Electronics and Communication Engineering | Embedded Systems | Digital Design
