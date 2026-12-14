# Smart warehouse AGV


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

## code

#include <BluetoothSerial.h>

BluetoothSerial BT;

const int IN1 = 26, IN2 = 27;
const int IN3 = 32, IN4 = 33;
const int IR = 34, TRIG = 18, ECHO = 19;

const int BLACK = LOW;
const float LIMIT = 25.0;

bool automatic = false;
char cmd = 'S';
unsigned long lastCommand = 0;

void motors(int a, int b, int c, int d) {
  digitalWrite(IN1, a);
  digitalWrite(IN2, b);
  digitalWrite(IN3, c);
  digitalWrite(IN4, d);
}

void stopCar() {
  motors(0, 0, 0, 0);
}

float distanceCm() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  unsigned long t = pulseIn(ECHO, HIGH, 25000);

  return t ? t * 0.0343f / 2 : -1;
}

void setup() {
  Serial.begin(115200);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  stopCar();

  pinMode(IR, INPUT);
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  digitalWrite(TRIG, LOW);

  BT.begin("ESP32_AGV");
}

void loop() {
  while (BT.available()) {
    char c = BT.read();

    if (c == 'A') {
      automatic = true;
      cmd = 'S';
    }
    else if (c == 'M' || c == 'S') {
      automatic = false;
      cmd = 'S';
      stopCar();
    }
    else if (c == 'F' || c == 'B' ||
             c == 'L' || c == 'R') {
      automatic = false;
      cmd = c;
      lastCommand = millis();
    }
  }

  float d = distanceCm();

  bool clear = d > LIMIT;
  bool onPath = digitalRead(IR) == BLACK;

  if (automatic) {
    if (clear && onPath)
      motors(1, 0, 1, 0);
    else
      stopCar();
  }
  else if (!BT.hasClient() ||
           millis() - lastCommand > 500) {
    stopCar();
    cmd = 'S';
  }
  else {
    switch (cmd) {
      case 'F':
        if (clear)
          motors(1, 0, 1, 0);
        else
          stopCar();
        break;

      case 'B':
        motors(0, 1, 0, 1);
        break;

      case 'L':
        motors(0, 1, 1, 0);
        break;

      case 'R':
        motors(1, 0, 0, 1);
        break;

      default:
        stopCar();
    }
  }

  Serial.print(d);
  Serial.print(" cm, path=");
  Serial.println(onPath);

  delay(60);
}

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
