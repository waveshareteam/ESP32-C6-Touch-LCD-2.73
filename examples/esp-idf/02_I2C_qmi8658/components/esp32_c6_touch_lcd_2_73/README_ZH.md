# C6 2.73 板级支持

[English](README.md) | [简体中文](README_ZH.md)

## 功能说明

为 ESP32-C6-Touch-LCD-2.73 提供共用 I²C/SPI、ILI9488 显示、GT911 触摸、按键、传感器、RTC、电池 ADC、SD 存储和 2.4 GHz Wi-Fi 硬件接口。各示例与出厂程序使用相同的板级支持。

## 硬件准备

ESP32-C6-Touch-LCD-2.73，16 MB Flash、无 PSRAM。引脚定义位于 [esp32_c6_touch_lcd_2_73.h](include/bsp/esp32_c6_touch_lcd_2_73.h)，应用层接口见 [board.h](include/bsp/board.h)。

## 运行方法

编译所属示例或出厂工程；本目录是组件，不是独立工程。显示示例调用 `bsp_display_start()`，完整出厂启动调用 `bsp_init()`；在 `bsp_display_lock()` 保护下创建界面，首屏准备完成后调用 `bsp_display_show()`。

## 预期现象

应用通过 `bsp/esp-bsp.h` 访问板载硬件。IO 扩展器读写串行化，SD 租约阻止文件使用期间卸载卡；卸载不会释放与 LCD 共用的 SPI 总线。显示缓冲区使用内部 RAM。

## 常见问题

从串口日志检查各外设的初始化及读取结果。电池采样返回电压，不代表已验证的剩余电量百分比。BSP 分别读取 RTC 和系统时间，由应用主动将校正时间写入 RTC。GPIO9 与 BOOT 共用，输出测试时不要按 BOOT。
