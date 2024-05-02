[Home](Home)/[Getting Started](Getting-Started)/Getting Started if New

# Getting Started as a New Member

First off, welcome to the team! This page is designed to help anyone who recently joined but may lack experience in the areas we work in. It will cover setting up your coding environment and defining common concepts. There is also a short "project" at the end that is intended to teach you how to use the `State` class and get some code running on an arduino.

If you haven't already, read the [General Overview](General-Overview) page, as it gives basic information about the club, Avionics, and the tools we use.

Essentially, we develop a flight computer for TRT that handles telemetry gathering and transmitting. In our case, a flight computer represents a custom built PCB, sensors, and an Arduino-based [Teensy](Teensy-4.1) that we call the [Unified Board](Unified-Board). This board has a number of sensors and a radio transmitter on it. It gathers GPS, Acceleration, and Barometric data, merges them as necessary to better estimate the state, or position, of the rocket, and then logs that data to a file and sends it to the ground station.

## Environment Setup

To develop the software for this board, we use a [VSCode](Install-VSCode) extension called [PlatformIO](Install-PlatformIO). This extension allows us to write code in C++ and compile it for the Teensy. It also allows us to upload the code to the Teensy and monitor the Teensy's output. To get ready to code, you will need to install both of these tools, as well as `git`.

First, install git. Download the appropriate version for your operating system from [git-scm.com](https://git-scm.com/download). It's recommended to just download the installer (the first link on each OS's page) and run it. The default settings should be fine, unless you know what you're doing.

When that's done, install [VSCode](Install-VSCode), followed by [PlatformIO](Install-PlatformIO). As the VSCode page says, we also recommend the C/C++ extension for syntax highlighting and IntelliSense.

If you need a crash course in git, check out [this page](Using-Git). That will teach you the basics of git and how to use it with GitHub.

From there, you should be ready to clone the SRAD_Avionics repository and start coding. You can copy this URL to clone the repository: `https://github.com/Terrapin-Rocket-Team/SRAD_Avionics.git`.

## Code Walkthrough

The code for the flight computer is written in C++ and is compiled using PlatformIO. It can be found under `Spaceport/23-24/Code/Teensy-based Avionics/`. The [Install PlatformIO](Install-PlatformIO) page has more information about how to set up your environment to run the code on the Teensy. This will be a general overview, but the [Documentation](Documentation) page has more detailed information.

There are a number of main and auxiliary files that combine to make the flight computer work. `main.cpp` is the entry point. It establishes the sensors and initializes everything. Every 100ms (10hz), it makes a call to the `State` object to update itself. `State` represents, perhaps unsurprisingly, the state of the rocket. It knows what stage it's in, where it is, and how fast it's going. As it updates itself with new data from the sensors, it logs that data to the SD card. Two times per second, `main` sends the latest update to the ground station via radio.