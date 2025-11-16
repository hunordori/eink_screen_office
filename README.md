Inspired by [ Madelena
/ esphome-weatherman-dashboard ](https://github.com/Madelena/esphome-weatherman-dashboard)

# Purpose

This project is to display information from a Home Assistant entity in an office environment on an E-Ink display.

More information: [blog.hunor.xyz](https://blog.hunor.xyz)

# Features

- 800x480 resolution
- display weather, distance information and temperature
- scheduled refresh
- on-demand refresh
- status change based on calendar events


# Used hardware

- Waveshare 7.5" E-Ink Display display
- Waveshare Universal e-Paper Driver Board ESP32
- Blue Charm Beacon BC021 Bluetooth Low Energy (BLE) beacon

# Files

eink_screen_office.yaml - use ESPHome to upload to the E-Ink controller
check_calendar.yaml - Home Assistant automation to check calendar events and trigger ESPHome to update the display
