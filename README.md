# Senmora HAPI 成员客户端下载

[查看正式发布和下载文件](https://github.com/codemote-host/hapi-client/releases)

适用于 Windows x64、Apple Silicon Mac 和 Linux x86-64。下载公开成员版无需加入 GitHub 组织或登录 GitHub。使用 HAPI 服务仍需向管理员单独领取服务地址和个人 Key。

如果发布页还没有 `client-v` 开头的正式版本，说明首个公开安装包尚未发布。已有客户端可以继续使用。

## 选择安装包

打开最新的正式版本，展开 **Assets**，下载与电脑匹配的 ZIP 和同一版本的 `SHA256SUMS`。

| 电脑 | 文件 |
| --- | --- |
| Windows x64 | `HAPI-Windows-x64.zip` |
| macOS · Apple Silicon | `HAPI-Mac-Apple-Silicon.zip` |
| Linux x86-64 | `HAPI-Linux-x86_64.zip` |

需要查看对应客户端源码和构建说明时，请选择 `HAPI-Client-Source.zip`。GitHub 自动生成的 **Source code** 压缩包只包含这个下载说明仓的内容。

## 校验与安装

在下载目录打开终端，按系统选择一条命令。

**Windows PowerShell**

```powershell
Get-FileHash .\HAPI-Windows-x64.zip -Algorithm SHA256
```

**macOS**

```sh
shasum -a 256 HAPI-Mac-Apple-Silicon.zip
```

**Linux**

```sh
sha256sum HAPI-Linux-x86_64.zip
```

将输出与 `SHA256SUMS` 中同名文件的摘要逐位比对。若不一致，请停止安装并重新下载。

首次安装请完整解压，按包内 `README.txt` 操作，保留原始 ZIP。已有客户端首次切换到公开渠道时，按新版包内的迁移说明操作，保留原有登录和项目配置。

## 后续更新

已安装公开成员版后，在终端执行以下命令检查版本。

```sh
hapi-senmora update --check
```

有新版本且工作已结束时，运行 `hapi-senmora update`。如果提示设备忙，请等任务结束再试。

请只在自己的设备上输入个人 Key 和验证码。不要公开上传登录信息、绑定二维码、恢复码或本机配置。
