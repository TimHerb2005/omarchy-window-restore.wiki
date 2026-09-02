# Code Documentation

Technical reference for the omarchy-window-restore codebase.

## Repository Structure

```
omarchy-window-restore/
├── bin/
│   ├── hypr-close-window           # SUPER+W handler
│   ├── hypr-restore-window         # SUPER+R handler
│   ├── hypr-restore-all            # SUPER+SHIFT+R handler
│   ├── hypr-restore-picker         # SUPER+ALT+R handler (Omarchy menu)
│   ├── hypr-restore-settings       # SUPER+D handler (settings menu)
│   ├── omarchy-install-window-restore   # Activates feature per user
│   └── omarchy-uninstall-window-restore # Removes feature per user
├── hooks/
│   ├── omarchy-window-restore-update.hook  # alpm hook: re-runs install on upgrade
│   ├── omarchy-window-restore-remove.hook  # installed by omarchy-install-window-restore
│   └── omarchy-window-restore-remove.sh    # called by remove hook (root context)
├── install.sh          # Manual install for git clone users
├── uninstall.sh        # Manual uninstall for git clone users
├── PKGBUILD            # AUR package definition
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── SECURITY.md
    └── PULL_REQUEST_TEMPLATE.md
```

## Cache Files

All runtime state is stored in `~/.cache/`:

| File | Format | Purpose |
|---|---|---|
| `hypr-window-history.json` | `[{class, args}]` | Relaunch mode: ordered history of closed windows |
| `hypr-restore-hidden.json` | `[{address, class}]` | Hide mode: addresses of hidden windows |
| `hypr-restore-mode` | plaintext `relaunch`/`hide` | Active mode |
| `hypr-restore-config.json` | JSON object | All user settings |

### Config Schema (`hypr-restore-config.json`)

```json
{
  "max_windows": 5,
  "excluded_classes": ["org.omarchy.btop"],
  "pause_on_close": true,
  "notifications_enabled": true,
  "hide_workspace": 99
}
```

| Key | Type | Default | Description |
|---|---|---|---|
| `max_windows` | int >= 1 | `5` | Max entries in history/hidden list |
| `excluded_classes` | string[] | `["org.omarchy.btop"]` | Window classes skipped by close handler |
| `pause_on_close` | bool | `true` | Pause media via playerctl when closing/hiding |
| `notifications_enabled` | bool | `true` | Show notify-send desktop notifications |
| `hide_workspace` | int >= 10 | `99` | Hyprland workspace used for hidden windows |

---

## Data Flow

### SUPER+W (close)

```
hypr-close-window
  get class, pid, address from hyprctl activewindow
  check excluded_classes - if excluded: pause_media(class) if pause_on_close,
                            hl.dsp.window.close(), return
  [Relaunch mode]
    get_launch_args(class, pid) - read /proc/{pid}/cmdline
      PWA? - ["omarchy-launch-webapp", "https://..."]
      Browser? - ["omarchy-launch-browser"]
      AppImage? - read /proc/{pid}/environ - $APPIMAGE path
      default - raw cmdline args
    prepend to history list, trim to max_windows
    hyprctl dispatch hl.dsp.window.close()
  [Hide mode]
    sync_hidden(hide_ws) - clean up stale/orphan entries
    if at max: close oldest hidden window
    prepend {address, class} to hidden list
    pause_media(class) if pause_on_close
    hyprctl dispatch hl.dsp.window.move({ workspace = hide_ws, follow = false })
```

> Hyprland 0.56+ (Omarchy "Quattro") replaced the classic string dispatch
> syntax (`killactive`, `movetoworkspacesilent ...`) with Lua expressions.
> All `hyprctl dispatch` calls in this project use the `hl.dsp.window.*`
> form since v1.12.0.

### SUPER+R (restore)

```
hypr-restore-window
  [Relaunch mode]
    pop first entry from history
    launch(args)
      omarchy-* - subprocess.Popen(args)
      other - subprocess.Popen(["uwsm-app", "--"] + args)
  [Hide mode]
    sync_hidden(hide_ws)
    pop first entry from hidden list
    hyprctl dispatch hl.dsp.window.move({ workspace = "e+0", window = "address:{addr}" })
```

---

## Key Functions

### `get_launch_args(window_class, pid)` in `hypr-close-window`

Determines how to relaunch a window. Called only in Relaunch mode.

1. **PWA detection**: Matches `chrome-{domain}__*-Default` class - returns `["omarchy-launch-webapp", "https://{domain}/"]`
2. **Known browsers**: `chromium`, `google-chrome`, `brave-browser`, `microsoft-edge` - returns `["omarchy-launch-browser"]`
3. **AppImage detection**: If `/proc/{pid}/cmdline` starts with `/tmp/.mount_`, reads `/proc/{pid}/environ` (null-separated) to find `APPIMAGE=...` - returns real path
4. **Default**: Returns raw `/proc/{pid}/cmdline` as a list of args
5. **Returns None** if the window is a Chromium helper process (`--type=` in cmdline)

### `sync_hidden(hide_ws)` in all scripts

Keeps the hidden list and actual hide workspace in sync. Called before every hide/restore operation.

1. Gets all window addresses currently on `hide_ws` via `hyprctl clients -j`
2. **Kills orphans**: windows on the hide workspace that are NOT in the tracked list
3. **Removes stale entries**: entries whose address no longer exists on the hide workspace
4. Saves the cleaned list and returns it

### `pause_media(window_class)` in `hypr-close-window`

