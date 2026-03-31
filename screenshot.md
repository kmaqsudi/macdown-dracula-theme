
# Dracula Theme for MacDown

> A dark Markdown editing experience using the full **Dracula color palette** — for both the editor and preview panes.

---

## Features

- 🟣 **Purple** headings
- 🟢 `Green` inline and block code
- 🟠 **Bold** text in orange
- 🟡 *Italic* text in yellow
- 🩷 Pink list markers
- 🔵 Cyan hyperlinks

---

## Installation

### Editor Theme

1. Go to **MacDown → Preferences → Editor** and press **Reveal**
2. Copy `Dracula.style` into the `Themes` directory
3. Press **Reload** then select **Dracula** from the Theme dropdown

### Preview Theme

1. Copy `dracula.css` into `~/Library/Application Support/MacDown/Styles/`
2. Go to **MacDown → Preferences → Rendering**
3. Select **dracula** from the CSS dropdown

---

## Code Blocks

### Bash

```bash
# Install the Dracula preview theme
STYLES=~/Library/Application\ Support/MacDown/Styles
cp dracula.css "$STYLES"
echo "Theme installed — restart MacDown and select 'dracula' in Preferences > Rendering"
```

### Python

```python
def dracula_palette() -> dict:
    """Return the full Dracula color palette."""
    return {
        "background": "#282a36",
        "foreground": "#f8f8f2",
        "purple":     "#bd93f9",
        "cyan":       "#8be9fd",
        "green":      "#50fa7b",
        "orange":     "#ffb86c",
        "pink":       "#ff79c6",
    }

for name, hex_val in dracula_palette().items():
    print(f"{name:<12} {hex_val}")
```

### YAML

```yaml
theme:
  name: Dracula
  editor: Dracula.style
  preview: dracula.css
  colors:
    background: "#282a36"
    foreground: "#f8f8f2"
    purple:     "#bd93f9"
    cyan:       "#8be9fd"
    green:      "#50fa7b"
```

---

## Architecture Diagram

```mermaid
flowchart LR
    MD["📝 Markdown File"] --> MacDown["MacDown 3000"]
    MacDown --> Editor["✏️ Editor — Dracula.style"]
    MacDown --> Preview["👁 Preview — dracula.css"]
    Preview --> H["🟣 Purple Headings"]
    Preview --> C["🟢 Green Code"]
    Preview --> L["🔵 Cyan Links"]
    Preview --> B["🟠 Orange Bold"]
```

---

## Color Palette

| Element      | Color   | Hex       |
|--------------|---------|-----------|
| Background   | Dark    | `#282a36` |
| Headings     | Purple  | `#bd93f9` |
| Code         | Green   | `#50fa7b` |
| Links        | Cyan    | `#8be9fd` |
| **Bold**     | Orange  | `#ffb86c` |
| *Italic*     | Yellow  | `#f1fa8c` |
| List markers | Pink    | `#ff79c6` |
| Comments     | Muted   | `#6272a4` |

---

## Blockquote

> *"Any fool can write code that a computer can understand.*
> *Good programmers write code that humans can understand."*
> — Martin Fowler

---

## Task List

- [x] Install `Dracula.style` editor theme
- [x] Install `dracula.css` preview theme
- [x] Enable Jekyll front-matter detection
- [x] Enable syntax highlighting in fenced code blocks
- [ ] Take a screenshot for the README
