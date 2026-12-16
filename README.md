# 天真下载

在 Windows 和 Mac 上下载 B 站与 YouTube 视频。粘贴链接或输入 BV 号，按回车保存 MP4。只想要声音？勾选「本次仅音频」，就能直接保存 WAV。

## 下载 2.8.1

| 安装包 | 系统要求 | 大小 |
| --- | --- | --- |
| **[Windows x64 · EXE](https://github.com/h-pl/tianzhen-download-releases/releases/download/v2.8.1/Tianzhen-Download-2.8.1-windows-x64.exe)** | Windows 10 版本 2004 及以上或 Windows 11，Intel / AMD 64 位 | 14.9 MB |
| **[macOS · DMG](https://github.com/h-pl/tianzhen-download-releases/releases/download/v2.8.1/Tianzhen-Download-2.8.1-arm64.dmg)** | Apple 芯片，macOS 15 或更高版本 | 18.7 MB |

[查看发布说明和安装包校验值](https://github.com/h-pl/tianzhen-download-releases/releases/tag/v2.8.1)

**查看版本**　打开「设置」，标题右侧会显示版本号。如果已安装 2.8.1，设置页仍未显示版本号，可从上方重新下载并覆盖安装。

**本次修复**　部分 B 站视频在解析时出现 HTTP 412，导致视频和音频都无法下载。升级后，点击原任务旁的「重试」即可重新解析。

[查看旧版 2.8.0](https://github.com/h-pl/tianzhen-download-releases/releases/tag/v2.8.0)

## 安装

**Windows**　双击 EXE，按提示安装。安装包尚未签名。如果系统提示缺少 WebView2，请安装[微软官方运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。

**Mac**　打开 DMG，把「天真下载」拖入「应用程序」。当前版本使用本地签名，未经 Apple 公证。若首次打开受阻，请先[核对安装包并查看处理方法](https://github.com/h-pl/tianzhen-download-releases/releases/tag/v2.8.1)。

## 常用操作

- **下载视频**　粘贴 B 站视频、番剧单集或 YouTube 视频链接。最高画质可选 1080p、2K 或 4K，也可优先下载 HDR。实际画质取决于片源和账号权限。
- **提取音频**　在「已完成」里找到 MP4，点击「提取音频」即可另存 WAV，原视频会保留。
- **后台下载**　支持多任务、暂停和续传。关闭窗口后下载继续，点击 Windows 系统托盘或 Mac 菜单栏里的天真下载图标即可返回。
- **连接 Codex**　在「设置」中开启 MCP，点击「连接 Codex」，按提示连接后即可添加任务、查询进度和定位文件。

## 账号登录

公开内容可以先直接下载。需要登录时，打开「设置 → 账号登录」。

- **B 站扫码**　点击「扫码」，用哔哩哔哩 App 扫码并确认。无需安装浏览器。
- **Windows 网页登录**　点击「登录」打开系统默认浏览器，无需安装 Firefox。YouTube 网页登录仅在浏览器生效。天真下载可以继续使用已保存且有效的 YouTube 授权。
- **Mac 网页登录**　点击「登录」，天真下载会打开最近使用的 Chrome 个人资料并核验本站登录状态。按提示完成登录后自动返回。

勾选「保持登录」后，天真下载会在本机加密保存应用已获得的授权。取消勾选后，登录仅在本次运行期间有效。

仅下载你有权获取的内容。本仓库用于发布安装包和使用说明。
