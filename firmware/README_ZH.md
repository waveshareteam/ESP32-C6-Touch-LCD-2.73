# ESP32-C6-Touch-LCD-2.73 出厂固件

[English](README.md) | [简体中文](README_ZH.md)

适用于 ESP32-C6-Touch-LCD-2.73（ESP32-C6，16 MB Flash）。BIN 为从 `0x0` 烧录的完整合并出厂固件，文件名中的日期即版本。可在运行 Arduino 或 ESP-IDF 示例后，用它恢复出厂触摸桌面。

| 文件 | 用途 | 烧录地址 |
| --- | --- | --- |
| [ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin](ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin) | 恢复出厂触摸桌面。 | `0x0` |

## Windows 烧录

1. 用 USB 数据线连接开发板。打开 [Espressif Flash Download Tool](https://www.espressif.com/zh-hans/support/download/other-tools)，芯片选择 **ESP32-C6**。
2. 选择下载的 BIN，勾选对应行，烧录地址填 `0x0`，然后选择开发板串口，参数选择 **DIO、80 MHz、16 MB**。
3. 点击 **START**。显示 **FINISH** 后，按一下板上的 **RESET**。

如果一直显示 **Connecting**，按住 **BOOT**，按下并松开 **RESET**，再松开 **BOOT**。如果串口号变化，重新选择开发板串口后重试。

## 使用 esptool 烧录

用 `python -m pip install esptool` 安装 esptool。在 BIN 所在目录打开终端，将 `COMx` 换成开发板串口。

```sh
python -m esptool --chip esp32c6 --port COMx write-flash --flash-mode dio --flash-freq 80m --flash-size 16MB 0x0 "ESP32-C6-Touch-LCD-2.73_FactoryOnly_20261116.bin"
```
