# .omp/AGENTS.md — frame-rust（OMP 项目上下文）

frame-rust 是 Rust workspace 的 Windows 桌面动态壁纸与桌面小组件应用（Linux 为实验性 Wayland x86_64 支持）。共享事实见 `docs/PROGRESS.md`、`docs/linux.md`、`docs/BUILDING.md`、`CONTRIBUTING.md`。硬性规则见 `.omp/RULES.md`。

## 环境与命令
- WSL2 Debian；仓库 `/mnt/d/Dev/frame-rust`（Windows `D:\Dev\frame-rust`，9p 慢）；不要在 `/mnt/d` 留 `target/`（`.gitignore` 只忽略根 `/target/` 与 `/target_*/`）；如需 Linux 检查可设 `CARGO_TARGET_DIR=/home/Debian/.cache/frame-rust-target`。
- 工具：OMP 内置 `read`/`grep`/`glob`/`bash`/`edit`；bash 内置 `rg`/`fd`/`jq` 可用，不要混用 Windows PATH 的 grep/find/cargo.exe；`gh` CLI 已安装，登录态取决于本机。
- Rust stable `~/.cargo/bin`（cargo 1.101.0，含 rustfmt/clippy，仅 Linux target）；`~/.cargo/config` 为 rsproxy 镜像。当前 WSL **未安装** Linux apt 依赖（`libwebkit2gtk-4.1-dev`/`libgtk-3-dev`/`libasound2-dev`/`libwayland-dev` 等），不要声称跑通 Linux 构建/测试。
- 校验命令：`cargo xtask ci`（`fmt --check` + 严格 Clippy `-D warnings` + 测试）；Windows 上覆盖全 workspace，Linux 上使用 `--locked` 且只覆盖 `xtask` 列出的 Linux crates；单测 `cargo test --locked -p <pkg> <filter>`；Linux CLI smoke `cargo test --locked -p frame-tools --test linux_headless`；shell 脚本 `shellcheck -x -P SCRIPTDIR linux/scripts/*.sh linux/packaging/*.sh`。
- Windows 构建（真实验证由用户在 Windows 执行）：`cargo build --release -p frame-ui -p frame-tools`，产物在 `target\release\frame-ui.exe` 与 `frame-tools.exe`；发布打包 `scripts/build-release.ps1 -Tag vX.Y.Z`（固定 libmpv 版本与 SHA-256，产出到 `dist/`）。不要未经用户要求自行在 WSL 里 `cargo build`。
- 前端改动校验：`node --check crates/ui/assets/*.js`（当前 WSL PATH 无 node，需先安装）与 `jq empty crates/ui/assets/i18n/*.json`；assets 通过 `include_str!` 嵌入 exe，改动后必须重新构建 Windows 产物才生效。
- Linux CI 环境：`unset DISPLAY WAYLAND_DISPLAY`、`RUST_TEST_THREADS=1`（lavapipe 并行偶发 segfault）、`XDG_RUNTIME_DIR` 0700、`VK_DRIVER_FILES=<lavapipe icd>`、`ALSA_CONFIG_PATH` null。不要随意在用户桌面运行 worker 或 `frame-tools run-*`；不要擅自 taskkill 用户实例。

