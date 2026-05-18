# FAQ

## What is the difference between Relaunch mode and Hide mode?

**Relaunch mode** (default): When you press `SUPER+W`, the window is closed (process killed) and the launch command is saved to a history stack. `SUPER+R` relaunches the app fresh.

- ✅ Low memory usage
- ❌ App content is lost (browser re-opens empty, unsaved files are gone)
- 💡 Browsers recover tabs via their own session restore

**Hide mode**: `SUPER+W` moves the window to an invisible workspace (process stays alive). `SUPER+R` brings it back exactly as it was.

- ✅ Full state preserved — YouTube keeps playing, tabs stay open
- ✅ Instant restore (no relaunch delay)
- ❌ Uses more RAM (process stays alive in the background)

Switch at any time with `SUPER+SHIFT+ALT+R` → **Mode**.

---

## What happens to hidden windows if I reboot or the system crashes?

They are lost. In Hide mode, windows are moved to a hidden workspace — they are normal running processes. If the system shuts down, those processes are killed.

For state that must survive reboots, use **Relaunch mode** — apps restart fresh on restore, and most apps (browsers, editors) have their own session recovery.

---

## Can I save more than 5 windows?

Yes. Press `SUPER+SHIFT+ALT+R` → **⚙ Settings** → **Max windows** and enter any number ≥ 1.

Be aware that in **Hide mode**, more hidden windows means more RAM usage, since all processes stay alive.

---

## Why is btop excluded by default?

`org.omarchy.btop` (the system monitor) has no meaningful state to restore. It's a monitoring tool — just reopen it when needed. Saving it to history and relaunching it provides no benefit.

You can remove it from the exclusion list if you prefer: `SUPER+SHIFT+ALT+R` → ⚙ Settings → Exclusions → Remove entry.

---

## What does "hide workspace 99" mean?

In Hide mode, windows are moved to workspace **99** (invisible because it's so high). Hyprland supports virtually unlimited workspaces, so workspace 99 is never visible under normal use.

You can change this number in `SUPER+SHIFT+ALT+R` → ⚙ Settings → **Hide workspace**. Recommendation: use any number ≥ 50 to avoid conflicts with normal workspaces.

If you accidentally navigate to workspace 99 (e.g. via a script), you'll see your hidden windows. They won't harm anything — just navigate back.

---

## Does it work with multiple monitors?

Yes. `SUPER+R` restores windows to the **currently active workspace** (on whichever monitor is focused). This is the same behavior regardless of monitor count.

In Hide mode, the window is moved to the hide workspace silently. On restore, it comes back to the active workspace on the focused monitor.

---

## What happens when I switch from Hide to Relaunch mode?

All currently hidden windows are **closed**. Their process state cannot be used in Relaunch mode, so they are killed to free memory.

A notification shows how many windows were closed (e.g. "Mode: RELAUNCH (3 hidden windows closed)").

---

## What happens when I switch from Relaunch to Hide mode?

Nothing happens to existing history. The relaunch history stays intact but is no longer used. New `SUPER+W` presses will start hiding windows instead of saving launch commands.

---

## Can I use both modes at the same time?

No. The mode is global — all `SUPER+W` presses use the currently active mode.

---

## SUPER+W used to open the run launcher. Did I break something?

No. `SUPER+W` was Hyprland's default **killactive** binding. The installer adds an `unbind = SUPER, W` directive before registering the Window Restore binding. Your original keybinding is intentionally replaced.

If you want the old behavior back, run:
```bash
omarchy-uninstall-window-restore
```

Or use `SUPER+ALT+W` for an instant close without saving to history.

---

## How do I completely remove Window Restore?

```bash
omarchy-uninstall-window-restore
sudo pacman -R omarchy-window-restore-git
```

Or for git clone installs:
```bash
bash uninstall.sh
```

This removes all scripts, keybindings, the pacman hook, and clears the cache. `SUPER+W` returns to its default killactive behavior.
