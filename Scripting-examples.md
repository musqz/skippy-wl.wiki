# Scripting examples

`--multi-select` prints window identifiers, `--activate` focuses one. Together they let a script act on windows you pick.

labwc has no IPC for moving windows. The scripts below focus a window, then press a labwc keybind with `wtype` to act on it.

## Setup
Install `wtype` and `libnotify`.

Add to `~/.config/labwc/rc.xml`, inside `<keyboard>`:

```xml
<keybind key="W-A-1"><action name="SnapToEdge" direction="left"/></keybind>
<keybind key="W-A-2"><action name="SnapToEdge" direction="right"/></keybind>
<keybind key="W-A-3"><action name="SnapToEdge" direction="up-left"/></keybind>
<keybind key="W-A-4"><action name="SnapToEdge" direction="up-right"/></keybind>
<keybind key="W-A-5"><action name="SnapToEdge" direction="down-left"/></keybind>
<keybind key="W-A-6"><action name="SnapToEdge" direction="down-right"/></keybind>
<keybind key="W-A-7"><action name="Maximize"/></keybind>
<keybind key="W-A-8"><action name="MoveToOutput" direction="right" wrap="yes"/></keybind>
```

Run `labwc --reconfigure`.

## Tile up to 4 windows
Save as `~/.local/bin/skippy-tile` and run `chmod +x ~/.local/bin/skippy-tile`.

```bash
#!/usr/bin/env bash
# Pick up to 4 windows in skippy-wl and tile them on the screen.
set -euo pipefail

mapfile -t ids < <(skippy-wl --show --multi-select || true)
n=${#ids[@]}
(( n > 0 )) || exit 0
if (( n > 4 )); then
	notify-send "skippy-tile" "Pick at most 4 windows ($n picked)"
	exit 1
fi

# slot -> key of the labwc keybind (see the rc.xml snippet)
case $n in
	1) keys=(7) ;;
	2) keys=(1 2) ;;
	3) keys=(1 4 6) ;;
	4) keys=(3 4 5 6) ;;
esac

for i in "${!ids[@]}"; do
	skippy-wl --activate "${ids[i]}"
	sleep 0.15
	wtype -M logo -M alt -k "${keys[i]}" -m alt -m logo
	sleep 0.1
done
```

Layouts: 1 window maximized, 2 side by side, 3 one left and two stacked right, 4 in quarters. The first window you pick takes the first slot.

Bind it in `rc.xml`:

```xml
<keybind key="W-t"><action name="Execute" command="skippy-tile"/></keybind>
```

Noctalia: add the same keybind to the `rc.xml` in your Noctalia config dir (`labwc -C <dir>`).

## Send windows to the next monitor and tile them
Save as `~/.local/bin/skippy-sendmon` and run `chmod +x ~/.local/bin/skippy-sendmon`.

```bash
#!/usr/bin/env bash
# Pick windows in skippy-wl, send them to the next monitor and tile them there (up to 4).
set -euo pipefail

mapfile -t ids < <(skippy-wl --show --multi-select || true)
n=${#ids[@]}
(( n > 0 )) || exit 0

press() {
	sleep 0.15
	wtype -M logo -M alt -k "$1" -m alt -m logo
	sleep 0.1
}

for id in "${ids[@]}"; do
	skippy-wl --activate "$id"
	press 8
done

# slot -> key of the labwc keybind; more than 4 windows stay where they landed
case $n in
	1) keys=(7) ;;
	2) keys=(1 2) ;;
	3) keys=(1 4 6) ;;
	4) keys=(3 4 5 6) ;;
	*) exit 0 ;;
esac

for i in "${!ids[@]}"; do
	skippy-wl --activate "${ids[i]}"
	press "${keys[i]}"
done
```

Picks one monitor to the right of each window, so pick windows that sit on the same monitor. Up to 4 windows are tiled with the `skippy-tile` layouts; more stay where they land.

## More ideas
- Focus the first pick: `skippy-wl --activate "$(skippy-wl --show --multi-select | head -n1)"`.
- Flip between the last two windows of one app: `skippy-wl --switch --app-id kitty`.
- One overlay per app: `skippy-wl --toggle --app-id firefox`.
- Restore minimized windows: `skippy-wl --toggle --status minimized`.
- Hide windows from every overlay: `[hide]` in `skippy-wl.rc`.
- Pick windows and close them: map each pick to a labwc `Close` keybind, same pattern as `skippy-sendmon`.
- Pick windows and toggle always-on-top or all-desktops: `ToggleAlwaysOnTop`, `ToggleOmnipresent`.
- Save a layout: tile with `skippy-tile`, then bind a second script that re-runs it on a fixed app list.
- Filter picks by app: `skippy-wl --show --multi-select --app-id '!firefox'`.
- Cancel is exit status 1 with no output, so `|| true` or check `$?` in `set -e` scripts.
