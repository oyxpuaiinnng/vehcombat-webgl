# VeCombat v0.4.1（WebGL & Windows 试玩版）

VeCombat 当前开发版本的在线 WebGL 构建与桌面发布仓库。

- **在线试玩（WebGL）**：https://oyxpuaiinnng.github.io/vehcombat-webgl/
- **版本下载（Windows 64 位 / 离线 WebGL 压缩包）**：https://github.com/oyxpuaiinnng/vehcombat-webgl/releases/tag/v0.4.1
- **当前版本**：`v0.4.1`（2026-12-15，Unity 6000.0.58f2 非 Development 构建）
- **更新日志**：完整更新记录见 [CHANGELOG.md](./CHANGELOG.md)

## v0.4.1 主要更新摘要

- **行走机构 A5–A8 全量入库与解耦**：独立收放架/缓冲支柱/轮架/轮组、整组联动切换、悬架高度与 10 个自由控制通道、机械传动链（发动机→齿轮箱→万向轴/差速器→驱动轮/履带）与持续重载损伤累计。
- **VC-37 与飞控**：VC-37 复刻（玻璃气泡座舱、机背挖孔、双 V 尾、低趴）；FBW 飞控（AoA/G 限制、动压缩放、偏航-滚转解耦）与可复制的 FBW 关键字速查；35 套起落架骨骼/液压动画；方向舵符号与非等比 SizeScale。
- **陆载具与悬挂**：SuspPhysicsKind 四型及按类型动态显隐的参数面板；去除 W/S 与 Shift/Ctrl 的重复地面驱动；轮子旋转与地形/道路贴图对齐修复。
- **操控与体验**：Shift/Ctrl 油门改为一阶导数双极性输入（本地 0–1）；履带 10% 温和默认差速；首次加载版本自动向缓存写入预设载具；地面 IAS 置 0。
- **性能与 WebGL**：试飞性能优化（12-13 1080p E2E 239.57 FPS）；WebGL 实机三修（隔空合体、穿地、建筑无碰撞）；损伤分析解除 3 分钟硬上限且不删已有日志。
- **仓库**：代码根由 `详细设计/src` 迁移至顶层 `src/`；`docs/` 更新至 v0.4.1 并新增内容期文档 06–09。

## 默认操控键位

- **姿态控制**：`W` 低头 / `S` 抬头 · `A` 左滚 / `D` 右滚 · `Q` 左偏与地面前轮左转 / `E` 右偏与地面前轮右转
- **油门与功能**：`Shift` 加油门 · `Ctrl` 减油门 · `B` 刹车 · `F` 开火 · `Space` 暂停 · `Esc` 返回编辑

## 本地运行（WebGL 离线版）

解压或克隆后执行 `serve.bat`（需要 Python），或用任意静态 HTTP 服务器打开本目录，浏览器访问 `http://localhost:8080/`；不要用 `file://` 直接打开 `index.html`。
