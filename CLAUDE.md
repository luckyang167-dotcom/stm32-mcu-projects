# CLAUDE.md - STM32 项目开发指南

## 项目概况
STM32F103C8 (Cortex-M3) 嵌入式开发工程，使用 Keil MDK-ARM V5 开发。

## 目录结构
- `main.c` - 主程序入口
- `start/` - CMSIS 标准库启动文件和内核支持
- `新建文件夹/main.c` - 备用入口文件
- `project1.uvprojx` - Keil 项目配置

## 开发约定
- 编译器: ARMCC V5.06 update 5
- 固件库: STM32F10x 标准外设库 V3.5.0
- 启动文件: startup_stm32f10x_md.s (中等容量)
- 目标芯片: STM32F103C8 (64KB Flash, 20KB SRAM)

## 新建源文件
- 头文件用 `#include "stm32f10x.h"` 包含外设寄存器定义
- 新功能模块放入 `新建文件夹/` 或根目录
- 每次提交前确保 Keil 编译无误 (0 Error, 0 Warning)

## 代码风格
- 缩进: Tab (Keil 默认)
- 命名: 小写下划线 (如 hal_gpio_init)
- 注释: 中文/英文均可，关键逻辑必须注释
- 函数定义遵循 CMSIS 标准接口

## Git 操作
- 构建产物在 .gitignore 中，提交前检查
- 提交信息格式: `[模块] 操作描述`
- 推送目标: github.com/luckyang167-dotcom/stm32-mcu-projects

## Keil 配置备忘
- Debug: ST-Link Debugger, SWD 接口
- Target: STM32F103C8, Xtal 8MHz
- Output HEX: 勾选 "Create HEX File"
- C/C++: Include Paths 包含 `start/` 目录
