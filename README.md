# infinitié

Minimal tiling Wayland compositor on wlroots.

Dwindle and floating layouts, tags, per-monitor rules, Lua config, dwl-ipc.
No bar, wallpaper or launcher included.

## Dependencies

wlroots 0.20, wayland, libinput, xkbcommon, Lua 5.4, wayland-protocols,
wayland-scanner, pkg-config.

XWayland needs xcb and xcb-icccm.

## Build

```sh
git clone https://github.com/sxlar333/infinitie
cd infinitie
make
sudo make install
```

Copy the config:

```sh
mkdir -p ~/.config/infinitie
cp /etc/infinitie/config.lua ~/.config/infinitie/config.lua
```

Run from a TTY:

```sh
infinitie
```

## Keys

Modifier is Super.

```
Super+Return          foot
Super+d               fuzzel
Super+q               close window
Super+Shift+e         quit

Super+h/j/k/l         focus
Super+Shift+h/j/k/l   swap with neighbour
Super+Tab             previous tag view
Super+t / Super+f     dwindle / floating layout
Super+F11             fullscreen
Super+Shift+space     toggle floating
Super+g               toggle gaps

Super+1..9            view tag
Super+Ctrl+1..9       toggle tag view
Super+Shift+1..9      move window to tag
Super+Ctrl+Shift+1..9 toggle window tag
Super+0               view all tags
Super+Shift+0         send window to all tags

Super+Ctrl+Arrow      pan desktop
Super+r               home canvas
Super+c               centre window
Super+Shift+c         pin window

Super+comma/period    focus monitor
Super+Shift+</>       send window to monitor
```

Floating layout is a pannable canvas. The camera is remembered per tag.

Mouse: `Super+Left` moves, `Super+Middle` floats, `Super+Right` resizes.
`Super+Left` on empty desktop and `Super+Shift+Left` pan the canvas.
Tag keys pressed during a drag apply to the dragged window.

## Configuration

Lua. Default is `/etc/infinitie/config.lua`, user override is
`~/.config/infinitie/config.lua`. See `example/config.lua` for all options.

Sections: `appearance`, `input`, `animations`, `rules`, `monitors`,
`keybinds`, `buttons`, `autostart`.

Input options need a restart. Other settings reload when the file changes.

Rules match `app_id` or `title` and can set `tags`, `floating` and
`monitor`. Dialogs and fixed-size windows float by default.

Monitor entries are checked in order. Put named outputs before a catch-all;
`name = nil` matches any output.

Start external programs with `autostart`:

```lua
autostart = {
    "waybar",
    "swaybg -i ~/wall.png -m fill",
}
```

Any layer-shell bar works. Check config syntax with:

```sh
luac5.4 -p example/config.lua
```

## IPC

`smsg` speaks the dwl-ipc protocol. See `smsg/README.md`.

## Credits

swindle, dwl, wlroots, Wayland. See `licenses/`.

## License

GPL-3.0. See `LICENSE` and `licenses/`.
