# omarchy-steam-green-theme

An Omarchy theme inspired by the original **Steam client UI (2003)** — the iconic army green color scheme that old-school Steam users will remember.

## Color Palette

| Role | Hex | Description |
|---|---|---|
| Background | `#3f4738` | Dark army green |
| Mid background | `#4c5844` | Steam's panel green |
| Dark background | `#2e3429` | Deep shadow green |
| Foreground | `#eff6ee` | Near-white text |
| Accent | `#968732` | Golden Steam highlight |
| Green | `#6a7d5e` | Muted mid-green |

## Installation

### Via Omarchy Menu (recommended)
Go to **Install > Style > Theme** in the Omarchy menu (`Super + Alt + Space`) and paste your repo URL.

### Manual
```bash
cp -r omarchy-steam-green-theme ~/.config/omarchy/themes/steam-green
```

Then select **steam-green** via **Style > Theme** in the Omarchy menu.

## Files Included

- `colors.toml` — Core color definitions (used to generate all other configs)
- `hyprland.conf` — Window manager border/shadow colors
- `hyprlock.conf` — Lock screen styling
- `mako.ini` — Notification styling
- `waybar.css` — Status bar
- `walker.css` — App launcher
- `swayosd.css` — On-screen display (volume, brightness)
- `neovim.lua` — Full Neovim colorscheme
- `vscode.json` — VS Code / Cursor color customizations
- `icons.theme` — GTK icon theme (Yaru-olive)
