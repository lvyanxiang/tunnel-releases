## 安装客户端

Local2HTTPS 当前正式支持 macOS。v0.2.0 同时提供 Windows 和 Linux 预览包，可从 [GitHub Releases](https://github.com/lvyanxiang/tunnel-releases/releases) 下载试用。

### macOS

已安装 Homebrew 的用户，运行：

```bash
brew install lvyanxiang/tap/local2https
```

也可以手动下载。根据 Mac 的芯片选择安装包，解压后在 `local2https` 所在目录打开终端：

| Mac 芯片 | v0.2.0 下载 |
| --- | --- |
| Apple 芯片（M 系列） | [darwin_arm64.tar.gz](https://github.com/lvyanxiang/tunnel-releases/releases/download/v0.2.0/local2https_0.2.0_darwin_arm64.tar.gz) |
| Intel 芯片 | [darwin_amd64.tar.gz](https://github.com/lvyanxiang/tunnel-releases/releases/download/v0.2.0/local2https_0.2.0_darwin_amd64.tar.gz) |

手动安装时，运行以下命令，将客户端放入命令搜索路径：

```bash
sudo install -d /usr/local/bin
sudo install -m 755 ./local2https /usr/local/bin/local2https
```

### Windows

下载 [Windows x64 压缩包](https://github.com/lvyanxiang/tunnel-releases/releases/download/v0.2.0/local2https_0.2.0_windows_amd64.zip) 并解压。在 `local2https.exe` 所在文件夹的地址栏输入 `powershell`，按回车打开终端。后续命令均可在此窗口运行。

### Linux

在终端运行 `uname -m` 查看架构，下载对应的压缩包：

| `uname -m` 输出 | v0.2.0 下载 |
| --- | --- |
| `x86_64` | [linux_amd64.tar.gz](https://github.com/lvyanxiang/tunnel-releases/releases/download/v0.2.0/local2https_0.2.0_linux_amd64.tar.gz) |
| `aarch64` 或 `arm64` | [linux_arm64.tar.gz](https://github.com/lvyanxiang/tunnel-releases/releases/download/v0.2.0/local2https_0.2.0_linux_arm64.tar.gz) |

解压后，在 `local2https` 所在目录运行：

```bash
sudo install -m 755 ./local2https /usr/local/bin/local2https
```

## 登录并创建第一个隧道

1. 登录 [Local2HTTPS 官网](https://local2https.lvyanxiang.com)，进入控制台，创建设备令牌。
2. 在终端运行下表中的登录命令，按提示输入设备令牌。
3. 启动你自己的本地服务，再运行创建隧道的命令。以下以 `8080` 为例，请替换成你的服务实际监听的端口。

| 操作 | macOS / Linux | Windows PowerShell |
| --- | --- | --- |
| 登录客户端 | `local2https login` | `.\local2https.exe login` |
| 为本地 8080 端口创建隧道 | `local2https 8080` | `.\local2https.exe 8080` |

连接成功后，终端会显示一个公网 HTTPS 地址。保持客户端运行，即可用手机或其他设备打开这个地址。

例如，你的本地回调地址是 `http://localhost:8080/webhooks/payment`，将 `/webhooks/payment` 拼接到终端显示的公网地址后面，就是可以填入支付平台测试环境的回调地址。
