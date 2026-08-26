# DAD-Tree 🌲

A lightweight, zero-dependency browser tool to drag, drop, and format raw download/mirror links into elegant, publication-ready Markdown release trees.

---

## ✨ Features

- **🖱️ Drag & Drop Intake**: Drop raw text, mixed notes, or batches of URLs straight into the browser window.
- **🔍 Smart URL Extraction**: Automatically extracts clean URLs with regex, ignoring extraneous whitespace or punctuation.
- **🏷️ Domain & Platform Detection**: Identifies hosting platforms (MediaFire, Pixeldrain, Mega, Rootz, VikingFile, Google Drive, Gofile, etc.) and falls back to clean domain names for unknown hosts.
- **🎨 160+ Curated Emoji Pool**: Randomly assigns a unique, eye-catching icon to each platform per export.
- **🌲 Unicode Tree Structure**: Formats links cleanly using `├─` and `╰─` branches.
  - **Single link**: Formatted as `╰─ [Archive](URL)`
  - **Multi-part links**: Formatted as `├─ [Part 1](URL)`, `├─ [Part 2](URL)`, ..., `╰─ [Part N](URL)`
- **📐 1-10 Box Sizing Slider**: Adjust the UI size from `1` (compact) to `10` (extra large) with a single CSS property.
- **📥 Direct Markdown Export**: Saves results directly as `mirrors.md`.
- **⚡ 100% Offline & Client-Side**: No servers, no tracking, no dependencies. Runs entirely in your browser.

---

## 🚀 Quick Start

1. Open `draggerui-text.html` in any web browser.
2. Drag and drop text containing URLs into the drop area.
3. Click **"Save to File"** to download the formatted `mirrors.md`.

---

## 📋 Example

### Raw Input Dropped:
```text
https://rootz.cc/part1
https://rootz.cc/part2
https://rootz.cc/part3
https://pixeldrain.com/u/abc123
https://mediafire.com/file/xyz
```

### Formatted Output (`mirrors.md`):
```markdown
🔶 **ROOTZ**
├─ [Part 1](https://rootz.cc/part1)
├─ [Part 2](https://rootz.cc/part2)
╰─ [Part 3](https://rootz.cc/part3)

💠 **PIXELDRAIN**
╰─ [Archive](https://pixeldrain.com/u/abc123)

🔥 **MEDIAFIRE**
╰─ [Archive](https://mediafire.com/file/xyz)
```

---

## ⚙️ Customization

### Adjusting UI Box Size
Open `draggerui-text.html` and change the `--BOX_SIZE` variable near line 13:

```css
:root {
    --BOX_SIZE: 5; /* Enter a number from 1 (Compact) to 10 (Extra Large) */
}
```

The drop zone expands or contracts smoothly, and the Save button reposition itself automatically.

---

## 📁 Repository Structure

```
DAD-Tree/
├── draggerui-text.html    # Main single-file web app
├── PROJECT_CONTEXT.md     # In-depth architectural documentation
├── README.md              # Project overview and quick start guide
└── To Add.md              # Formatting and styling specification
```
