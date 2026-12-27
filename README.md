![XingHua He · HXHakf | 嵌入式开发、硬件设计与 AI 工具](assets/readme/profile.webp)

我做物联网设备，也写开发工具。从电路板和整机结构，到设备固件、屏幕交互和桌面端应用，我都参与设计和调试。

## 硬件设计与低功耗设备

给墨水屏相框设计主板时，我需要兼顾功耗、接口位置和装配空间。联网版用单节锂电，离线版用四节 AAA，两版共用一块双层板。

**[BoardTrace · 板迹](https://github.com/HXHakf/hardware-design-workflow)** 是我为嘉立创 EDA 专业版做的 AI 硬件设计工作流，涵盖器件选型、原理图、PCB 布局布线和打样前检查。

[旋转 PCB](https://hxhakf.github.io/hardware-design-workflow/?lang=zh)　·　[看原理图](https://hxhakf.github.io/hardware-design-workflow/explore.html)　·　[安装指南](https://github.com/HXHakf/hardware-design-workflow#安装与使用)

## AI 与工程自动化

我用 Python 核对原理图、网表和物料清单，也把分散在不同项目里的检查方法整理成 AI 助手能复用的工具。

**[AI Hub · AI 工作中枢](docs/ai-hub.md)** 让不同助手共用规则、技能和工作流，按项目和分支找回上次的改动、验证结果和下一步。

[中枢设计](docs/ai-hub.md)　·　[接续示例](docs/ai-hub.md#接续示例)　·　[交接模板](docs/ai-hub.md#交接模板)

## 嵌入式开发与设备交互

我用 C/C++ 开发 ESP32 和 STM32 固件，处理传感器数据、屏幕显示、触控和语音交互，也写设备与电脑之间的通信程序。

**[STM32 工创项目固件](https://github.com/HXHakf/Project_GC_V6.0)** 面向 STM32F407，用 RT-Thread 将串口通信、视觉处理、PID 控制和电机驱动拆成独立任务。
