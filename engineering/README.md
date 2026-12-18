# Hobo 工程与发布

[设计文档首页](../README.md) · [持续集成](ci.md) · [版本与 GitHub Releases](release.md) · [安装脚本](installers.md)

2026-12-18 · 首版设计约定 · 以下工作流和脚本规划在 [hobo-rs/hobo](https://github.com/hobo-rs/hobo) 中实现。本文档仓库不执行产品发布，安装示例在首个正式版本发布后生效。

## 首版交付

维护者在本地使用 `cargo bumpp` 统一更新版本、提交、打签名标签并推送。GitHub Actions 校验标签对应的提交，编译六个平台的二进制，测试两个安装脚本，最后一次性公开完整的 GitHub Release。用户安装 Hobo 不需要 Rust 或 Node.js。

```mermaid
flowchart LR
  P[PR 或 main 更新] --> C[复用 CI]
  B[cargo bumpp] --> T[推送签名标签]
  T --> V[核对签名与版本]
  V --> C
  C -->|仅发布流程| M[六平台编译与打包]
  M --> S[校验清单和安装测试]
  S --> A[构建来源证明]
  A --> R[核对草稿并发布]
```

首版不发 crates.io，不需要注册包名、分发 Cargo Registry 令牌或运行 Harbor 的 registry 发布命令。命令名固定为 `hobo`。暂不接入 Homebrew、Scoop、WinGet、cargo-dist 和内置自更新。用户可以重跑安装脚本升级。

## 产品仓库布局提案

```text
hobo/
├── .github/workflows/
│   ├── ci.yaml             # PR、主分支及标签共用检查
│   ├── assets.yaml         # 可复用构建、归档和安装测试
│   └── release.yaml        # 标签校验、证明和发布
├── scripts/
│   ├── package-release.sh
│   ├── package-release.ps1
│   ├── install.sh
│   └── install.ps1
├── tests/install/          # 两个安装器共用场景与测试夹具
├── Cargo.toml
├── Cargo.lock
└── bumpp.toml
```

## 参考项目与取舍

| 来源 | Hobo 采用的做法 |
| --- | --- |
| [cargo-bumpp 0.4.1](https://github.com/imba97/cargo-bumpp/tree/a8633fb33bb973cfa97d8fdf47e12e10431c003d) | 一个版本源、变更计划和确认、签名提交与标签。复用 CI 工作流，保留独立最低 Rust 版本检查 |
| [Harbor 0.1.4 构建流程](https://github.com/imba97/harbor/blob/c4d2662847f2a28faf86d9d223047d85fceac4ab/.github/workflows/assets.yaml) | 按目标架构归档、分平台打包脚本和 SHA256SUMS。Hobo 由最后一个任务统一发布，避免用户下载到尚未齐全的版本 |
| [Harbor 命令运行器](https://github.com/imba97/harbor/blob/c4d2662847f2a28faf86d9d223047d85fceac4ab/src/runner.rs) | 将 Git、SSH、GPG 等外部进程封装为可替换接口，失败与重试可以离线测试 |

## 上线前需要确定

首个版本号、最低 Rust 版本、受信任的发版签名指纹、目标系统最低兼容版本由首次发布前的测试和维护者确认。本文用 `v0.1.0` 演示命名，不预先创建标签。
