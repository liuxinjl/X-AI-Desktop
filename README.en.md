<img src="assets/cover.png" width="210" align="right" alt="X-AI P10 v0.9 concept art">

# X-AI Desktop

[简体中文](README.md) · [Download v1.2.1 Beta for Apple silicon](https://github.com/liuxinjl/X-AI-Desktop/releases/download/v1.2.1/X-AI-Desktop-1.2.1-arm64.dmg) · [Setup](SETUP.txt)

Ask Codex a question from your FoloToy AI Passport P10 and hear the answer in one of nine voices. Check your weekly allowance and follow task progress from the device.

Independent community project by Liu Xin. This repository hosts binaries, guides and issue tracking. The desktop interface and spoken replies are primarily in Chinese.

**Preview build** · 1.66 GB · Apple silicon · targets macOS 15 or later. The app is ad hoc signed and has no Apple notarization. macOS may block it. If that happens, please wait for a signed release.

1. Sign in to a voice-capable Codex installation on your Mac. Use a P10 running X-AI v0.9. Allow 5 GB of free space.
2. Quit older bridges, open the disk image and drag X-AI Desktop to Applications. Launch it and let the bundled Qwen3-TTS model warm up.
3. Connect a USB data cable and select USB and the serial port under 设备中心. Click 连接. Hold OK to speak, then release. Tap Up to change pages or Down to switch voices.

Bluetooth also works with standard X-AI v0.9 firmware. Wi-Fi requires a firmware image personalized for your Mac. Read the [setup notes](SETUP.txt) and back up your device before flashing. Use one bridge at a time.

Download SHA256SUMS alongside the DMG and run `shasum -a 256 -c SHA256SUMS` in the download directory. See [privacy](PRIVACY.md) and [third-party notices](THIRD_PARTY.txt) before use.

Hold Up and select Power to adjust screen sleep and task wake alerts. [Release notes](CHANGELOG.md)
