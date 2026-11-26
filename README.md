# PromptBridge

[![Release v0.9.2](https://img.shields.io/badge/release-v0.9.2%20prerelease-blue?style=flat-square)](https://github.com/Misaka066/PromptBridge/releases/tag/v0.9.2)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-green?style=flat-square)](LICENSE)
[![Platform: macOS 14+ Apple Silicon](https://img.shields.io/badge/platform-macOS%2014%2B%20arm64-lightgrey?style=flat-square)](#下载与开始使用)
[![Built with Swift](https://img.shields.io/badge/built%20with-Swift-orange?style=flat-square)](docs/development.md)

**Native macOS app to translate & polish drafts in-place with a custom hotkey (`⌥T`)** — works seamlessly in chat/browser input boxes, **Claude Code**, **Codex CLI**, and your own OpenAI/Anthropic-compatible models.

在 macOS 任意输入框里写好中文草稿，按 **`⌥T`**（可自定义），PromptBridge 就会将整份草稿翻译或润色成目标语言并填回原处；什么时候发送，仍由你决定。不想直接替换时，关闭 `Auto` 即可在浮窗中对照原文预览编辑；临时翻译一段话也可直接在浮窗输入后复制。

[快速下载](#下载与开始使用) · [核心特性](#核心特性) · [自定义快捷键](#换成顺手的快捷键) · [模型连接](#模型连接) · [English Summary](#english-summary)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/translation-dark.png">
  <img src="docs/images/translation.png" width="390" alt="翻译浮窗将中文编程提示词译为英文，可对照原文并复制译文">
</picture>

## 核心特性

- **原位整框翻译与润色**：按快捷键一键将输入框草稿译为目标语言并直接回填，无需来回切窗复制粘贴。
- **支持终端编程助手**：原生支持 **Claude Code** 与 **Codex CLI**，在设置中启用后新开 Terminal 即可按快捷键直译提示词。
- **Auto / 预览双模式**：开启 `Auto`（默认）即译即换；关闭 `Auto` 则先在浮窗里对照原文斟酌、编辑译文，再点击“确认替换”。
- **可恢复原文 & 直接输入**：在仍可核对原目标的情况下支持恢复最近一次替换；无法读取输入框的应用也可在浮窗粘贴后直接翻译复制。
- **兼容主流与自建模型 API**：支持 OpenAI Chat Completions、Responses 与 Anthropic Messages 格式；API Key 仅保存在本机。

## 下载与开始使用

需要 **macOS 14+、Apple Silicon (`arm64`)**。

1. 从 [GitHub Releases](https://github.com/Misaka066/PromptBridge/releases) 下载应用 ZIP（最新预发布版 `PromptBridge-0.9.2-arm64.zip`）并解压，校验 `sha256` 可参考同页附件。
2. 打开 PromptBridge，在 **“设置 → 模型连接”** 填写服务地址、API Key 与模型名称，点击“保存并使用”。
3. 若要在其他应用的输入框里原位翻译，前往 **“设置 → 翻译与浮窗 → 输入框接入”** 点击“安装并启用”，并授予系统辅助功能权限（仅使用浮窗直接输入则不需要此权限）。
4. 在任意目标输入框写好内容，按 **`⌥T`** 或点击浮窗即可完成翻译与替换。

> **签名提示**：下载版使用自签名证书，**未经 Apple 公证**。首次打开可能被 macOS 拦截，请按照[安装说明](docs/installation.md)在“系统设置 → 隐私与安全性”允许单个应用打开；无需关闭全局系统安全保护。

## 换成顺手的快捷键

在 **“设置 → 翻译与浮窗”** 点击当前键位，按下新组合键后再点“保存设置”。新快捷键立即生效，重启后仍可用；按 `Esc` 可取消本次录入，点击“恢复默认”并保存可切回 `⌥T`。

<img src="docs/images/translation-settings.png" width="450" alt="翻译与浮窗设置，可录入整框翻译快捷键、恢复默认或切换 Auto">

## 日常使用

- **翻译或优化表达**：保留原意精准翻译，也可同步润色措辞，让英文或目标语言提示词更清晰自然。
- **Auto 开启（默认）**：一键翻译，并自动替换原输入框中的文本。
- **Auto 关闭**：先在浮窗对比原文并修改译文，再手动点击“确认替换”。
- **直接输入**：在浮窗中直接输入或粘贴任意文本，翻译后一键复制。
- **恢复原文**：在仍可定位原目标的情况下，恢复最近一次替换前的内容。
- **长稿与草稿**：原文与译文框均随内容自动增高至上限并独立滚动；更多菜单仅列出本次进程实际保存的草稿，退出应用后清空。

在 **“设置 → CLI 接入”** 中启用 Claude Code 或 Codex 后，新开一个 Terminal 会话照常启动 CLI 即可使用。详细步骤见[安装与使用](docs/installation.md)。

## 模型连接

连接你自己的模型服务，填写服务地址、API Key 和模型名称即可开始使用，支持 OpenAI Chat Completions、Responses 和 Anthropic Messages 格式及兼容服务。

下图以示例服务演示配置项；实际使用时请填写你的模型服务商地址与模型名。

<img src="docs/images/model-settings.png" width="450" alt="模型 API 设置示例，包含消息格式、Base URL、API Key 与模型名称">

模型调用费用按所选服务的规则计收。API Key 保存在本机；数据使用与权限说明见[隐私说明](docs/privacy.md)。

## 支持、文档与反馈

部分应用的输入框可能因权限或控件实现限制无法直接读取或替换，此时可在浮窗中粘贴原文，翻译后复制使用。当前版本的验证范围见[版本记录](docs/releases/0.9.2.md)。

- [安装与常见问题](docs/installation.md) · [隐私说明](docs/privacy.md)
- [源码构建与测试](docs/development.md) · [架构与接入原则](docs/architecture.md)
- [贡献说明](CONTRIBUTING.md) · [安全报告](SECURITY.md) · [变更记录](CHANGELOG.md)
- [首次公开发布计划](docs/plans/2026-11-08-public-release.md)

## 许可

[Apache-2.0](LICENSE)。图标与第三方声明见 [NOTICE](NOTICE)。

---

## English Summary

**PromptBridge** is a lightweight native macOS (`14+`, Apple Silicon) app written in Swift that translates and polishes your draft **in-place** inside any input box—including chat apps, browsers, **Claude Code**, and **Codex CLI**—via a customizable global hotkey (`⌥T` by default).

- **Translate & replace without switching windows**: Write in your native language, hit `⌥T`, review or auto-replace directly in the active field, and keep control over when to send.
- **Auto & Preview modes**: Auto-replace immediately, or turn off `Auto` to inspect side-by-side and edit before confirming; also works standalone as a paste-and-copy floating translator.
- **Bring your own LLM**: Supports OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, and compatible endpoints with local Keychain/storage for API keys.
- **Download**: Grab `PromptBridge-0.9.2-arm64.zip` from [GitHub Releases](https://github.com/Misaka066/PromptBridge/releases) (self-signed & unnotarized preview; see [installation guide](docs/installation.md)) or build from source (`docs/development.md`).
