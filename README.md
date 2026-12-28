# Marko

**English** | [简体中文](./README_CN.md)

A lightweight, distraction-free **Live Preview** Markdown editor. Works seamlessly as a cross-platform desktop app (Windows / macOS / Linux) and directly over local `.md` folders in modern browsers—no account, no cloud lock-in.

[Portal & User Guide](https://elvix-lab.github.io/marko/) · [Download Desktop App](#download--usage) · [Sponsor on Afdian](https://afdian.com/a/elvix-lab)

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

## Key Capabilities

- **Cursor-Aware Live Preview**: Renders headings, emphasis, highlights, underlines, super/subscripts, `<kbd>` keys, inline code, inline/block math, theme-adaptive Mermaid diagrams, task checkboxes, blockquotes, links, images, and aligned GFM tables directly in place—revealing raw syntax only when the caret enters a span. Press `Ctrl+E` (or `Cmd+E` on macOS) or click the status bar mode button to switch to plain Source Mode anytime.
- **Rich Formatting & Paragraph Commands**: Complete **Format** and **Paragraph** menus plus a **floating selection toolbar** with multi-line/block-prefix-preserving formatting (including tables, code blocks, math blocks, HTML blocks, ordered/unordered/task lists, loose-list toggles, horizontal rules, and YAML Front Matter).
- **Code Highlighting, Math & Diagrams**: On-demand syntax highlighting for 40+ languages inside fenced code blocks, inline (`$...$`) and display (`$$...$$`) equations via **KaTeX**, and theme-adaptive **Mermaid** diagrams with automatic fallback normalization for common `requirementDiagram` keyword variants.
- **Workspace Explorer, Outline & Quick Open**: Slim Activity Bar switching a collapsible, resizable sidebar with multi-file and multi-folder workspace support (removing an entry only hides it from the list without deleting files on disk) and a filterable, scroll-synced **Outline** tree. `Ctrl+F` / `Cmd+F` for Find & Replace, `Ctrl+P` / `Cmd+P` for Quick Open across recent and workspace files.
- **Twelve Editor Themes & Preferences**: 6 curated theme families with paired Light & Dark schemes (**12 editor themes** total: Marko, GitHub, Catppuccin, Nord, Gruvbox, Solarized), System mode sync, configurable font size, writing width (`700px` / `960px` / `100%`), reading font (`Sans` / `Serif` / `Mono`), line spacing, auto-save, session restore, minimize-to-tray (desktop), customizable hotkeys, and **English / 简体中文 / 日本語** UI localization.
- **Print-Ready HTML & PDF Export**: Exports self-contained HTML (with inline KaTeX styles, code highlighting, and pre-rendered Mermaid SVGs) and formatted **PDF** documents with **White / Theme** full-bleed color mode, **A4 / Letter** paper size, **Compact / Normal / Wide** margins, and independent optional header & footer page numbers.
- **Online Portal & User Guide**: Trilingual product site and interactive manual ([elvix-lab.github.io/marko](https://elvix-lab.github.io/marko/)) featuring live preview demos, theme transition showcases, and an OS-aware shortcut explorer. The Four Seasons floral motif ("四时花信") belongs exclusively to the **Portal** and is separate from the 12 editor themes.

---

## Download & Usage

### Desktop Installers

| Platform | Download |
| :--- | :--- |
| **Windows (x64)** | [`Marko-Setup-x64.exe`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-Setup-x64.exe) |
| **macOS (Universal)** | [`Marko-macOS-universal.dmg`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-macOS-universal.dmg) |
| **Linux (AppImage)** | [`Marko-x86_64.AppImage`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-x86_64.AppImage) |
| **Linux (Debian / Ubuntu)** | [`Marko-amd64.deb`](https://github.com/elvix-lab/marko/releases/latest/download/Marko-amd64.deb) |

For past releases and notes, visit [GitHub Releases](https://github.com/elvix-lab/marko/releases).

### Browser & Portal

- Open local `.md` files or folders directly in modern browsers (powered by the File System Access API & IndexedDB handle persistence, with upload/download fallback where unsupported). Due to browser sandboxing, use the desktop app for local relative image paths.
- Product Portal & Interactive User Guide: [https://elvix-lab.github.io/marko/](https://elvix-lab.github.io/marko/)

---

## Default Shortcuts

*(All `Ctrl` bindings accept `Cmd` on macOS. H1–H6 are unbound by default to avoid conflicting with tab switching; every shortcut can be customized in **Preferences → Hotkeys**.)*

| Action | Shortcut | Action | Shortcut |
| :--- | :--- | :--- | :--- |
| Toggle Sidebar | `Ctrl+B` | Toggle Live / Source Mode | `Ctrl+E` |
| New / Open / Save / Save As | `Ctrl+N` / `O` / `S` / `Ctrl+Shift+S` | Find / Quick Open / Preferences | `Ctrl+F` / `Ctrl+P` / `Ctrl+,` |
| Bold / Italic / Underline | `Ctrl+Shift+B` / `I` / `U` | Highlight / Strikethrough | `Ctrl+Shift+H` / `Ctrl+Shift+X` |
| Superscript / Subscript | `Ctrl+Shift+P` / `Ctrl+Shift+D` | Inline Code / Inline Math | `Ctrl+Shift+C` / `Ctrl+Shift+M` |
| Link / Image / Clear Format | `Ctrl+Shift+K` / `G` / `R` | Heading Level Up / Down | `Ctrl+=` / `Ctrl+-` |
| Code Block / Table / Quote | `Ctrl+Shift+O` / `T` / `Q` | Math Block / HTML Block | `Ctrl+Alt+N` / `Ctrl+Alt+H` |
| Task / Ordered / Bullet List | `Ctrl+Alt+X` / `Ctrl+G` / `Ctrl+H` | Loose List / Paragraph | `Ctrl+Alt+L` / `Ctrl+Shift+0` |
| Horizontal Rule / Front Matter | `Ctrl+Shift+L` / `Ctrl+Alt+Y` | — | — |

---

## Documentation

- **Product Portal & Interactive User Guide**: [https://elvix-lab.github.io/marko/](https://elvix-lab.github.io/marko/)
- **Engineering Architecture & Maintenance Guide (Developers)**: See [`ARCHITECTURE_GUIDE.md`](./ARCHITECTURE_GUIDE.md) for module boundaries, data flow, build/release pipelines, Portal vs. Editor separation, and compatibility/fallback strategies.

---

## Support & Community

- **Repository**: [github.com/elvix-lab/marko](https://github.com/elvix-lab/marko)
- **Sponsor Development**: [Afdian](https://afdian.com/a/elvix-lab) *(free for personal use, voluntary support welcome)*
- **Feedback & Community**: Email [elwin0204@gmail.com](mailto:elwin0204@gmail.com) for feedback, suggestions, bug reports, or an invite to the WeChat user group (mention `"Marko 交流群"` in your message).

---

## License

**Marko Personal Free License (Non-Commercial & No Redistribution)** — see [`LICENSE`](./LICENSE) for full bilingual terms (Chinese & English).

- **Personal Free Use**: Individuals may freely download, install, and use Marko for personal study, writing, note-taking, and non-profit personal projects.
- **Restrictions**: Commercial use, paid resale, closed-source monetization, SaaS hosting, bundled promotion, enterprise redistribution, and public rebranding or redistribution without prior written authorization from **Elwin** are prohibited.
- **Brand & IP Ownership**: All rights to the **Marko** name, rounded M-tile brand mark, and Blue Inkdrop mascot (**Marko Inkdrop**) artwork remain the exclusive property of **Elwin**.
