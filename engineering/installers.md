# install.sh 与 install.ps1

[工程首页](README.md) · [发布资产与校验清单](release.md#首版目标与名称)

## 用户入口

以下为首版发布后的预期命令，当前仅用于设计讨论。两个安装器随每个 Release 分发，采用 [GitHub 最新正式版链接](https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases)。不依赖 main 分支脚本、额外域名、Node.js、Rust 或包管理器。

### Linux 与 macOS

```sh
curl -fsSL --proto '=https' --proto-redir '=https' https://github.com/hobo-rs/hobo/releases/latest/download/install.sh | sh
```

### Windows PowerShell

```powershell
irm https://github.com/hobo-rs/hobo/releases/latest/download/install.ps1 | iex
```

以上快捷方式会直接执行下载内容，仅适用于信任该发布入口的用户。脚本将全部定义放在入口函数中，完整接收脚本后才调用。不得修改系统执行策略或要求用户关闭安全软件。执行策略不允许时提供手动下载与校验方式。

### 固定版本与先检查再运行

建议把脚本下载到空目录，阅读代码并验证来源后再运行。下例使用示意版本，需替换成真实已发布标签。脚本与二进制使用同一标签。

```sh
url=https://github.com/hobo-rs/hobo/releases/download/v0.1.0
curl -fLsS --proto '=https' --proto-redir '=https' "$url/install.sh" -o install.sh
gh attestation verify install.sh --repo hobo-rs/hobo
# 核对验证结果与脚本内容后执行
sh ./install.sh --version v0.1.0 --dir "$HOME/.local/bin"
```

```powershell
$url = 'https://github.com/hobo-rs/hobo/releases/download/v0.1.0'
Invoke-WebRequest "$url/install.ps1" -OutFile .\install.ps1
gh attestation verify .\install.ps1 --repo hobo-rs/hobo
# 核对验证结果与脚本内容后执行
.\install.ps1 -Version v0.1.0 -Dir "$env:LOCALAPPDATA\Hobo\bin"
```

增强验证依赖 [GitHub CLI](https://cli.github.com/manual/gh_attestation_verify)。应核对预期发布工作流和标签，不能仅凭文件同名判断可信。无脚本安装时，从同一版本下载归档和 SHA256SUMS，校验来源与摘要后，将可执行文件放到用户 PATH 内的目录。

## 参数与默认值

| 行为 | install.sh | install.ps1 | 默认 |
| --- | --- | --- | --- |
| 固定版本 | --version vX.Y.Z | -Version vX.Y.Z | 当前安装脚本绑定的发布标签 |
| 自定义安装目录 | --dir PATH | -Dir PATH | Linux 和 macOS 用 ~/.local/bin，Windows 用 %LOCALAPPDATA%\Hobo\bin |
| 仅查看计划 | --dry-run | -DryRun | 只列目标、归档、版本、路径和拟变更，不写磁盘或 PATH |
| 禁止修改 PATH | --no-path | -NoPath | Unix 默认只提示，Windows 可追加用户级 PATH |
| 显式降级 | --allow-downgrade | -AllowDowngrade | 拒绝把较新版本替换为旧版 |
| 强化校验 | --verify | -Verify | 默认校验 SHA-256，启用后还须验证归档的 GitHub 构建来源 |

目标版本取自构建时注入安装器的标签常量，发布前测试确保占位符已替换。通过 Latest 下载的脚本也只读取该固定标签下的归档和清单，避免两次请求之间发生版本切换。显式版本与安装器标签不一致时拒绝执行，打印对应脚本的固定下载链接。预发行版只能通过固定版本入口安装。

## 两端一致的安装步骤

1. **预检**。检查系统、CPU、下载与解压工具、校验能力、目录权限和当前 PATH 中的同名程序。Unix 使用 POSIX sh，支持 curl 或 wget、tar、sha256sum 或 shasum。Windows 覆盖 Windows PowerShell 5.1 和 PowerShell 7，使用系统 HTTP、ZIP 和 Get-FileHash 能力。预检不执行来源未知的同名程序。
2. **选择归档**。按[目标矩阵](release.md#首版目标与名称)确定文件。将 x86_64、AMD64 映射到 x64，将 aarch64、arm64 映射到 arm64。Windows 优先查询原生系统架构，避免模拟进程误判；macOS 识别 Rosetta。未知平台、32 位架构或不支持的 libc 明确退出，不猜测替代包。
3. **下载**。只从固定仓库、合法标签和已知资产名拼接 HTTPS 地址。使用独占临时目录、超时和有限次重试。不关闭证书校验，不要求 GitHub Token。支持已有网络代理，输出中隐藏凭据。
4. **校验**。严格匹配清单中唯一的目标文件名，忽略其他平台，拒绝缺项、重复项、非法摘要及不匹配的内容。先验后解压。强化校验失败或工具缺失时停止，不降低验证等级。同源哈希只能检测内容不一致，无法抵御安装脚本和清单同时被篡改。
5. **解包与验证**。拒绝绝对路径、越界路径、符号链接、硬链接和重复条目。仅提取预期文件。先在暂存目录运行候选程序的 `--version`，核对版本再进入替换阶段。用户选择自定义目录时按原样处理空格和非 ASCII 字符。
6. **安装或升级**。只写用户目录，优先同文件系统临时文件与原子替换。记录用户目录中 Hobo 安装的版本和文件摘要。同版本且摘要相同时无操作。未知来源的同名文件、目标被占用或权限不足时停止，说明处理方式，保留旧版。不得自动终止现有 daemon。
7. **PATH 和收尾**。Unix 未命中 PATH 时给出适合当前 Shell 的临时与持久配置示例，不盲改多个 rc 文件。Windows 只对用户 PATH 做去重追加，提示新终端生效。先用安装文件的绝对路径复验，再检查 PATH 是否指向同一份程序。失败时还原本次替换及 PATH 修改，清理临时文件。安装过程不读取身份库，不启动隧道，不修改 Git、SSH 或 GPG。

## 输出与升级

遵循[终端 UI 标准](../terminal-ui/README.md)。管道运行时不读取交互输入，不输出动态控制字符。日志使用 stderr，成功退出码为 0，失败返回非零并给出修复建议。

```text
✓  Hobo v0.1.0 · Windows ARM64
✓  SHA-256 校验通过
✓  已安装到 %LOCALAPPDATA%\Hobo\bin\hobo.exe
└  打开新终端，执行 hobo --version
```

升级时重新运行稳定版安装命令。回退时使用旧版固定链接和显式降级参数。卸载只移除安装记录能够确认归属的程序和 PATH 项，用户的身份、备份、目标机器配置由用户另行处理。

## 验收矩阵

| 场景 | 预期结果 |
| --- | --- |
| 六个原生平台、无 Rust 环境 | 归档匹配，安装后版本正确，Windows ARM64 不误选 x64 |
| Latest 切换、固定版本、预发布 | 单次安装始终绑定同一个标签，稳定版不拉取预发布包 |
| 同版本重装、升级、降级 | 不重复写 PATH，升级可恢复，未授权降级被拒绝 |
| 下载中断、校验清单缺项、重复项、归档损坏 | 返回非零，未执行损坏文件，旧程序保持可用 |
| 请求来源证明但工具缺失或验证失败 | 明确失败，无静默降级 |
| 路径含空格或中文、目录无权限、Windows 文件锁 | 路径处理正确，失败不留下半成品 |
| 非交互管道、只预览、PATH 冲突 | 不阻塞输入，预览无写入，提示实际命中的程序路径 |
| SSH、GPG、代理及身份库已有配置 | 安装前后内容相同，不创建常驻进程 |
