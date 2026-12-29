# TextBridge

本仓库包含 TextBridge 的 Android 发送端、Linux 桌面接收端和 Fcitx5 插件：

- `textbridge/android`：Android Kotlin + Compose 发送端。
- `textbridge/desktop/server`：Python 标准库 HTTP 到 Unix datagram 转发服务，以及 Bluetooth RFCOMM 到 Unix datagram 转发服务。
- `textbridge/desktop/fcitx5-addon`：Fcitx5 C++ 插件，负责向当前输入上下文提交文本。
- `textbridge/tools`：本地 Unix socket 调试工具和 USB/ADB 连接辅助脚本。

## Development

Run `direnv allow` at the repository root to load the desktop shell with Python
and the Fcitx5 build tools.

For Android development, run `nix develop path:.` from the repository root.
In that shell, run `scripts/android-doctor` to check the Android SDK, ADB and Gradle.

To check the desktop packages, run `nix flake check path:.`.
See the [setup guide](textbridge/README.md) for build and installation instructions.
