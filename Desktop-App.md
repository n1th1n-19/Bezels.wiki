# Desktop App

> **Status: experimental, never built or tested.** The web UI (`bezels serve` → http://localhost:4477) is the supported interface. Pull requests that get the desktop app building on Linux, macOS or Windows are welcome.

The desktop app in `desktop/` is a thin Tauri 2 window around the Bezels UI. It uses the system webview instead of bundling a browser, and adds a global shortcut that works when Bezels isn't focused.

## What it does

- Opens a window (1440×960, minimum 900×600) on `http://localhost:4477`.
- Starts `bezels serve` itself if no daemon is running. `BEZELS_CLI` overrides the path to `dist/cli.js` (default `../../dist/cli.js`, relative to `desktop/src-tauri`). It stops the daemon it started when the window closes.
- **Ctrl+Alt+C** (global): copies the focused device's framed screenshot to the clipboard.

## Building

Linux dependencies (once):

```bash
sudo apt install libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev
```

Then:

```bash
cargo install tauri-cli --version "^2" --locked
cd desktop/src-tauri && cargo tauri dev     # or: cargo tauri build
```

Build Bezels itself first (`npm run build`) so `dist/cli.js` exists.

## Files

| Path | What |
|---|---|
| `desktop/src-tauri/src/main.rs` | Starts the daemon, registers the global shortcut, calls the `copy_focused` RPC method |
| `desktop/src-tauri/tauri.conf.json` | Window and bundle settings |
| `desktop/src-tauri/capabilities/default.json` | `core:default` and `global-shortcut:default` permissions |
| `desktop/src-tauri/Cargo.toml` | Rust dependencies |
