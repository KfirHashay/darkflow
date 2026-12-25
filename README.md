# Darkflow - Teal Dark Theme

A sleek, modern dark theme for VS Code with **teal accents**, **vibrant bracket colorization**, and **comprehensive syntax highlighting**. Darkflow brings your code to life with carefully curated colors that enhance readability while maintaining visual harmony.

![Darkflow Theme Preview](https://raw.githubusercontent.com/KfirHashay/darkflow/master/preview.png)

## ✨ Features

### 🎨 Beautiful Color Palette

-   **Primary Accent**: Teal for buttons (`#0f766e`), focus and active states (`#14b8a6`), and links (`#76c7c0`)
-   **Soft Purple**: Elegant purple (`#bc9abc`) for secondary accents
-   **Dark Backgrounds**: Blue-tinted dark grays that keep the code in focus
-   **Vibrant Syntax Colors**: Each language element has been thoughtfully colored

### 🌈 Advanced Bracket Colorization

Six distinct, harmonious colors for bracket pairs:

-   **Teal** (`#76c7c0`)
-   **Purple** (`#8b7cf0`)
-   **Warm Yellow** (`#f5c542`)
-   **Lavender** (`#a29bfe`)
-   **Soft Orange** (`#f08a5d`)
-   **Light Lime** (`#d9f99d`)

### 📝 Comprehensive Syntax Highlighting

Optimized for:

-   **JavaScript/TypeScript** - Enhanced JSX/TSX support with distinct component colors
-   **React** - Component tags stand out with a unique cyan
-   **Python** - Decorators, magic methods, and self highlighting
-   **CSS/SCSS** - Beautiful property and value colors
-   **Markdown** - Clear headings, code, and links
-   **JSON** - Easy-to-read key-value pairs
-   **HTML/XML** - Distinct tags and attributes

### 💡 Enhanced Developer Experience

-   **Readable Comments**: Soft green comments that don't distract
-   **Clear Variables**: Light cyan for easy identification
-   **Distinct Functions**: Yellow function names that pop
-   **Type Safety**: Teal class/type names for TypeScript lovers
-   **Git Integration**: Color-coded file decorations
-   **Terminal**: Carefully chosen ANSI colors

## 🚀 Installation

### From VS Code Marketplace

1. Open **Extensions** sidebar (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **"Darkflow"**
3. Click **Install**
4. Click **Set Color Theme** or press `Ctrl+K Ctrl+T` and select **Darkflow**

### Manual Installation

1. Download the `.vsix` file from [releases](https://github.com/KfirHashay/darkflow/releases)
2. Open VS Code
3. Go to Extensions (`Ctrl+Shift+X`)
4. Click the `...` menu → **Install from VSIX**
5. Select the downloaded file

### From Source

```bash
git clone https://github.com/KfirHashay/darkflow.git
cd darkflow
code --install-extension .
```

## 🎯 Recommended Settings

For the best experience, add these to your `settings.json`:

```json
{
    // Enable bracket pair colorization
    "editor.bracketPairColorization.enabled": true,

    // Enable bracket pair guides
    "editor.guides.bracketPairs": "active",

    // Enable indent guides
    "editor.guides.indentation": true,
    "editor.guides.highlightActiveIndentation": true,

    // Better cursor
    "editor.cursorBlinking": "phase",
    "editor.cursorSmoothCaretAnimation": "on",

    // Optional: Use a nice font with ligatures
    "editor.fontFamily": "Fira Code, Cascadia Code, JetBrains Mono, Consolas, monospace",
    "editor.fontLigatures": true
}
```

## 📸 Screenshots

### JavaScript/TypeScript

![JavaScript Screenshot](https://raw.githubusercontent.com/KfirHashay/darkflow/master/screenshots/javascript.png)

### React/JSX

![React Screenshot](https://raw.githubusercontent.com/KfirHashay/darkflow/master/screenshots/react.png)

### Python

![Python Screenshot](https://raw.githubusercontent.com/KfirHashay/darkflow/master/screenshots/python.png)

### JSON

![JSON Screenshot](https://raw.githubusercontent.com/KfirHashay/darkflow/master/screenshots/json.png)

## 🎨 Color Reference

### Primary Colors

| Use Case           | Color                                                           | Hex       |
| ------------------ | --------------------------------------------------------------- | --------- |
| Accent, Buttons    | ![#0f766e](https://via.placeholder.com/15/0f766e/000000?text=+) | `#0f766e` |
| Accent, Focus      | ![#14b8a6](https://via.placeholder.com/15/14b8a6/000000?text=+) | `#14b8a6` |
| Accent, Links      | ![#76c7c0](https://via.placeholder.com/15/76c7c0/000000?text=+) | `#76c7c0` |
| Secondary Accent   | ![#bc9abc](https://via.placeholder.com/15/bc9abc/000000?text=+) | `#bc9abc` |
| Editor Background  | ![#1e2428](https://via.placeholder.com/15/1e2428/000000?text=+) | `#1e2428` |
| Sidebar Background | ![#0d1216](https://via.placeholder.com/15/0d1216/000000?text=+) | `#0d1216` |

### Syntax Colors

| Element       | Color                                                           | Hex       |
| ------------- | --------------------------------------------------------------- | --------- |
| Comments      | ![#7aae65](https://via.placeholder.com/15/7aae65/000000?text=+) | `#7aae65` |
| Strings       | ![#ce9178](https://via.placeholder.com/15/ce9178/000000?text=+) | `#ce9178` |
| Keywords      | ![#c586c0](https://via.placeholder.com/15/c586c0/000000?text=+) | `#c586c0` |
| Functions     | ![#dcdcaa](https://via.placeholder.com/15/dcdcaa/000000?text=+) | `#dcdcaa` |
| Classes/Types | ![#4ec9b0](https://via.placeholder.com/15/4ec9b0/000000?text=+) | `#4ec9b0` |
| Variables     | ![#9cdcfe](https://via.placeholder.com/15/9cdcfe/000000?text=+) | `#9cdcfe` |
| Numbers       | ![#b5cea8](https://via.placeholder.com/15/b5cea8/000000?text=+) | `#b5cea8` |

## 🔧 Customization

You can customize any color in your `settings.json`:

```json
{
    "workbench.colorCustomizations": {
        "[Darkflow]": {
            "editor.background": "#1a1a1a",
            "activityBar.background": "#000000"
        }
    },
    "editor.tokenColorCustomizations": {
        "[Darkflow]": {
            "comments": "#88bb88"
        }
    }
}
```

## 🤝 Contributing

Found a bug or have a suggestion? Please [open an issue](https://github.com/KfirHashay/darkflow/issues) or submit a pull request!

## 📜 License

MIT © [Kfir Hashay](https://github.com/KfirHashay)

## 🙏 Acknowledgments

-   Inspired by **VS Code's Default Dark Modern** theme
-   Color palette influenced by modern design systems
-   Built with love for developers who care about aesthetics

---

**Enjoy coding with Darkflow!** If you like this theme, please ⭐ star the repo and share it with your friends!
