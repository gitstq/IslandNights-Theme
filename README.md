<p align="center">
  <a href="#简体中文">简体中文</a> | 
  <a href="#繁體中文">繁體中文</a> | 
  <a href="#english">English</a>
</p>

---

<a name="简体中文"></a>
# 🌴 Island Nights Theme

<div align="center">

![VSCode Version](https://img.shields.io/badge/VSCode-%5E1.60.0-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Theme Count](https://img.shields.io/badge/Themes-3-orange?style=flat-square)

**一款灵感源自海洋岛屿与热带夜晚的精美深色主题**

[快速开始](#-快速开始) · [主题预览](#-主题变体) · [安装指南](#-安装方式)

</div>

---

## 🎉 项目介绍

**Island Nights Theme** 是一款为 Visual Studio Code 设计的深色主题扩展，灵感来源于宁静的海洋岛屿与热带夜晚的迷人色彩。无论您是深夜编码还是白天工作，这款主题都能为您带来舒适的视觉体验。

### 💡 设计理念

- **护眼优化**：精心调配的色彩对比度，减少长时间编码的视觉疲劳
- **语义化配色**：不同语法元素采用差异化配色，提升代码可读性
- **多变体支持**：三种风格迥异的主题变体，满足不同审美需求

### ✨ 自研差异化亮点

| 特性 | 描述 |
|------|------|
| 🎨 **三款主题变体** | Dark / Ocean / Sunset，一款扩展，三种体验 |
| 🔤 **30+ 语言支持** | 完整支持主流编程语言的语法高亮 |
| 👁️ **护眼优化** | 基于人眼舒适度的色彩科学调配 |
| 🖥️ **全工作台适配** | 侧边栏、终端、状态栏全面美化 |

---

## ✨ 核心特性

### 🌙 Island Nights Dark
**深邃夜空风格** - 以深蓝黑色为基调，搭配柔和的蓝绿色调，适合长时间专注编码。

- 🎯 **背景色**：`#0d1117` (GitHub风格深黑)
- 💙 **主色调**：柔和蓝 `#58a6ff`
- 🌿 **字符串色**：清新绿 `#a5d6ff`

### 🌊 Island Nights Ocean
**海洋深蓝风格** - 以深海蓝为基调，搭配青绿色点缀，带来清凉的海洋感受。

- 🎯 **背景色**：`#0a192f` (深海蓝)
- 💚 **主色调**：薄荷绿 `#64ffda`
- 🐚 **字符串色**：自然绿 `#98c379`

### 🌅 Island Nights Sunset
**日落暖色风格** - 以紫黑色为基调，搭配暖橙色调，营造温馨的黄昏氛围。

- 🎯 **背景色**：`#1a1423` (暮光紫)
- 🧡 **主色调**：暖橙色 `#f4a261`
- 🌸 **字符串色**：柔和绿 `#81b29a`

---

## 🚀 快速开始

### 环境要求

- **Visual Studio Code** >= 1.60.0
- 支持 Windows、macOS、Linux

### 安装方式

#### 方式一：VSCode 扩展市场（推荐）

1. 打开 VSCode
2. 按 `Ctrl+Shift+X` (Windows/Linux) 或 `Cmd+Shift+X` (macOS) 打开扩展面板
3. 搜索 `Island Nights Theme`
4. 点击 **安装**

#### 方式二：命令行安装

```bash
code --install-extension gitstq.island-nights-theme
```

#### 方式三：手动安装

```bash
# 克隆仓库
git clone https://github.com/gitstq/IslandNights-Theme.git

# 进入目录
cd IslandNights-Theme

# 安装依赖
npm install

# 打包扩展
npm run package

# 安装 .vsix 文件
code --install-extension island-nights-theme-1.0.0.vsix
```

### 切换主题

1. 按 `Ctrl+K Ctrl+T` (Windows/Linux) 或 `Cmd+K Cmd+T` (macOS)
2. 选择以下主题之一：
   - **Island Nights Dark** - 深邃夜空
   - **Island Nights Ocean** - 海洋深蓝
   - **Island Nights Sunset** - 日落暖色

---

## 📖 详细使用指南

### 推荐配置

在 `settings.json` 中添加以下配置，获得最佳体验：

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 22,
  "editor.fontLigatures": true,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.smoothScrolling": true,
  "workbench.iconTheme": "material-icon-theme"
}
```

### 推荐配套扩展

| 扩展名称 | 用途 |
|---------|------|
| [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) | 文件图标美化 |
| [Bracket Pair Colorizer 2](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2) | 括号配对着色 |
| [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) | 缩进彩虹显示 |

### 支持的语言

✅ JavaScript / TypeScript  
✅ Python  
✅ Java / Kotlin  
✅ C / C++ / C#  
✅ Go / Rust  
✅ PHP  
✅ Ruby  
✅ Swift / Objective-C  
✅ HTML / CSS / SCSS / Less  
✅ JSON / YAML / TOML  
✅ Markdown  
✅ SQL  
✅ Shell / Bash  
✅ Vue / React / Svelte  
...以及更多！

---

## 💡 设计思路与迭代规划

### 设计理念

Island Nights Theme 的设计遵循以下原则：

1. **色彩心理学**：深色背景减少屏幕眩光，暖色调缓解视觉疲劳
2. **语义一致性**：相同语义的语法元素使用相近颜色
3. **对比度平衡**：确保代码可读性的同时保持视觉舒适

### 后续迭代计划

- [ ] 新增 **Island Nights Aurora** 极光主题变体
- [ ] 支持 JetBrains IDE 系列
- [ ] 添加自定义配置选项
- [ ] 优化 Markdown 预览样式

---

## 📦 打包与部署

### 本地打包

```bash
# 安装 vsce 工具
npm install -g @vscode/vsce

# 打包扩展
vsce package

# 生成的 .vsix 文件可直接安装
```

### 发布到市场

```bash
# 登录 Microsoft 账号
vsce login <publisher-name>

# 发布
vsce publish
```

---

## 🤝 贡献指南

欢迎所有形式的贡献！

### 提交 Issue

如果您发现配色问题或有改进建议，请 [提交 Issue](https://github.com/gitstq/IslandNights-Theme/issues)

### 提交 PR

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: 添加某个特性'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源协议发布。

---

<p align="center">
  如果您喜欢这个主题，请给个 ⭐️ Star 支持一下！
</p>

---

<a name="繁體中文"></a>
# 🌴 Island Nights Theme

<div align="center">

![VSCode Version](https://img.shields.io/badge/VSCode-%5E1.60.0-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Theme Count](https://img.shields.io/badge/Themes-3-orange?style=flat-square)

**一款靈感源自海洋島嶼與熱帶夜晚的精美深色主題**

[快速開始](#-快速開始-1) · [主題預覽](#-主題變體-1) · [安裝指南](#-安裝方式-1)

</div>

---

## 🎉 專案介紹

**Island Nights Theme** 是一款為 Visual Studio Code 設計的深色主題擴充功能，靈感來源於寧靜的海洋島嶼與熱帶夜晚的迷人色彩。無論您是深夜編碼還是白天工作，這款主題都能為您帶來舒適的視覺體驗。

### 💡 設計理念

- **護眼優化**：精心調配的色彩對比度，減少長時間編碼的視覺疲勞
- **語義化配色**：不同語法元素採用差異化配色，提升程式碼可讀性
- **多變體支援**：三種風格迥異的主題變體，滿足不同審美需求

### ✨ 自研差異化亮點

| 特性 | 描述 |
|------|------|
| 🎨 **三款主題變體** | Dark / Ocean / Sunset，一款擴充功能，三種體驗 |
| 🔤 **30+ 語言支援** | 完整支援主流程式語言的語法高亮 |
| 👁️ **護眼優化** | 基於人眼舒適度的色彩科學調配 |
| 🖥️ **全工作台適配** | 側邊欄、終端機、狀態列全面美化 |

---

## ✨ 核心特性

### 🌙 Island Nights Dark
**深邃夜空風格** - 以深藍黑色為基調，搭配柔和的藍綠色調，適合長時間專注編碼。

- 🎯 **背景色**：`#0d1117` (GitHub風格深黑)
- 💙 **主色調**：柔和藍 `#58a6ff`
- 🌿 **字串色**：清新綠 `#a5d6ff`

### 🌊 Island Nights Ocean
**海洋深藍風格** - 以深海藍為基調，搭配青綠色點綴，帶來清涼的海洋感受。

- 🎯 **背景色**：`#0a192f` (深海藍)
- 💚 **主色調**：薄荷綠 `#64ffda`
- 🐚 **字串色**：自然綠 `#98c379`

### 🌅 Island Nights Sunset
**日落暖色風格** - 以紫黑色為基調，搭配暖橙色調，營造溫馨的黃昏氛圍。

- 🎯 **背景色**：`#1a1423` (暮光紫)
- 🧡 **主色調**：暖橙色 `#f4a261`
- 🌸 **字串色**：柔和綠 `#81b29a`

---

## 🚀 快速開始

### 環境要求

- **Visual Studio Code** >= 1.60.0
- 支援 Windows、macOS、Linux

### 安裝方式

#### 方式一：VSCode 擴充功能市集（推薦）

1. 開啟 VSCode
2. 按 `Ctrl+Shift+X` (Windows/Linux) 或 `Cmd+Shift+X` (macOS) 開啟擴充功能面板
3. 搜尋 `Island Nights Theme`
4. 點擊 **安裝**

#### 方式二：命令列安裝

```bash
code --install-extension gitstq.island-nights-theme
```

#### 方式三：手動安裝

```bash
# 複製儲存庫
git clone https://github.com/gitstq/IslandNights-Theme.git

# 進入目錄
cd IslandNights-Theme

# 安裝相依套件
npm install

# 打包擴充功能
npm run package

# 安裝 .vsix 檔案
code --install-extension island-nights-theme-1.0.0.vsix
```

### 切換主題

1. 按 `Ctrl+K Ctrl+T` (Windows/Linux) 或 `Cmd+K Cmd+T` (macOS)
2. 選擇以下主題之一：
   - **Island Nights Dark** - 深邃夜空
   - **Island Nights Ocean** - 海洋深藍
   - **Island Nights Sunset** - 日落暖色

---

## 📖 詳細使用指南

### 推薦設定

在 `settings.json` 中新增以下設定，獲得最佳體驗：

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 22,
  "editor.fontLigatures": true,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.smoothScrolling": true,
  "workbench.iconTheme": "material-icon-theme"
}
```

### 推薦配套擴充功能

| 擴充功能名稱 | 用途 |
|-------------|------|
| [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) | 檔案圖示美化 |
| [Bracket Pair Colorizer 2](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2) | 括號配對著色 |
| [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) | 縮排彩虹顯示 |

### 支援的語言

✅ JavaScript / TypeScript  
✅ Python  
✅ Java / Kotlin  
✅ C / C++ / C#  
✅ Go / Rust  
✅ PHP  
✅ Ruby  
✅ Swift / Objective-C  
✅ HTML / CSS / SCSS / Less  
✅ JSON / YAML / TOML  
✅ Markdown  
✅ SQL  
✅ Shell / Bash  
✅ Vue / React / Svelte  
...以及更多！

---

## 💡 設計思路與迭代規劃

### 設計理念

Island Nights Theme 的設計遵循以下原則：

1. **色彩心理學**：深色背景減少螢幕眩光，暖色調緩解視覺疲勞
2. **語義一致性**：相同語義的語法元素使用相近顏色
3. **對比度平衡**：確保程式碼可讀性的同時保持視覺舒適

### 後續迭代計劃

- [ ] 新增 **Island Nights Aurora** 極光主題變體
- [ ] 支援 JetBrains IDE 系列
- [ ] 新增自訂設定選項
- [ ] 優化 Markdown 預覽樣式

---

## 📦 打包與部署

### 本地打包

```bash
# 安裝 vsce 工具
npm install -g @vscode/vsce

