# 实时字幕 · Live Captions

面向课堂、会议、视频和外语学习的免费实时字幕与翻译工具。

**[下载最新版 / Downloads](https://github.com/easonyip2008/live-captions/releases)**

## 实机演示 / Live demo

以下为 macOS 2.4.2 实际运行截图：播放一段原创英语学习示例，由本机语音识别生成英文字幕，并通过本地翻译生成简体中文。未使用任何云端 AI API。

*Actual macOS screenshots: local English speech recognition and Simplified Chinese translation of a synthetic speech sample.*

### 英中双语实时字幕 · Bilingual live captions

![macOS 实时识别英文语音并显示中文译文](docs/demo/mac-live-bilingual.png)

### 电影字幕式迷你窗口 · Mini caption window

![macOS 迷你双语字幕浮窗](docs/demo/mac-mini.png)

演示仅代表该次 macOS 测试的实际结果，Windows 预览版仍以发布说明中的测试范围为准。

## 下载与兼容性

| 系统 | 版本 | 状态 |
| --- | --- | --- |
| macOS | 2.4.2 (Apple Silicon) | [下载](https://github.com/easonyip2008/live-captions/releases/tag/v2.4.2-mac) |
| Windows | 2.4.2-win.2 (x64) | [预览版下载](https://github.com/easonyip2008/live-captions/releases/tag/v2.4.2-win.2) |

### macOS
- Apple Silicon Mac，macOS 26.0 或以上。
- 下载 ZIP，解压后将「实时字幕.app」拖到「应用程序」文件夹。
- 首次使用时按系统提示授予所需的麦克风、屏幕录制等权限。首次使用新语种可能需要联网下载系统语言模型。
- 当前为独立试用发布，不是 App Store 版本，使用临时签名，尚未通过 Apple 公证；仅从本仓库下载并核对 SHA-256。不要关闭系统安全防护。

### Windows（免费预览版）
- Windows x64，已在 Windows 11 ARM64 虚拟机以 x64 模拟运行方式通过界面与综合自检。尚非完整实机验证的稳定版。
- 完整解压 ZIP，运行 `LiveCaptions.exe`。语音、屏幕 OCR、本地翻译分别需要用户自行下载配置 Whisper、本地模型、Tesseract、Ollama。
- 如果语音引擎提示 DLL 缺失，请安装 [Microsoft Visual C++ 运行库](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist)。本次 VM 的实际语音引擎验收因缺少运行库和系统授权未完成。请先查看 [Windows 发布说明](https://github.com/easonyip2008/live-captions/releases/tag/v2.4.2-win.2) 和包内使用手册。
- 当前无付费入口，软件本身免费；如使用自带 API，费用由对应服务商决定。

### 功能
- 系统音频及麦克风实时转写、双向翻译。
- 屏幕文字 OCR、混合语言识别、原位翻译浮层和电影字幕式迷你窗口。
- 逐词讲解、术语管理、字幕历史及导出。
- 可选择离线处理，或自行配置支持的 AI API。联网 AI 模式可能产生第三方费用并发送所需文字，请阅读软件内的隐私与使用说明。
- 多语言界面、浅色/深色主题及多语言使用手册。

支持的语种、模型和效果依赖系统、硬件与已安装的模型。翻译并非完全准确；在课堂录音或转写前请确保获得必要许可。

## English

Live Captions is a free desktop tool for real-time transcription, translation, on-screen OCR and language learning. The macOS package currently supports Apple Silicon and macOS 26 or later. See the release notes and in-app manual for setup, permissions, offline language packs and optional bring-your-own API settings. A Windows x64 preview is now available separately. It requires independently installed local engines/models for offline speech, OCR and translation; see its release notes for actual test coverage and limitations.

## About this repository

这是下载与反馈仓库，不是开源项目。应用源码和作者管理工具不在此公开。软件免费下载使用；第三方组件遵循各自的许可证。欢迎通过 [Issues](https://github.com/easonyip2008/live-captions/issues) 报告问题（请勿附上个人录音、API 密钥或其他敏感信息）。

Author: Eason Yip
