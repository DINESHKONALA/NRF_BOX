# Safe Hardware Wiring — ESP32-S3 DevKit-N16R8

This document covers the display, navigation buttons, indicator LED, and USB power only. It does not document radio-module wiring or radio transmission features.

## OLED (4-pin I²C, 128×64)

Recommended pins for this board:

| OLED label | ESP32-S3 connection |
|---|---|
| GND | GND |
| VDD | 3V3 |
| SCK (this is I²C SCL) | GPIO 1 |
| SDA | GPIO 21 |

Why GPIO 21 for SDA: GPIO 2 is already assigned in the repository, so it should not be shared with the OLED. GPIO 21 is exposed on the supplied DevKit-N16R8 pinout and is not assigned by the current main sketch.

For Arduino-ESP32, initialize I²C explicitly before `u8g2.begin()`:

```cpp
Wire.begin(21, 1); // SDA, SCL
u8g2.begin();
```

The OLED's pin marked `SCK` is being used as I²C SCL here, not as an SPI clock. Confirm the display is an I²C module before wiring.

## Navigation buttons

Use the existing main-menu assignments:

| Button | ESP32-S3 pin | Other button terminal |
|---|---:|---|
| UP | GPIO 26 | GND |
| SELECT | GPIO 32 | GND |
| DOWN | GPIO 33 | GND |

Configure these pins as `INPUT_PULLUP`. The Settings source currently defines SELECT as GPIO 27; keep the Settings SELECT assignment consistent with the main-menu GPIO 32 if that code is used.

## NeoPixel indicator

The current sketch assigns the NeoPixel data line to GPIO 14. Use an appropriate supply for the LED module and connect its ground to ESP32 ground. Do not assume the ESP32 3V3 pin can supply additional high-current peripherals.

## USB power bank

- Power the ESP32-S3 through its USB-C power input from the power bank's 5V USB output.
- An inline USB power switch can provide manual ON/OFF.
- Never connect 5V to the ESP32 3V3 pin.
- Turn power off before changing wiring.

## Before powering up

1. Confirm the OLED is an I²C model (not SPI).
2. Check VDD is connected to 3V3, not 5V.
3. Check for shorts between 3V3 and GND.
4. Confirm the firmware calls `Wire.begin(21, 1)` before initializing U8g2.
