# hypr-winp

A Win+P style display mode switcher for [Hyprland](https://hyprland.org/). Press a key and pick how your monitors should behave — just like Windows.

Developed and tested on [Omarchy 4](https://omarchy.org). Should work on any Hyprland setup.

## Modes

| Mode | Description |
|---|---|
| **Extend** | Both screens active (restores your configured layout) |
| **Main only** | Disables the secondary monitor |
| **Second only** | Disables the primary monitor |
| **Mirror** | Secondary screen duplicates the primary |

## Requirements

- [Hyprland](https://hyprland.org/) (tested on 0.47+)
- `python3` and `notify-send` (standard on most distros)
- A menu picker — first found in this order:
  - [walker](https://github.com/abenz1267/walker) *(default on Omarchy)*
  - [wofi](https://hg.sr.ht/~scoopta/wofi)
  - [rofi](https://github.com/davatorium/rofi)
  - [fuzzel](https://codeberg.org/dnkl/fuzzel)

## Installation

```bash
cp hypr-winp ~/.local/bin/hypr-winp
chmod +x ~/.local/bin/hypr-winp
```

## Keybinding

**Omarchy 4+ — `~/.config/hypr/bindings.lua`**

> Note: `SUPER+P` is bound to *Pseudo window* by default in Omarchy. Unbind it first and move it to another key if you want to keep both.

```lua
hl.unbind("SUPER + P")
o.bind("SUPER + P", "Display layout", "hypr-winp")
o.bind("SUPER + ALT + P", "Pseudo window", hl.dsp.window.pseudo())
```

**Omarchy 3 / vanilla Hyprland — `~/.config/hypr/hyprland.conf`**

```
bind = SUPER, P, exec, hypr-winp
```

## Compatibility

| Setup | Status |
|---|---|
| Omarchy 4+ (Lua config) | ✅ Tested |
| Omarchy 3 (legacy .conf) | ✅ Supported (untested) |
| Vanilla Hyprland (any distro) | ⚠️ Should work — untested |

## How it works

- Detects all connected monitors at runtime via `hyprctl monitors all` — nothing is hardcoded.
- Automatically detects whether you're running Omarchy 4+ (Lua) or an older `.conf`-based config and uses the appropriate `hyprctl` command.
- **Extend** restores monitors by calling `hyprctl reload`, which re-reads your own config.
- All other modes apply changes live without touching any config files.
