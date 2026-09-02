# Troubleshooting

## "No windows in history" notification

**Relaunch mode:** The app was on the exclusion list, or the window had no valid launch command (e.g. a background Chromium helper process).

**Hide mode:** No windows are currently hidden on the hide workspace.

**Fix:**
1. Press `SUPER+D` → check current mode
2. Press `SUPER+D` → ⚙ Settings → Exclusion list — check if the app is excluded
3. Try closing a window with `SUPER+W`, then restoring with `SUPER+R`

---

## App restores as a wrong/generic command

Some apps (Chromium, Brave, etc.) share a single process for all windows. The script detects them by window **class** and maps to the correct launcher:

- `chromium` → `omarchy-launch-browser`
- `chrome-*-Default` → `omarchy-launch-webapp <url>` (PWA)

If your browser opens but not the right URL, that's normal for Relaunch mode — the browser's own session restore will recover tabs.

---

## AppImage error: "Path /tmp/.mount_... does not exist"

This was a bug fixed in **v1.8.0**. AppImages mount to a temporary path at runtime — that path disappears after the app closes.

**Fix:** Update to v1.9.0 or later:
```bash
yay -Syu omarchy-window-restore-git
```

The fix reads the real AppImage path from `$APPIMAGE` environment variable instead of the mount point.

---

## SUPER+D and SUPER+ALT+R do nothing (SUPER+W / SUPER+R still work)

This was a bug fixed in **v1.14.0**. Omarchy "Quattro" removed Walker as the
system menu and replaced it with a native Quickshell menu — the
`omarchy-launch-walker` command that the settings and picker menus depended
on no longer exists on Quattro, so both menus silently failed while the
non-menu bindings (close/restore, which don't open a menu) kept working.

**Fix:** Update to v1.14.0 or later:
```bash
yay -Syu omarchy-window-restore-git   # AUR install
# or
cd omarchy-window-restore && git pull && bash install.sh   # git-clone install
```
No keybinding changes are needed — this only touches how the menus are drawn internally (`omarchy-menu-select`/`omarchy-menu-input` instead of Walker).

---

## Keybinding does not respond

1. Check if the binding is active:
   - Press `SUPER+K` → search for "Restore" or "Close window"
   - Or run: `hyprctl -j binds | python3 -c "import json,sys; [print(b['key'],b.get('description','')) for b in json.load(sys.stdin)]"`

2. Check the keybindings file. Since Omarchy "Quattro" (Hyprland 0.56+),
   Hyprland loads `bindings.lua` instead of `bindings.conf` when
   `~/.config/hypr/hyprland.lua` exists — check whichever one applies:
   ```bash
   grep -A20 "Window Restore" ~/.config/hypr/bindings.lua   # Quattro
   grep -A20 "Window Restore" ~/.config/hypr/bindings.conf  # older Omarchy
   ```

3. Re-run the installer (idempotent — safe to run again):
   ```bash
   omarchy-install-window-restore
   ```

---

## Hidden window disappeared after reboot/suspend

**This is expected behavior.** In Hide mode, windows are moved to workspace 99 (or your configured hide workspace). When the system restarts, all running processes — including hidden windows — are gone.

For persistent state across reboots, use **Relaunch mode** instead (apps relaunch fresh on restore).

---

## Window restored to the wrong workspace

In Hide mode, `SUPER+R` restores the window to the **currently active workspace** using `movetoworkspace e+0`. If you're on workspace 3 when you restore, the window goes to workspace 3.

This is intentional — restore always brings the window to where you are.

---

## Debugging: Run a script manually

Run any script directly in a terminal to see errors:

```bash
# Test close (closes the currently focused window)
python3 ~/.local/bin/hypr-close-window

# Test restore
python3 ~/.local/bin/hypr-restore-window

# Test settings menu
python3 ~/.local/bin/hypr-restore-settings
```

---

## Generate a bug report

Press `SUPER+D` → **🐛 Create bug report**

A file is generated in `~/Downloads/` with:
- Package, Omarchy and Hyprland versions
- All config values
- Current mode
- App class names in history/hidden lists (no URLs or personal data)

Attach this file when [opening an issue](https://github.com/TimHerb2005/omarchy-window-restore/issues/new?template=bug_report.md).
