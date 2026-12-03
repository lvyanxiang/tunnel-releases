# Local2HTTPS · 把本地服务映射成公网 HTTPS 地址

Local2HTTPS 是一个面向开发者的内网穿透工具。它为本地端口提供一个公网 HTTPS 地址，让你在开发时就能分享网页预览、用真机联调接口，或接收第三方 Webhook（事件回调）。

[项目官网](https://local2https.lvyanxiang.com) · [下载最新版](https://github.com/lvyanxiang/tunnel-releases/releases/latest) · [查看更新记录](https://github.com/lvyanxiang/tunnel-releases/releases)

## 使用场景

- **分享网页预览**：把本机运行的 Vite 或 Next.js 页面发给同事，对方用浏览器打开链接就能预览。
- **调试支付回调**：把公网 HTTPS 地址加上本地服务的回调路径，填入 Stripe 测试环境，就能在本机查看事件并调试处理逻辑。
- **手机真机联调**：让手机 App 通过 HTTPS 访问电脑上运行的后端接口，手机和电脑可以使用不同网络。

## 安装与登录

使用 Homebrew 安装客户端：

```bash
brew install lvyanxiang/tap/local2https
```

也可以从[最新版下载页](https://github.com/lvyanxiang/tunnel-releases/releases/latest)选择适合自己系统和处理器的安装包。

登录[项目官网](https://local2https.lvyanxiang.com)获取设备令牌，然后在终端运行：

```bash
local2https login
```

按提示输入设备令牌，再配置需要映射的本地端口。例如，预览 Vite 项目时选择它实际监听的端口（通常是 `5173`）；调试支付回调时，选择处理回调的后端端口。

## 关于本仓库

本仓库用于分发 Local2HTTPS 客户端，提供各版本的下载文件、校验和与更新说明。Local2HTTPS 原名 YanLink，旧版用户可查看 [v0.2.0 迁移说明](https://github.com/lvyanxiang/tunnel-releases/releases/tag/v0.2.0)。
