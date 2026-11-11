# Web UI and Keyboard

The web UI is served by `bezels serve` (or by the MCP server when no daemon is running) at http://localhost:4477. It shows one device at a time, or two side by side in Compare mode, with a device list, side panel (state, sensors, emulation), DevTools drawer and screenshot tray. Sessions opened by Claude Code show up here too.

![Bezels workspace](https://raw.githubusercontent.com/n1th1n-19/Bezels/main/docs/ui-audit.png)

## Keyboard basics

- Every action has a key or is in the command palette (**Ctrl/Cmd+K**).
- **?** shows the cheat sheet.
- Keys are remappable in Settings (**Ctrl/Cmd+,**) and stored in `~/.config/bezels/keymap.json`. Conflicts and browser-reserved combinations are flagged.
- Clicking a device (or pressing **Enter**) sends keystrokes to the page; **Esc** takes them back.
- `g` chords (`g e`, `g n`, …) time out after 1 second.
- "Mod" is Ctrl on Linux and Windows, Cmd on macOS.

## Default shortcuts

### General

| Key | Action |
|---|---|
| Mod+K | Command palette |
| ? | Shortcut cheat sheet |
| L | Focus URL bar |
| R | Reload device |
| Shift+R | Hard reload all (clear cache) |
| Enter | Send keys to device |
| Mod+, | Settings and keymap |
| Shift+M | Memory meter details |
| g h | Honest limits of emulation |
| Z | Full screen: hide all panels |
| g z | Browser full screen (hides browser UI too) |

### Devices

| Key | Action |
|---|---|
| ← / → | Previous / next device |
| 1 to 9 | Jump to device 1 to 9 |
| / | Search devices |
| Shift+D | Switch device set |
| V | Single ↔ Compare 2 |
| Shift+← / Shift+→ | Compare: previous / next second device |
| Shift+V | Compare: sync scroll and navigation |
| = / - / \ | Zoom in / out / fit |
| g d | New custom device |

### Device state

| Key | Action |
|---|---|
| O / Shift+O | Rotate clockwise / anticlockwise |
| F | Fold / unfold |
| Shift+F | Half-open posture (tabletop / book) |
| B | Browser bars: expanded → collapsed → PWA |
| Shift+B | Switch browser |
| T | Light / dark |
| Shift+T | Telegram Mini App on / off |
| Alt+1 / Alt+2 / Alt+3 | Telegram compact / expanded / fullscreen |
| Alt+B | Telegram BackButton press |

### Screenshots

| Key | Action |
|---|---|
| C | Copy device screenshot |
| Shift+C | Copy full-page screenshot |
| Alt+C | Framed / plain for next capture |
| S | Save PNG |
| Shift+S | Capture all (contact sheet) and copy |
| Y | Screenshot tray |
| g o | Screenshot options |

### DevTools

| Key | Action |
|---|---|
| ` | Open / close DevTools drawer |
| I | Inspect: pick an element |
| g e / g c / g n / g p / g s / g a / g u / g t | Elements / Console / Network / Performance / Storage / Accessibility / Audit / Telegram events |
| X | Clear current panel |
| Shift+N | Cycle network speed |
| Shift+W | Offline on / off |
| Shift+P | Cycle CPU throttle |
| A | Run layout audit (device) |
| Shift+A | Run layout audit (whole set) |
| g f | Fresh visit (clear storage and reload) |

### Sensors

| Key | Action |
|---|---|
| g l | Sensors panel |
| Shift+L | Location preset picker |
| Shift+Z | Timezone and language picker |
| K | Send shake event |
| Shift+E | Emulation menu |

### Claude Code

| Key | Action |
|---|---|
| g k | Show Claude Code activity |
| Shift+K | Pause / resume Claude Code control |

## Settings

Settings (**Mod+,**) include the memory budget, maximum live devices (1 to 4), idle close time, engine idle time, live view maximum fps, the keymap, and shows the screenshots folder. See [Configuration](Configuration).

## Developing the UI

The UI is Vite + React + Tailwind, built to `ui/dist` and served by the core's own HTTP server. For UI work, run `node dist/cli.js serve` in one terminal and `npm run dev:ui` in another; Vite on port 5173 proxies to the engine.
