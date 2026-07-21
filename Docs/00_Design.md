# 文档导航与当前设计基线

本文档是 AutoPhotoRig 的设计入口。具体内容已按总体设计、机械、材料、电气、组装、调试和软件流程拆分，不再在一个文件中重复维护全部细节。

## 当前机械基线

- 驱动：M6030G9 轴输出、插头版、RS-485、9 N·m、单圈编码器；
- 承载：RU85UUCC0P5 独立交叉滚子轴承；
- 主传动：同轴零背隙双膜片或金属波纹管联轴器直连；
- 备选传动：AT5 同步带 24/48 齿、2:1；
- 工作面盘：300 mm 快换结构，预留升级至 350 mm；
- 控制器：ESP32-S3，Step/Dir 主控制，RS-485 诊断；
- 输出基准：安装在最终转台侧的独立光电回零传感器；
- 设计载荷：20 kg、最大偏心 150 mm；
- 运动范围：10～20°/s，20～50°/s²，每次移动 5°、7.5°或 10°。

## 文档结构

| 文档 | 内容 |
|---|---|
| [01_System_Design.md](01_System_Design.md) | 项目目标、系统边界、总体架构和设计指标 |
| [02_Mechanical_Design.md](02_Mechanical_Design.md) | 承载路径、驱动结构、轴承、联轴器、面盘和机械公差 |
| [03_Materials_and_BOM.md](03_Materials_and_BOM.md) | 材料规格、采购清单、采购阶段和参考链接 |
| [04_Electrical_and_Control.md](04_Electrical_and_Control.md) | 电源、安全回路、接口、接线和运动参数 |
| [05_Assembly_Guide.md](05_Assembly_Guide.md) | 到货检验、机械装配、电气装配和注意事项 |
| [06_Commissioning_and_Test.md](06_Commissioning_and_Test.md) | 初次上电、回零、运动调试、负载测试和验收标准 |
| [07_Capture_and_Lighting.md](07_Capture_and_Lighting.md) | 相机、光照、拍摄覆盖和背景 Mask |
| [08_Software_Pipeline.md](08_Software_Pipeline.md) | 任务管理、文件结构、RealityScan 和后处理自动化 |
| [09_Decisions_and_Open_Items.md](09_Decisions_and_Open_Items.md) | 已定方案、被替代方案、风险与未决事项 |

## 维护原则

- 采购型号和数量只在材料与采购清单中维护；
- 机械尺寸和公差只在机械设计中维护；
- 接线和运动参数只在电气与运动控制中维护；
- 方案变更必须同步记录到设计决策与待确认事项；
- 本文件仅保留当前基线与文档导航。
