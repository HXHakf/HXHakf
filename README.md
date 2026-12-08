<p align="center">
  <img src="assets/readme/hero.svg" alt="XingHua He · 嵌入式开发与硬件设计" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/github/followers/HXHakf?style=flat-square&label=Followers&labelColor=162823&color=dbe893" alt="Followers">
  <img src="https://img.shields.io/badge/Location-%E5%B9%BF%E5%B7%9E-162823?style=flat-square" alt="Location">
  <img src="https://img.shields.io/badge/GZHU-%E5%B9%BF%E5%B7%9E%E5%A4%A7%E5%AD%A6-162823?style=flat-square" alt="广州大学">
  <img src="https://img.shields.io/badge/IoT-%E7%89%A9%E8%81%94%E7%BD%91%E5%B7%A5%E7%A8%8B-162823?style=flat-square" alt="物联网工程">
</p>

## 关于我

我是 **XingHua He**，在广州大学读物联网工程硕士。日常在两条线之间来回：一条是**嵌入式固件**，在 ESP32 与 STM32 上跑 RTOS、驱动外设、联调传感器；另一条是**硬件设计**，用嘉立创 EDA 从需求一路做到原理图、PCB 布局和打样预检。

比起"能跑就行"，我更在意**每一步都能回读、能复核、能交付给下一个人**。所以我做的东西大多带着检查清单和验证记录 —— 这个主页上的仓库也一样。

## 技术栈

**嵌入式固件**

![ESP-IDF](https://img.shields.io/badge/ESP--IDF-162823?style=flat-square&logo=espressif&logoColor=dbe893)
![STM32](https://img.shields.io/badge/STM32-162823?style=flat-square&logo=stmicroelectronics&logoColor=dbe893)
![RT-Thread](https://img.shields.io/badge/RT--Thread-162823?style=flat-square&logoColor=dbe893)
![C](https://img.shields.io/badge/C-162823?style=flat-square&logo=c&logoColor=dbe893)
![C++](https://img.shields.io/badge/C++-162823?style=flat-square&logo=cplusplus&logoColor=dbe893)

**硬件设计**

![EasyEDA Pro](https://img.shields.io/badge/EasyEDA_Pro-162823?style=flat-square&logoColor=dbe893)
![KiCad](https://img.shields.io/badge/KiCad-162823?style=flat-square&logo=kicad&logoColor=dbe893)
![PCB Layout](https://img.shields.io/badge/PCB_Layout-162823?style=flat-square&logoColor=dbe893)
![DRC / Gerber](https://img.shields.io/badge/DRC_%2F_Gerber-162823?style=flat-square&logoColor=dbe893)

**工具与自动化**

![Python](https://img.shields.io/badge/Python-162823?style=flat-square&logo=python&logoColor=dbe893)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-162823?style=flat-square&logoColor=dbe893)
![Git](https://img.shields.io/badge/Git-162823?style=flat-square&logo=git&logoColor=dbe893)
![Linux](https://img.shields.io/badge/Linux-162823?style=flat-square&logo=linux&logoColor=dbe893)

## 公开项目

<p align="center">
  <a href="https://github.com/HXHakf/easyeda-schematic-orchestrator">
    <img src="https://github-readme-stats-salesp07.vercel.app/api/pin/?username=HXHakf&repo=easyeda-schematic-orchestrator&bg_color=162823&title_color=dbe893&text_color=faf8ea&icon_color=dbe893&border_color=60766d&hide_border=false" alt="easyeda-schematic-orchestrator" width="49%">
  </a>
  <a href="https://github.com/HXHakf/hardware-design-workflow">
    <img src="https://github-readme-stats-salesp07.vercel.app/api/pin/?username=HXHakf&repo=hardware-design-workflow&bg_color=162823&title_color=dbe893&text_color=faf8ea&icon_color=dbe893&border_color=60766d&hide_border=false" alt="hardware-design-workflow" width="49%">
  </a>
</p>

| 仓库 | 做什么 | 关键词 |
| --- | --- | --- |
| **[easyeda-schematic-orchestrator](https://github.com/HXHakf/easyeda-schematic-orchestrator)** | 把功能需求整理成可确认的电路方案，在嘉立创 EDA 专业版完成绘图、保存重开与逐脚回读。 | `原理图` `AI Skill` `证据交付` |
| **[hardware-design-workflow](https://github.com/HXHakf/hardware-design-workflow)** | 五阶段硬件工作流：需求、选型、原理图、PCB 双预览、布线与打样预检，含 70 项离线回归。 | `PCB` `布局预览` `物理场` |
| **[Project_GC_V6.0](https://github.com/HXHakf/Project_GC_V6.0)** | STM32F407VETx + RT-Thread 工创项目固件，含串口、PID、舵机、步进电机与视觉线程。 | `STM32` `RT-Thread` `固件` |

## 硬件工作流

一套贯穿五个阶段的流程，每个阶段都有明确的输入、输出和核对项：

1. **需求核对** · 明确供电、峰值负载、接口电平、结构尺寸和交付目标。
2. **器件选型** · 按原厂数据手册核对参数、封装和完整料号，同步确认采购料号、库存和交期。
3. **原理图设计** · 确认方案后绘图，保存重开并回读，核对物理引脚、网络和图面可读性。
4. **PCB 预览** · 先用 2D／3D 预览评估板框、器件摆位、净空、丝印及电源与地回流路径。
5. **PCB 写回与打样预检** · 逐批规划布线并回读，打样前检查 DRC、Gerber、钻孔和贴片坐标。

进入固件联调时，ESP32 或 STM32 工程沿用同一份引脚、电平和上电时序约束。

## GitHub 统计

<p align="center">
  <img src="https://github-readme-stats-salesp07.vercel.app/api?username=HXHakf&show_icons=true&include_all_commits=true&count_private=true&bg_color=162823&title_color=dbe893&text_color=faf8ea&icon_color=dbe893&border_color=60766d&hide_border=false" alt="GitHub stats" height="180">
  <img src="https://github-readme-stats-salesp07.vercel.app/api/top-langs/?username=HXHakf&layout=compact&langs_count=8&bg_color=162823&title_color=dbe893&text_color=faf8ea&icon_color=dbe893&border_color=60766d&hide_border=false" alt="Top languages" height="180">
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=HXHakf&background=162823&border=60766d&stroke=779487&ring=dbe893&fire=dbe893&currStreakNum=faf8ea&sideNums=faf8ea&currStreakLabel=dbe893&sideLabels=779487&dates=779487" alt="Streak stats">
</p>

<details>
<summary>私有项目（点击展开）</summary>

<br>

| 仓库 | 做什么 |
| --- | --- |
| **desktop-companion** | ES3C28P 桌面摆件：Helm 舵枢（监控并语音驱动 AI Agent）与中英混合对话学习机。 |
| **epd-frame-share** | ESP32-S3 六色墨水屏相框，TF 卡离线版与内置 Web 版双固件。 |
| **prayer-album** | 祈祷相册 · 六色墨水屏相框，含 PSRAM 缓存轻睡眠低功耗方案与 Web 上传工作台。 |
| **easyeda-hardware-workflow** | 嘉立创 EDA 五阶段工作流的在线客户端版本，覆盖 HTML 预览与 PCB Layout 写回。 |

</details>

---

<p align="center">
  <sub>主页与仓库持续整理中 · 欢迎通过 Issue 交流硬件与嵌入式话题</sub>
</p>
