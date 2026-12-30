# frame-rust 强制规则

- **Git 安全**：禁止把 GitHub token/密码/SSH 私钥/带凭据 URL 写入仓库；`git push` 必须经过用户当次明确同意；不提交本地笔记（`AGENTS.md`/`MEMORY.md`）、fixtures、构建产物（`/target/`、`dist/`、`*.dll` 等）。
- **Git 分支**：`main` 稳定；修复/功能从 `main` 切主题分支（`fix/*`/`feat/*`/`docs/*`/`chore/*`/`refactor/*`），测试通过后推送 fork 并向 `aliumutidiz/frame-rust:main` 提 PR；不要直接改 `main`。
- **构建/验证**：真实构建与 `cargo xtask ci` 由用户在 Windows 执行（`cargo build --release -p frame-ui -p frame-tools`）；不要在 WSL 里对 `/mnt/d` 跑 `cargo build`；WSL 未装 Linux apt 依赖，不要声称 Linux 构建/测试通过；仅可执行不依赖系统库的检查（如 `cargo fmt --all -- --check`、`node --check`、`jq empty`）。
- **Rust 安全**：`unsafe_op_in_unsafe_fn = "deny"`、Clippy `undocumented_unsafe_blocks = "deny"`；每个 `unsafe` 写 `// SAFETY:`；Win32/COM 句柄 RAII + `Drop`；不破坏 Windows 构建（平台差异用 `#[cfg]` / target dependencies 隔离）。
- **合规**：GPL-3.0-only；clean-room 实现；不提交 Wallpaper Engine 资产、Workshop 内容、专有 SDK 或第三方二进制；保留 `LICENSE`/`THIRD_PARTY_NOTICES.txt`。
- **前端资产**：前端源码只放 `crates/ui/assets/`；新增/重命名资产同步 `crates/ui/src/protocol.rs` 的 `include_str!` 常量与路由；i18n JSON 键集合保持同步（`zh-CN/tr/es/ar/fa/fr/ru`）。
- **文档/笔记**：用户可见行为变更同步 `docs/PROGRESS.md` 与相关文档（`docs/linux*.md`、README/发布说明）；改动后同步 `.omp/AGENTS.md`（规则/操作变化），环境/状态/经验记在本地 `MEMORY.md`（不提交）。
