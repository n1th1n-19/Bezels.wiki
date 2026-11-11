# Architecture

Bezels is one Node + TypeScript process (the core) with three front doors: the MCP server, the web UI and the CLI.

```
            ┌────────────── core (Node + TypeScript, one process) ──────────────┐
            │ Playwright: one Chromium + one WebKit process, a context per page  │
            │ deduped pages · live limit · freeze/evict · memory budget          │
            └──────────┬────────────────────────┬───────────────────────┬────────┘
              MCP server (stdio)        Web UI (static, served         CLI
              → Claude Code             by core on :4477, WebSocket)   bezels shot/audit
```

## One method table

Every action goes through one method table in `src/core/rpc.ts`. The UI calls it over WebSocket, the MCP server and CLI call it directly in-process or over HTTP (`POST /rpc`) to a running daemon. So anything an MCP tool can do, the UI can do too.

When the MCP server or the CLI starts, it checks `GET /health` on the configured port:

- **Daemon running:** it forwards calls to the daemon, and sessions show up in the UI.
- **No daemon:** it runs the core in-process. The MCP server also serves the UI on the port.

## Source layout

| Path | What |
|---|---|
| `src/shared/devices.ts` | 66 devices with a source per entry (`npm run devices:json` → `devices.json`), device sets, engine choice |
| `src/shared/layout.ts` | The realism rule: viewport = screen − status bar − browser bars, per orientation, bars, fold and Telegram |
| `src/shared/frame.ts` | SVG device frames, shared by the UI and the screenshot compositor |
| `src/shared/keymap.ts` | Every command and its default key |
| `src/shared/telegram.ts` | Mini Apps versions, minimum version per method, theme presets |
| `src/core/engine.ts` | One browser per engine, launched lazily, shut down when idle |
| `src/core/host.ts` | One browser context + page: emulation, input, screencast, DevTools buffers |
| `src/core/core.ts` | Sessions, dedupe, live limit, budget, captures, audits, sensors, Telegram |
| `src/core/inpage.ts` | Scripts that run in the page: audit, inspect, overlays, breakpoints, storage, Web Vitals |
| `src/core/flow.ts` | Flow runner, steps, checkpoints, report |
| `src/core/telegram.ts` | Mock `Telegram.WebApp` and initData signing |
| `src/core/rpc.ts` | The method table |
| `src/core/config.ts` | Config, keymap, custom devices, audit rules, helpers, flows on disk |
| `src/server.ts` | HTTP server: static UI, `/rpc`, `/ws`, `/shots`, `/snap`, `/health` |
| `src/mcp.ts` | MCP server and tool definitions |
| `src/cli.ts` | The `bezels` command |
| `src/maint.ts` | `update`, `cleanup`, `uninstall`, `stop` |
| `ui/src` | Web UI (Vite + React + Tailwind), built to `ui/dist` |
| `desktop/` | Experimental Tauri wrapper |
| `install.sh` | One-line installer |
| `bench/` | Memory benchmark baselines |
| `test/fixture/` | Pages with planted layout bugs for the end-to-end tests |

## Sessions and pages

- A **session** is one device in the list. A **host** is the browser context and page behind it.
- Sessions with the same device context, viewport, state and URL share one host (dedupe). Telegram sessions never share.
- Changing state on a shared session, or switching engine, detaches it into its own page.

## Memory rules

- One browser per engine. WebKit launches only when an Apple device opens, and an engine shuts down after 3 minutes with no contexts.
- Only the focused device (plus the Compare partner) is live. Others are frozen with `Page.setWebLifecycleState`, then closed when idle or when over `maxMemoryMB`, in least-recently-used order. A closed page reopens at the same URL and scroll position.
- Pages a call is using are marked busy and are never frozen or closed mid-call.
- `screenshot_matrix` and `audit_all` run one device at a time, with one context per config group, resizing between devices.
- Captures are streamed to disk. The tray loads 120 px thumbnails, and MCP replies carry a preview of at most 768 px plus the full-resolution path.
- DevTools data is collected only for the focused device, in capped ring buffers (1,000 console lines, 500 requests). Response bodies are fetched on demand.
- The memory meter uses PSS from `/proc`, so Chromium's shared pages aren't double-counted. Open it with **Shift+M**; `stats` returns the same numbers.

`npm run bench` covers idle, one live device and a 10-device matrix. It fails if a scenario exceeds the target or regresses more than 15% against `bench/baseline.json`. Reference numbers from the README:

| Scenario | Peak | Target |
|---|---|---|
| Idle | 88 MB | 150 MB |
| 1 live device | 240 MB | 500 MB |
| 10-device matrix | 388 MB | 1000 MB |

## Security

Bezels runs a local server that can open URLs, run JavaScript in the emulated pages, read their storage and cookies, and write screenshots to disk. Treat it like a local dev server with remote-control powers.

- It binds to `127.0.0.1` only.
- `/rpc` and the WebSocket reject requests whose `Origin` isn't Bezels' own UI (the CLI and MCP send no Origin). A foreign `Host` header is rejected too, which blocks DNS rebinding.
- Pages under test are untrusted. Values they pass to Telegram APIs (colours, button text, popup text) are validated or escaped before they reach the UI or the frame SVG.
- No telemetry.
- `BEZELS_TG_BOT_TOKEN` is used only to sign test initData locally and is never logged or saved.
- Bezels asks the OS for no permissions. It uses the clipboard only when you ask it to copy.

Report vulnerabilities privately through **GitHub → Security → Report a vulnerability**, not in a public issue. See `SECURITY.md` in the repository.

## Design decisions

| Problem | Decision |
|---|---|
| WebKit has no screencast | Chromium streams via CDP `Page.startScreencast` (capped at 15 fps). WebKit is polled with JPEG screenshots, about 6 fps after input and 1 fps when idle; frames are skipped while one is in flight and dropped if unchanged. |
| WebKit has no CDP | Playwright's cross-engine API where one exists; everything else is marked **Chromium only** in the UI. Safe areas are approximated by rewriting `env(safe-area-inset-*)` rules; timezone and locale changes rebuild the context. |
| Dedupe rarely triggers | Android uses Chrome's reduced user agent, so same-size phones share one page. |
| Static UI | Vite + React + Tailwind built to `ui/dist` and served by the core's HTTP server: no second dev server at runtime. |
