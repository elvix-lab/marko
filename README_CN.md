# Marko

[English](./README.md) | **简体中文**

轻量、专注的**实时预览（Live Preview）** Markdown 编辑器，基于 **SolidJS**、**CodeMirror 6**、**Tailwind CSS** 与 **Electron** 构建。

Marko 可同时运行于现代浏览器（通过 File System Access API 与 IndexedDB 直连本地目录）和跨平台桌面端（Windows / macOS / Linux），并在 [`docs/`](./docs/) 中内置了中 / 英 / 日三语产品门户与交互式使用手册。

![Marko — 所写即所见，落笔自成篇](./public/og-cover.jpg)

---

## 为什么选择 Marko？

| 对比维度 | Marko | 常见分栏 / 订阅制工具 |
| :--- | :--- | :--- |
| **书写体验** | 单纸面行内实时预览，`Ctrl+E` 秒切源码 | 左右分栏割裂视线，或无法随时查看原文语法 |
| **文件与隐私** | 直连本地纯正 `.md` 文件夹，零账号与零私有库 | 绑定云端账号、私有数据库或强迫迁移仓库 |
| **排版与导出** | 主题全幅底色无白边 PDF、自动安全距页眉页码与单文件 HTML | 深色导出留白边，或需要手写复杂打印 CSS |
| **个人授权** | 个人学习与日常写作免费使用，核心功能全开放 | 按设备付费激活或持续订阅制门槛 |

---

## 核心特性

- **光标感知实时预览**：在同一纸面上直接渲染标题、加粗/斜体、高亮、下划线、上下标、`<kbd>` 按键、行内代码、行内与块级公式、自适应主题 Mermaid 图表、任务复选框、引用块、链接、本地/网络图片以及自动对齐的 GFM 表格——仅当光标进入对应语法片段时显现原始标记。随时按 `Ctrl+E`（macOS 为 `Cmd+E`）或点击状态栏按钮切换至纯源码模式。
- **完备的格式与段落命令**：内置完整的**格式**（加粗、斜体、下划线、上标、下标、高亮、行内代码/公式、删除线、链接、图片、清除格式）与**段落**（H1–H6、升降标题级别、表格、代码块、引用块、公式块/HTML 块、有序/无序/任务列表、宽松列表切换、分割线、YAML Front Matter）菜单，搭配**选中文字浮动工具栏**，支持多行/段落前缀保持的批量排版。
- **代码高亮、数学公式与流程图**：围栏代码块按需加载 30+ 常见语言语法高亮；基于 **KaTeX** 渲染行内（`$...$`）与块级（`$$...$$`）公式；**Mermaid** 流程图按需加载并自动跟随当前主题配色。
- **活动栏、工作区文件树与大纲**：极简 IDE 风格侧边活动栏，可切换可折叠/调宽的侧边栏，内置懒加载本地文件夹管理器（支持右键新建、重命名、移入回收站、在系统中定位）以及支持关键词过滤与滚动同步的文档**大纲**树。
- **查找替换与快速跳转**：全局查找替换栏（`Ctrl+F` / `Cmd+F`），支持区分大小写与逐项定位；`Ctrl+P` / `Cmd+P` 快速搜索并打开最近文档与工作区文件。
- **十二套精调主题与模块化偏好设置**：6 套配色家族、成对浅色与深色方案（共 **12 套主题**：Marko、GitHub、Catppuccin、Nord、Gruvbox、Solarized），提供 4×4 色卡预览、圆形波纹切换动画、跟随系统深浅色、自定义字号、写作栏宽（`700px` / `960px` / `100%`）、阅读字体（`Sans` / `Serif` / `Mono`）、行高、自动保存、会话恢复、桌面最小化托盘、全快捷键自定义、**简体中文 / English / 日本語** 三语切换与一键生成预设反馈邮件。
- **出版级 HTML 与 PDF 导出**：支持导出单文件自包含 HTML（内嵌 KaTeX 公式、`highlight.js` 高亮与预渲染 Mermaid SVG）及精致排版 **PDF**（`文件 → 导出 HTML / 导出 PDF`），支持 **纯白 / 跟随主题全幅底色**、**A4 / Letter** 纸张、**紧凑 / 标准 / 宽阔**页边距以及独立的页眉与页脚页码（`1 / 8`）。
- **产品门户与交互式使用手册（`docs/`）**：中 / 英 / 日三语产品官网与 4 章节交互式上手手册，复用 Marko 主题设计规范，内置实时预览交互舞台、圆形主题波纹体验、PDF 排版预览及分系统快捷键检索器。

