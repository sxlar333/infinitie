# infinitié

A minimal tiling Wayland compositor.

`dwindle` · `floating` · `Lua` · `wlroots`

---

A fork of [vindle](https://github.com/tinyopsec/vindle), itself based on [swindle](https://github.com/kantiankant/swindle) and [dwl](https://codeberg.org/dwl/dwl).

## Installation

### Dependencies

- wlroots 0.20
- Wayland
- libinput
- xkbcommon
- Lua 5.4
- wayland-protocols
- wayland-scanner
- pkg-config

XWayland additionally requires `xcb` and `xcb-icccm`.

### Build

```sh
git clone https://github.com/sxlar333/infinitie
cd infinitie

make
sudo make install
```

Copy the default configuration:

```sh
mkdir -p ~/.config/infinitie
cp /etc/infinitie/config.lua ~/.config/infinitie/config.lua
```

Start from a TTY:

```sh
infinitie
```

## Features

- Dwindle tiling layout
- Floating windows
- Infinite floating desktop
- Nine workspaces
- Per-monitor configuration
- Window rules
- Configurable borders and gaps
- Optional animations
- Layer shell support
- XWayland support
- Lua configuration
- Configuration hot reload
- dwl-compatible IPC

No built-in bar, wallpaper manager or application launcher.

## Usage

The default modifier is `Super`.

### Windows

| Binding | Action |
|---|---|
| `Super + Return` | Terminal |
| `Super + D` | Launcher |
| `Super + Q` | Close window |
| `Super + Shift + E` | Quit |
| `Super + H/J/K/L` | Focus window |
| `Super + T` | Dwindle layout |
| `Super + F` | Floating layout |
| `Super + F11` | Fullscreen |
| `Super + Shift + Space` | Toggle floating |
| `Super + G` | Toggle gaps |
| `Super + Tab` | Previous tag view |

### Infinite desktop

The floating layout uses a pannable desktop.

| Binding | Action |
|---|---|
| `Super + Ctrl + Arrow` | Pan desktop |
| `Super + R` | Return to origin |
| `Super + C` | Centre focused window |
| `Super + Shift + C` | Pin window |

The desktop position is remembered per tag.

### Workspaces

| Binding | Action |
|---|---|
| `Super + 1-9` | Switch tag |
| `Super + Ctrl + 1-9` | Toggle tag view |
| `Super + Shift + 1-9` | Move window to tag |
| `Super + Ctrl + Shift + 1-9` | Toggle window tag |

### Mouse

| Binding | Action |
|---|---|
| `Super + Left` | Move window |
| `Super + Middle` | Toggle floating |
| `Super + Right` | Resize window |
| `Super + Left` on desktop | Pan desktop |
| `Super + Shift + Left` | Pan desktop |

While dragging a window, tag bindings apply to the dragged window.

## Configuration

Configuration is written in Lua.

The default configuration is located at:

```text
/etc/infinitie/config.lua
```

User configuration:

```text
~/.config/infinitie/config.lua
```

The compositor watches the user configuration and reloads supported settings when the file changes.

### Options

| Section | Description |
|---|---|
| `appearance` | Borders, colours and gaps |
| `input` | Keyboard and pointer settings |
| `animations` | Animation types and durations |
| `rules` | Per-window behaviour |
| `monitors` | Per-monitor settings |
| `keybinds` | Keyboard bindings |
| `buttons` | Mouse bindings |
| `autostart` | Startup commands |

Input settings require a restart. Most other settings reload automatically.

### Window rules

```lua
rules = {
    { app_id = "Gimp", floating = true },
    { app_id = "MPlayer", floating = true },
}
```

Rules can match application IDs and window titles, assign tags, set floating behaviour and select monitors.

Dialogs and fixed-size windows float automatically.

### Monitors

```lua
monitors = {
    {
        name = nil,
        mfact = 0.5,
        nmaster = 1,
        scale = 1.0,
        layout = "dwindle",
        x = -1,
        y = -1
    },
}
```

Monitor entries are matched in order. An empty name matches any output.

### External programs

infinitié does not include a status bar or wallpaper manager.

These can be started through `autostart`:

```lua
autostart = {
    "waybar",
    "swaybg -i ~/wall.png -m fill",
}
```

Any compatible layer-shell bar can be used.

## Development

infinitié is written in C11 and uses the wlroots scene graph for rendering.

The project follows the dwl lineage and retains its IPC interface.

Build requirements:

```sh
make
```

Check the Lua configuration:

```sh
luac5.4 -p example/config.lua
```

Contributions and bug reports are welcome. Keep changes small and avoid unnecessary dependencies.

## Credits

- [vindle](https://github.com/tinyopsec/vindle)
- [swindle](https://github.com/kantiankant/swindle)
- [dwl](https://codeberg.org/dwl/dwl)
- [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots)
- [Wayland](https://wayland.freedesktop.org)

## License

GPL-3.0. See `LICENSE` and `licenses/` for details.