## 项目与规范
- Workspace：`crates/desktop-host`（桌面图标后窗口、显示器、暂停规则、托盘）、`pkg`（clean-room `.pkg`/`.tex`/`.mdl`）、`scene`（`project.json`/`scene.json`、Steam 库、设置）、`render`（wgpu、GLSL→WGSL、粒子、puppet、3D、Live2D）、`script`（SceneScript QuickJS）、`audio`、`video`（libmpv）、`web`（WebView2/WebKitGTK、Wallpaper Engine web API）、`ui`（管理器 `frame-ui`）、`tools`（worker/CLI `frame-tools`）、`widgets`（Windows 桌面小组件，Direct2D）、`xtask`。版本 `3.7.0`，edition 2024，`resolver 3`，GPL-3.0-only，`publish = false`；release profile `lto="thin"`/`panic="abort"`/`strip="symbols"`。
- Lint：`unsafe_op_in_unsafe_fn = "deny"`、Clippy `undocumented_unsafe_blocks = "deny"`；每个 `unsafe` 写 `// SAFETY:`，Win32/COM 句柄 RAII + `Drop`。尽量不新增/升级 crate；日志用 `tracing`，错误最后一行输出到 stderr。
- 大文件：`crates/render/src/scene_renderer.rs` ~1.96 万行、`crates/ui/assets/app.js` ~6.6k、`crates/ui/src/app.rs` ~5.4k、`crates/ui/assets/styles.css` ~2.8k、`crates/ui/assets/index.html` ~2.1k；改动前先 `rg` 定位读周边测试。
- 模块边界：`pkg`/`scene` 解析，`render` 渲染，`script` 脚本，`desktop-host` 平台宿主，`tools` CLI/worker，`ui` UI/IPC；不破坏 Windows 构建，平台差异用 `#[cfg]` + target dependencies 隔离（`crates/ui/src/lib.rs` 用 `#[cfg_attr(target_os = "linux", path = "...")]` 映射 Linux 实现，例如 `linux/static_wallpaper.rs`）。
- 前端资产：统一放在 `crates/ui/assets/`（`index.html`、`styles.css`、`picker.css`、`widgets.css`、`app.js`、`picker.js`、`previews.js`、`youtube.js`、`music.js`、`widgets.js`、`i18n/*.json`、`logo.*`/`tray.png`/`app.ico`），由 `crates/ui/src/protocol.rs` 的 `INDEX_HTML`/`STYLES_CSS`/`APP_JS` 等 `include_str!` 常量与路由提供；新增/重命名前端文件须同步 `protocol.rs` 与 `index.html` 引用。i18n 目录：`zh-CN/tr/es/ar/fa/fr/ru`，键必须同步。
- 品牌/合规：`origin = https://github.com/uperfic/frame-rust`（fork），上游 `aliumutidiz/frame-rust`；品牌标识 `frame-rust`/`frame-*`/`io.github.frame_rust.*`/`FRAME_*`；保留 `LICENSE`/`THIRD_PARTY_NOTICES.txt`；不提交 Wallpaper Engine 资产、Workshop 文件、专有 SDK、第三方二进制（fixtures 在 gitignored 目录）；clean-room 实现。
- 文档：用户可见行为变更同步 `docs/PROGRESS.md`（在 `## Current Phase` 顶部加 `Unreleased (日期)` 条目）、`docs/linux*.md`，必要时 `README.md`、`CONTRIBUTING.md`、`docs/BUILDING.md`、`docs/releases/vX.md`；提交聚焦。
- Git：`main` 为稳定分支；修复/功能从 `main` 切主题分支（`fix/*`/`feat/*`/`docs/*`/`chore/*`/`refactor/*`），推送 fork 后向 `aliumutidiz/frame-rust:main` 提 PR；PR 遵循 `.github/PULL_REQUEST_TEMPLATE.md`（Summary / Verification 清单）。
- 本地笔记：`.omp/AGENTS.md` + `.omp/RULES.md` 提交；根 `AGENTS.md` 仅作本机指针、`MEMORY.md` 仅本地，两者均不提交（已加入 `.gitignore`）。每次改动后同步更新规则/操作与 `MEMORY.md`，事实以仓库现状为准。

## 当前功能约定
- **无边框 Apple 风格 UI**：`crates/ui/assets/styles.css`、`picker.css`、`widgets.css` 按 `index.html` 加载；自定义 HTML 标题栏与红黄绿交通灯（`WindowMinimize`/`WindowToggleMaximize`/`WindowClose`/`WindowDrag` IPC）；Windows 下无边框 + 原生边缘缩放 + workarea 最大化（`crates/ui/src/window.rs`），Linux 下无装饰 GTK（`crates/ui/src/linux/window.rs`）。
- **静态 Windows 壁纸/锁屏同步**：`crates/ui/src/static_wallpaper.rs`（Windows）与 stub `crates/ui/src/linux/static_wallpaper.rs`；`StaticWallpaperBackup::default_path()` 与 `settings.json` 同目录（`%APPDATA%\frame-rust\settings.json` 旁的 `static_wallpaper_backup.json`；Linux 不启用）。备份副本存放在 `static_wallpaper_backup.json` 同目录（配置目录），不放可清空的 `static-sync` 缓存；生成帧 `static-sync\still_*.png` 永不作为原始壁纸；记录到的备份缺失或被生成帧污染时，用注册表 `HKCU\Software\Microsoft\Internet Explorer\Desktop\General\WallpaperSource`、`Control Panel\Desktop\WallPaper`、`Explorer\Wallpapers\BackgroundHistoryPath0..4`（过滤生成帧与临时主题路径）修复；恢复失败保留备份并返回错误，仅在成功应用壁纸后清空备份。
- **设置/路径**：Windows `%APPDATA%\frame-rust\settings.json`（`AppSettings::default_path()`）；Linux XDG：settings `$XDG_CONFIG_HOME/frame-rust/settings.json`、catalog/downloads `$XDG_DATA_HOME/frame-rust`、cache `$XDG_CACHE_HOME/frame-rust`、logs `$XDG_STATE_HOME/frame-rust/logs`（见 `docs/linux.md`）。
- **Windows 应用**：管理器、托盘、库、`project.json` 属性检查器、多显示器映射、后台 worker supervisor（`crates/ui/src/app.rs`、`supervisor.rs`）；worker/CLI 在 `crates/tools`。桌面小组件（`crates/widgets`，Windows only，Direct2D 绘制；`widgets.js`/`widgets.css`/`widgets` 页）。
- **发布**：推 `v*` tag 触发 `.github/workflows/release.yml`；`scripts/build-release.ps1` 固定 libmpv 版本与 SHA-256；release 构建使用 `RUSTFLAGS="-C target-feature=+crt-static"`。
