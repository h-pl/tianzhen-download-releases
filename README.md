# 天真下载

把 B 站或 YouTube 链接粘贴到 Mac 上，关掉窗口，下载照常继续。

**[下载天真下载 2.8.0 · macOS 安装包（DMG）](https://github.com/h-pl/tianzhen-download-releases/releases/download/v2.8.0/Tianzhen-Download-2.8.0-arm64.dmg)**

适用于 Apple 芯片的 Mac，需 macOS 15 或更高版本。打开 DMG，将「天真下载」拖入「应用程序」。安装包使用本地签名，未经 Apple 公证，首次打开时系统可能拦截。

- 支持多个任务同时下载，可以暂停和续传。关窗后，点菜单栏的 T 回到任务。
- 最高画质可选 1080p、2K 或 4K，支持优先下载 HDR。实际画质取决于片源和账号权限。
- 可以只下载 WAV，也可以从已有视频中直接提取音频。
- 开启 MCP 后，可以用 Codex 添加下载、查询进度和定位文件。

## 首次打开受阻时

如果系统提示无法验证开发者，先核对下载的 DMG。文件保存在默认下载目录时，可以在终端运行下面的命令。

```sh
shasum -a 256 "$HOME/Downloads/Tianzhen-Download-2.8.0-arm64.dmg"
```

2.8.0 的 SHA-256 应为 `92966501b376ae8cd34732848141c6bb0c8e22e459348aa903aace851cfc69a5`。

确认来自本页、校验值一致，且已将 App 拖入「应用程序」后，如仍因未公证而无法打开，可在终端运行以下命令，移除天真下载的隔离标记。

```sh
sudo xattr -rd com.apple.quarantine "/Applications/天真下载.app"
```

按提示输入 Mac 管理员密码，按回车，再打开天真下载。若校验值不符或系统报告恶意软件，请停止安装。