# 打包擴充功能
vsce package

# 生成的 .vsix 檔案可直接安裝
```

### 發佈到市集

```bash
# 登入 Microsoft 帳號
vsce login <publisher-name>

# 發佈
vsce publish
```

---

## 🤝 貢獻指南

歡迎所有形式的貢獻！

### 提交 Issue

如果您發現配色問題或有改進建議，請 [提交 Issue](https://github.com/gitstq/IslandNights-Theme/issues)

### 提交 PR

1. Fork 本儲存庫
2. 建立特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交變更 (`git commit -m 'feat: 新增某個特性'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

---

## 📄 開源協議

本專案基於 [MIT License](LICENSE) 開源協議發佈。

---

<p align="center">
  如果您喜歡這個主題，請給個 ⭐️ Star 支持一下！
</p>

---

<a name="english"></a>
# 🌴 Island Nights Theme

<div align="center">

![VSCode Version](https://img.shields.io/badge/VSCode-%5E1.60.0-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Theme Count](https://img.shields.io/badge/Themes-3-orange?style=flat-square)

**A beautiful dark theme inspired by ocean islands and tropical nights**

[Quick Start](#-quick-start) · [Theme Preview](#-theme-variants) · [Installation](#-installation)

</div>

---

## 🎉 Introduction

**Island Nights Theme** is a dark theme extension for Visual Studio Code, inspired by the serene colors of ocean islands and tropical nights. Whether you're coding late at night or during the day, this theme provides a comfortable visual experience.

### 💡 Design Philosophy

- **Eye-Friendly**: Carefully tuned color contrast to reduce visual fatigue during long coding sessions
- **Semantic Coloring**: Differentiated colors for different syntax elements to improve code readability
- **Multiple Variants**: Three distinct theme variants to suit different aesthetic preferences

### ✨ Unique Features

| Feature | Description |
|---------|-------------|
| 🎨 **Three Theme Variants** | Dark / Ocean / Sunset - one extension, three experiences |
| 🔤 **30+ Language Support** | Full syntax highlighting for mainstream programming languages |
| 👁️ **Eye Protection** | Scientifically tuned colors based on visual comfort |
| 🖥️ **Full Workbench Support** | Sidebar, terminal, and status bar fully styled |

---

## ✨ Core Features

### 🌙 Island Nights Dark
**Deep Night Sky Style** - Based on deep blue-black tones with soft blue-green accents, perfect for focused long coding sessions.

- 🎯 **Background**: `#0d1117` (GitHub-style deep black)
- 💙 **Primary Color**: Soft Blue `#58a6ff`
- 🌿 **String Color**: Fresh Green `#a5d6ff`

### 🌊 Island Nights Ocean
**Deep Ocean Blue Style** - Based on deep sea blue tones with teal accents, bringing a cool ocean feel.

- 🎯 **Background**: `#0a192f` (Deep sea blue)
- 💚 **Primary Color**: Mint Green `#64ffda`
- 🐚 **String Color**: Natural Green `#98c379`

### 🌅 Island Nights Sunset
**Warm Sunset Style** - Based on purple-black tones with warm orange accents, creating a cozy twilight atmosphere.

- 🎯 **Background**: `#1a1423` (Twilight purple)
- 🧡 **Primary Color**: Warm Orange `#f4a261`
- 🌸 **String Color**: Soft Green `#81b29a`

---

## 🚀 Quick Start

### Requirements

- **Visual Studio Code** >= 1.60.0
- Supports Windows, macOS, Linux

### Installation

#### Option 1: VSCode Marketplace (Recommended)

1. Open VSCode
2. Press `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (macOS) to open Extensions panel
3. Search for `Island Nights Theme`
4. Click **Install**

#### Option 2: Command Line

```bash
code --install-extension gitstq.island-nights-theme
```

#### Option 3: Manual Installation

```bash
# Clone the repository
git clone https://github.com/gitstq/IslandNights-Theme.git

# Enter directory
cd IslandNights-Theme

# Install dependencies
npm install

# Package extension
npm run package

# Install .vsix file
code --install-extension island-nights-theme-1.0.0.vsix
```

### Switch Theme

1. Press `Ctrl+K Ctrl+T` (Windows/Linux) or `Cmd+K Cmd+T` (macOS)
2. Select one of the following themes:
   - **Island Nights Dark** - Deep Night Sky
   - **Island Nights Ocean** - Deep Ocean Blue
   - **Island Nights Sunset** - Warm Sunset

---

## 📖 Detailed Guide

### Recommended Settings

Add the following to your `settings.json` for the best experience:

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 22,
  "editor.fontLigatures": true,
  "editor.cursorBlinking": "smooth",
  "editor.cursorSmoothCaretAnimation": "on",
  "editor.smoothScrolling": true,
  "workbench.iconTheme": "material-icon-theme"
}
```

### Recommended Companion Extensions

| Extension | Purpose |
|-----------|---------|
| [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) | File icon beautification |
| [Bracket Pair Colorizer 2](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2) | Bracket pair coloring |
| [Indent Rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) | Rainbow indentation display |

### Supported Languages

✅ JavaScript / TypeScript  
✅ Python  
✅ Java / Kotlin  
✅ C / C++ / C#  
✅ Go / Rust  
✅ PHP  
✅ Ruby  
✅ Swift / Objective-C  
✅ HTML / CSS / SCSS / Less  
✅ JSON / YAML / TOML  
✅ Markdown  
✅ SQL  
✅ Shell / Bash  
✅ Vue / React / Svelte  
...and more!

---

## 💡 Design Philosophy & Roadmap

### Design Principles

Island Nights Theme follows these principles:

1. **Color Psychology**: Dark background reduces screen glare, warm tones relieve visual fatigue
2. **Semantic Consistency**: Similar semantic syntax elements use similar colors
3. **Contrast Balance**: Ensures code readability while maintaining visual comfort

### Future Roadmap

- [ ] Add **Island Nights Aurora** theme variant
- [ ] Support JetBrains IDE series
- [ ] Add custom configuration options
- [ ] Optimize Markdown preview styles

---

## 📦 Packaging & Deployment

### Local Packaging

```bash
# Install vsce tool
npm install -g @vscode/vsce

# Package extension
vsce package

# Generated .vsix file can be installed directly
```

### Publish to Marketplace

```bash
# Login to Microsoft account
vsce login <publisher-name>

# Publish
vsce publish
```

---

## 🤝 Contributing

All forms of contribution are welcome!

### Submit an Issue

If you find color issues or have improvement suggestions, please [Submit an Issue](https://github.com/gitstq/IslandNights-Theme/issues)

### Submit a PR

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'feat: Add some feature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Submit a Pull Request

---

## 📄 License

This project is released under the [MIT License](LICENSE).

---

<p align="center">
  If you like this theme, please give it a ⭐️ Star!
</p>
