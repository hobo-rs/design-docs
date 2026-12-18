# Hobo 设计文档

Hobo 帮助开发者在可信主力机之间同步一套开发身份，并向多台开发机部署、同步或还原配置。个人私钥在主力机之间加密同步，开发机按需使用授权。

项目名取自 Hobo，延续游牧者带着家当四处落脚的意象。产品名写作 Hobo，命令名为 `hobo`。

## 设计主题

- [Hobo 远程开发图集](diagrams/README.md) · SSH 开发场景、终端演示、多机方案与技术架构
- [工程与发布](engineering/README.md) · [CI](engineering/ci.md)、[GitHub Releases](engineering/release.md) 和 [Shell / PowerShell 安装](engineering/installers.md)
- [主力机同步与身份库](remote-development/identity-sync.md) · 配置采集、GitHub 同步、age 加密和本机解锁偏好
- [终端 UI 开发标准](terminal-ui/README.md) · 配色、交互、加载与折叠、兼容性和[离线预览](terminal-ui/preview.html)
- [远程开发与身份管理](remote-development/README.md) · 首版目标、用户流程、架构、安全边界和验收场景

每个主题有独立目录，以 README.md 为入口。本文档仓库独立于产品代码仓库和用户的私有配置仓库。示例只使用占位身份和测试地址。
