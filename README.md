# ESP32-S3 GNSS NTP Server

本仓库存放 GNSS/NTP 服务器的嘉立创EDA（EasyEDA Pro）工程、接线参考图和引脚清单。

> 注意：工程名中的 `new_project_2026-12-04...` / `new_project_2026-12-07...` 是嘉立创EDA 自动生成的名称，不代表主控型号。当前主要工程中的主控为 **ESP32-S3-WROOM-1-N8R2**，外接 W5500、ATGM336H GNSS 与 DS3231 RTC。

## 目录结构

```
.
├─ eda/
│  ├─ new_project_2026-12-07_16-14-42/   # 新工程（A1 图纸，60 个元件，从零绘制）
│  ├─ new_project_2026-12-04_09-45-10/   # 旧工程（历史版本，含 NTP_SCH / NTP_PCB）
│  └─ gnss_ntp_server/                   # 早期 GNSS NTP Server 工程
├─ gnss_reference_hand.html              # 已确认的接线参考图（浏览器打开）
├─ pins_current_project.txt              # 从新工程读取的元件引脚清单
└─ README.md
```

## 当前主要工程

目录：`eda/new_project_2026-12-07_16-14-42`

- 格式：嘉立创EDA 专业版 `.eprj3` 文件夹工程
- 图纸：A1（2300 × 1600 单位）
- 元件：60 个，位号唯一
- 连线：223/233 引脚已连接；剩余 10 个为有意保留的未用引脚（见下）

## 有意留空的 10 个引脚

这些引脚**不接是设计决定，不是漏接**：

| 元件 | 引脚 | 留空原因 |
|---|---|---|
| U1 ESP32-S3 | IO46, IO35, IO41, IO42, RXD0, TXD0, IO2 | 未使用的扩展 GPIO / UART0；部分涉及启动配置或模组内部复用，不乱接 |
| J1 HR911105A | 4, 5 | 网口变压器中心抽头，终端方式需按 W5500 PHY 资料确定，当前不接 |
| J1 | 7 | NC，本来就没有功能 |

复位/启动相关脚已通过 BOOT/USER/EN 网络正确处理。
- 主要器件：
  - U1：ESP32-S3-WROOM-1-N8R2
  - U2：W5500 以太网模块
  - U3：ATGM336H-5N-71-0 GNSS
  - U4：DS3231MZ/V+T RTC
  - U5：MP1584WN DC-DC
  - J4：USB Type-C 16P
  - J1：HR911105A RJ45
  - J2：SMA 天线座
  - J3：4P 排针，定义为 OLED 显示接口（V3V3 / GND / I2C_SCL / I2C_SDA），可接 0.96" SSD1306 OLED
- Git 历史内的节点：`7eb827f`（GND/V3V3 电源网络已连接）、`b8d8f46`（Source API 完成 29 个网络直角连线）、`6a75ce8`（元件与连线移入 A1 图框）、`fd52ac7`（补齐 RC/信号连线）、`baf745a`（J3 作为 OLED 接口）

## 功能说明

该板实现 GNSS 授时 + NTP 网络时间服务器：ATGM336H 接收卫星时间/PPS 秒脉冲，DS3231 + CR1220 在失锁/掉电时保持时间，ESP32-S3 通过 SPI 控制 W5500 和 RJ45 对外提供 NTP 服务。USB Type-C 供电与通信，MP1584 提供 3.3V。I2C 上的 J3 预留 OLED，用于显示时间、GNSS 状态、IP 和 NTP 客户端数。

## 接线参考图

用浏览器打开 [`gnss_reference_hand.html`](gnss_reference_hand.html) 查看。该图为人工核对后的总线走向参考：

- 红色：电源（3V3 / 5V / VBAT）
- 黑色：GND
- 橙色：SPI（W5500）
- 青色：UART（GNSS）
- 紫色：I2C（RTC）
- 玫红虚线：RF 50Ω

该 HTML 是**参考图**，不直接等同于 EDA 内部导线。实际 EDA 原理图请在嘉立创EDA 中打开工程查看。

## 引脚清单

[`pins_current_project.txt`](pins_current_project.txt) 是从当前工程通过嘉立创EDA API 读取到的真实引脚列表，包含每个元件的位号与引脚名，可用于人工核对连接关系。

## 如何打开工程

1. 安装嘉立创EDA 专业版
2. 打开 `.eprj3` 工程文件，例如：
   `eda/new_project_2026-12-07_16-14-42/new project_2026-12-07_16-14-42.eprj3`
3. 在左侧工程树中打开 `Schematic1/P1` 查看原理图

## Git 使用建议

每个工程原目录下曾有独立 Git 历史，复制到本仓库时未包含各子目录的 `.git`，以本仓库为统一版本管理入口。

修改原理图或 PCB 前建议先提交快照：

```bash
git add -A
git commit -m "snapshot: before wiring changes"
```

出问题时可用：

```bash
git checkout -- <file>
```

## 注意事项

- 嘉立创EDA `.eprj3` 工程是文本文件目录，适合 Git 管理；但EDA 可能在保存时自动重写整个文件，提交前建议查看 diff。
- PCB 生产 Gerber 包不属于可编辑工程，本仓库主要保存可编辑 `.eprj3` 工程。
- 接线时请以 EDA 内实际引脚坐标和 `pins_current_project.txt` 为准，不要凭记忆连接。
