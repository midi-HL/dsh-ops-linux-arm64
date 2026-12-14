# Linux ARM64 · dsh-ops 0.5.7

`linux-arm64/dsh-ops-worker` 和同目录的 `provenance.json` 配套使用。
本地以 Rust 1.97.1 和 rust-lld 交叉编译上游 v0.5.7（d465b75f），
目标为 `aarch64-unknown-linux-musl`。静态 ELF64，3,659,200 字节。
上游核心版本为 0.5.4，收据对应插件 0.5.7。见[构建和验证记录](../交接-dsh.md)。

This static AArch64 worker was built locally for plugin 0.5.7.
The upstream Rust crate still reports 0.5.4. Keep the binary and receipt together.
Verify the digest and run `bash scripts/install.sh --profile web` from the checkout
on Linux ARM64 with dsh-ops 0.5.7 installed. Restart DSH after installation.

```text
e4beae0e3111f18e4455612005ff680a382106e95f8c4db22730c2c760e166ae  prebuilt/linux-arm64/dsh-ops-worker
```
