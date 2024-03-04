[Home](Home)/Documentation

# Documentation
This is the documentation for the SRAD Avionics platform. It is intended to be a comprehensive guide to the systems and tools we use to develop our avionics systems. This includes the flight computer, ground station, and any other systems we develop.

## General Overview
### Code:
All sensor implementations, main, and the State is stored in the `src` folder.

The `lib` folder contains some libraries used in the project, both custom written and third-party.

The `include` folder contains the header files for the sensors.

The `test` folder contains tests for the sensors, but needs work.

[~~`src/StateTest`~~]() contains code related to testing the state estimation system.

## Flight Computer
The flight computer is the brain of the avionics system. It is responsible for collecting data from the sensors, logging that data, and transmitting it to the ground station.

### Code:
You can see our current implementation of each sensor by following the links to their interfaces. See also [Avionics Equipment](Avionics-Equip).

- [~~`Sensor.h`~~]() - The Sensor interface.
  - [~~`GPS.h`~~]() - The GPS interface.
  - [~~`IMU.h`~~]() - The IMU interface.
  - [~~`Barometer.h`~~]() - The Barometer interface.
  - [~~`RTC.h`~~]() - The RTC interface (unused).

- [~~`Radio.h`~~]() - The Radio interface.

- [~~`State.h`~~]() - The State estimation system.

- [~~`main.cpp`~~]() - The main file for the flight computer.

- [~~`platformio.ini`~~]() - The PlatformIO configuration file.

- [~~`StateTest.cpp`~~]() - The State estimation system test file.
  - [~~`SendData.py`~~]() - A Python script to send data during testing.
  - [~~`Fake[Sensor].h`~~]() - Fake sensor implementations for testing.

### Hardware:
