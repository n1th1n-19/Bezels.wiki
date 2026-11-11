# Getting Started

This page assumes Bezels is installed and `bezels` is on your `PATH` (see [Installation](Installation)). From a source checkout, use `node dist/cli.js` instead of `bezels`.

## 1. Start the UI

```bash
bezels serve
```

Open http://localhost:4477. Useful options:

```bash
bezels serve --watch ../myapp/src                                  # reload every device when files change
bezels serve --open http://localhost:3000 --devices phones         # open a URL on a set right away
bezels serve --port 4478                                           # use another port
```

`--watch` ignores changes under `node_modules`, `.git`, `.next` and `dist`.

## 2. Open a page on some devices

Type a URL in the URL bar (**L** focuses it). `http://localhost:*` works. Pick devices from the device list, or switch the whole device set with **Shift+D**.

Only the focused device (plus a Compare partner) is live. Other devices are frozen and shown as snapshots until you focus them. Use **←** / **→** to move between devices, **V** to compare two side by side.

Change the device state from the keyboard:

| Key | Action |
|---|---|
| **O** / **Shift+O** | Rotate clockwise / anticlockwise |
| **F** / **Shift+F** | Fold or unfold / half-open posture (tabletop or book) |
| **B** | Browser bars: expanded → collapsed → PWA |
| **Shift+B** | Switch browser (for example Safari ↔ Chrome on iPhone) |
| **T** | Light / dark |
| **Shift+T** | Telegram Mini App mode on / off |

Press **?** for the full cheat sheet, or **Ctrl/Cmd+K** for the command palette. See [Web UI and Keyboard](Web-UI-and-Keyboard).

## 3. Audit the layout

Press **A** to audit the focused device or **Shift+A** to audit the whole set. Issues are grouped across the set. See [Layout Audits](Layout-Audits).

## 4. Take screenshots

**C** copies the focused device's screenshot to the clipboard, **S** saves it, **Shift+S** captures a contact sheet of the whole set and copies it. Files go to `~/.cache/bezels/shots/` on Linux. See [Screenshots](Screenshots).

## 5. Use the CLI

The CLI uses a running daemon when there is one (so its sessions show in the UI), otherwise it runs in-process.

```bash
bezels devices                                                         # list device ids
bezels shot http://localhost:3000 --devices phones,folds --framed --out ./shots
bezels shot http://localhost:3000 --device iphone-16-pro --framed --copy
bezels audit http://localhost:3000 --devices all --json               # exits 1 if any error-level issue is found
```

See [CLI Reference](CLI-Reference).

## 6. Let Claude Code drive it

Register the MCP server (see [Installation](Installation#add-the-mcp-server-to-claude-code)), then ask Claude Code to check your page. The intended loop:

> open localhost:3000 on `phones,folds` → `audit_all` → fix the CSS → `audit_layout` → `screenshot_matrix`

If `bezels serve` is running, you see every session Claude opens in the UI. See [Using with Claude Code](Using-with-Claude-Code).
