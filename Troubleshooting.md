# Troubleshooting

## iPhone or iPad devices don't open

**`WebKit (iPhone/iPad/Safari) needs system libraries. Run: sudo apt-get install …`**

WebKit's system libraries are missing (Linux). Run the command in the message, or:

```bash
sudo npx playwright install-deps webkit
```

**`webkit is not installed. Run: npx playwright install webkit`** (or the same for `chromium`)

The browser is not downloaded. Run the command in the message. If you installed with `--no-webkit`, Apple devices are not available until you install WebKit.

## `bezels: command not found`

The launcher is in `~/.local/bin`. Add it to your `PATH`:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

From a source checkout without the installer, use `node dist/cli.js`.

## The UI says "UI not built"

The static UI in `ui/dist` is missing. Run `npm run build` in the Bezels directory.

## MCP server prints "UI not started"

When no daemon is running, the MCP server tries to serve the UI on the configured port. If that fails (for example because another program uses port 4477), it prints `bezels: UI not started (<reason>)` and the tools still work. Free the port, or set another one with `BEZELS_PORT` / `port` in `config.json` (see [Configuration](Configuration)). The MCP server, CLI and UI must use the same port to share sessions.

## "The page navigated or reloaded while it ran"

A call ran while the page changed (a hot reload, a redirect, or a click that changed the page). The session is still open; run the call again, or wait for the page to settle first.

## "The page was closed while it ran"

The page reopens automatically at its last URL on the next call; run the call again. If it keeps happening, raise `maxMemoryMB` in Settings or open fewer devices at once.

## "Claude Code control is paused by the user in Bezels"

Someone pressed **Shift+K** in the UI. Press **Shift+K** again to resume. Read-only tools keep working while paused.

## Device errors

| Message | Cause |
|---|---|
| `Unknown device or set "…". Sets: …` | The name is not a device id, display name or set. Run `bezels devices` |
| `Unknown device "…". Use list_devices.` | Unknown id |
| `No session "…". Use open() or list_sessions().` | The session was closed, or the id is wrong |
| `<device> has no <browser>. Options: …` | That browser isn't offered on that device |
| `<device> is not a foldable.` | Fold states only apply to foldables |
| `Telegram mode is off for this device.` | Call `set_state({ telegram: { enabled: true } })` first |

## `bezels shot --copy` fails

**`wl-copy not found`** or **`xclip not found`**: install the clipboard tool for your session.

```bash
sudo apt install wl-clipboard   # Wayland
sudo apt install xclip          # X11
```

## `403 forbidden origin`

The local server only accepts requests from Bezels' own UI (or from no browser at all, as with the CLI and MCP) and with a `localhost` / `127.0.0.1` Host header. Open the UI at `http://localhost:4477`, not through another hostname or a proxy.

## Some controls show "Chromium only"

WebKit has no DevTools protocol, so some emulation (network and CPU throttling, vision deficiencies, idle state, orientation override and others) is only available on Chromium devices. See [Browser Engines](Browser-Engines).

## `bezels update` refuses to run

**`Local changes in …`**: the install directory has uncommitted changes. Commit or stash them, or run `bezels update --force` (git pull still refuses conflicts).

**`Not a git install`**: Bezels came from npm. Run `npm i -g bezels@latest`.

**`Not a terminal: pass --yes to proceed.`**: maintenance commands need `--yes` when not run in a terminal.

## Installer problems

- `Unsupported OS`: on Windows, use WSL2 (Ubuntu) and run the installer there.
- `Node.js 20+ is required`: install Node.js 20 or newer.
- `No apt-get`: WebKit's system libraries must be installed by hand (`npx playwright install-deps webkit`).
- If a step fails, the installer prints the last lines of its log and the log path.

## A permission prompt appeared while Bezels was running

Bezels asks the OS for nothing: it runs headless browsers and needs no screen recording, remote-desktop, accessibility, camera or microphone access. It uses the clipboard only when you ask it to copy. A prompt like that comes from another tool.

## Still stuck

Open an issue with the bug template: https://github.com/n1th1n-19/Bezels/issues
