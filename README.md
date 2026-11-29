<h1 align="center">infinitié</h1>

<p align="center">
  <strong>A minimal tiling Wayland compositor.</strong><br>
  Dwindle layout · floating canvas · Lua config · fast scene-graph animations
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-GPL--3.0-FFFFFF?style=flat&labelColor=222222&logo=opensourceinitiative&logoColor=FFFFFF" alt="license GPL-3.0">
  <img src="https://img.shields.io/badge/C11-CCCCCC?style=flat&label=lang&labelColor=222222&logo=c&logoColor=CCCCCC" alt="C11">
  <img src="https://img.shields.io/badge/0.2-CCCCCC?style=flat&label=version&labelColor=222222&logo=tag&logoColor=CCCCCC" alt="version 0.2">
  <img src="https://img.shields.io/badge/Linux-FFFFFF?style=flat&labelColor=222222&logo=linux&logoColor=FFFFFF" alt="Linux">
  <img src="https://img.shields.io/badge/wlroots--0.20-CCCCCC?style=flat&label=compositor&labelColor=222222&logo=wayland&logoColor=CCCCCC" alt="wlroots 0.20">
  <img src="https://img.shields.io/badge/lua5.4-FFFFFF?style=flat&label=config&labelColor=222222&logo=lua&logoColor=FFFFFF" alt="lua5.4">
  <img src="https://img.shields.io/badge/make-CCCCCC?style=flat&label=build&labelColor=222222&logo=gnu&logoColor=CCCCCC" alt="make">
</p>

<p align="center">
  A fork of <a href="https://github.com/tinyopsec/vindle">vindle</a>,
  itself a fork of <a href="https://github.com/kantiankant/swindle">swindle</a>
  and <a href="https://codeberg.org/dwl/dwl">dwl</a>.
</p>