---

## 技术栈

- **界面与状态**：SolidJS、Lucide SVG 图标、`@solid-primitives/i18n`
- **编辑内核**：CodeMirror 6（`@codemirror/lang-markdown`、`@codemirror/lang-yaml`、`@lezer/markdown` 与按需拆分的语言高亮包）
- **渲染与导出**：KaTeX、Mermaid、highlight.js、Tailwind CSS v4
- **构建与桌面端**：Vite、TypeScript、Electron、`esbuild`、`electron-builder`

---

## 快速开始

### 环境要求

- **Node.js** 20+ 与 **npm**

### 安装与启动

```bash
# 克隆仓库并安装依赖
git clone https://github.com/elvix-lab/marko.git
cd marko
npm install

# 启动 Web 开发服务器 http://localhost:3000（`dev:web` 为等效别名）
npm run dev

# 启动 Electron 桌面端开发环境
npm run dev:electron

# 启动产品门户与使用手册开发服务器 http://localhost:3001
npm run docs:dev
```

### 构建与校验

```bash
# 校验渲染层（tsconfig.json）与 Electron 主进程（tsconfig.electron.json）类型
npm run lint

# 构建 Web 产物（`vite build`）或执行 类型校验 + 构建（`build:web`）
npm run build
npm run build:web

# 构建产品门户与手册至 docs/dist/
npm run docs:build

# 本地预览已构建的 Web 版或门户站点
npm run preview
npm run docs:preview

# 构建 Electron 主进程与 preload 脚本至 dist-electron/
npm run build:main

# 生成应用图标、NSIS 安装器位图与默认 build/installer.nsh（如缺失）
npm run build:icons
```

### 桌面端打包发布

*（桌面端专用包 `electron` 与 `electron-builder` 会在执行 `dev:electron`、`package:*` 或 `npm run setup:desktop` 时按需自动安装，保持日常 Web 与门户开发的轻量安装速度。）*

```bash
# 标准安装包输出（release/）—— 自动匹配当前系统或指定平台
npm run package:electron
npm run package:electron:win
npm run package:electron:mac
npm run package:electron:linux

# 独立安装器输出（release/installer/）—— NSIS / DMG / AppImage & deb
npm run package:installer
npm run package:installer:win
npm run package:installer:mac
npm run package:installer:linux

# 免下载 @electron/get 的 Windows 绿色便携版打包（输出至 release/）
npm run package:portable
```

---

## 默认快捷键

*（以下 `Ctrl` 组合在 macOS 下对应 `Cmd`，所有快捷键均可在 **偏好设置 → 快捷键** 中自定义。）*

| 功能 | 快捷键 | 功能 | 快捷键 |
| :--- | :--- | :--- | :--- |
| 显示/隐藏侧边栏 | `Ctrl+B` | 切换实时预览 / 源码模式 | `Ctrl+E` |
| 新建 / 打开 / 保存 / 另存为 | `Ctrl+N` / `O` / `S` / `Ctrl+Shift+S` | 查找 / 快速打开 / 偏好设置 | `Ctrl+F` / `Ctrl+P` / `Ctrl+,` |
| 加粗 / 斜体 / 下划线 | `Ctrl+Shift+B` / `I` / `U` | 高亮 / 删除线 | `Ctrl+Shift+H` / `Ctrl+Shift+X` |
| 上标 / 下标 | `Ctrl+Shift+P` / `Ctrl+Shift+D` | 行内代码 / 行内公式 | `Ctrl+Shift+C` / `Ctrl+Shift+M` |
| 链接 / 图片 / 清除格式 | `Ctrl+Shift+K` / `G` / `R` | 标题升一级 / 降一级 | `Ctrl+=` / `Ctrl+-` |
| 代码块 / 表格 / 引用 | `Ctrl+Shift+O` / `T` / `Q` | 公式块 / HTML 块 | `Ctrl+Alt+N` / `Ctrl+Alt+H` |
| 任务 / 有序 / 无序列表 | `Ctrl+Alt+X` / `Ctrl+G` / `Ctrl+H` | 宽松列表 / 分割线 / Front Matter | `Ctrl+Alt+L` / `Ctrl+Shift+L` / `Ctrl+Alt+Y` |

