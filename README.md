# Nord Light Theme for Kitty

A light theme for the [Kitty](https://sw.kovidgoyal.net/kitty/) terminal based on the [Nord](https://www.nordtheme.com/) color palette, adapted for light backgrounds.

## Installation

1. Copy or symlink `themes/nord-light.conf` into your Kitty config directory:

   ```bash
   ln -s "$(pwd)/themes/nord-light.conf" ~/.config/kitty/nord-light.conf
   ```

2. Include it from `kitty.conf`:

   ```conf
   include nord-light.conf
   ```

3. Reload the config (`ctrl+shift+f5`) or restart Kitty.

### Switching between Nord and Nord Light

Kitty resolves `include` at startup, so to switch themes just point the `include` line at `nord.conf` (dark) or `nord-light.conf`, then reload. If you use `kitty +kitten themes` to manage themes, you can instead place this file under `~/.config/kitty/themes/` and select "Nord Light" from that picker.

## Project Structure

```
nord-light-kitty/
├── themes/
│   └── nord-light.conf   # Kitty color scheme
├── LICENSE
└── README.md
```

## Color Palette

### Base Colors (Nord Snow Storm)

These colors are used for backgrounds and UI elements:

| Name | Hex | Usage |
|------|-----|-------|
| Nord 4 | `#D8DEE9` | Selection background |
| Nord 5 | `#E5E9F0` | ANSI white |
| Nord 6 | `#ECEFF4` | Main background |

### Text Colors (Nord Polar Night)

| Name | Hex | Usage |
|------|-----|-------|
| Nord 0 | `#2E3440` | Foreground, cursor, selection foreground |
| Nord 1 | `#3B4252` | ANSI black |
| Nord 3 | `#4C566A` | ANSI bright black |

### Accent Colors Comparison

The original Nord accent colors are designed for dark backgrounds. For the light theme, we darkened the "regular" ANSI slots significantly to ensure proper contrast and readability, while the "bright" ANSI slots keep the original, more vivid Nord tones — matching the convention used in the [VS Code](https://github.com/nord-light/vscode) and [JetBrains](https://github.com/nord-light/jetbrains) ports.

| Element | Original Nord | Nord Light | Description |
|---------|---------------|------------|-------------|
| Functions / cyan | `#88C0D0` (nord8) | `#0D7D8C` | Regular cyan |
| Tags / blue | `#5E81AC` (nord10) | `#3B5E85` | Regular blue |
| Strings / green | `#A3BE8C` (nord14) | `#6B8B4F` | Regular green |
| Numbers / magenta | `#B48EAD` (nord15) | `#8B5E84` | Regular magenta |
| Constants / yellow | `#EBCB8B` (nord13) | `#B8941E` | Regular yellow |
| Errors / red | `#BF616A` (nord11) | `#BF616A` | Regular + bright red (unchanged) |

### Color Rationale

- **Darkening factor:** ~25-40% darker than original Nord colors
- **Saturation:** Maintained or slightly increased for vibrancy
- **Contrast ratio:** All colors meet WCAG AA standards against `#ECEFF4` background

## Credits

- Based on [Nord Theme](https://www.nordtheme.com/) by [Sven Greb](https://github.com/svengreb)
- JetBrains version: [nord-light/jetbrains](https://github.com/nord-light/jetbrains)
- Visual Studio Code version: [nord-light/vscode](https://github.com/nord-light/vscode)

## License

MIT License

## Author

Created by [Vincenzo Petrucci](https://nahi.me/) ([@nahime0](https://github.com/nahime0)) as part of [Illegal Studio](https://illegal.studio/).
