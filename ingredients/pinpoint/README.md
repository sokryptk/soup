# pinpoint

Point at anything on screen, say what's wrong, and paste it into a Claude Code
session. One paste carries your notes and the path of a marked-up screenshot.

## Use

- Run `pinpoint` (or press its shortcut) to freeze the focused monitor.
- Click a spot or drag a box, then type a note. Click elsewhere to add another;
  click a numbered badge to edit that note.
- `Enter` copies, `Shift+Enter` adds a line, `Esc` removes the current mark, and
  `Esc` with no note open cancels.

If all the marks are on one window, the picture is that window; otherwise it is the
whole monitor. Marks on an Android emulator are moved onto a full-resolution
capture from the device. If the two can't be lined up, for example because the app
moved on, the window picture is used.

Screenshots are kept in `~/.cache/pinpoint` and are never cleaned up automatically.

## Requirements

- Hyprland, `grim`, `wl-copy` (wl-clipboard), and `notify-send`.
- Python 3 with PyGObject, pycairo, and Pillow, plus GTK 4 and gtk4-layer-shell.
- For emulators: NumPy and a running `adb` server. It is contacted directly, so
  pinpoint never starts or restarts it.

## Install

From the repository root:

```sh
install -Dm755 ingredients/pinpoint/pinpoint ~/.local/bin/pinpoint
```

Then bind it in `~/.config/hypr/hyprland.lua`:

```lua
hl.bind("ALT + 7", hl.dsp.exec_cmd(os.getenv("HOME") .. "/.local/bin/pinpoint"),
    { description = "Mark up the screen for Claude" })
```

Set `PINPOINT_TRACE=1` to print how long the overlay took to appear.
