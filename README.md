# Mason for Omarchy

Dark monochrome-blue theme for [Omarchy](https://omarchy.org/).

## Install

```bash
omarchy theme install https://github.com/masonleetompkins/omarchy-mason-theme.git
```

This clones to `~/.config/omarchy/themes/mason` and applies it.

## Update

```bash
git -C ~/.config/omarchy/themes/mason pull
omarchy theme set mason
```

## Contents

- `colors.toml` — theme colors (dark, monochrome, accent `#1e90ff`)
- `icons.theme` — `Yaru-gray`
- `backgrounds/` — 6 wallpapers and 2 animated ones, 4K matrix rain loops: `1-mono-rain-glow.mp4` (white code) and `1-blue-rain-glow.mp4` (code in the `#1e90ff` accent). Pick one with `omarchy theme bg next` or `omarchy theme bg set ~/.config/omarchy/themes/mason/backgrounds/<file>`
