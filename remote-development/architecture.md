# 架构与仓库划分

[返回主题](README.md)

## 三类仓库

| 仓库 | 内容 | 管理方式 |
| --- | --- | --- |
| design-docs | 需求、决策、协议、验收用例 | 独立 Git 仓库 |
| 产品代码 | Rust 内核、CLI 和可选桌面端 | 一个 Cargo workspace，统一依赖和测试 |
| 用户配置 | Git 身份、公钥、主机规则、代理端口等 | 用户自己的 GitHub 私有仓库，支持本地副本 |

建议布局如下。只有 design-docs 在本次创建。代码仓库名暂用 app，目录名待定。

```text
C:/Projects/hobo/
├── design-docs/
│   └── remote-development/
└── app/
    ├── Cargo.toml
    ├── crates/
    │   ├── hobo-core/
    │   └── hobo-platform/
    └── apps/
        ├── cli/
        └── desktop/   # 可选
```

## 模块分工

- **hobo-core** 定义配置模型、机器状态、变更计划、授权策略和验证结果。输入相同的目标配置与机器快照，应生成相同的计划。可独立做单元测试。
- **hobo-platform** 负责文件、进程、Git、SSH、GnuPG、GitHub API、系统凭据存储和自启动适配。初期可以保留为内核内部模块，第二个平台出现后再独立拆包。
- **CLI** 解析参数、交互确认、展示差异和返回退出码。首版以单个 hobo 二进制提供前台命令和 daemon 子命令。
- **桌面端** 只有在需要托盘、设备视图和授权提醒时再引入。复用同一内核，通过限制为当前用户访问的本地接口查询和控制守护进程。桌面端关闭不影响隧道。

## 运行模型

```mermaid
flowchart LR
  Repo[私有配置仓库] -->|读取配置| CLI[控制端 CLI]
  CLI -->|SSH 检测、应用、验证| Dev[Linux 开发账号]
  CLI -->|注册机器| D[本机守护进程]
  D -->|独立 SSH 反向转发| Dev
  Dev -->|经隧道访问代理| Proxy[本机 Clash]
  Dev -. 授权期间请求认证或签名 .-> Agent[本机 SSH 与 GPG Agent]
```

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
      "proxy": { "localPort": 7897, "remotePort": 17897 }
    }
  }
}
```

建议优先级从低到高为内置默认值、Profile、机器覆盖、显式命令参数。权限上限由控制端本地策略决定，仓库不能自行开启密钥转发或放宽授权。配置文件和引用的公钥应取自同一提交，预览和应用绑定同一快照。运行状态、令牌、Agent 套接字路径和进程号留在本地。
