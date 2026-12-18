# 版本与 GitHub Releases

[工程首页](README.md) · [CI](ci.md) · [安装器](installers.md)

## 版本唯一来源

根清单使用 [Cargo workspace 继承](https://doc.rust-lang.org/cargo/reference/workspaces.html)。首版 CLI、内核和平台模块共用版本，提交 Cargo.lock。所有成员都继承禁止发布到 registry 的设置。

```toml
# 根 Cargo.toml 节选
[workspace.package]
version = "0.1.0"
publish = false

[profile.release]
lto = "thin"
strip = true
```

```toml
# apps/cli/Cargo.toml 节选
[package]
name = "hobo-cli"
version.workspace = true
publish.workspace = true

[[bin]]
name = "hobo"
path = "src/main.rs"
```

内部依赖若声明版本，应与共享版本一致。CI 通过 cargo metadata 检查成员实际版本和禁止发布设置。CLI 从编译时包版本生成 `hobo --version`，禁用手写的第二份版本常量。

## 本地发版

使用 [cargo-bumpp](https://github.com/imba97/cargo-bumpp/blob/a8633fb33bb973cfa97d8fdf47e12e10431c003d/README_CN.md)。直接安装发布版，避免将其仓库内指向自身源码的 Cargo alias 复制到 Hobo。

```sh
# 维护者工具，参考版本
cargo install cargo-bumpp --version 0.4.1 --locked
```

```toml
# bumpp.toml
git-check = true
lockfile = true
commit = true
tag = true
sign = true
push = true
commit-message = "chore: release v{version}"
tag-name = "v{version}"
```

1. 确认 main 已同步、工作区干净、上游正确、维护者有推送权限且本机 GPG 可签名。若分支保护要求 PR，先确定允许的版本提交路径，不绕过保护。
2. 在仓库根目录执行 `cargo bumpp`，选择版本，检查工作区清单、依赖和锁文件的变更计划后确认。
3. 工具更新版本与锁文件，创建签名提交和签名附注标签，先推送分支再推送该标签。发布由标签触发，普通提交不发版。
4. 若仅推送失败，核对本地和远端分支、标签的实际状态，补推缺失引用。不要为同一份本地提交重复升版或强推标签。

## Actions 流程

`release.yaml` 监听 `push.tags: ['v*.*.*']`。通配符只做初筛。首版接受规范的 `vMAJOR.MINOR.PATCH` 和带 SemVer 预发行标识的标签，如 `v0.2.0-rc.1`。暂不接受构建元数据、路径或不规范版本。

1. **校验引用**。获取附注标签和 main 历史，解析出提交 SHA，核对提交在 main 历史内、签名标签与提交来自允许的发布身份，且标签去掉 v 后与工作区版本完全相同。受信任指纹由受保护的仓库配置维护，不能直接信任待发布提交中新增的公钥。检查失败时不进入发布任务。
2. **复用 CI**。通过 workflow_call 调用 [ci.yaml](ci.md)，检查并记录同一提交 SHA。
3. **构建与测试**。调用 assets.yaml，矩阵中每项执行 `cargo build --locked --release --bin hobo --target <target>`。按下表归档，在原生系统解压并执行安装测试。只上传工作流内部产物。
4. **汇总**。从已验证的同一提交取出两份安装脚本。检查六个归档和两份脚本的文件名唯一且完整，生成 SHA256SUMS，测试两个脚本确实能读取这份清单。生成[GitHub 构建来源证明](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations)，覆盖归档、安装器和清单。
5. **公开发布**。仅最终任务创建对应已有标签的草稿，不允许自动生成缺失标签。上传九个自管文件，重新下载并核对字节摘要及版本。写入变更说明、兼容性信息和安装入口。确认齐全后公开。预发行版标记为 prerelease，不能成为 Latest；旧版本补发也不能覆盖更新的 Latest。
6. **发布后检查**。验证固定版本链接。新稳定版还应验证 Latest 入口。失败时报告受影响版本和链接，保留原标签，不静默替换已公开文件。

构建和 CI 只读。生成证明的任务单独授予 `id-token: write`、`attestations: write` 和必要读取权限。写 Release 的任务单独授予 `contents: write`，不执行产品代码。签名私钥仅由维护者本机使用。无需个人 GitHub 写令牌或 crates.io Token。

## 首版目标与名称

参考 [GitHub 托管运行器列表](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)。Runner 标签为建议值，实际落地前检查提供情况。归档名称固定，版本放在下载 URL 的标签中。更换 runner 时不改变用户侧文件名。

| 平台 | Runner 建议 | Rust target | Release 归档 |
| --- | --- | --- | --- |
| Linux x64 | ubuntu-22.04 | x86_64-unknown-linux-gnu | hobo-linux-x64.tar.gz |
| Linux ARM64 | ubuntu-22.04-arm | aarch64-unknown-linux-gnu | hobo-linux-arm64.tar.gz |
| macOS Intel | macos-15-intel | x86_64-apple-darwin | hobo-macos-x64.tar.gz |
| macOS Apple Silicon | macos-15 | aarch64-apple-darwin | hobo-macos-arm64.tar.gz |
| Windows x64 | windows-2025 | x86_64-pc-windows-msvc | hobo-windows-x64.zip |
| Windows ARM64 | windows-11-arm | aarch64-pc-windows-msvc | hobo-windows-arm64.zip |

每个归档根目录放一个 `hobo` 或 `hobo.exe` 以及 LICENSE。Unix 保留执行位。首版 Linux 面向 glibc，musl 未测试前不声明兼容。runner 的系统版本不直接等于最低兼容版本。

另附 `install.sh`、`install.ps1`、`SHA256SUMS`。清单使用 UTF-8 无 BOM，LF 换行，每行由 64 位小写十六进制摘要、两个空格和纯文件名组成。按文件名排序，覆盖八个下载文件，不含清单自身和 GitHub 自动生成的源码包。

## 重跑与恢复

- 同一标签只有一条发布流程写入。遇到草稿时检查目标 SHA 和文件摘要。只补传缺失文件，摘要冲突时停止，不能用默认覆盖掩盖冲突。
- 已公开版本仅允许验证。发现缺陷发布补丁版，保留旧版固定下载地址供用户主动回退。
- 未发布的构建失败不会改变 Latest。多个版本并行完成时，按 SemVer 比较稳定版本，避免较早版本因任务较慢抢占 Latest。
- 发布记录保留标签、提交 SHA、工具链、六个目标、摘要与证明的核验结果。构建来源证明不等同于 Windows Authenticode 或 macOS 公证，未完成平台签名时如实告知。
