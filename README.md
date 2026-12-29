# Senmora HAPI 成员客户端下载

[复制给 Agent](#复制给-agent) · [主要更新](#主要更新) · [下载最新版](https://github.com/codemote-host/hapi-client/releases/latest) · [历史版本](https://github.com/codemote-host/hapi-client/releases)

适用于 Windows x64、Apple Silicon Mac 和 Linux x86-64。下载公开成员版无需加入 GitHub 组织或登录 GitHub。使用 HAPI 服务仍需向管理员单独领取服务地址和个人 Key。

## 复制给 Agent

在**要连接的电脑**上打开 Codex 或其他能操作终端的 Agent。点击代码块右上角的复制按钮，粘贴到 **Agent 对话框**并发送。无需修改内容或提前下载。请勿直接粘贴到终端。

```text
请在这台电脑上安装或更新 Senmora HAPI 成员版，让我能用手机继续本机的 Codex 会话。
请实际执行并验证。如果你无法操作这台电脑，请先告诉我。

1. 检查系统、CPU 架构、Codex 和已有安装。成员版请从下方地址获取。
https://github.com/codemote-host/hapi-client/releases/latest
操作前先读该版本的发布说明，简述主要变化，告诉我哪些改进需要升级电脑端。
手动下载时，只取适合本机的成员 ZIP 和同版 SHA256SUMS。
先核对 SHA-256，再按包内 README.txt 操作。校验失败就停止，跳过源码包和完整版。

2. 已安装成员版时，用原启动器检查版本和 runner status。已是最新版就复用。
1.4.20 起执行 update --check，有新版且空闲时再执行 update。
1.4.15 至 1.4.19 用 update --from-package 加已核验的原始 ZIP 绝对路径迁移。
更早版本按包内说明迁移。保留账号、项目权限和运行状态。
遇到完整版、在跑的任务、排队消息或待审批时停止升级，不要强停进程。

3. 首次安装时，先问我管理员提供的 HTTPS 服务地址。完整解压后按包内说明安装成员版，不安装 Hub。
请自行找到已核验的 ZIP，把原包的绝对路径传给 --archive。需要登录时，给我完整的 auth login 命令，
等我在本机终端输入个人 Key 和验证码。请勿在聊天里索取或展示任何凭据。

- Windows 首次安装和启动都不需要我提供项目目录。登录后默认同步 Codex 正式项目和
  来源已核实的无项目会话。用 projects status 核对，已启用时直接执行 runner start。
  只有我明确要求额外开放文件夹时，才询问该路径并添加 --workspace-root。
- macOS 和 Linux 先让我确认要开放的项目目录。Mac 安装时也指定该目录并检查访问权限。
  确认同步设置后，用 runner start --workspace-root 加我授权的目录绝对路径启动。

首次接入时，若 projects status 显示尚未启用同步，说明范围并让我在本机确认 projects enable，
再检查同步状态。保留已有的只读或关闭设置。

4. 最后核对版本、auth status、projects status 和 runner status。
告诉我手机访问地址、如何确认电脑在线和项目可见，以及还需我完成的步骤。
不要替我发送测试消息或调用模型。
```

## 主要更新

### [1.4.24](https://github.com/codemote-host/hapi-client/releases/tag/client-v1.4.24) · 2026-12-29

**修复 ChatGPT 自动更新后，手机无法引导 Mac 当前任务的问题。**

- Runner 会自动识别 ChatGPT 的队列功能。只要相关功能保持兼容，就不用每次更新 ChatGPT 都跟着升级 Runner。
- 想让 Mac 先检查日志，可以在手机上长按发送，滑到「引导」松开。已经排队的文字，点消息旁的右弯箭头即可。
- 后台唤醒不可用时，文字引导仍可使用 Mac 原会话里已显示的按钮。收到原回合的回执后，手机显示「已介入」。找不到对应按钮时会保留排队消息并提示原因，无需重复发送。

**谁需要升级**　已使用 1.4.23 网页和 Hub 的成员，只需将 Mac Runner 升到 1.4.24。手机网页无需更新，Windows 和 Linux 无需为这项修复升级。

**使用条件**　Mac 独立运行 ChatGPT 时，请保持原会话可见。文字引导默认关闭。请按安装包 README.txt 的说明单独开启，并为受信任的 Runner 授予辅助功能权限。卡片实时答题有独立开关，仍需要后台唤醒。普通发送不受影响。

### [1.4.23](https://github.com/codemote-host/hapi-client/releases/tag/client-v1.4.23) · 2026-12-29

**Mac 正在执行 Codex 任务时，也能从手机补充要求。**

- 普通发送不再弹出排队确认框。Mac 忙时，消息排队等待。执行权限沿用 Mac 的设置。手机接手时会核对上次选择的权限，权限变化时保留原文，方便重新选择。
- 想让当前任务先检查日志，可以长按发送，滑到「引导」松开。已经发出的文字可展开「排队中」，点消息旁的右弯箭头。当前任务收到后会显示「已介入」。
- 引导失败时，输入框上方会显示原因。展开队列后，原因跟随对应消息。关闭提示不会取消或重发消息。

**如何启用**　管理员更新 Hub 和网页后，手机重新加载即可看到新版操作和提示。使用完整的 Mac 协作功能还需将 Mac Runner 升至 1.4.23。普通发送无需辅助功能权限。独立启动的 ChatGPT for Mac 26.1218.51550（48034）支持文字引导。该功能默认关闭。使用时需按安装包 README.txt 单独启用，授予 Mac Runner 辅助功能权限，并保持原会话可见。Windows 和 Linux 无需为这项功能升级。

**弱网提示**　断网恢复后再次选择引导，如果只显示排队，可在原消息上点右弯箭头。若只看到网络错误，刷新后再查看该条消息的状态。

### [1.4.22](https://github.com/codemote-host/hapi-client/releases/tag/client-v1.4.22) · 2026-12-28

**手机和网页重新加载后**

- 在手机上发出指令后遇到断网，或从 Wi-Fi 切换到移动网络，页面会先确认消息有没有送达。已收到的消息会恢复显示，只有确认未收到时才提示重试，减少同一条指令重复执行的情况。
- 历史会话多时，手机先加载最近的会话，继续展开时再分批读取。置顶和待处理的会话仍会显示，搜索时也能找到较早的记录。

**电脑端无需为这两项改进升级。** 正在使用 1.4.21 的电脑可以继续运行。手机网页刷新即可，主屏幕应用出现更新提示时，先保存输入再点「重新加载」。在「设置 → 关于」可核对 Inkite 1.4.22。

### [1.4.21](https://github.com/codemote-host/hapi-client/releases/tag/client-v1.4.21) · 2026-12-28

**电脑端升级到 1.4.21 后**

- Codex 正在执行任务或还有消息排队时，会提醒你稍后再手动压缩对话，避免打断当前任务。
- 连接繁忙时，任务开始和结束的状态也会发送到手机，减少任务已结束却仍显示运行中的情况。
- 在手机上点「拒绝」时，即使底层工具缺少对应选项，也会取消这次请求。

**手机和网页重新加载后**

- 撤回排队消息时，如果电脑已开始执行，页面会保留消息并显示实际状态。
- 恢复 Codex 会话时，明确选择「默认权限」会覆盖上次的高权限设置。
- DeepSeek Harness 的命令菜单隐藏误显示的 Claude 内置命令，保留自定义命令。
- 缩放分享图片或图表后，视图会保持在你选定的位置。
- 「设置 → 关于」显示 Inkite 1.4.21，并注明选用 HAPI v0.37.5 的部分修复。

### [1.4.20](https://github.com/codemote-host/hapi-client/releases/tag/client-v1.4.20) · 2026-12-28

- Windows、Apple Silicon Mac 和 Linux 成员版开放下载，后续在线更新无需登录 GitHub。
- 改进 Codex 旧会话兼容性，减少因消息中新增空字段而被误判为只读的情况。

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
