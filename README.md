# ESP32 Smart Aroma Diffuser

基于 ESP32-S3 的智能香薰机项目，支持 BLE 蓝牙控制。

## 功能特性

- ✅ BLE 蓝牙连接，可被 iOS/Android 设备发现和控制
- ✅ 香薰开关控制
- ✅ 定时功能
- ✅ 低功耗设计
- ✅ 支持 ST7735 LCD 显示屏 (128x160)
- ✅ INMP441 麦克风输入
- ✅ MAX98357A 音频功放输出

## 硬件配置

### 目标板卡
- 型号：bread-compact-wifi-lcd
- 芯片：ESP32-S3

### 屏幕
- 型号：ST7735 128x160

### 音频硬件
- **麦克风 (INMP441)**
  - WS: GPIO 4
  - SCK: GPIO 5
  - DIN: GPIO 6

- **功放 (MAX98357A)**
  - DOUT: GPIO 7
  - BCLK: GPIO 15
  - LRC: GPIO 16
  - SD: GPIO 14 (低电平有效)

### BLE 配置
- 设备名称：Smart Aroma
- 支持 GATT Server
- 自定义香薰控制服务

## 开发环境

- ESP-IDF 框架
- ESP32-S3 芯片
- C/C++ 编程语言

## 编译和烧录

```bash
# 设置 ESP-IDF 环境
. $IDF_PATH/export.sh

# 配置项目
idf.py set-target esp32s3
idf.py menuconfig

# 编译
idf.py build

# 烧录
idf.py flash monitor
```

## 注意事项

1. 编译前请确保 `config.h` 中的 GPIO 定义与物理接线完全一致
2. MAX98357A 的 SD 引脚需要设置为低电平以启用功放
3. BLE 连接参数需符合 iOS 设备规范

## 许可证

本项目基于开源协议发布。
