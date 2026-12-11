# Swemarican
keyboard layouts for swedes that code using american keyboard layout but want to quickly type åäö

## Win10
altgr + [ = å

altgr + ' = ä

altgr + ; = ö

## macOS
option + [ = å

option + ' = ä

option + ; = ö

## Linux / Wayland (XKB)
Four portable XKB symbol files live in `linux/` (no root needed, works on Omarchy, Hyprland, Sway, Niri, GNOME, KDE, etc.):

| File | Base | Modifier for `å / ä / ö` | Caps Lock |
| --- | --- | --- | --- |
| `linux/swemarican` | `us` | Right Alt (`AltGr`) | Default |
| `linux/swemarican-esc` | `us` | Right Alt (`AltGr`) | Escape |
| `linux/swemarican-mac` | `us(mac)` (all macOS Option symbols) | Either Option / Alt | Default |
| `linux/swemarican-mac-esc` | `us(mac)` (all macOS Option symbols) | Either Option / Alt | Escape |

## Installation

### Linux / Wayland

1. Copy the layout files into `~/.config/xkb/symbols/`:
   ```sh
   mkdir -p ~/.config/xkb/symbols
   cp linux/swemarican* ~/.config/xkb/symbols/
   ```

2. Activate the variant you want in your compositor:

   **Omarchy (`~/.config/hypr/input.lua`):**
   ```lua
   hl.config({
     input = {
       kb_layout = "swemarican-mac-esc", -- or swemarican, swemarican-esc, swemarican-mac
       kb_options = "", -- required for -esc variants so Omarchy's default shift_caps_compose doesn't override Caps Lock
     },
   })
   ```
   Then run `hyprctl reload`.

   **Hyprland (`~/.config/hypr/hyprland.conf`):**
   ```ini
   input {
     kb_layout = swemarican-mac-esc
   }
   ```

   **Sway (`~/.config/sway/config`):**
   ```
   input type:keyboard {
     xkb_layout swemarican-mac-esc
   }
   ```

Want to customize keys, dead keys, or modifiers visually? Edit these layouts with [Keysmith](https://github.com/jb-san/keysmith).

### MacOS
download and unzip the latest release from the release page.
move the `swemarican.bundle` file to `/Library/Keyboard\ Layouts` and it should show up as a valid input in the keyboard switcher

### Win
download and unzip the latest release from the release page.
run `setup.exe`
