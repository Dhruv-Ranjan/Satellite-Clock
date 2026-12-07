
# Smart Satellite Clock

A satellite-inspired smart desk clock based on the **Smart Satellite** project by Huy Vector.

I wanted to build something that combines practical electronics with an interesting physical design. Instead of making an ordinary digital clock, I followed the Smart Satellite concept: a small spacecraft-inspired desk gadget that displays time, weather and environmental information, with an Edison-style LED that doubles as a desk lamp.

The project uses an ESP32-based controller and Wi-Fi connectivity to retrieve information and display it on an LCD.

## Features

- **Digital clock:** Displays the current time, synchronized over Wi-Fi.
- **Weather information:** Retrieves outdoor weather data through the OpenWeatherMap API.
- **Environmental monitoring:** Uses an AHT10 sensor to measure indoor temperature and humidity.
- **LCD interface:** Displays the clock and environmental information.
- **LED desk lamp:** An Edison-style LED provides ambient lighting.
- **Satellite-inspired construction:** Uses a combination of metal structural elements and a wooden base to create the appearance of a small spacecraft.

## Inspiration and Credits

This project is based on the Smart Satellite design by **Huy Vector**.

Original project and documentation:
https://www.huyvector.org/clocks/smart-satellite

I followed the original project's design concept, component references and circuit documentation as the starting point for my build.

The original project provides both a handmade brass-frame version and a 3D-printed version. This build follows the handmade construction approach rather than creating a separate custom 3D-printed enclosure.

All credit for the original Smart Satellite concept and reference design goes to Huy Vector.

## How It Works

The ESP32 connects to a Wi-Fi network and retrieves the current time and weather information.

The clock uses the OpenWeatherMap API to obtain outdoor weather data. An AHT10 sensor measures the temperature and humidity of the surrounding indoor environment.

The ESP32 processes this information and sends it to the LCD for display.

The Edison-style LED is controlled through a transistor-based switching circuit, allowing it to function as a small desk lamp.

### System Overview

1. The ESP32 connects to Wi-Fi.
2. Time information is synchronized through an internet time service.
3. Weather information is retrieved from OpenWeatherMap.
4. The AHT10 measures indoor temperature and humidity.
5. The collected information is displayed on the LCD.
6. The LED circuit provides the lighting feature.

## Hardware

| Component | Purpose |
|---|---|
| XIAO ESP32-based board | Main controller and Wi-Fi connectivity |
| 1.3-inch LCD (ST7789 version) | Display interface |
| AHT10 sensor | Indoor temperature and humidity measurements |
| Edison-style LED | Desk lighting |
| MOSFET / transistor switching circuit | LED control |
| Brass tubes | Structural frame |
| Copper wire | Structural elements |
| Wooden base | Physical base of the clock |
| USB-C connector | Power connection |
| Resistors | Circuit components |

Refer to the BOM for the actual component quantities and specifications used in this build.

## Circuit Schematic

The circuit schematic is included below.

![Smart Satellite Clock Circuit Schematic](https://github.com/user-attachments/assets/74e8a67a-6ad7-4955-8426-8ec1b2f62acd)

## Software

The firmware is written for the Arduino environment and uses ESP32-compatible libraries.

### Libraries

The reference project uses:

- GFX Library for Arduino
- Adafruit AHTX0
- Adafruit Unified Sensor
- Adafruit SHT31 Library
- Adafruit BusIO

### Configuration

1. Open the Arduino sketch in Arduino IDE.
2. Install the required libraries.
3. Select the appropriate ESP32 board.
4. Enter your Wi-Fi credentials in the firmware.
5. Configure your OpenWeatherMap API key.
6. Set the appropriate timezone.
7. Connect the board and upload the firmware.

**Important:** Wi-Fi passwords and API keys should be configured locally and should not be committed to the public repository.

## Repository Contents

| File | Description |
|---|---|
| `README.md` | Project documentation |
| `Satellite_Clock.ino` | Arduino firmware |
| `BOM.csv` | Component list and quantities |
| `Schematic` | Circuit schematic |

## Build Approach

The project follows the handmade satellite-frame approach from the original reference.

The structure is assembled using brass tubes and copper wire, supported by a wooden base. The electronics are arranged around this structure to create a compact desk device.

A separate custom enclosure CAD model is not included because this version follows the handmade frame construction rather than a custom 3D-printed enclosure.


Original project: https://www.huyvector.org/clocks/smart-satellite
