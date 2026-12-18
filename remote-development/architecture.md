# 架构与仓库划分

[返回主题](README.md)

## 仓库分工

| 仓库 | 内容 | 管理方式 |
| --- | --- | --- |
| design-docs | 需求、决策、协议、验收用例 | 独立 Git 仓库 |
| 产品代码 | Rust 内核、CLI 和可选桌面端 | 一个 Cargo workspace，统一依赖和测试 |
| [hobo-rs/skills](https://github.com/hobo-rs/skills) | 面向 Codex 等 AI 助手的 Hobo 官方技能 | 独立发布，待核心功能稳定后编写和验证 |
| 用户配置 | 配置、开发机清单、公钥、age 加密身份库 | 用户自己的 GitHub 私有仓库，支持本地副本 |

产品代码和设计文档分别使用 hobo-rs/hobo 与 hobo-rs/design-docs。以下为建议布局。

```text
C:/Projects/hobo/
├── design-docs/
│   ├── engineering/
│   ├── remote-development/
│   └── terminal-ui/
├── skills/                  # 官方技能仓库
└── hobo/
    ├── Cargo.toml
    ├── crates/
    │   ├── hobo-core/
    │   └── hobo-platform/
    └── apps/
        ├── cli/
        └── desktop/   # 可选
```

产品版本由 cargo-bumpp 统一管理。首版通过 GitHub Releases 分发二进制和安装脚本，详见[工程与发布](../engineering/README.md)。

## 官方技能发布计划

待 Hobo 核心功能和 CLI 参数稳定后，在 `hobo-rs/skills` 编写 `SKILL.md`，以已发布版本的实际行为为准。覆盖主力机初始化、身份同步、开发机部署、诊断和恢复。明确哪些操作只读、哪些需要用户授权，以及如何避免将主密码、令牌或私钥写入对话和日志。

技能发布后，用户可通过以下命令全局安装。技能提供 Hobo 使用指导，Hobo 二进制需要单独安装。

```sh
pnpx skills add hobo-rs/skills -g
```

发布前在干净环境验证技能发现、安装和典型任务，注明适用的 Hobo 版本。

## 模块分工

- **hobo-core** 定义配置模型、机器状态、变更计划、授权策略和验证结果。输入相同的目标配置与机器快照，应生成相同的计划。可独立做单元测试。
- **hobo-platform** 负责文件、进程、Git、SSH、GnuPG、GitHub API、系统凭据存储和自启动适配。初期可以保留为内核内部模块，第二个平台出现后再独立拆包。
- **CLI** 解析参数、交互确认、展示差异和返回退出码。首版以单个 hobo 二进制提供前台命令和 daemon 子命令。
- **桌面端** 只有在需要托盘、设备视图和授权提醒时再引入。复用同一内核，通过限制为当前用户访问的本地接口查询和控制守护进程。桌面端关闭不影响隧道。

## 运行模型

```mermaid
flowchart LR
  Repo[GitHub 私有配置仓库] <-->|配置与加密身份库| CLI[主力机 A]
  Repo <-->|配置与加密身份库| B[主力机 B]
  B -->|按需部署配置和公钥| Dev
  CLI -->|SSH 检测、应用、验证| Dev[Linux 开发账号]
  CLI -->|注册机器| D[本机守护进程]
  D -->|独立 SSH 反向转发| Dev
  Dev -->|经隧道访问代理| Proxy[本机 Clash]
  Dev -. 授权期间请求认证或签名 .-> Agent[本机 SSH 与 GPG Agent]
```

**主力机同步**通过 GitHub 交换加密身份库和共享配置，具体见[主力机同步与身份库](identity-sync.md)。共享设备清单不自动启动全部隧道。每个目标端口只允许一个控制端占用，遇到冲突提示当前状态，不主动抢占。

**初始化**通过已有登录通道执行。首版优先在控制端生成计划，通过固定操作调用目标工具，不要求每台 Linux 机器安装常驻服务。将来需要远端辅助程序时，按目标架构选择并校验二进制。

**常驻代理**由控制端管理，每台机器独立维护运行状态和重试间隔。控制端登录后可自启动。退出 CLI 不会关闭已注册的隧道。

**身份授权**按开发会话或显式授权管理。多个会话共享同一授权时，需要跟踪使用者，最后一个会话关闭或授权到期后释放。守护进程重启不自动恢复已到期的授权。

## 配置示意

以下为讨论用结构。个人身份和机器策略分开，同一身份可复用到不同机器。

```json
{
  "schema": 1,
  "profiles": {
    "personal": {
      "git": {
        "name": "Example",
        "email": "dev@example.com",
        "signCommit": true,
        "signTag": true
      },
      "ssh": {
        "loginPublicKey": "keys/login.pub",
        "gitAuth": "forward"
      },
      "gpg": {
        "publicKey": "keys/signing.asc",
        "fingerprint": "<完整公钥指纹>",
        "mode": "forward"
      }
    }
  },
  "machines": {
    "dev": {
      "sshHost": "dev",
      "profile": "personal",
      "proxy": { "localEndpoint": "auto", "remotePort": 17897 }
    }
  }
}
```

本机代理探测参考系统代理设置、HTTP_PROXY、HTTPS_PROXY、ALL_PROXY 和已知代理工具的本地配置。支持 HTTP、HTTPS 和 SOCKS5，Clash 只是其中一个来源。候选结果须验证协议和可用性，多候选时让用户选择，保留手动指定入口。同步策略与远端端口，本地地址和认证信息由各主力机单独处理。

建议优先级从低到高为内置默认值、Profile、机器覆盖、显式命令参数。权限上限由控制端本地策略决定，仓库不能自行开启密钥转发或放宽授权。配置文件和引用的公钥应取自同一提交，预览和应用绑定同一快照。运行状态、令牌、Agent 套接字路径和进程号留在本地。