Uses `playerctl -l` to find active media players. Filters to those whose name starts with the window class. Calls `playerctl -p {matched} pause`. Only fires if `pause_on_close: true`.

### `launch(args)` in restore scripts

- `args[0]` starts with `omarchy-`: calls directly via `subprocess.Popen(args)`
- Otherwise: wraps with `uwsm-app --` for proper Wayland session integration

---

## Install / Uninstall Flow

Both the AUR-activated commands and the git-clone `install.sh`/`uninstall.sh`
first check for `~/.config/hypr/hyprland.lua`. If it exists (Omarchy
"Quattro"/Hyprland 0.56+), bindings are written to/removed from
`~/.config/hypr/bindings.lua` in Lua syntax (`hl.unbind(...)` / `o.bind(...)`,
marker `-- Window Restore`). Otherwise they target the classic
`~/.config/hypr/bindings.conf` (`unbind = ...` / `bindd = ...`, marker
`# Window Restore`). `uninstall.sh` and `omarchy-uninstall-window-restore`
check **both** files unconditionally, so a leftover block from before an
Omarchy upgrade still gets cleaned up.

### `omarchy-install-window-restore`

Run by the user after AUR install. Also auto-triggered on every upgrade by the alpm hook.

1. Copies `hypr-*` scripts from `/usr/share/omarchy-window-restore-git/bin/` to `~/.local/bin/`
2. Detects Lua vs `.conf` mode, appends the keybinding block to the right file in the right syntax (idempotent)
3. Creates default `~/.cache/hypr-restore-config.json` (idempotent)
4. Installs pacman remove hook to `/etc/pacman.d/hooks/` via sudo

### `omarchy-uninstall-window-restore`

1. Removes `hypr-*` scripts from `~/.local/bin/`
2. Removes the Window Restore block from `bindings.lua` and/or `bindings.conf` (whichever has it) via inline Python
3. Removes the pacman hook
4. Deletes all cache files

### `install.sh` / `uninstall.sh` (git-clone path)

Same Lua-detection and keybinding logic as the AUR commands above, minus the
pacman hook step (there is no package to hook into for a manual clone).

### ALPM Hooks

| Hook | Trigger | Action |
|---|---|---|
| `omarchy-window-restore-update.hook` | Install/Upgrade | Runs `omarchy-install-window-restore` for all active users |
| `omarchy-window-restore-remove.hook` | Remove | Runs `omarchy-uninstall-window-restore` for all active users |

The remove hook is installed outside the package (via sudo) because hooks belonging to the package being removed are not executed during removal.

---

## Settings Menu (`hypr-restore-settings`)

Uses Omarchy's built-in menu (`omarchy-menu-select` for choices, `omarchy-menu-input` for freeform text) as the UI layer. Both are thin wrappers around the `omarchy.menu` Quickshell plugin — see `/usr/share/omarchy/bin/omarchy-menu-select`.

Before Omarchy "Quattro", this used [walker](https://github.com/abenz1267/walker) in `--dmenu` mode via `omarchy-launch-walker`. Quattro dropped Walker entirely in favor of the native Quickshell menu, and `omarchy-launch-walker` no longer exists — v1.14.0 ported `pick()`/`input_text()` (in `hypr-restore-settings`) and `show_picker()` (in `hypr-restore-picker`) to the new commands.

### Menu Structure

```
main() - loops until ESC
  Mode         - menu_mode()
  Settings     - menu_settings() - loops until ESC (returns to main)
    Max windows     - menu_max()
    Exclusions      - menu_exclusions()
    Pause on close  - menu_pause()
    Notifications   - menu_notify()
    Hide workspace  - menu_ws()
  Bug report   - menu_bugreport()
```

ESC (or closing the menu without picking) makes `omarchy-menu-select`/`omarchy-menu-input` exit non-zero with empty output; `pick()`/`input_text()` turn that into `""`. Each loop checks `if not selected: return`.

Config values are re-read at the top of each loop iteration so changes show immediately.

### v1.15.0: direct CLI subcommands + Quickshell plugin

Each `menu_*()` function's mutation (the part after the `pick()`/`input_text()` call) is factored into a pure `apply_*()` function — e.g. `menu_max()` calls `apply_max(config, n)`, which does the actual validation/save/notify. `hypr-restore-settings` also takes direct subcommands (`set-mode`, `set-max`, `add-exclusion`, `remove-exclusion`, `set-pause`, `set-notify`, `set-workspace`, `bugreport` — see `cli_main()`) that call the same `apply_*()` functions with a value already collected elsewhere, and `hypr-restore-picker` takes `--restore <index>` the same way.

This exists for `plugin/`, an optional Quickshell plugin (`plugin/extras/install.sh`) that renders its own overlay UI — reading `~/.cache/hypr-restore-*` reactively via `FileView` — and calls these subcommands instead of going through `omarchy-menu-select`/`omarchy-menu-input`. The plain interactive CLI (no arguments) is untouched, so a keybinding-only install behaves exactly as before.

---

## PKGBUILD / AUR

The package is a `-git` package. `pkgver()` generates version dynamically:

```bash
pkgver() {
  cd "$srcdir/$pkgname"
  printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}
# Example output: r50.530cc77
```

`.SRCINFO` must be updated manually when pushing to AUR since `makepkg --printsrcinfo` requires the source to be checked out.

---

## Python Compatibility

All scripts target **Python 3.10+**. No third-party dependencies — only stdlib: `json`, `os`, `re`, `shlex`, `subprocess`, `datetime`.
