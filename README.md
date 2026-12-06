# ![XingHua He · 嵌入式开发与硬件设计](assets/readme/hero.svg)

我是 XingHua He，在广州大学学习物联网工程。这里记录我的嵌入式开发、硬件设计和项目工具。

## 硬件工作流

1. **需求核对** · 先明确供电、峰值负载、接口电平、结构尺寸和交付目标。
2. **器件选型** · 按原厂数据手册核对参数、封装和完整料号，同步确认采购料号、库存和交期。
3. **原理图设计** · 确认方案后绘图，保存重开并回读，核对物理引脚、网络和图面可读性。
4. **PCB 预览** · 先用 2D／3D 预览评估板框、器件摆位、净空、丝印及电源与地回流路径。
5. **PCB 写回与打样预检** · 逐批规划布线并回读，打样前检查 DRC、Gerber、钻孔和贴片坐标。

进入固件联调时，ESP32 或 STM32 工程沿用同一份引脚、电平和上电时序约束。ESP-IDF 的烧录证据可用 [boardctl](https://github.com/HXHakf/boardctl) 留存和核对。

[查看公开的嘉立创 EDA 原理图工作流](https://github.com/HXHakf/easyeda-schematic-orchestrator)

## 公开项目

- **[easyeda-schematic-orchestrator](https://github.com/HXHakf/easyeda-schematic-orchestrator)** · 面向嘉立创 EDA 专业版，按设计确认、绘图、回读和证据交付推进。
- **[boardctl](https://github.com/HXHakf/boardctl)** · 用 Python 记录烧录证据，并核对证据是否仍对应当前源码。
- **[drone-pcb-project](https://github.com/HXHakf/drone-pcb-project)** · KiCad 工程、原理图草稿与布局说明。
- **[Project_GC_V6.0](https://github.com/HXHakf/Project_GC_V6.0)** · 工创项目固件，包含设备驱动和应用线程。
