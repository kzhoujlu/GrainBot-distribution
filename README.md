# GrainBot-distribution

## 安装与更新

[Windows x64 单个 EXE 安装器（installer12，约 1.4 MB）](https://github.com/kzhoujlu/GrainBot-distribution/releases/download/2026.10.27.installer12/GrainBot-Setup-Windows-x64-2026.10.27.installer12.exe)

当前应用为 [2026.12.15.post1](https://github.com/kzhoujlu/GrainBot-distribution/releases/tag/2026.12.15.post1)，仅包含前后端、MatMorph 与维护组件纯代码发行包（模型与数据集资源见 [GrainBot-resources](https://github.com/kzhoujlu/GrainBot-resources)）。本版已支持 `lfp-microsam-v2-gran`（`2026.12.15.resources7`）、工作台与标注画布重构、边界拓扑图提取与数据训练导出修复。

已有用户：在启动中心“版本与更新 → 应用软件”检查更新，更新完成后重启 Studio。上一版 [2026.10.27.post2](https://github.com/kzhoujlu/GrainBot-distribution/releases/tag/2026.10.27.post2) 完整保留，支持随时回滚。

安装器 installer12 仍可安装；新安装用户安装后可通过上述入口更新至本版。选择原安装目录和相同 CPU/CUDA 配置可保留原有数据。此次仅发布三个 wheel（`grainbot_maintenance`、`grainbot_studio_app`、`matmorph`）和一个前端 ZIP，未重发安装器或内嵌模型权重。

## 推荐模型

| 场景 | 模型 | 安装源 |
|---|---|---|
| 粉末颗粒 | EMPS BPartIS Official | resources1，沿用已发布版本 |
| TEM 晶界 | Patrick BF-TEM U-Net Official | resources6 |
| 钙钛矿晶相 | Perovskite YOLOv8x instances | resources6 |
| 316L 光学金相晶界 | 316L RG DeepLabV3+ | resources6 |
| SEM 孔洞 | SEM pore ASPP (instance-balanced) | resources5 |

更新到 post11 并重启网页服务后，在模型库分别安装所需模型。模型推荐以适用图像和任务为依据，现有权重、阈值及后处理不变；未重新训练，也不因此获得跨材料精度承诺。

## 发布资源

- [resources6：TEM／钙钛矿／316L 三个独立模型包](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.15.resources6)
- [resources5：SEM 孔洞模型](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.15.resources5)
- [resources4：GrainBot-V2 SEM Pores，唯一 16 张合并集](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.15.resources4)
- [resources3：GrainBot 原始权重](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.15.resources3)
- [resources2：EMPS／ExONE 原始数据](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.14.resources2)
- [resources1：BPartIS、既有数据及 UO2 资源](https://github.com/kzhoujlu/GrainBot-resources/releases/tag/2026.10.14.resources1)

全部历史 Release 文件保持不变。
