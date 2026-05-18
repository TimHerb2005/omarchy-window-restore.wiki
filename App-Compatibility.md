# App Compatibility

This page lists how different types of apps behave with Window Restore and which mode is recommended.

## Compatibility Table

| App / Type | Recommended Mode | Notes |
|---|---|---|
| **Chromium** | Relaunch | Browser session restore recovers tabs automatically |
| **Google Chrome** | Relaunch | Same as Chromium |
| **Brave** | Relaunch | Same as Chromium |
| **Firefox** | Relaunch | Session restore recovers tabs |
| **VS Code** | Relaunch | Reopens last workspace automatically |
| **Zed** | Relaunch | Reopens last session |
| **Spotify** | Hide ⭐ | Music keeps playing while hidden |
| **YouTube (browser tab)** | Hide ⭐ | Video keeps playing while hidden |
| **PWAs** (Teams, ChatGPT, etc.) | Relaunch | URL is saved — app reopens to the correct page |
| **AppImages** (TablePlus, etc.) | Relaunch | Supported since v1.8.0 |
| **Electron apps** | Relaunch | Most reopen last state on their own |
| **Terminals** | Exclude | Session state can't be restored — better to just open a new one |
| **btop** | Exclude *(default)* | No meaningful state to restore — excluded by default |
| **Video players** (mpv, VLC) | Hide | Keeps position and playback |
| **Image viewers** | Relaunch or Hide | Depends on whether file path is stable |

⭐ = Hide mode is especially useful here

## Window Classes for Exclusions

To find the window class of any open app:

```bash
# Class of the currently focused window
hyprctl activewindow -j | jq '.class'

# Classes of all open windows
hyprctl clients -j | jq -r '.[].class'
```

Common window classes:

| App | Window Class |
|---|---|
| Chromium | `chromium` |
| Google Chrome | `google-chrome` |
| Brave | `brave-browser` |
| Microsoft Edge | `microsoft-edge` |
| Firefox | `firefox` |
| VS Code | `code` |
| Alacritty | `Alacritty` |
| Kitty | `kitty` |
| Ghostty | `com.mitchellh.ghostty` |
| Spotify | `spotify` |
| btop (Omarchy) | `org.omarchy.btop` |
| Teams (PWA) | `chrome-teams.cloud.microsoft__-Default` |
| ChatGPT (PWA) | `chrome-chatgpt.com__-Default` |

## Adding an App to the Exclusion List

1. Press `SUPER+SHIFT+ALT+R` → **⚙ Settings** → **Exclusions**
2. Choose **Pick from open windows** (easiest) or **Enter app ID manually**
3. The app will be closed normally with `SUPER+W` but not saved to history

## PWA Window Classes

PWAs installed via Chromium follow this pattern:
```
chrome-{domain}__-Default
```

Examples:
- `https://teams.cloud.microsoft/` → `chrome-teams.cloud.microsoft__-Default`
- `https://chatgpt.com/` → `chrome-chatgpt.com__-Default`

Window Restore automatically detects PWA classes and saves the correct URL as the restore command.
