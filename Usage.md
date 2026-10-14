# Usage

## Start
Start the daemon, then toggle the overlay:

    skippy-wl --daemon &
    skippy-wl --toggle

Commands: `--toggle`, `--show`, `--switch` (focus the previous window, no overlay), `--activate <identifier>`, `--quit`, `--version`.

## Keys
- Arrows, Home, End, Tab: move the selection.
- Return: focus the selected window.
- Delete: close it. `m`: minimize or restore it.
- `/` or any unbound key: type to filter by app id or title.
- Escape: clear the filter. A second Escape closes the overlay.
- Mouse: click focuses, middle click closes.

`man skippy-wl` lists all keys. Change them with `[bind]` in the config.

## labwc
Add to `~/.config/labwc/autostart`:

    skippy-wl --daemon &

Add to `~/.config/labwc/rc.xml`, inside `<keyboard>`:

    <keybind key="A-Tab">
      <action name="Execute" command="skippy-wl --toggle"/>
    </keybind>

Run `labwc --reconfigure`.

## Switch like Alt-Tab
Hold the modifier, tap Tab to cycle, release to pick. Pause before releasing to keep the overlay open.

    <keybind key="W-Tab">
      <action name="Execute" command="skippy-wl --show --next"/>
    </keybind>
    <keybind key="W-S-Tab">
      <action name="Execute" command="skippy-wl --show --prev"/>
    </keybind>

## Filters
Limit the windows with `--app-id`, `--title` and `--status` (`minimized`, `maximized`, `fullscreen`, `activated`). Lists are comma separated globs. A leading `!` excludes.

    skippy-wl --toggle --app-id kitty,foot
    skippy-wl --toggle --title '*vim*'
    skippy-wl --toggle --app-id '!firefox' --status '!minimized'

Hide windows from every overlay with `[hide]` in the config.

## Pick several windows
    skippy-wl --show --multi-select

Click or Space toggles a window. Return prints the identifiers in toggle order, one per line. Escape cancels (exit status 1, no output).

Focus the first pick:

    skippy-wl --activate "$(skippy-wl --show --multi-select | head -n1)"

More in [[Scripting examples]].

## systemd
Run the daemon as a user service instead of the autostart line. Add to `~/.config/labwc/autostart`:

    systemctl --user import-environment WAYLAND_DISPLAY
    systemctl --user start skippy-wl.service

Logs: `journalctl --user -u skippy-wl`.

## Config
    mkdir -p ~/.config/skippy-wl
    cp ~/.local/share/skippy-wl/skippy-wl.rc ~/.config/skippy-wl/skippy-wl.rc

Changes apply the next time the overlay opens. To follow the Noctalia colors, set `theme_file = ~/.local/share/themes/noctalia/openbox-3/themerc` under `[colors]`.
