# CodeSnap

一个纯前端的代码截图工具，打开即用，零依赖部署。选择本地项目文件，实时预览代码高亮，一键导出为精美的截图。

![CodeSnap](https://img.shields.io/badge/CodeSnap-v1.0-007aff?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Browser](https://img.shields.io/badge/browser-Chrome%20%7C%20Edge-blueviolet?style=flat-square)

---

## ✨ 功能特性

- **本地文件浏览** — 通过 File System Access API 直接读取本地项目目录，自动过滤 `node_modules`、`.git`、`target` 等无关目录和二进制文件
- **8 套终端主题** — macOS Dark / Light、Dracula、Monokai、Nord、GitHub、One Dark、Sunset，语法高亮配色独立调校
- **自定义背景** — 纯色、渐变、上传自定义图片，截图自带精美画框效果
- **窗口样式** — macOS 红黄绿按钮、简洁标题栏、无标题栏三种风格自由切换
- **灵活导出** — 单张保存 / 批量导出，支持 PNG / JPEG / WebP，1x / 2x / 3x 分辨率
- **分组打包** — 超过 10 个文件自动分组，每组独立打包 ZIP，内存友好不卡顿
- **命名规则** — 原文件名、自定义前缀 + 编号、完整路径名三种命名方式
- **保存位置** — 支持选择目标文件夹逐个保存，或打包 ZIP 下载

## 📸 预览

```
┌─────────────────────────────────────────────────────┐
│  [打开文件夹]      CodeSnap       [⚙] [批量保存 ⑤] │
├──────────────┬──────────────────────────────────────┤
│  📁 项目树    │  ┌─ ● ● ●  UserController.java ───┐│
│              │  │  1  package com.example;         ││
│  ▼ src/      │  │  2                               ││
│    ▼ main/   │  │  3  import java.util.*;          ││
│      ✅ App  │  │  4                               ││
│    ▼ ctrl/   │  │  5  @RestController              ││
│      ✅ User │  │  6  public class UserController  ││
│              │  │  7      private String name;     ││
│              │  │                              [📷]││
│              │  └──────────────────────────────────┘│
└──────────────┴──────────────────────────────────────┘
```

## 🚀 快速开始

### 方式一：直接打开

双击 `codesnap.html` 文件，在 Chrome 或 Edge 浏览器中打开即可使用。

### 方式二：本地服务器

```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .

# 然后访问 http://localhost:8080/codesnap.html
```

## 📖 使用说明

### 1. 打开项目

点击顶部 **「打开项目文件夹」** 按钮，选择你的项目目录（如 Spring 项目、UniApp 前端项目）。工具会自动扫描目录结构，过滤无关文件。

### 2. 选择文件

在左侧文件树中勾选你想截图的文件（如 `.java`、`.vue`、`.ts`），右侧即时显示代码预览。支持搜索过滤和展开/折叠操作。

### 3. 调整外观

点击 **⚙ 设置按钮**，自定义：

| 选项 | 说明 |
|------|------|
| 终端主题 | 8 套主题，实时切换预览 |
| 截图背景 | 纯色 / 渐变 / 上传自定义图片 |
| 字体大小 | 11px ~ 18px |
| 最大行数 | 100 / 200 / 500 / 1000 / 不限 |
| 窗口样式 | macOS / 简洁 / 无标题栏 |

### 4. 导出截图

- **单张保存**：每张代码卡片右上角点击 📷 按钮，可自定义文件名、分辨率、格式
- **批量保存**：点击顶部 **「批量保存」** 按钮，配置命名规则和保存方式

> 💡 超过 10 个文件时自动分组导出，每组独立打包一个 ZIP，稳定不卡顿。

## 🛠 技术栈

| 技术 | 用途 |
|------|------|
| [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) | 读取本地项目文件 |
| [highlight.js](https://highlightjs.org/) | 语法高亮（190+ 语言） |
| [html2canvas](https://html2canvas.hertzen.com/) | DOM 截图渲染 |
| [JSZip](https://stuk.github.io/jszip/) | 批量打包 ZIP |
| [FileSaver.js](https://github.com/eligrey/FileSaver.js/) | 触发浏览器下载 |

整个项目是一个 **单 HTML 文件**，无构建步骤，无后端依赖。

## 🌐 浏览器兼容性

| 浏览器 | 支持 | 说明 |
|--------|------|------|
| Chrome 86+ | ✅ | 完整支持 |
| Edge 86+ | ✅ | 完整支持 |
| Firefox | ⚠️ | File System Access API 不支持，需配合后端 |
| Safari | ⚠️ | File System Access API 不支持，需配合后端 |

> 核心截图功能在所有现代浏览器均可使用，仅「打开本地文件夹」依赖 File System Access API。

## 📝 命名规则说明

| 模式 | 示例 | 说明 |
|------|------|------|
| 原文件名 | `UserController.png` | 使用源文件名 |
| 前缀 + 编号 | `codesnap_001.png` | 自定义前缀，自动编号 |
| 路径名 | `src_controller_UserController.png` | 路径中的 `/` 替换为 `_` |

## 📄 License

[MIT](LICENSE)
