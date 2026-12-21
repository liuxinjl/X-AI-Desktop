<img src="assets/cover.png" width="210" align="right" alt="X-AI P10 v0.9 concept art">

# X-AI Desktop

[English](README.en.md) · [安装与配网](SETUP.txt) · [隐私说明](PRIVACY.md) · [版本记录](CHANGELOG.md)

让 FoloToy AI Passport P10 成为随身的 Codex 语音助手。按住确认键问“我本周还有多少额度？”，松开后听回答。离开桌面，也能查看任务进度，收到完成、中断和失败提醒。

**[下载 v1.2.1 Beta · Apple 芯片 Mac · 1.66 GB](https://github.com/liuxinjl/X-AI-Desktop/releases/download/v1.2.1/X-AI-Desktop-1.2.1-arm64.dmg)**

这是独立社区项目，作者 Liu Xin。此仓库提供安装包、使用说明和问题反馈。应用内部版本为 1.2.1。本次为本地签名测试版，未经 Apple 公证。macOS 可能阻止启动，如遇拦截请等待正式签名版。

## 三步开始

1. 准备 Apple 芯片 Mac、已登录且支持语音输入的 Codex，以及已安装 X-AI v0.9 的 P10。目标系统为 macOS 15 及以上，请预留 5 GB 空间。
2. 退出旧版和独立桥接脚本。打开 DMG，把 X-AI Desktop 拖到“应用程序”并启动。内置 Qwen3-TTS 和九种音色，首次运行需等待模型预热。
3. 用 USB 数据线连接 P10。在“设备中心”选择 USB 和串口，点击“连接”。按住确认键说话，松开发送。短按上键翻页，下键换音色。

蓝牙用户可在“网络管理”连接已记住的设备。**新 Mac 使用 WiFi 时，需要先导出并刷入绑定本机证书的专属固件**，详见[安装与配网](SETUP.txt)。USB 和蓝牙可直接使用通用 v0.9 固件。请勿同时运行多个桥接进程。

## 核验下载

将 DMG 和 SHA256SUMS 放在同一目录，打开终端进入该目录，执行以下命令。

```sh
shasum -a 256 -c SHA256SUMS
```

只有输出 OK 才表示与本次发布的文件一致。文件校验无法替代开发者签名和公证。

[报告问题](https://github.com/liuxinjl/X-AI-Desktop/issues)时请说明系统版本、连接方式和复现步骤，隐去账号、会话标题、网络信息及配对码。请勿上传私钥、凭据或完整日志。

长按上键进入电源管理，设置自动息屏和任务唤醒。[更新日志](CHANGELOG.md)
