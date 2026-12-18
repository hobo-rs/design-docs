# Hobo 远程开发图集

四张图按使用场景、操作步骤、多机方案和实现原理排列。点击图片可查看 3200 像素宽的 PNG，标题下方提供可编辑的 SVG。

## 01 · AI 工作台的 SSH 远程开发

[SVG 源图](01-ssh-development.svg) · [PNG 高清图](01-ssh-development.png)

![主力机已配置的开发身份与新开发机缺少的能力](01-ssh-development.png)

图标来源为 [LobeHub 的 Codex 图标](https://cdn.jsdelivr.net/npm/@lobehub/icons-static-svg@latest/icons/codex-color.svg) 和 [WorkBuddy 官网](https://www.workbuddy.cn/)。产品名称和标志归各自权利人所有。

## 02 · 使用 Hobo 接入远程开发机

[SVG 源图](02-terminal-walkthrough.svg) · [PNG 高清图](02-terminal-walkthrough.png) · [终端交互预览](../terminal-ui/preview.html)

![左侧终端依次演示初始化、登记、部署、启动代理、检查和授权，右侧逐步解释](02-terminal-walkthrough.png)

示例使用 Bash 和已验证的 SSH 别名 `fedora`。终端内容为精简模拟，使用占位账号。假设本机代理监听 7897，远端 17897 空闲。若远端已有可用隧道，跳过启动步骤。示例中的 `GPG_EXTRA` 指向主力机的 GPG Agent 额外套接字，仅在可信目标上开启身份转发。

## 03 · Hobo 远程开发方案

[SVG 源图](03-overview.svg) · [PNG 高清图](03-overview.png)

![两台主力机通过加密身份库同步，按需为多台开发机提供配置、授权和网络代理](03-overview.png)

## 04 · Hobo 技术架构与实现原理

[SVG 源图](04-architecture.svg) · [PNG 高清图](04-architecture.png) · [架构设计](../remote-development/architecture.md)

![从主力机到 Linux 开发机，展示临时执行程序、Agent 转发和独立代理隧道的工作方式](04-architecture.png)