---

## 项目结构

```text
├── build/                          # 应用图标、NSIS 位图资源与 installer.nsh
├── docs/                           # 中/英/日三语产品门户与轻量使用手册（marko-portal）
│   ├── content/                    # Markdown 手册正文（zh-CN/、en/、ja/）
│   └── src/                        # 门户页面、实时演示、i18n、Markdown 渲染与交互实验室
├── electron/                       # Electron 主进程（托盘、IPC、PDF 导出、marko-local://）与 preload 桥接
├── scripts/                        # 开发启动器、esbuild 打包脚本、图标生成与便携版打包脚本
├── src/
│   ├── assets/                     # 蓝色墨水小精灵高分形象图（marko-mascot.png）
│   ├── components/                 # 标题栏、活动栏、侧边栏、大纲树、QuickOpen、关于与偏好设置界面
│   ├── data/                       # 内置欢迎文档与示例模板
│   ├── editor/                     # CodeMirror 初始化、原子排版命令、主题与实时预览扩展
│   ├── i18n/                       # 英文、简体中文、日文界面词典
│   ├── services/                   # 主题系统、偏好持久化、HTML 导出、意见反馈与平台适配桥接
│   ├── stores/                     # 响应式文档、工作区、会话与大纲状态仓库
│   └── styles/                     # 主题 CSS Token、Tailwind v4 映射、滚动条、形象与编辑器样式
├── ARCHITECTURE_GUIDE.md           # 详细工程架构与维护指南
├── LICENSE                         # Marko 个人免费许可协议（禁止商用与二次分发）
├── electron-builder.json           # 桌面端标准构建配置（输出至 release/）
├── electron-builder.installer.json # 安装包构建配置（输出至 release/installer/）
└── package.json
```

---

## 文档导航

- **工程架构与维护指南**：请参阅 [`ARCHITECTURE_GUIDE.md`](./ARCHITECTURE_GUIDE.md)，了解多进程职责边界、CodeMirror 6 `StateField` / `ViewPlugin` 渲染原理、偏好设置与主题 Token、PDF/HTML 导出管线及桌面端打包脚本说明。
- **产品门户与使用手册**：运行 `npm run docs:dev`（或使用 `npm run docs:build` 构建静态资源）即可浏览 [`docs/`](./docs/) 下的三语门户与交互式使用手册。

---

## 支持与交流

- **项目仓库**：[github.com/elvix-lab/marko](https://github.com/elvix-lab/marko)
- **支持开发**：[爱发电主页](https://afdian.com/a/marko-app) *（个人免费使用，随缘支持）*
- **交流与反馈**：欢迎通过邮箱 [elwin0204@gmail.com](mailto:elwin0204@gmail.com) 交流使用体验、提交建议或反馈问题；如需加入微信交流群，来信说明「Marko 交流群」即可，我会尽快为你发送入群方式。

---

## 许可协议

**Marko Personal Free License（个人免费许可协议 · 禁止商用与二次分发）** —— 完整中英文条款（具有同等效力）请参阅 [`LICENSE`](./LICENSE)。

- **个人免费使用**：任何个人均可免费下载、安装并使用 Marko 进行个人学习、日常写作、笔记记录与非营利个人项目。欢迎随时通过邮箱（`elwin0204@gmail.com`）反馈建议或随缘支持。
- **使用限制**：未经作者 **Elwin** 事先书面授权，禁止用于任何商业用途、付费转售、闭源商业化、SaaS 托管服务、捆绑推广、企业内部分发以及改名二次分发。
- **品牌与知识产权归属**：**Marko** 名称、圆角 M 品牌徽标以及蓝色墨水小精灵（**Marko Inkdrop**）形象美术作品的全部知识产权归 **Elwin** 独家所有。
