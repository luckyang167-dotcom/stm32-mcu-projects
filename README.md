# 🧩 STM32 MCU 项目集 / STM32 MCU Projects

基于 STM32F103C8 微控制器的嵌入式开发练习项目集合。包含温控风扇、多功能灯控、散热器控制等入门级嵌入式应用。

---

## 📋 目录

- [技术栈](#-技术栈)
- [项目结构](#-项目结构)
- [子项目列表](#-子项目列表)
- [硬件平台](#-硬件平台)
- [开发环境搭建](#-开发环境搭建)
- [编译与烧录](#-编译与烧录)
- [快速开始](#-快速开始)

---

## 🛠️ 技术栈

| 类别       | 内容                         |
| ---------- | ---------------------------- |
| **MCU**    | STM32F103C8 (Cortex-M3)      |
| **IDE**    | Keil MDK-ARM V5 (μVision)    |
| **编译器** | ARMCC V5.06 update 5         |
| **语言**   | C (C99)                      |
| **固件库** | STM32F10x 标准外设库 V3.5.0  |
| **调试器** | ST-Link / J-Link             |
| **启动文件** | startup_stm32f10x_md.s     |

### 芯片关键参数

- **内核**: ARM Cortex-M3 (32-bit RISC)
- **主频**: 最高 72 MHz
- **Flash**: 64 KB
- **SRAM**: 20 KB
- **GPIO**: 37 个可用 I/O 口
- **外设**: USART ×3, SPI ×2, I²C ×2, ADC ×2(10通道), Timer ×4

---

## 📁 项目结构

```
stm32-mcu-projects/
├── main.c                          # 主程序入口（基础演示）
├── 新建文件夹/
│   └── main.c                      # 第二入口示例（含标准库头文件）
├── start/                          # CMSIS 启动与内核支持文件
│   ├── stm32f10x.h                 # 外设寄存器映射头文件
│   ├── core_cm3.h                  # Cortex-M3 内核寄存器与内联函数
│   ├── core_cm3.c                  # 内核函数实现（如 NVIC、SysTick）
│   ├── system_stm32f10x.h          # 系统时钟配置头文件
│   ├── system_stm32f10x.c          # 系统初始化实现（时钟树配置）
│   ├── startup_stm32f10x_md.s      # 启动文件（中等容量 64-128KB Flash）
│   ├── startup_stm32f10x_ld.s      # 低密度启动文件（16-32KB Flash）
│   ├── startup_stm32f10x_hd.s      # 高密度启动文件（256-512KB Flash）
│   ├── startup_stm32f10x_cl.s      # 互联型启动文件
│   └── startup_stm32f10x_xl.s      # 超高密度启动文件（768KB+ Flash）
├── project1.uvprojx                # Keil μVision 项目文件
├── project1.uvoptx                 # IDE 选项配置
└── README.md                       # 本文件
```

### 启动文件说明

项目中提供多个 STM32F10x 系列启动文件以兼容不同 Flash 容量型号：

| 文件                                   | 适用型号                          |
| -------------------------------------- | --------------------------------- |
| `startup_stm32f10x_md.s`   **当前使用** | STM32F103C8（中等容量）           |
| `startup_stm32f10x_ld.s`              | STM32F101/103 低容量（16-32KB）   |
| `startup_stm32f10x_hd.s`              | STM32F101/103 高容量（256-512KB） |
| `startup_stm32f10x_cl.s`              | STM32F105/107 互联型              |
| `startup_stm32f10x_xl.s`              | STM32F101/103 超高容量（768KB+）  |

---

## 🎯 子项目列表

### 1️⃣ 温控风扇（规划中）

基于 DS18B20 温度传感器的智能风扇控制器。

- **传感器**: DS18B20（单总线数字温度传感器）
- **执行器**: 5V/12V 直流风扇 + MOSFET 驱动
- **显示**: OLED SSD1306 (I²C) / 1602 LCD
- **逻辑**: PID 算法实现平滑调速
- **计划功能**:
  - 实时温度采集与显示
  - 温度阈值设置（按键可调）
  - PWM 无级调速（0-100%）
  - 手动/自动模式切换

### 2️⃣ 多功能灯控（规划中）

支持多种模式的 LED 灯光控制器。

- **负载**: RGB LED / WS2812 灯带 / 普通 LED
- **控制**: 按键 + 电位器模拟输入
- **模式**:
  - 呼吸灯效果
  - 彩虹渐变
  - 音乐律动（通过 ADC 采集音频信号）
  - 定时开关

### 3️⃣ 散热器控制器（规划中）

适用于 PC 水冷/风冷系统的智能散热管理。

- **传感器**: 多路 NTC 热敏电阻 / LM35
- **执行**: 多路 PWM 风扇接口
- **通信**: USART 串口协议与上位机通讯
- **特色**:
  - 多路温度监测
  - 独立风扇曲线配置
  - 过温报警（蜂鸣器）

### 4️⃣ 入门演示 - 现有代码

当前仓库包含两个基础入口文件，作为开发学习的起点：

| 文件                          | 说明                                        |
| ----------------------------- | ------------------------------------------- |
| `main.c`                      | 最简骨架程序，包含 `stdio.h` 和空 `main()`  |
| `新建文件夹/main.c`           | 含标准库头文件的骨架程序，含 `while(1)` 循环 |

这些文件可以直接在 Keil 中编译运行，验证开发环境是否正常。

---

## 🔧 硬件平台

### 核心板

- **型号**: STM32F103C8T6 最小系统板（"Blue Pill"）
- **封装**: LQFP-48
- **时钟源**: 8MHz 外部晶振（HSE）+ 32.768kHz RTC 晶振
- **供电**: USB 5V → AMS1117-3.3V 稳压
- **调试接口**: SWD（SWDIO + SWCLK）

### 引脚资源规划

| 功能       | 引脚分配              |
| ---------- | --------------------- |
| SWD 调试    | PA13(SWDIO), PA14(SWCLK) |
| USART1     | PA9(TX), PA10(RX)    |
| I²C1       | PB6(SCL), PB7(SDA)   |
| SPI1       | PA5(SCK), PA6(MISO), PA7(MOSI) |
| PWM 输出   | PA0-TIM2_CH1, PA1-TIM2_CH2, PA2-TIM2_CH3 |
| ADC 输入   | PA0, PA1, PA2        |

### 推荐外设模块

- **温湿度**: DHT11 / DHT22
- **温度**: DS18B20（防水型）
- **显示**: 0.96" OLED SSD1306 (I²C)
- **通信**: HC-05/HC-06 蓝牙模块 (USART)
- **舵机**: SG90 (PWM 控制)

---

## 💻 开发环境搭建

### 1. 安装 Keil MDK

1. 访问 [Keil 官网](https://www.keil.com/demo/eval/arm.htm) 下载 MDK-ARM
2. 安装完成后打开 μVision
3. 通过 **Pack Installer** 安装 `Keil.STM32F1xx_DFP.2.4.1` 或更新版本的器件支持包

### 2. 配置 ST-Link 调试器

1. 将 ST-Link V2 连接到开发板的 SWD 接口
   - `SWDIO` → `PA13`
   - `SWCLK` → `PA14`
   - `GND` → `GND`
   - `3.3V` → `3.3V`
2. 在 Keil 中点击 **Project → Options for Target → Debug**
3. 选择 **ST-Link Debugger**，点击 **Settings**
4. 确认 SWDIO 和 SWCLK 已正确识别

### 3. 安装串口驱动（可选）

如果使用 USB 转 TTL 模块进行串口通讯：

- CH340G: [官方驱动](http://www.wch.cn/download/CH341SER_EXE.html)
- CP2102: [Silicon Labs 驱动](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

---

## 🚀 编译与烧录

### Keil MDK 操作步骤

```bash
# 1. 用 Keil μVision 打开项目
#    双击 project1.uvprojx 或在 Keil 中点击 Project → Open Project

# 2. 编译
#    点击工具栏 Build 按钮 (F7) 或 Rebuild all target files
#    编译成功应显示: "0 Error(s), 0 Warning(s)"

# 3. 烧录到开发板
#    点击 Download 按钮 (F8)
#    烧录成功应显示: "Flash Download Complete"
```

### 使用命令行烧录（可选）

```bash
# 需要安装 ST-Link 命令行工具
# 编译生成 .hex 文件后：

st-flash write ./Objects/project1.hex 0x08000000
```

### 使用 J-Flash 烧录

1. 打开 J-Flash，创建新项目
2. 选择设备：`STM32F103C8`
3. 加载编译好的 `.hex` 或 `.axf` 文件
4. 点击 **Target → Connect**，然后 **Target → Production Programming**

---

## 🏃 快速开始

```bash
# 克隆仓库
git clone https://github.com/luckyang167-dotcom/stm32-mcu-projects.git
cd stm32-mcu-projects

# 目录概览
ls -la

# 用 Keil μVision 打开项目
# start project1.uvprojx

# 或者用 VSCode + EIDE 插件打开此文件夹
code .
```

---

## 📌 注意事项

- 本项目当前为 **Keil MDK 专有工程格式**，暂不支持 GCC/CLion 直接导入
- 默认使用 `startup_stm32f10x_md.s` 启动文件，适配 STM32F103C8（64KB Flash）
- 烧录前请确认开发板 BOOT0 跳线为 **GND**（从 Flash 启动）
- 如果更换不同 Flash 容量的 STM32F10x 芯片，请同步更换 `start/` 目录下对应的启动文件

---

## 📄 许可证

MIT License © 2026 luckyang167-dotcom

---

*由 CodeVision ✦ STM32 Workshop 维护*
