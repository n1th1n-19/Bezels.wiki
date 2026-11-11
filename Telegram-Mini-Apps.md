# Telegram Mini Apps

![Telegram Mini App mode: Telegram header and MainButton drawn by Bezels, every WebApp call logged](https://raw.githubusercontent.com/n1th1n-19/Bezels/main/docs/ui-telegram.png)

Telegram mode shows your page as a Telegram Mini App on the device. A mock `Telegram.WebApp` (Bot API 10.1) is injected before page scripts, and the page's own request for `telegram.org/js/telegram-web-app.js` is intercepted so it cannot replace the mock.

## Turning it on

- UI: **Shift+T**, or "Open in → Telegram".
- MCP: `set_state({ session, state: { telegram: { enabled: true } } })`.
- Flows: `run_flow({ ..., state: { telegram: { enabled: true } } })`.
- The `telegram` device set is a quick choice of phones: `iphone-16-pro`, `pixel-9`, `galaxy-s25`, `iphone-se`.

## Telegram settings

Set through `set_state` under `telegram`:

| Field | Values |
|---|---|
| `enabled` | `true` / `false` |
| `mode` | `compact`, `expanded` (default), `fullscreen` |
| `platform` | `ios`, `android`, `tdesktop`, `macos`, `weba`, `webk` (defaults from the device's OS) |
| `theme` | `light` (default), `dark`, `custom` |
| `version` | Mini Apps version, default `10.1` |
| `startParam` | Start parameter passed to the app |
| `language` | User language, default `en` |

UI shortcuts: **Alt+1** compact, **Alt+2** expanded, **Alt+3** fullscreen, **Alt+B** presses the BackButton. The Telegram events panel is **g t**.

Versions offered: 6.0, 6.1, 6.2, 6.4, 6.7, 6.9, 7.0, 7.2, 7.7, 7.8, 7.10, 8.0, 9.0, 9.1, 9.6, 10.0, 10.1.

## What the mock covers

- the full `--tg-*` CSS variables;
- viewport and stable height;
- safe area and content safe area per device and mode;
- MainButton, SecondaryButton, BackButton and SettingsButton, drawn by Bezels and clickable;
- popups and QR;
- CloudStorage, DeviceStorage and SecureStorage, kept in memory;
- per-version method gating: calling a method newer than the selected version is flagged.

The Telegram header and MainButton shrink the viewport like the real client; fullscreen sets the content safe area.

## initData and signing

initData is **unsigned** by default (a fake hash), so server-side validation fails on purpose. To sign it exactly like Telegram does, put a **test** bot token in the environment or in `.env` in the directory where Bezels starts:

```bash
BEZELS_TG_BOT_TOKEN=<test bot token>
```

The token is used only to sign test initData locally and is never logged or saved. Never use a production bot token.

## Inspecting and simulating

- `telegram_events({ session })` returns every `Telegram.WebApp` method the Mini App called, with arguments and unsupported flags, plus the current Telegram UI state.
- `telegram_trigger({ session, what, arg? })` simulates Telegram: `mainButton`, `secondaryButton`, `backButton`, `settingsButton`, `themeChanged`, `dragSheet`, `popup` (arg = button id), `qr` (arg = text), `activate`, `deactivate`, `close`, `reopen`. It fails if Telegram mode is off, if the MainButton is hidden, or if no popup is open.

## Audit checks

With Telegram mode on, the [layout audit](Layout-Audits) adds:

- `tg-vh`: any `vh` unit instead of `var(--tg-viewport-stable-height)` / `--tg-viewport-height`;
- `obscured`: content under the Telegram header controls (fullscreen);
- `tg-version`: methods not supported by the selected version (guard with `Telegram.WebApp.isVersionAtLeast`);
- `tg-swipes`: vertical swipes left on in an app with its own scrolling or drag gestures (call `disableVerticalSwipes()`);
- `tg-ready`: `ready()` never called.

## Limits

Telegram mode is a mock. Do a final check in real Telegram, using the test environment and a test bot. Telegram pages are never shared between devices (each gets its own page).
