# Smart warehouse AGV
# Smart Warehouse AGV

## Project Overview

The Smart Warehouse Automated Guided Vehicle (AGV) is a low-cost, sensor-based robotic vehicle designed to demonstrate automated material transportation in warehouses and industrial environments.

The system uses an ESP32 microcontroller as its central processing unit, an infrared sensor for predefined path detection, an HC-SR04 ultrasonic sensor for obstacle detection, and an L298N motor driver to control four DC geared motors.

The vehicle supports both autonomous and Bluetooth-based manual operation. In autonomous mode, it moves along a detected black-tape path and automatically stops when an obstacle is detected within 25 cm or when the predefined path is lost.

## Key Features

- ESP32-based embedded control system.
- Infrared-based black-tape path detection.
- Real-time ultrasonic distance measurement.
- Automatic stopping during obstacle detection.
- Bluetooth-based wireless manual control.
- Four-wheel-drive robotic platform.
- Dual autonomous and manual operating modes.
- Low-cost and expandable hardware architecture.

## Project Objective

The primary objective is to explore how sensors, microcontrollers, wireless communication and embedded systems can be integrated to develop an affordable automated transportation solution for smart warehouses.

## Technologies Used

- Embedded C/C++
- Arduino IDE
- ESP32 Microcontroller
- Bluetooth Classic
- Infrared Sensing
- Ultrasonic Distance Measurement
- H-Bridge Motor Control

## Potential Applications

- Smart warehouses and inventory management.
- Automated material transportation.
- Manufacturing and assembly units.
- Industrial automation research.
- Educational robotics and embedded systems.

## Future Enhancements

- RFID-based destination identification.
- Multi-sensor path tracking.
- Automatic obstacle avoidance and alternative route selection.
- IoT-based vehicle monitoring dashboard.
- PID-based motor speed and navigation control.
- Multi-AGV coordination.
- Real-time battery monitoring.

## Academic Information

**Institution:** National Institute of Technology Bhopal

**Programme:** M.Tech – Computer Networking

**Subject:** Sensor, Microcontroller and Embedded Systems

**Faculty Guide:** Dr. Vijay Bhaskar Semwal

## Project Status

Educational AGV prototype. The reference firmware requires hardware calibration and experimental validation before industrial deployment.
