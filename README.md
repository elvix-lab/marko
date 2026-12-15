# Marko

**English** | [简体中文](./README_CN.md)

A lightweight, distraction-free **Live Preview** Markdown editor built with **SolidJS**, **CodeMirror 6**, **Tailwind CSS**, and **Electron**.

Marko runs seamlessly in both modern browsers (via the File System Access API & IndexedDB handle persistence) and as a cross-platform desktop app (Windows / macOS / Linux), accompanied by a trilingual Product Portal & interactive User Guide under [`docs/`](./docs/).

![Marko — Write light, preview right](./public/og-cover.jpg)

---

## Why Marko?

| Dimension | Marko | Typical Split-Pane / Subscription Editors |
| :--- | :--- | :--- |
| **Writing Flow** | Single-sheet inline Live Preview, instant `Ctrl+E` source toggle | Dual-pane split clutter or rigid WYSIWYG lock-in |
| **Files & Privacy** | Plain local `.md` folders, zero account or cloud lock-in | Proprietary vault, cloud account, or forced sync |
| **PDF & HTML Output** | Full-bleed theme backgrounds, safe margins, self-contained HTML | White borders on dark themes or manual CSS tweaking |
| **Personal License** | Free for personal study & writing, all features unlocked | Paid seat licenses or recurring subscription paywalls |

---

## Key Features

- **Cursor-Aware Live Preview**: Renders headings, emphasis, highlights, underlines, super/subscripts, `<kbd>` keys, inline code, inline/block math, theme-adaptive Mermaid diagrams, task checkboxes, blockquotes, links, local/remote images, and aligned GFM tables directly in place—revealing raw syntax only when the caret enters a span. Press `Ctrl+E` (or `Cmd+E` on macOS) or click the status bar mode button to switch to plain Source Mode anytime.
- **Rich Formatting & Paragraph Commands**: Complete **Format** (Bold, Italic, Underline, Superscript, Subscript, Highlight, Inline Code/Math, Strikethrough, Link, Image, Clear Formatting) and **Paragraph** (H1–H6, level up/down, Table, Code Block, Blockquote, Math/HTML Block, Ordered/Unordered/Task Lists, Loose List toggle, Horizontal Rule, YAML Front Matter) menus, plus a **floating selection toolbar** and multi-line/block-prefix-preserving formatting.
- **Code, Mathematics & Diagrams**: On-demand syntax highlighting across 30+ languages inside fenced code blocks, inline (`$...$`) and display (`$$...$$`) equations via **KaTeX**, and lazy-loaded **Mermaid** diagrams styled with the active theme palette.
- **Activity Bar, Workspace Explorer & Outline Tree**: Slim IDE-style Activity Bar switching a collapsible, resizable sidebar with a lazy-loaded local folder/file explorer (context menu for create/rename/trash/reveal) and a live, filterable, scroll-synced heading **Outline** tree.
- **Find & Replace and Quick Open**: Document-wide Find & Replace bar (`Ctrl+F` / `Cmd+F`) with case sensitivity and match navigation, plus a `Quick Open` palette (`Ctrl+P` / `Cmd+P`) across recent and workspace files.
- **Themes, Typography & Modular Preferences**: 6 curated theme families with paired Light & Dark schemes (**12 themes** total: Marko, GitHub, Catppuccin, Nord, Gruvbox, Solarized) previewed with theme-accurate 4×4 color swatches, circular View Transition reveal, System mode sync, configurable editor font size, writing width (`700px` / `960px` / `100%`), reading font (`Sans` / `Serif` / `Mono`), line spacing, auto-save, session restore, minimize-to-tray (desktop), customizable hotkeys, **English / 简体中文 / 日本語** UI localization, and pre-filled feedback email launch.
- **Print-Ready HTML & PDF Export**: Exports self-contained styled HTML (with KaTeX math, `highlight.js` code blocks, and pre-rendered Mermaid SVGs) and formatted **PDF** documents (`File → Export HTML / Export PDF`) with **White / Theme** color mode (full-bleed edge-to-edge background on dark/tinted themes), **A4 / Letter** paper size, **Compact / Normal / Wide** margins, and independent optional header & footer page numbers (`1 / 8`).
- **Product Portal & Interactive Guide (`docs/`)**: Trilingual (`简体中文` / `English` / `日本語`) showcase site and 4-chapter interactive guide reusing Marko's theme tokens, live preview demo, circular theme ripple showcase, PDF flow preview, and OS-aware shortcut explorer.

