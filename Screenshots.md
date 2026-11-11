# Screenshots

Per device you can capture the screen or the full page, framed (inside the device mockup) or plain, with a transparent or solid background, at CSS scale (1×) or device DPR.

![Contact sheet: Generic 360, Galaxy Z Fold 6, Galaxy Tab S9, Laptop 1366](https://raw.githubusercontent.com/n1th1n-19/Bezels/main/docs/contact-sheet.png)

## In the UI

| Key | Action |
|---|---|
| **C** | Copy the device screenshot to the clipboard |
| **Shift+C** | Copy a full-page screenshot |
| **Alt+C** | Framed / plain for the next capture |
| **S** | Save PNG |
| **Shift+S** | Capture all (contact sheet of the whole set) and copy |
| **Y** | Screenshot tray |
| **g o** | Screenshot options |

The UI copies through the browser, so no clipboard tool is needed.

## From MCP

- `screenshot({ session, fullPage?, framed?, background?, scale?, fast? })` returns a downscaled preview image (at most 768 px) plus the full-resolution PNG path.
- `screenshot_matrix({ url, devices?, fullPage?, framed? })` builds a framed contact sheet of many devices. It runs one device at a time in the background without opening sessions.

For bulk runs, `fast: true` skips the frame, device scale and thumbnail: about 30 ms per capture instead of about 300 ms.

Claude Code's captures appear in the same tray as yours.

## From the CLI

```bash
bezels shot http://localhost:3000 --devices phones,folds --framed --out ./shots   # contact sheet
bezels shot http://localhost:3000 --device iphone-16-pro --framed --copy         # one device, to the clipboard
```

See [CLI Reference](CLI-Reference#bezels-shot) for all options. `--copy` needs `wl-clipboard` (Wayland) or `xclip` (X11) on Linux.

## Where files go

Screenshots are saved to the user cache, not your project:

| OS | Default folder |
|---|---|
| Linux | `~/.cache/bezels/shots/` (or `$XDG_CACHE_HOME/bezels/shots/`) |
| macOS | `~/Library/Caches/bezels/shots/` |
| Windows | `%LOCALAPPDATA%\bezels\shots\` |

File names look like `2026-11-06_iphone-16-pro_portrait.png`. Change the folder with `BEZELS_SHOTS_DIR` or `shotsDir` in `config.json` (see [Configuration](Configuration)). `bezels shot --out ./dir` copies results where you want them. Flow output goes to a `flows/` subfolder.

`bezels cleanup --older-than N` offers to delete screenshots older than N days (default 30).

## Full screen

**Z** (or the expand button in the top bar) hides every panel: top bar, device list, side panel, DevTools and screenshot tray. The device fills the window and may grow past 100%. A small pill (device ‹ ›, rotate, copy screenshot, browser full screen, exit) fades out while the mouse is still. **g z** also hides the browser's own UI. **Esc** or **Z** brings the panels back; the mode is remembered across reloads.
