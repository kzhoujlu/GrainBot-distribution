GrainBot Studio 2026.12.15.post1 — 前后端与科学核心更新（纯代码发行包，模型资源见 GrainBot-resources）。

- 前端：重构工作台四阶段导航、LFP/SAM 协同标注画布、数据库与训练 Runs 视图、认证登录体验、可折叠/可拖拽侧栏与工具栏修复；`npm run typecheck` 与 `npm test`（78/78）全部通过。
- 后端与 MatMorph：集成 `lfp-microsam-v2-gran`（对应 `GrainBot-resources` `2026.12.15.resources7`）、边界拓扑图提取与连通性自检、数据集 `*_valid.png` 监督掩膜与 `GBGchar -> MatMorph` 测量迁移修复；核心 Python 测试（795 passed）与隔离安装打包验收（`wheel_install` / `backend_health` / `frontend_served`）全部通过。
- 纯代码发布：三个 Python wheel 与一个前端 ZIP 均未内嵌 `.pth` 权重或运行时环境；上一版 `2026.10.27.post2` 及其文件完整保留，支持回滚。
