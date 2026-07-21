# AutoPhotoRig

AutoPhotoRig 是一套面向自然素材摄影测量的桌面自动化转台方案，用于按计划旋转石头、树枝等物体，控制相机拍摄，并将照片交给 RealityScan 等工具完成三维重建。

当前机械基线采用：

```text
M6030G9 轴输出一体伺服
+ 零背隙双膜片或金属波纹管联轴器
+ RU85 独立交叉滚子轴承
+ 300 mm 快换工作面盘
+ ESP32-S3 运动控制
```

独立轴承承担工件重量、径向载荷和倾覆力矩；M6030G9 只负责传递旋转扭矩。同步带保留为需要侧置电机、中央通孔或降低整机高度时的备选方案。

## 文档

- [文档导航与当前基线](Docs/00_Design.md)
- [系统总体设计](Docs/01_System_Design.md)
- [机械设计](Docs/02_Mechanical_Design.md)
- [材料与采购清单](Docs/03_Materials_and_BOM.md)
- [电气与运动控制](Docs/04_Electrical_and_Control.md)
- [组装指南](Docs/05_Assembly_Guide.md)
- [调试与验收](Docs/06_Commissioning_and_Test.md)
- [拍摄、相机与光照](Docs/07_Capture_and_Lighting.md)
- [软件与重建流程](Docs/08_Software_Pipeline.md)
- [设计决策与待确认事项](Docs/09_Decisions_and_Open_Items.md)

## 当前状态

项目处于机械结构细化和首批采购阶段。加工转台轮毂、轴承安装板和工作面盘前，需要先取得 RU85 实物尺寸图，并复测电机输出轴和联轴器尺寸。
