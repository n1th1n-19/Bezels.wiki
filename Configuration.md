# Configuration

Bezels keeps its settings in a config directory and reads a few environment variables. There is nothing to configure for a first run.

## Config directory

Default: `~/.config/bezels/` (or `$XDG_CONFIG_HOME/bezels/`). Override with `BEZELS_CONFIG_DIR`.

| File | Contents | Written by |
|---|---|---|
| `config.json` | General settings (below) | Settings in the UI |
| `keymap.json` | Custom key bindings | Settings → keymap |
| `custom-devices.json` | Custom devices | **g d** in the UI |
| `audit-rules.json` | Audit rules per site origin | `audit_rules` tool, Settings |
| `helpers.json` | Helper scripts per site origin | `set_helpers` tool |
| `flows.json` | Saved flows by name | `save_flow` tool |

## `config.json`

| Key | Default | Meaning |
|---|---|---|
| `port` | 4477 | Port of the local server |
| `maxMemoryMB` | 1000 | Memory budget. Background pages are closed in least-recently-used order when over it |
| `maxLive` | 2 | Maximum devices streaming live at once |
| `idleCloseMs` | 300000 (5 min) | Close a background page after this long without use |
| `engineIdleMs` | 180000 (3 min) | Shut an engine down after this long with no contexts |
| `shotsDir` | user cache `bezels/shots` | Screenshots folder |
| `screencastFps` | 15 | Live view maximum fps |
| `favourites` | `iphone-16-pro`, `pixel-9`, `galaxy-z-fold-6`, `ipad-mini`, `laptop-1366` | Favourite devices |
| `sets` | `{ "mixed": [same five devices] }` | Custom device sets shown in the UI |

Example:

```json
{
  "maxMemoryMB": 1500,
  "maxLive": 3
}
```

## Environment variables

| Variable | Used by | Meaning |
|---|---|---|
| `BEZELS_PORT` | core | Port (overrides `config.json`; `--port` sets it too) |
| `BEZELS_MAX_MEMORY_MB` | core | Memory budget |
| `BEZELS_SHOTS_DIR` | core | Screenshots folder |
| `BEZELS_CONFIG_DIR` | core | Config directory |
| `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` | core | Base for the config and default screenshot folders on Linux |
| `BEZELS_TG_BOT_TOKEN` | core | Test bot token to sign Telegram initData. Read from the environment or from `.env` in the current directory; never saved |
| `BEZELS_DIR` | installer, `uninstall` | Install directory (default `~/.bezels`) |
| `BEZELS_SOURCE` | installer | Git URL or path to install from |
| `PLAYWRIGHT_BROWSERS_PATH` | installer, maintenance | Playwright browser cache location |
| `BEZELS_CLI` | desktop app | Path to `dist/cli.js` |

## Default screenshot folder

| OS | Folder |
|---|---|
| Linux | `~/.cache/bezels/shots` |
| macOS | `~/Library/Caches/bezels/shots` |
| Windows | `%LOCALAPPDATA%\bezels\shots` |

## Audit rules

Per-site audit rules (`minTextPx`, `minTapPx`, `ignore`, `clippedIsIntended`, `disable`) are described in [Layout Audits](Layout-Audits#rules).