> [!TIP]
> **Want a status bar?** infinitié draws none, but any layer-shell bar works and the tiling area avoids it. See [External Bars](#external-bars).

## Contents

- [Quick Start](#quick-start)
- [What infinitié is](#what-infinitié-is)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Key Bindings](#key-bindings)
- [Configuration](#configuration)
- [Window Rules](#window-rules)
- [Infinite Desktop](#infinite-desktop)
- [Monitors](#monitors)
- [External Bars](#external-bars)
- [How It Works](#how-it-works)
- [Contributing](#contributing)
- [Related](#related)

---

## Quick Start

```sh
git clone https://github.com/sxlar333/infinitie
cd infinitie
make && sudo make install
cp /etc/infinitie/config.lua ~/.config/infinitie/config.lua
infinitie
```

> [!NOTE]
> The default terminal is `foot` and the default launcher is `fuzzel`. Change them in your config before starting if you use something else (see [Configuration](#configuration)).
>
> infinitié needs `XDG_RUNTIME_DIR` for the Wayland socket. On a seat it is set already; with a bare flow, export it first.

---

## What infinitié is

infinitié manages windows and input on Wayland and nothing else. One tiling layout (dwindle) plus floating, 9 tags as a bitmask, predictable focus, a double border inherited from the swindle lineage and kept, optional fast animations. No bar, no widgets, no wallpaper, no themes. External programs cover the rest: foot, fuzzel, waybar, swaybg.

It is written to be read: a small C codebase with a small Lua config. If you spare an evening you will know where everything lives.

---

## Features

| Category | Details |
|---|---|
| Layouts | Dwindle (binary split, honors `mfact`) and floating |
| Infinite desktop | The floating layout is a canvas: pan the viewport, home to the origin, centre the focused window, and pin windows so they stay put. The camera is remembered per tag |
| Animations | Configurable open, close, move and tag switch animations with a shared cubic bezier curve. Opening is the close animation in reverse: a slide from the nearest edge with a fade, same duration both ways; a duration of 0 or `enabled = false` gives the fully static behavior |
| Workspaces | 9 tags via bitmasks; windows may carry multiple tags |
| Mouse support | Move, resize, toggle floating via modifier plus button; a tiled window floats in place at its current size; carry a dragged window to another tag with the tag keys |
| Gaps | Configurable `gaps` with `smart_gaps`; toggle at run time with `Mod+g` |
| Borders | Double ring: inner plus outer widths and colors for normal, focus and urgent states. The two rings plus the gap read as one calm frame |
| Fullscreen | Toggle via keybind or client request |
| Urgent hints | Activation requests mark windows urgent instead of stealing focus |
| Dialogs | Dialog windows and fixed size windows float automatically |
| Layer shell | Bars and panels reserve space; tiling avoids it |
| XWayland | Optional at build time (`XWAYLAND` in `config.mk`) |
| Keyboard | `us` first, `ru` second with Alt+Shift toggle (changeable in one line); layout independent binds with key repeat |
| Hot reload | Config watcher reapplies values on save; input options still need a restart |
| IPC | Frozen dwl-ipc surface plus the `smsg` client tool |
| Compilation | Zero warnings under `-std=c11 -Wall -Wextra` |

---

## Installation

### Requirements

| Dependency | Purpose | Note |
|---|---|---|
| wlroots 0.20 | Compositor backend | Pinned major, compiled with libinput |
| wayland | Protocols | Server side |
| libinput | Pointer and touchpad config | |
| xkbcommon | Keyboard layouts | |
| lua5.4 | Config file | Frozen, no upgrades |
| wayland-protocols, wayland-scanner, pkg-config | Build time only | |
| xcb, xcb-icccm | XWayland build flag only | |

Install these with their development packages, then build. Linux is the primary target.

### From Source

```sh
git clone https://github.com/sxlar333/infinitie
cd infinitie
make
sudo make install   # installs to /usr/local/bin/infinitie, config to /etc/infinitie, man page to share/man/man1
```

Change `PREFIX` in `config.mk` to install elsewhere. To stage the install (packaging), use `make DESTDIR=/tmp/stage install`. Downstream packaging is out of scope for this repo on purpose: the portable `Makefile` covers all targets.

### BSD notes (best effort)

BSD builds on a best-effort basis with no promises.

```sh
gmake LUA_PKG=lua-5.4
sudo gmake ETCDIR=/usr/local/etc/infinitie install
```

Start from a TTY, not from inside X11 (unset `DISPLAY` or set `WLR_BACKENDS` to pick the DRM backend). Seat access is required: enable `seatd`, join the `video` group. If no user config exists, the installed default is used directly.

### Uninstall

```sh
sudo make uninstall
```

---

## Usage

### Starting infinitié

From a TTY:

```sh
infinitie
```

With an explicit config or a startup command:

```sh
infinitie -c ~/.config/infinitie/config.lua
infinitie -s "waybar"
```

`infinitie -v` prints the version. `infinitie -d` enables debug logging.

infinitié sets `XDG_CURRENT_DESKTOP` and `XDG_SESSION_DESKTOP` to `infinitié` and advertises the same name as its process title, so system-info tools such as fastfetch and neofetch list it once, as a window manager, under its proper name.

### Display Managers

For display managers:

```ini
# /usr/share/wayland-sessions/infinitie.desktop
[Desktop Entry]
Name=infinitié
Comment=Minimal tiling Wayland compositor
Exec=infinitie
Type=Application
```

### Terminal and Launcher

Defaults in `example/config.lua`:

```lua
{ mods = {"logo"}, key = "Return", action = "spawn", args = {"foot"} },
{ mods = {"logo"}, key = "d",      action = "spawn", args = {"fuzzel"} },
```

Use any Wayland native pair instead, for example `foot` plus `bemenu` or `alacritty` plus `fuzzel`.

> [!IMPORTANT]
> Copy `/etc/infinitie/config.lua` to `~/.config/infinitie/config.lua` and edit the copy. Reinstalls overwrite `/etc/infinitie`.

---

## Key Bindings

The default modifier is Super (Win).

### Windows and Layouts

| Key | Action |
|---|---|
| Mod + Return | Spawn terminal (foot) |
| Mod + d | Spawn launcher (fuzzel) |
| Mod + q | Kill focused window |
| Mod + Shift + e | Quit infinitié |
| Mod + h | Focus left |
| Mod + j | Focus down |
| Mod + k | Focus up |
| Mod + l | Focus right |
| Mod + Tab | Toggle to the previously viewed tag set |
| Mod + t | Dwindle layout |
| Mod + f | Floating layout |
| Mod + F11 | Toggle fullscreen |
| Mod + Shift + Space | Toggle floating for focused window |
| Mod + Ctrl + Left/Right/Up/Down | Pan the infinite desktop (floating layout) |
| Mod + r | Home: return the canvas to its origin |
| Mod + c | Centre the focused window in the viewport |
| Mod + Shift + c | Pin or unpin the focused window |
| Mod + 0 | View all tags |
| Mod + Shift + 0 | Assign focused window to all tags |
| Mod + g | Toggle gaps |
| Mod + Shift + H/J/K/L | Swap with the neighbor in that direction |
| Mod + comma/period | Focus monitor left/right |
| Mod + Shift + less/greater | Send focused window to monitor left/right |

### Tags

| Key | Action |
|---|---|
| Mod + 1-9 | Switch to tag |
| Mod + Ctrl + 1-9 | Toggle tag view (show alongside current) |
| Mod + Shift + 1-9 | Move focused window to tag |
| Mod + Ctrl + Shift + 1-9 | Toggle tag assignment on focused window |

### Mouse (modifier held over a client window)

| Button | Action |
|---|---|
| Mod + Left | Move window (tiled windows float in place) |
| Mod + Middle | Toggle floating |
| Mod + Right | Resize window |
| Mod + Left on empty desktop | Pan the infinite desktop |
| Mod + Shift + Left | Pan the infinite desktop from anywhere |

While dragging, tag and view keys apply to the dragged window, so it travels to the new tag with you.

All bindings live in `keybinds` and `buttons` in the Lua config.

---

## Configuration

The chain is `example/config.lua` (repo) to `/etc/infinitie/config.lua` (installed default) to `~/.config/infinitie/config.lua` (yours). The compositor watches your file and reloads on save.

| Section | Holds |
|---|---|
| Top level | `sloppy_focus`, `bypass_surface_visibility`, `log_level` |
| `appearance` | Inner and outer border widths and colors (normal, focus, urgent), `gaps`, `smart_gaps`, root and fullscreen colors |
| `input` | Repeat rate and delay, libinput options, `layout`/`variant`/`options` for XKB |
| `animations` | Master switch, per kind durations in ms, open and close types (`none`, `slide`, `zoom`, `fade`), tag slide axis, opacity fades, one shared cubic bezier `curve` |
| `rules` | `app_id`, `title`, `tags`, `floating`, `monitor` per window |
| `monitors` | `name`, `mfact`, `nmaster`, `scale`, `layout`, `transform`, `x`, `y` per output |
| `keybinds`, `buttons` | Mods plus key or button plus action plus args |
| `autostart` | Plain shell commands, run in order once the socket is live |

Reload notes:

- Appearance, rules, binds, autostart list and monitor `mfact` apply on save without a restart
- Animation settings (durations, types, curve) apply on save; running tweens finish on their own
- Input options (repeat, libinput, layout) apply at startup only
- Misspelled keys print `unknown key` warnings to standard error. The session keeps running

---

## Window Rules

```lua
rules = {
    { app_id = "Gimp",    floating = true,  monitor = -1 },
    { app_id = "MPlayer", floating = true,  monitor = -1 },
}
```

Empty `app_id` or `title` matches anything. `monitor` -1 means current. Dialogs and fixed size windows float even without a rule.

New floating windows open centred in the monitor's usable area. Parented dialogs keep the position chosen by their parent.

---

## Infinite Desktop

The floating layout is an infinite canvas. Windows keep their own geometry; the monitor is a viewport that pans over them. Press `Mod+f` to enter it, then:

```lua
{ mods = {"logo", "ctrl"},  key = "Left",   action = "movecanvas", args = {"left"} },
{ mods = {"logo", "ctrl"},  key = "Right",  action = "movecanvas", args = {"right"} },
{ mods = {"logo", "ctrl"},  key = "Up",     action = "movecanvas", args = {"up"} },
{ mods = {"logo", "ctrl"},  key = "Down",   action = "movecanvas", args = {"down"} },
{ mods = {"logo"},          key = "r",      action = "homecanvas" },
{ mods = {"logo"},          key = "c",      action = "centerwindow" },
{ mods = {"logo", "shift"}, key = "c",      action = "pinwindow" },
```

`Mod+Left` drag on empty desktop, or `Mod+Shift+Left` from anywhere, pans with the mouse. The camera is stored per tag, so every tag is a separate spot on the same canvas. Pinned windows ignore panning and stay on screen; layer shell bars and panels never move. New windows open in the middle of the current viewport.

Switching back to dwindle saves the canvas layout, and switching to floating again restores it. Tags, focus, mouse move/resize and animations keep working as before.

---

## Monitors

```lua
monitors = {
    { name = nil, mfact = 0.5, nmaster = 1, scale = 1.0,
      layout = "dwindle", x = -1, y = -1 },
}
```

First match wins; empty `name` matches any output. `mfact` is the first child share of every dwindle split (0.5 splits evenly). `nmaster` is accepted but reserved by the dwindle layout. `x` and `y` of -1 mean automatic placement.

---

## External Bars

infinitié has no bar and never will: drawing widgets is outside its scope. It cooperates with layer shell bars, so the bar reserves its edge and tiling uses what is left.

Minimal [waybar](https://github.com/Alexays/Waybar) autostart (`~/.config/infinitie/config.lua`):

```lua
autostart = {
    "dbus-update-activation-environment WAYLAND_DISPLAY XDG_SESSION_TYPE XDG_CURRENT_DESKTOP",
    "waybar",
}
```

Start wallpaper the same way (`swaybg -i ~/wall.png -m fill`), since the compositor manages no wallpaper itself.

---

## How It Works

infinitié renders through the wlroots scene graph. Each window owns a scene tree with its surface plus eight border rectangles (four inner, four outer). Tiling writes geometry into a per tag binary tree and the tree is walked top down with integer arithmetic, so there is no pixel drift. Every split divides the parent in the `mfact` share; wider parents split left and right, taller ones top and bottom.

Tags are bitmasks. Each client carries a tag bitmask and the active view is a bitmask. A client is visible when the bitwise AND of its tags and the current view is nonzero.

Focus is explicit and predictable: the focused client leads the focus stack, tag switches refocus the top visible client, urgency never steals focus, fullscreen is tracked per monitor. The focused window is the dwindle insertion anchor, so new windows split what you look at.

State leaves the compositor two ways: human readable stdout lines (tags, titles, layouts per output, same shape as dwl) and the frozen dwl-ipc protocol consumed by `smsg`. The ext-workspace protocol publishes one workspace object per tag per monitor for panels that speak it.

It is hard to explain in words, but you can grasp the entire code structure if you spend an evening reading the code.

---

## Contributing

Found a bug or a rough edge? Open an issue.

<details>
<summary>What a good patch looks like</summary>

- Small change in current style, no rewrites for beauty
- No new dependencies, no new config mechanisms, no new IPC or protocols
- It builds with zero warnings (`cc -std=c11 -Wall -Wextra`)
- Prove it: `luac5.4 -p example/config.lua` plus a headless run with socket up and zero config errors
- New behavior needs a live check or an honest `NOT VERIFIED` line

</details>

---

## Related

### Lineage

| Project | Link |
|---|---|
| vindle | [github.com/tinyopsec/vindle](https://github.com/tinyopsec/vindle) |
| swindle | [github.com/kantiankant/swindle](https://github.com/kantiankant/swindle) |
| dwl | [codeberg.org/dwl/dwl](https://codeberg.org/dwl/dwl) |

### Specifications

| Spec | Link |
|---|---|
| wlroots | [gitlab.freedesktop.org/wlroots/wlroots](https://gitlab.freedesktop.org/wlroots/wlroots) |
| Wayland | [wayland.freedesktop.org](https://wayland.freedesktop.org) |
| xkbcommon | [xkbcommon.org](https://xkbcommon.org/doc/current/) |
| Lua 5.4 | [lua.org/manual/5.4](https://www.lua.org/manual/5.4/) |

---

## License

GPL-3.0, see `LICENSE` plus attributions in `licenses/`.
