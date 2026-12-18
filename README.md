# fq-compressor-rust

用 Rust 实现的 FASTQ 压缩工具和块索引 `.fqc` 归档格式。单个 `fqc` 二进制可以压缩、解压、查看归档信息并校验完整性，支持完整归档模式和内存有界的流式模式。

## 和 C++ 版不是同一种格式

本仓库实现的是 `fqc-indexed/v2`；[fq-compressor](https://github.com/holtwood-genomics/fq-compressor) 实现的是 `fqc-sequential/v2`。两者都叫 `fqc`、都用 `.fqc` 后缀，但 magic、字节布局和访问模型不同，**不能互相解码**。

| 仓库 | 格式族 | 访问模型 |
|---|---|---|
| `fq-compressor-rust`（本仓库） | `fqc-indexed/v2` | 块索引归档，支持查看、校验和范围提取 |
| `fq-compressor` | `fqc-sequential/v2` | 顺序流式归档，不支持随机访问 |

`.fqc` 扩展名不能说明格式；读取方必须检查 archive magic。两个实现也都安装名为 `fqc` 的二进制，同时安装时请用 `which fqc` 确认实际调用的是哪一个。

## 特点

- FASTQ 感知的列式压缩，而不是把文件当普通字节流处理
- 块级元数据，便于 `info`、`verify` 和按范围提取 read
- 小批量短读可使用实验性 ABC 路径，中长读使用基于 Zstd 的压缩路径
- Rust 1.75+；禁用 `unsafe`

## 快速开始

```bash
cargo build --release

./target/release/fqc compress   -i tests/data/test_se.fastq -o sample.fqc
./target/release/fqc info       -i sample.fqc
./target/release/fqc verify     -i sample.fqc
./target/release/fqc decompress -i sample.fqc -o sample.fastq
```

双端输入、`--streaming` / `--pipeline`、区间解压和内存限制见：

- [快速开始教程](docs/tutorials/quick-start.md)
- [CLI 参考](docs/reference/cli.md)
- [ARM64 安装说明](docs/how-to/installation.md#arm64--aarch64-linux-服务器)

## 文档

技术文档在 [docs/](docs/README.md)，按用途分为：

- [教程](docs/tutorials/)：第一次跑通
- [操作指南](docs/how-to/)：完成具体任务
- [参考](docs/reference/)：CLI、格式规范和基准报告
- [解释](docs/explanation/)：架构、算法、理论和竞品对比

## 开发

```bash
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --lib --tests
cargo doc --no-deps
```

贡献流程见 [CONTRIBUTING.md](CONTRIBUTING.md)，变更历史见 [CHANGELOG.md](CHANGELOG.md)。领域术语先查 [CONTEXT.md](CONTEXT.md)。

## 许可证

[GPL-3.0-or-later](LICENSE)。

## 相关项目

- [fq-compressor](https://github.com/holtwood-genomics/fq-compressor)：同题 C++23 实现；格式不同，互不兼容
- [minibwa-rust](https://github.com/holtwood-genomics/minibwa-rust)：Rust 短读比对器
