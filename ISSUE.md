---
title: 支持中文界面 / Chinese UI Support
labels: feature-request
---

## 需求描述 / Description

希望 Codex 桌面应用能支持中文（简体）界面。

目前界面只有英文，所有菜单、按钮、设置面板、提示信息、弹窗、状态栏、快捷键提示都是英文，对不熟悉英文的中文用户使用起来很不方便。

### 具体范围 / Scope

- 菜单和按钮文字（Menus & buttons）
- 设置面板（Settings panels）
- 提示信息和弹窗（Tooltips & popups）
- 底部状态栏（Status bar）
- 快捷键提示（Keyboard shortcut hints）
- 所有用户可见的界面文本（All visible UI text）

### 项目背景 / Background

项目是 Rust 编写的 TUI 应用（`codex-rs/tui/`），目前所有界面字符串都硬编码在 Rust 源文件中，没有任何国际化（i18n）基础设施。

如果要实现中文界面，可能需要：
1. 引入一个 Rust i18n 框架（如 `fluent-rs` 或 `rust-i18n`）
2. 将所有界面字符串提取为翻译文件
3. 添加简体中文翻译

如果 OpenAI 愿意引入 i18n 框架，我可以帮忙贡献中文翻译。

---

I am requesting Chinese (Simplified) language support for the Codex desktop app. The current UI is English-only, which makes it difficult for Chinese-speaking users who are not familiar with English.

All interface elements need translation: menus, buttons, settings panels, tooltips, popups, status bar, and shortcut hints.

The project is a Rust TUI application (`codex-rs/tui/`). All UI strings are currently hardcoded in Rust source files without any i18n infrastructure. Adding Chinese support would require introducing an i18n framework like `fluent-rs` or `rust-i18n`, extracting all strings, and adding Chinese translations.

I can help contribute Chinese translations if the i18n framework is adopted.
