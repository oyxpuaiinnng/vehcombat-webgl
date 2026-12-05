# VeCombat v0.3.0（WebGL & Windows 试玩版）

VeCombat 当前开发版本的在线 WebGL 构建与桌面发布仓库。

- **在线试玩（WebGL）**：https://oyxpuaiinnng.github.io/vehcombat-webgl/
- **版本下载（Windows 64 位 / 离线 WebGL 压缩包）**：https://github.com/oyxpuaiinnng/vehcombat-webgl/releases/tag/v0.3.0
- **当前版本**：`v0.3.0`（2026-12-04，Unity 6000.0.58f2 非 Development 构建）
- **更新日志**：完整更新记录见 [CHANGELOG.md](./CHANGELOG.md)

## v0.3.0 主要更新摘要

- **模块化动力系统重构**：引擎、变速箱与螺旋桨独立拆分并支持物理与效果缩放（`PlacementScale` / `PartEffectScale`）；修复 27 套模块化动力 FBX 模型并实现单 DrawCall 参数化实时拼装；零件面板按性能曲线族收敛为单磁贴，新增变速箱透视连线与端口拾取器。
- **结构/机翼内置油箱与弹药库（方案 B）**：取消独立弹药箱对武器射速属性的篡改，结构板与机翼内部可直接配置同口径弹药库（按连接拓扑向同口径武器均分补弹并保留武器原有备弹）；新增结构板/机翼油量滑条，修复飞行 HUD 总余弹重复累加。
- **载具存档升级与 WebGL 缓存/导出**：新增可读 `.vcraft.json` 与 SP2 `.xml` 导入；WebGL 新增浏览器本地缓存（`localStorage`）持久化存档列表与「存到浏览器缓存」快捷保存，同时保留「导出下载到本地」与「从本地导入载具…」。
- **WebGL 试飞地形并行预加载与快速进场**：将霍基蒂卡三维地形转为 `.gzbin` GZip 压缩分发（48.5 MB → 22.3 MB），进入编辑界面即后台并行预加载，点击试飞时显示进度卡片并支持随时跳过地形立即起飞。
- **WebGL2 URP 管线与叠加相机栈修复**：启用标准 Forward LDR 与 Render Compatibility Mode 并修复编辑/试飞切换时的叠加相机栈清理，消除 `GL_INVALID_FRAMEBUFFER_OPERATION` 渲染中断。
- **多机 AI、战斗弹道与试飞损伤追踪**：新增平飞/编队/狗斗 AI、弹道提前量瞄准、命中反馈特效与试飞损伤追踪复盘视图（移除占位损伤纸娃娃）。
- **编辑器、物理与稳定性**：三屏单游标流式抽屉与直接几何拖拽、机体分析（尺寸盒 / CoM / CoL）、设置页与陀螺仪阻尼控制、无限地面/起落架与关节柔度重修、全局 `CS86xx` 可空告警清零。

## 默认操控键位

- **姿态控制**：`W` 低头 / `S` 抬头 · `A` 左滚 / `D` 右滚 · `Q` 左偏与地面前轮左转 / `E` 右偏与地面前轮右转
- **油门与功能**：`Shift` 加油门 · `Ctrl` 减油门 · `B` 刹车 · `F` 开火 · `Space` 暂停 · `Esc` 返回编辑

## 本地运行（WebGL 离线版）

解压或克隆后执行 `serve.bat`（需要 Python），或用任意静态 HTTP 服务器打开本目录，浏览器访问 `http://localhost:8080/`；不要用 `file://` 直接打开 `index.html`。