---

## Tech Stack

- **UI & State**: SolidJS, Lucide SVG Icons, `@solid-primitives/i18n`
- **Editor Engine**: CodeMirror 6 (`@codemirror/lang-markdown`, `@codemirror/lang-yaml`, `@lezer/markdown`, code-split language modes)
- **Rendering & Export**: KaTeX, Mermaid, highlight.js, Tailwind CSS v4
- **Build & Desktop**: Vite, TypeScript, Electron, `esbuild`, `electron-builder`

---

## Quick Start

### Prerequisites

- **Node.js** 20+ and **npm**

### Install & Run

```bash
# Clone the repository and install dependencies
git clone https://github.com/elvix-lab/marko.git
cd marko
npm install

# Start Web dev server at http://localhost:3000 (`dev:web` is an alias)
npm run dev

# Start Desktop (Electron) dev environment
npm run dev:electron

# Start Product Portal & User Guide dev server at http://localhost:3001
npm run docs:dev
```

### Build & Verify

```bash
# Type-check renderer (tsconfig.json) & Electron (tsconfig.electron.json)
npm run lint

# Build web bundle (`vite build`) or type-check + build (`build:web`)
npm run build
npm run build:web

# Build Product Portal & User Guide into docs/dist/
npm run docs:build

# Preview built web bundle or docs portal locally
npm run preview
npm run docs:preview

# Build Electron main & preload bundles into dist-electron/
npm run build:main

# Generate app icons, NSIS BMP assets, and default build/installer.nsh (if missing)
npm run build:icons
```

### Package Desktop Releases

*(Desktop-only packages `electron` and `electron-builder` are installed automatically on demand when running `dev:electron`, `package:*`, or `npm run setup:desktop`, keeping default web/portal installs fast.)*

```bash
# Standard packages (release/) — current OS or explicit target platform
npm run package:electron
npm run package:electron:win
npm run package:electron:mac
npm run package:electron:linux

# Dedicated installers (release/installer/) — NSIS / DMG / AppImage & deb
npm run package:installer
npm run package:installer:win
npm run package:installer:mac
npm run package:installer:linux

# Offline Windows portable package (release/) without @electron/get download
npm run package:portable
```

---

## Default Shortcuts

*(All `Ctrl` bindings accept `Cmd` on macOS and can be customized in **Preferences → Hotkeys**.)*

| Action | Shortcut | Action | Shortcut |
| :--- | :--- | :--- | :--- |
| Toggle Sidebar | `Ctrl+B` | Toggle Live / Source Mode | `Ctrl+E` |
| New / Open / Save / Save As | `Ctrl+N` / `O` / `S` / `Ctrl+Shift+S` | Find / Quick Open / Preferences | `Ctrl+F` / `Ctrl+P` / `Ctrl+,` |
| Bold / Italic / Underline | `Ctrl+Shift+B` / `I` / `U` | Highlight / Strikethrough | `Ctrl+Shift+H` / `Ctrl+Shift+X` |
| Superscript / Subscript | `Ctrl+Shift+P` / `Ctrl+Shift+D` | Inline Code / Inline Math | `Ctrl+Shift+C` / `Ctrl+Shift+M` |
| Link / Image / Clear Format | `Ctrl+Shift+K` / `G` / `R` | Heading Level Up / Down | `Ctrl+=` / `Ctrl+-` |
| Code Block / Table / Quote | `Ctrl+Shift+O` / `T` / `Q` | Math Block / HTML Block | `Ctrl+Alt+N` / `Ctrl+Alt+H` |
| Task / Ordered / Bullet List | `Ctrl+Alt+X` / `Ctrl+G` / `Ctrl+H` | Loose List / Rule / Front Matter | `Ctrl+Alt+L` / `Ctrl+Shift+L` / `Ctrl+Alt+Y` |

