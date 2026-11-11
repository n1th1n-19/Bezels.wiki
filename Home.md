# Bezels

Bezels shows a web page the way it looks on a real phone, foldable, tablet, laptop or desktop, inside that device's browser. It runs real browser engines with device emulation (Chromium for Android and desktop, WebKit for iPhone and iPad) and draws the device frame around the page: browser bars, notches, Dynamic Island, home indicator, safe areas and fold hinges. Claude Code can drive it as an agent browser over MCP.

![Bezels workspace: one device at a time, issues grouped across the whole set](https://raw.githubusercontent.com/n1th1n-19/Bezels/main/docs/ui-audit.png)

## One engine, three ways in

```
            ┌────────────── core (Node + TypeScript, one process) ──────────────┐
            │ Playwright: one Chromium + one WebKit process, a context per page  │
            │ deduped pages · live limit · freeze/evict · memory budget          │
            └──────────┬────────────────────────┬───────────────────────┬────────┘
              MCP server (stdio)        Web UI (static, served         CLI
              → Claude Code             by core on :4477, WebSocket)   bezels shot/audit
```

The web UI and Claude Code see the same sessions. Every action goes through one method table, so anything an MCP tool can do, the UI can do too.

## What it does

- 66 built-in devices with a source for every size, plus custom sizes. See [Devices and Device Sets](Devices-and-Device-Sets).
- Realistic viewports: viewport = screen minus status bar minus browser bars, per orientation, bar state, fold posture and Telegram mode.
- Layout audits for overflow, overlapping text, cut-off controls, small tap targets, content under the notch or browser bars, `100vh` misuse and more. See [Layout Audits](Layout-Audits).
- Flows that replay a path through your app on every device, with screenshots and audits at checkpoints. See [Flows](Flows).
- A Telegram Mini App mode with a mock `Telegram.WebApp`. See [Telegram Mini Apps](Telegram-Mini-Apps).
- Framed screenshots and contact sheets. See [Screenshots](Screenshots).
- DevTools data (console, network, performance, storage, accessibility) and sensor emulation (location, timezone, locale, permissions, vision deficiencies).

## Start here

| Page | What it covers |
|---|---|
| [Installation](Installation) | One-line installer, manual setup, npm, adding the MCP server to Claude Code |
| [Getting Started](Getting-Started) | First run of the UI, the CLI and Claude Code |
| [Using with Claude Code](Using-with-Claude-Code) | The typical test-and-fix loop |
| [MCP Tools Reference](MCP-Tools-Reference) | Every MCP tool and its parameters |
| [CLI Reference](CLI-Reference) | Every `bezels` command and option |
| [Web UI and Keyboard](Web-UI-and-Keyboard) | The UI and its default shortcuts |
| [Browser Engines](Browser-Engines) | Chromium vs WebKit, what each emulates |
| [Configuration](Configuration) | Settings, files and environment variables |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [Architecture](Architecture) | How the pieces fit, memory rules, security |

## Limits

- iPhone and iPad run Playwright's WebKit, which is close to iOS Safari but not identical. There are no iOS-only quirks, no real address-bar animation and no keyboard resize.
- This is emulation: no real GPU, fonts or performance of the actual phone. Browser-bar heights are measured values and are marked as approximate (≈).
- Telegram mode is a mock. Do a final check in real Telegram, using the test environment and a test bot.
- For final checks, still test on one real Android device (Chrome remote debugging) and one real iPhone.

Bezels is MIT licensed. It drives Playwright (Apache-2.0) and loads axe-core (MPL-2.0) unmodified for accessibility audits. Device names belong to their makers; the frames are generic drawings, not their artwork.
