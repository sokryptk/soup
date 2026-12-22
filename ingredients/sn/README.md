# sn

Snapshot a Hyprland workspace's kitty windows and reopen them later, with Claude
Code sessions resumed where they left off.

## Use

```sh
sn save [workspace] [name]   # default: current workspace, named ws<N>
sn restore [name]            # reopen on the same workspace
sn list
sn show <name>
```

- Claude Code sessions reopen with `claude --resume`. Ones that are still running are
  skipped, and `--dangerously-skip-permissions` is kept if the session had it.
- Any other command is printed in the new terminal, not run again.
- Windows other than kitty are recorded but not reopened.
- Saving again under the same name replaces the earlier snapshot.

Snapshots are JSON files in `~/.local/share/sn`.

## Requirements

- Hyprland with a Lua configuration, since windows are opened through Lua dispatchers.
- `kitty`, `fish`, `jq`, `pgrep`, and `notify-send`.
- `claude`, to resume sessions.

## Install

From the repository root:

```sh
install -Dm755 ingredients/sn/sn ~/.local/bin/sn
```

Then bind it in `~/.config/hypr/hyprland.lua`:

```lua
local sn = os.getenv("HOME") .. "/.local/bin/sn"
hl.bind("SUPER + CTRL + S", hl.dsp.exec_cmd(sn .. " save"), { description = "Save workspace snapshot" })
hl.bind("SUPER + CTRL + R", hl.dsp.exec_cmd(sn .. " restore"), { description = "Restore workspace snapshot" })
```