---

## Project Structure

```text
├── build/                          # Generated icons, NSIS BMP assets & installer.nsh
├── docs/                           # Trilingual Product Portal & Lightweight User Guide (`marko-portal`)
│   ├── content/                    # Markdown chapters (`zh-CN/`, `en/`, `ja/`)
│   └── src/                        # Portal UI, live demos, i18n, Markdown renderer & interactive labs
├── electron/                       # Electron main process (tray, IPC, PDF, marko-local://) & preload bridge
├── scripts/                        # Dev launcher, esbuild Electron packager, icon generator & portable packager
├── src/
│   ├── assets/                     # High-resolution Marko Inkdrop mascot artwork (`marko-mascot.png`)
│   ├── components/                 # Titlebar, ActivityBar, Sidebar, Outline tree, QuickOpen, About & Preferences UI
│   ├── data/                       # Built-in welcome & template documents
│   ├── editor/                     # CodeMirror setup, atomic formatting commands, theme & Live Preview extensions
│   ├── i18n/                       # English, Simplified Chinese & Japanese dictionaries
│   ├── services/                   # Theme system, preferences persistence, HTML export, feedback & platform bridge
│   ├── stores/                     # Reactive document, workspace, session & outline store
│   └── styles/                     # Theme tokens, Tailwind CSS v4 mappings, scrollbar, mascot & editor CSS
├── ARCHITECTURE_GUIDE.md           # Detailed engineering architecture & maintenance guide
├── LICENSE                         # Marko Personal Free License (Non-Commercial & No Redistribution)
├── electron-builder.json           # Standard desktop build config (outputs to release/)
├── electron-builder.installer.json # Installer build config (outputs to release/installer/)
└── package.json
```

---

## Documentation

- **Engineering Architecture & Maintenance Guide**: See [`ARCHITECTURE_GUIDE.md`](./ARCHITECTURE_GUIDE.md) for a comprehensive breakdown of multi-process boundaries, CodeMirror 6 `StateField` / `ViewPlugin` architecture, preference & theme token design, PDF/HTML export pipeline, Portal integration, and packaging scripts.
- **Product Portal & User Guide**: Run `npm run docs:dev` (or build static assets with `npm run docs:build`) to launch the trilingual website and interactive user guide under [`docs/`](./docs/).

---

## Support & Community

- **Repository**: [github.com/elvix-lab/marko](https://github.com/elvix-lab/marko)
- **Support Development**: [Afdian](https://afdian.com/a/marko-app) *(free for personal use, voluntary support welcome)*
- **Community & Feedback**: Email [elwin0204@gmail.com](mailto:elwin0204@gmail.com) for feature requests, bug reports, or to request an invite to the WeChat user group (mention `"Marko 交流群"` in your message).

---

## License

**Marko Personal Free License (Non-Commercial & No Redistribution)** — see [`LICENSE`](./LICENSE) for full bilingual terms (Chinese & English).

- **Personal Free Use**: Individuals may freely download, install, and use Marko for personal study, writing, note-taking, and non-profit personal projects. Feedback and voluntary support are always welcome (`elwin0204@gmail.com`).
- **Restrictions**: Commercial use, paid resale, closed-source monetization, SaaS hosting, bundled promotion, enterprise redistribution, and public rebranding or redistribution without prior written authorization from **Elwin** are prohibited.
- **Brand & IP Ownership**: All rights to the **Marko** name, rounded M-tile brand mark, and Blue Inkdrop mascot (**Marko Inkdrop**) artwork remain the exclusive property of **Elwin**.
