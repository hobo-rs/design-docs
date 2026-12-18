# 持续集成

[工程首页](README.md) · [发布流程](release.md) · [安装验收](installers.md#验收矩阵)

## 触发与权限

`ci.yaml` 监听面向 main 的 pull_request、main 分支 push 和 workflow_call。PR 与主分支运行检查。标签由 `release.yaml` 触发，调用相同的 CI 并检查标签指向的提交。PR 不得通过构建过程取得发布权限。

- 默认 `contents: read`。不把令牌、真实身份库、个人 SSH/GPG 私钥或解锁凭据传入测试。外部 Action 固定到审核过的完整提交 SHA，注释保留上游版本。
- 同一 PR 有新提交时可取消旧检查。发布任务按标签互斥，不取消正在写入的 Release。跨版本发布时单独校验 Latest 的版本顺序。
- 使用已提交的 Cargo.lock，缓存键区分 OS、架构、Rust 工具链和锁文件。缓存丢失时仍能构建。日志记录 rustc、cargo、目标三元组和提交 SHA。

## 检查任务

| 任务 | 运行范围 | 通过条件 |
| --- | --- | --- |
| 格式与静态检查 | stable，Linux 格式检查，三系统 Clippy | 格式一致，所有参与构建的目标无警告 |
| 测试 | stable，Linux、Windows、macOS | 单元、集成与文档测试通过，覆盖平台特有分支 |
| API 文档 | stable，Linux | rustdoc 警告视为错误 |
| MSRV | 从根清单读取 rust-version | 在独立任务使用声明的最低工具链编译工作区与测试目标 |
| 安装脚本 | Ubuntu、macOS、Windows | Shell 语法、PowerShell 解析和离线安装场景通过 |
| 发布归档 | 发布时六个原生目标 | 从最终打包文件安装，命令可运行，版本与标签相同 |

工作区检查基线如下。MSRV 任务切换到声明的工具链后单独执行最后一条。平台互斥的可选特性使用专门矩阵，避免把无法共存的特性一并启用。

```sh
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked
cargo build --workspace --all-targets --locked
```

## Hobo 特有的测试

1. **静态配置**。以临时 HOME、独立 Git 配置和临时 GNUPGHOME 运行。重复部署两次，检查第二次无重复条目。模拟部署后手工修改，验证 clean 和 restore 的不同结果。
2. **密钥和进程**。只使用测试密钥。用可替换命令运行器模拟签名取消、凭据管理器不可用、SSH 端口占用和网络重连。至少在 Linux 用真实临时 Git 仓库验证 commit 和 tag 的签名。
3. **输出与脱敏**。按[终端验收标准](../terminal-ui/rendering.md)验证无 TTY、窄屏、JSON 退出码和控制字符清洗。用合成的敏感标记检查 stdout、stderr 与日志。
4. **脚本一致性**。两套脚本共用版本、架构、归档名和校验失败夹具。PR 测试不请求线上 Latest、不写真实用户 PATH、不访问开发机。
5. **发布前回归**。在六个目标上运行候选安装器和候选归档，禁止从上个 Release 下载脚本代测。一次构建的文件贯穿测试、生成证明和发布，不在上传前重新编译。

## 失败处理

矩阵设置 `fail-fast: false` 便于一次收集所有失败。任一必需任务失败时停止发布，保留经过脱敏的诊断和失败目标列表。重跑时保持提交、工具链和锁文件一致。修复产品代码后使用新版本，不能让旧标签指向新内容。
