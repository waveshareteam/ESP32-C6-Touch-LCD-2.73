# ESP32-C6-Touch-LCD-2.73 Factory Firmware

[English](README.md) | [简体中文](README_ZH.md)

For ESP32-C6-Touch-LCD-2.73 (ESP32-C6, 16 MB Flash). The BIN is a complete merged factory image to flash at `0x0`. The date in the filename identifies the version. Use it to restore the factory touch desktop after running Arduino or ESP-IDF examples.

| File | Purpose | Flash address |
| --- | --- | --- |
| [ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin](ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin) | Restore the factory touch desktop. | `0x0` |

## Flash from Windows

1. Connect the board using a USB data cable. Open [Espressif Flash Download Tool](https://www.espressif.com/en/support/download/other-tools) and select **ESP32-C6**.
2. Select the downloaded BIN, enable its row, and enter `0x0` as the address. Select the board's serial port and use **DIO, 80 MHz, 16 MB**.
3. Click **START**. When the tool shows **FINISH**, press **RESET** on the board.

If the tool remains at **Connecting**, hold **BOOT**, press and release **RESET**, and then release **BOOT**. Select the board's serial port again if it changes.

## Flash with esptool

Install esptool with `python -m pip install esptool`. Open a terminal in the folder containing the BIN and replace `COMx` with the board's serial port.

```sh
python -m esptool --chip esp32c6 --port COMx write-flash --flash-mode dio --flash-freq 80m --flash-size 16MB 0x0 "ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin"
```
