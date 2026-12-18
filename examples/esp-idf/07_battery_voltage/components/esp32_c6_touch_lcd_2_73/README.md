# C6 2.73 Board Support

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Provides shared I²C/SPI buses, the ILI9488 display, GT911 touch, buttons, sensors, RTC, battery ADC, SD storage and 2.4 GHz Wi-Fi interfaces for ESP32-C6-Touch-LCD-2.73. The examples use the same board support as the factory application.

## Hardware Required

ESP32-C6-Touch-LCD-2.73 with 16 MB Flash and no PSRAM. Pin assignments are defined in [esp32_c6_touch_lcd_2_73.h](include/bsp/esp32_c6_touch_lcd_2_73.h), with application-facing APIs in [board.h](include/bsp/board.h).

## How to Run

Build the parent example or factory project; this directory is a component, not a standalone project. Display examples call `bsp_display_start()`; the factory application calls `bsp_init()`. Create the UI under `bsp_display_lock()`, then call `bsp_display_show()` when the first screen is ready.

## Expected Result

Applications access onboard hardware through `bsp/esp-bsp.h`. IO-expander accesses are serialized. SD leases prevent unmounting while a client owns files; unmounting does not free the SPI bus shared with the LCD. Display buffers use internal RAM.

## Troubleshooting

Check the initialization and read results in the serial log. Battery sampling returns voltage, not a verified state-of-charge percentage. The BSP reads RTC and system time independently; the application must write time corrections to the RTC. GPIO9 is shared with BOOT, so leave BOOT released during output tests.
