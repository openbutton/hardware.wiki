# What is it?
A smart hardware "Do something" button that is connected to your WiFi and powered by an ESP8266 chip programmed with Lua. The target price for one button is $15.

# Hardware

## Case

3D printed, two variants:

- Standalone: battery-powered, round button (5cm diameter)
- Integrated: AC-powered, for integration in standard light switches

Bottom: holds power supply, ESP8266 and the switch on a PCB

Top: can easily be removed, plugs into the Cherry MX Switch

## Electronics

- ESP8266 (ESP-WROOM-02) with NodeMCU firmware
- Power supply:
  - Button cell CR2477 with holder
  - HLK-PM03 for AC power
- Main component: Cherry MX Brown Switch
- Small print button for setup mode
- LED for status codes
  - short blink: success
  - triple blink: network error
  - blinking quickly five times: program error

# Software

- Deep Sleep with RF_CAL, main button on reset pin
- Setup mode is activated when the small button is pressed within 3 seconds after the main button.
  - Setup mode: ESP acts as an AP with the SSID `openbutton <chip-id>` . In that WiFi, the setup interface can be reached at `[setup.openbutton.org](http://setup.openbutton.org)` or `10.10.10.10` .
  - On first installation a password is generated, which should be printed or written on the swich. This password is later used as a PSK for the network.
  - Options in setup mode:
    - Editing the do.lua file
    - Loading existing programs from the examples repo or an URL
    - Setting the deep sleep mode
    - Configuring the network
    - Password change
    - Log viewer
  - Pressing the setup key for 5 seconds will reset everything