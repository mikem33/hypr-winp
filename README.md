# hypr-winp

A Win+P style display mode switcher for [Hyprland](https://hyprland.org/). Press a key and pick how your monitors should behave — just like Windows.

Developed and tested on [Omarchy 4](https://omarchy.org). Should work on any Hyprland setup.

## Modes

| Mode | When shown | Description |
|---|---|---|
| **Extend** | Always | All screens active (restores your configured layout) |
| **Main only** | Always | Only the primary monitor (id:0) stays on; all others off |
| **Second only** | 2 monitors | Only the secondary stays on; primary off |
| **Only — \<name\>** | 3+ monitors | One entry per secondary; keeps that screen on, all others off |
| **Mirror** | Always | All secondary screens duplicate the primary |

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
- The **primary monitor** is always the one with `id:0` (the first monitor Hyprland assigns, where workspace 1 lives by default).
- Automatically detects whether you're running Omarchy 4+ (Lua) or an older `.conf`-based config and uses the appropriate `hyprctl` command.
- **Extend** restores all monitors by calling `hyprctl reload`, which re-reads your own config, and saves a position cache to `/tmp/hypr-winp-state`.
- **Single-monitor modes** use the cache to re-enable specific monitors at their exact position without a full reload — no visual flash. Falls back to reload only on the very first run before Extend has been used.
- All changes are live and temporary; a `hyprctl reload` (or choosing Extend) always restores your full configured layout.
- Its notifications are short-lived and sent as **transient** under the app name "Hypr WinP", so notification daemons that honour the hint (mako, swaync, …) show them without keeping them in their history.
