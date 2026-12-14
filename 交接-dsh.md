# dsh-ops Linux ARM64 交接 · 2026-12-14

已在本地 main 合并上游 v0.5.7（d465b75f），保留 Linux ARM64 准入、清单校验、发布矩阵和打包执行位。相对上游未修改 native/。未推送、未发布、未改手机。用 `git diff v0.5.7 HEAD` 查看本地差异。

## 交付物

- `prebuilt/linux-arm64/dsh-ops-worker` 为 3,659,200 字节的静态 ELF64 AArch64，已去符号，执行权限 0755。配套 `provenance.json` 的版本为 0.5.7。
- SHA-256 为 `e4beae0e3111f18e4455612005ff680a382106e95f8c4db22730c2c760e166ae`。
- 上游 v0.5.7 的 `native/Cargo.toml` 仍声明核心版本 0.5.4。新 ARM64 文件与官方 npm 包中的 x64 文件执行 `--version` 都返回 0.5.4。收据必须匹配插件版本 0.5.7。
- 在 Linux x64 上使用 Rust 1.97.1 和 rust-lld 构建，仓库内旧版 0.5.2 手机验收及 Actions 记录仅供历史参考。

```bash
export RUSTUP_TOOLCHAIN=1.97.1
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_MUSL_LINKER=rust-lld
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_MUSL_RUSTFLAGS="-C strip=symbols --remap-path-prefix=$HOME/.cargo=/cargo --remap-path-prefix=$PWD=/src"
cargo build --release --locked --manifest-path native/Cargo.toml --target aarch64-unknown-linux-musl
node bin/native-runtime.mjs stage --platform linux-arm64 --input native/target/aarch64-unknown-linux-musl/release
node bin/native-runtime.mjs check --platform linux-arm64
```

## 验证结果

| 项目 | 结果 |
|---|---|
| Node 24.22.3、npm 11.19.1 | 锁定安装、build、build:ptc、Niubash 离线暂存通过。Linux x64 和 ARM64 均通过 check:ptc-runtime |
| npm run verify | 清单 96 项通过。Linux x64 全部 292 个套件中 283 通过、9 跳过、0 失败。启用 DSH_OPS_REQUIRE_RUNTIME=1 并使用仓库 POSIX 跳过名单 |
| QEMU 8.2.2 执行预编译文件 | linux-args、linux-attributes、linux-paths、linux-protocol 共 4 套件 28 项通过，0 跳过。首轮发现 musl 和 glibc 的文件名过长提示拼写不同，改查 ENAMETOOLONG 错误号后复测，x64 的 linux-paths 也通过 8 项。全量 verify 在此调整前完成 |
| Rust 工作区 | 默认 root 环境 658 通过、4 失败。去掉目录权限绕过能力后 660 通过、2 失败、0 忽略。容器 /sys 挂载为 tmpfs，两项 ops-linux-index 测试要求 sysfs，未修改上游断言 |
| 工作流结构检查 | 137 项通过。未运行远端构建或五平台实机验收 |

跳过的 Windows 专用套件为 niubash-consumer、niubash-security-host、result-storage-cache-prep、shells-full-access-confinement、shells-msys-shared-section、shells-niubash-prepared-boundary 和 windows-security。tui-host、tui-native 缺外部 TUI 环境。

Rust 复核命令为 `setpriv --bounding-set=-dac_override,-dac_read_search -- cargo test --workspace --locked --no-fail-fast --manifest-path native/Cargo.toml`。剩余失败为 `the_real_mount_table_classifies_proc_and_sys_offline` 和 `source_reports_offline_for_a_pseudo_file_system_root`。

## 手机部署待办

据简报，手机 web profile 已装 DSH 0.2.3-alpha.2 和上游 dsh-ops 0.5.7，符合宿主范围。手机仍缺 ARM64 worker。以下命令留给后续部署，尚未执行。先在目标机确认版本和架构，停止 DSH Web 后再运行安装。安装脚本会备份插件，旧脚本的 dry-run 只检查摘要和目标，不能证明插件版本、架构和重启后的工具可用性。

```bash
set -e
P="${DSH_HOME:-$HOME/.dsh}/profiles/web/node_modules/dsh-ops"
test "$(node -p 'process.platform + "-" + process.arch')" = linux-arm64
test "$(node -p "require('$P/package.json').version")" = 0.5.7
sha256sum prebuilt/linux-arm64/dsh-ops-worker
bash scripts/install.sh --profile web --dry-run
bash scripts/install.sh --profile web
(cd "$P" && node bin/native-runtime.mjs check --platform linux-arm64 && node bin/dsh-ops.mjs ladder)
```

确认解析路径为 `runtime/linux-arm64/dsh-ops-worker`，重启 Web 并在新会话验证实际文件读取及 PTC 调用。回滚时先停服务，检查本次输出的备份目录中有完整的 `dsh-ops-pkg`，将当前插件目录移到旁边，再复制备份复原。重新安装上游包会覆盖补丁。

## English summary

This local merge adds a static Linux ARM64 worker for dsh-ops 0.5.7. The upstream core reports 0.5.4. The x64 verification run passed 283 suites and skipped nine. QEMU passed 28 ARM64 checks. Two Rust tests require sysfs at /sys, which this container mounts as tmpfs. Phone deployment and remote publication remain pending.
