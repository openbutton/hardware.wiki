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

- ESP8266 ([ESP-12F](https://www.ebay.de/itm/322911281206)) with NodeMCU firmware [~2,50 €]
- Power supply:
  - ~Button cell CR2477 (because it has 1000 mAh) with [holder](https://www.ebay.de/itm/351818674668) [\~3 € + 0,50 €]~
  - 2x AAA battery (because it can supply the required current) with [holder](http://de.farnell.com/keystone/2466/batteriehalter/dp/1702632) [~4 €]
  - [Boost Converter](https://de.aliexpress.com/item/Low-Quiescent-Current-1-5V-1-8V-3V-to-3-3V-Boost-DC-DC-Converter-Board/32802383877.html) [1,50 €]
- Main component: [Cherry MX Switch](http://www.switchtop.com/product/cherry-mx-switches) of your choice [0,60 €]
- Small print button for setup mode
- LED for status codes
  - short blink: success
  - triple blink: network error
  - blinking quickly five times: program error
- ~Resistor and capacitor for multi-functional reset button: https://arduino.stackexchange.com/a/35418 (?!)~
- Logic Inverter, e.g. 74HC1G04, to drive the reset pin [0,10 €]

Cost: ~8€ + Case

# Software

- Deep Sleep with RF_CAL, main button on reset pin
- Setup mode is activated when the small button is pressed within 3 seconds after the main button.
  - Setup mode: ESP acts as an AP with the SSID `openbutton <chip-id>` . In that WiFi, the setup interface can be reached at `[setup.openbutton.org](http://setup.openbutton.org)` or `10.10.10.10` .
  - On first installation a password is generated, which should be printed or written on the button. This password is later used as a PSK for the network.
  - Options in setup mode:
    - Editing the do.lua file
    - Loading existing programs from the examples repo or an URL
    - Setting the deep sleep mode
    - Configuring the network
    - Password change
    - Log viewer
  - Pressing the setup key for 5 seconds will reset everything