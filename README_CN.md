# Marko

[English](./README.md) | **简体中文**

轻量、专注的**实时预览（Live Preview）** Markdown 编辑器。支持跨平台桌面端（Windows / macOS / Linux）与现代浏览器本地直连 `.md` 文件夹使用，无需账号、无云端绑定。

[访问在线门户与使用手册](https://elvix-lab.github.io/marko/) · [下载桌面端](#下载与使用) · [支持开发](https://afdian.com/a/elvix-lab)

![Marko — 所写即所见，落笔自成篇](./public/og-cover.jpg)

---

## 为什么选择 Marko？

| 对比维度 | Marko | 常见分栏 / 订阅制工具 |
| :--- | :--- | :--- |
| **书写体验** | 单纸面行内实时预览，`Ctrl+E` 秒切源码 | 左右分栏割裂视线，或无法随时查看原文语法 |
| **文件与隐私** | 直连本地纯正 `.md` 文件夹，零账号与零私有库 | 绑定云端账号、私有数据库或强迫迁移仓库 |
| **排版与导出** | 主题全幅底色无白边 PDF、自动安全距页眉页码与自包含 HTML | 深色导出留白边，或需要手写复杂打印 CSS |
| **个人授权** | 个人学习与日常写作免费使用，核心功能全开放 | 按设备付费激活或持续订阅制门槛 |

---

## 核心能力

- **光标感知实时预览**：在同一纸面上直接渲染标题、加粗/斜体、高亮、下划线、上下标、`<kbd>` 按键、行内代码、行内/块级公式、自适应主题 Mermaid 图表、任务复选框、引用块、链接、图片与自动对齐的 GFM 表格——仅在光标进入对应语法片段时显现原始标记。随时按 `Ctrl+E`（macOS 为 `Cmd+E`）或点击状态栏按钮切换纯源码模式。
- **完备的格式与段落命令**：内置完整的**格式**与**段落**菜单及**选中文字浮动工具栏**，支持多行/段落前缀保持的批量排版（含表格、代码块、公式块、HTML 块、有序/无序/任务列表、宽松列表切换、分割线与 YAML Front Matter）。
- **代码高亮、数学公式与图表**：围栏代码块支持 40+ 常见语言按需高亮；**KaTeX** 渲染行内（`$...$`）与块级（`$$...$$`）公式；**Mermaid** 图表跟随当前主题配色渲染，并内置对 `requirementDiagram` 常见变体关键字的自动兜底兼容。
- **工作区文件树、大纲与快速跳转**：极简活动栏搭配可折叠/调宽侧边栏，支持多单文件与多文件夹共存管理（仅从列表移除不影响磁盘原文件），内置可过滤且滚动同步的文档**大纲**树；`Ctrl+F` / `Cmd+F` 全局查找替换，`Ctrl+P` / `Cmd+P` 快速打开工作区与最近文件。
- **十二套编辑器主题与偏好设置**：6 大主题家族成对浅/深方案（共 **12 套编辑器主题**：Marko、GitHub、Catppuccin、Nord、Gruvbox、Solarized），支持跟随系统深浅色、自定义字号、写作栏宽（`700px` / `960px` / `100%`）、阅读字体（`Sans` / `Serif` / `Mono`）、行高、自动保存、会话恢复、桌面最小化托盘、全快捷键自定义及 **简体中文 / English / 日本語** 三语界面。
- **出版级 HTML 与 PDF 导出**：导出自包含 HTML（内嵌 KaTeX 样式、代码高亮与预渲染 Mermaid SVG）及精致排版 **PDF**，支持 **纯白 / 跟随主题全幅底色**、**A4 / Letter** 纸张、**紧凑 / 标准 / 宽阔**页边距以及独立的页眉与页脚页码。
- **在线门户与使用手册**：三语产品官网与交互式使用手册（[elvix-lab.github.io/marko](https://elvix-lab.github.io/marko/)），包含实时预览演示、主题切换体验与分系统快捷键检索。门户独有的「四时花信」四季背景装饰仅属于官网门户，不会混入编辑器主题。

---

## 下载与使用

### 桌面端安装包

| 平台 | 下载文件 |
| :--- | :--- |
| **Windows (x64)** | [`Marko-Setup-x64.exe`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-Setup-x64.exe) |
| **macOS (Universal)** | [`Marko-macOS-universal.dmg`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-macOS-universal.dmg) |
| **Linux (AppImage)** | [`Marko-x86_64.AppImage`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-x86_64.AppImage) |
| **Linux (Debian / Ubuntu)** | [`Marko-amd64.deb`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-amd64.deb) |

所有历史版本与发行说明请前往 [GitHub Releases](https://github.com/elvix-lab/marko/releases)。

### 浏览器端与门户

- 在现代浏览器中直接打开本地 `.md` 文件或文件夹（基于 File System Access API 与 IndexedDB 句柄持久化，不支持的浏览器自动降级为文件导入/下载）。受浏览器沙箱限制，本地相对路径图片请使用桌面端查看。
- 产品门户与在线使用手册：[https://elvix-lab.github.io/marko/](https://elvix-lab.github.io/marko/)

---

## 默认快捷键

*（以下 `Ctrl` 组合在 macOS 下对应 `Cmd`；H1–H6 默认不设快捷键以避免与标签页切换冲突，所有绑定均可在 **偏好设置 → 快捷键** 中自定义。）*

| 功能 | 快捷键 | 功能 | 快捷键 |
| :--- | :--- | :--- | :--- |
| 显示/隐藏侧边栏 | `Ctrl+B` | 切换实时预览 / 源码模式 | `Ctrl+E` |
| 新建 / 打开 / 保存 / 另存为 | `Ctrl+N` / `O` / `S` / `Ctrl+Shift+S` | 查找 / 快速打开 / 偏好设置 | `Ctrl+F` / `Ctrl+P` / `Ctrl+,` |
| 加粗 / 斜体 / 下划线 | `Ctrl+Shift+B` / `I` / `U` | 高亮 / 删除线 | `Ctrl+Shift+H` / `Ctrl+Shift+X` |
| 上标 / 下标 | `Ctrl+Shift+P` / `Ctrl+Shift+D` | 行内代码 / 行内公式 | `Ctrl+Shift+C` / `Ctrl+Shift+M` |
| 链接 / 图片 / 清除格式 | `Ctrl+Shift+K` / `G` / `R` | 标题升一级 / 降一级 | `Ctrl+=` / `Ctrl+-` |
| 代码块 / 表格 / 引用 | `Ctrl+Shift+O` / `T` / `Q` | 公式块 / HTML 块 | `Ctrl+Alt+N` / `Ctrl+Alt+H` |
| 任务 / 有序 / 无序列表 | `Ctrl+Alt+X` / `Ctrl+G` / `Ctrl+H` | 宽松列表 / 正文段落 | `Ctrl+Alt+L` / `Ctrl+Shift+0` |
| 分割线 / Front Matter | `Ctrl+Shift+L` / `Ctrl+Alt+Y` | — | — |

---

## 文档导航

- **产品门户与交互式使用手册**：[https://elvix-lab.github.io/marko/](https://elvix-lab.github.io/marko/)
- **工程架构与维护指南（开发者）**：请参阅 [`ARCHITECTURE_GUIDE.md`](./ARCHITECTURE_GUIDE.md)，了解模块边界、数据流、构建发布链路、门户与编辑器职责隔离及兼容降级策略。

---

## 支持与交流

- **项目仓库**：[github.com/elvix-lab/marko](https://github.com/elvix-lab/marko)
- **赞助与支持**：[爱发电主页](https://afdian.com/a/elvix-lab) *（个人免费使用，随缘支持）*
- **交流与反馈**：欢迎通过邮箱 [elwin0204@gmail.com](mailto:elwin0204@gmail.com) 交流体验、提交建议或反馈问题；如需加入微信交流群，来信说明「Marko 交流群」即可。

---

## 许可协议

**Marko Personal Free License（个人免费许可协议 · 禁止商用与二次分发）** —— 完整中英文条款（具有同等效力）请参阅 [`LICENSE`](./LICENSE)。

- **个人免费使用**：任何个人均可免费下载、安装并使用 Marko 进行个人学习、日常写作、笔记记录与非营利个人项目。
- **使用限制**：未经作者 **Elwin** 事先书面授权，禁止用于任何商业用途、付费转售、闭源商业化、SaaS 托管服务、捆绑推广、企业内部分发以及改名二次分发。
- **品牌与知识产权归属**：**Marko** 名称、圆角 M 品牌徽标以及蓝色墨水小精灵（**Marko Inkdrop**）形象美术作品的全部知识产权归 **Elwin** 独家所有。
