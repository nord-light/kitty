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
| Nord 5 | `#E5E9F0` | Main background, tab bar |
| — | `#C8D0DA` | Selection background |
| Nord 6 | `#ECEFF4` | Active tab text |

### Text Colors (Nord Polar Night)

| Name | Hex | Usage |
|------|-----|-------|
| Nord 0 | `#2E3440` | Foreground, cursor, selection foreground |
| Nord 1 | `#3B4252` | ANSI black |
| Nord 3 | `#4C566A` | ANSI bright black |

### Accent Colors Comparison

The original Nord accent colors are designed for dark backgrounds. For the light theme, we darkened the ANSI slots significantly to ensure proper contrast and readability. Each "bright" slot matches its regular counterpart: on a light background the original vivid Nord tones would be unreadable as foreground text, so brightness can't be used to differentiate them (the same reasoning behind Solarized Light and GitHub Light repurposing these slots). White/bright white become a mid gray (`#5F6A7E`) for the same reason; bright black stays `#4C566A`, lighter than black, preserving the usual "dim text" role. The accent values match the [VS Code](https://github.com/nord-light/vscode) and [JetBrains](https://github.com/nord-light/jetbrains) ports.

| Element | Original Nord | Nord Light | Description |
|---------|---------------|------------|-------------|
| Functions / cyan | `#88C0D0` (nord8) | `#0C7482` | Regular cyan |
| Tags / blue | `#5E81AC` (nord10) | `#3B5E85` | Regular blue |
| Strings / green | `#A3BE8C` (nord14) | `#577140` | Regular green |
| Numbers / magenta | `#B48EAD` (nord15) | `#865B7F` | Regular magenta |
| Constants / yellow | `#EBCB8B` (nord13) | `#7F6614` | Regular yellow |
| Errors / red | `#BF616A` (nord11) | `#AE4750` | Regular + bright red, darkened for contrast |

### Color Rationale

- **Darkening factor:** ~25-40% darker than original Nord colors
- **Saturation:** Maintained or slightly increased for vibrancy
- **Contrast ratio:** Verified by calculation (WCAG relative luminance). Text colors (`#2E3440`/`#3B4252`/`#4C566A`) exceed 6:1 against every background. Accent colors and the muted gray meet >=4.5:1 (WCAG AA) against both the `#E5E9F0` and `#ECEFF4` backgrounds.

## Credits

- Based on [Nord Theme](https://www.nordtheme.com/) by [Sven Greb](https://github.com/svengreb)

## Other Nord Light Ports

- [JetBrains IDEs](https://github.com/nord-light/jetbrains)
- [Neovim](https://github.com/nord-light/neovim)
- [Omarchy](https://github.com/nord-light/omarchy-nord-light-theme)
- [tmux](https://github.com/nord-light/tmux)
- [Visual Studio Code](https://github.com/nord-light/vscode)
- [Zellij](https://github.com/nord-light/zellij)

## License

MIT License

## Author

Created by [Vincenzo Petrucci](https://nahi.me/) ([@nahime0](https://github.com/nahime0)) as part of [Illegal Studio](https://illegal.studio/).
