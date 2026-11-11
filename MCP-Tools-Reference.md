# MCP Tools Reference

The MCP server is named `bezels` and talks over stdio. Every tool calls the same method table the UI uses. Errors come back as tool errors with a message that says what happened and what to do.

Common parameters:

- **`session`**: a session id returned by `open` (for example `s3-iphone-16-pro`), or a device id if only one session uses that device. Some tools accept `"all"`.
- **`devices`**: a device id, a set name, or a mix, as a comma-separated string or an array. Sets: `phones`, `iphones`, `android`, `folds`, `tablets`, `laptops`, `desktop`, `breakpoints`, `telegram`, `all`. See [Devices and Device Sets](Devices-and-Device-Sets).

## Tools at a glance

| Area | Tools |
|---|---|
| Devices and sessions | `list_devices`, `list_sessions`, `open`, `navigate`, `reload`, `set_state`, `close` |
| Capture | `screenshot`, `screenshot_matrix` |
| Input | `interact`, `eval` |
| Audits | `audit_layout`, `audit_all`, `audit_rules`, `a11y_audit` |
| Flows | `run_flow`, `save_flow`, `list_flows`, `set_helpers` |
| DevTools | `console_logs`, `network_errors`, `network_log`, `request_detail`, `inspect`, `perf_metrics`, `storage`, `network_block` |
| Sensors and emulation | `set_location`, `set_emulation` |
| Telegram | `telegram_events`, `telegram_trigger` |
| App | `stats` |

## Devices and sessions

### `list_devices`
List device ids with screen size (CSS px), DPR and browsers.

| Parameter | Type | Notes |
|---|---|---|
| `category` | `phone` \| `foldable` \| `tablet` \| `laptop` \| `desktop` \| `custom` | Optional filter |

### `list_sessions`
Open sessions (yours and the user's) with URL, state, viewport and issue counts. No parameters.

### `open`
Open a URL on one or many devices. `http://localhost:*` works. Returns, per device, the session id, device name, engine, viewport and any sessions it shares a page with. Devices beyond the live limit start as lazy background pages.

| Parameter | Type | Notes |
|---|---|---|
| `url` | string | Required |
| `devices` | devices | Required |
| `state` | object | Optional: `orientation` (`portrait`, `landscape-left`, `landscape-right`, `portrait-upside-down`), `bars` (`expanded`, `collapsed`, `pwa`), `colorScheme` (`light`, `dark`) |

### `navigate`
Navigate one session, or `"all"`, to a URL.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Default `"all"` |
| `url` | string | Required |

### `reload`
Reload a session or `"all"`.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Default `"all"` |
| `hard` | boolean | Clear the cache |

### `set_state`
Change device state. All fields are optional.

| Field | Values |
|---|---|
| `orientation` | `portrait`, `landscape-left`, `landscape-right`, `portrait-upside-down` |
| `fold` | `folded`, `unfolded`, `tabletop`, `book` (foldables only) |
| `bars` | `expanded`, `collapsed`, `pwa` |
| `browser` | `safari`, `chrome`, `samsung`, `edge` (must be one the device offers) |
| `colorScheme` | `light`, `dark` |
| `reducedMotion` | boolean |
| `network` | `none`, `fast4g`, `slow4g`, `3g`, `offline` |
| `cpu` | number (throttle rate, for example 1, 4, 6) |
| `width` | number or null (custom viewport width) |
| `telegram` | `{ enabled, mode, platform, theme, version, startParam, language }`; see [Telegram Mini Apps](Telegram-Mini-Apps) |

Parameters: `session` (required), `state` (object).

### `close`
Close a session, or `"all"`.

| Parameter | Type |
|---|---|
| `session` | string |

## Capture

### `screenshot`
Screenshot one device. Returns a downscaled preview image and the full-resolution PNG path. The capture also appears in the user's screenshot tray.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `fullPage` | boolean | Full page instead of the screen |
| `framed` | boolean | Composite the device mockup around it |
| `background` | `transparent` \| `solid` | |
| `scale` | `css` \| `device` | 1× or device DPR |
| `fast` | boolean | Bulk mode: plain, CSS scale, no thumbnail |

### `screenshot_matrix`
Contact sheet of many devices (framed). Runs one device at a time in the background without opening sessions. Returns a preview and the path.

| Parameter | Type | Notes |
|---|---|---|
| `url` | string | Required |
| `devices` | devices | Default `phones` |
| `category` | string | Alternative to `devices` |
| `fullPage` | boolean | |
| `framed` | boolean | |

## Input

### `interact`
Act on the page at a CSS selector or at x,y (viewport CSS px). Touch devices get real touch events.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `action` | object | Required. `type` is one of `tap`, `longpress`, `swipe`, `scroll`, `type`, `press`, `pinch`, `hover`, `back`, `forward`, `goto` |

`action` fields by type:

| Type | Fields |
|---|---|
| `tap`, `hover` | `selector` or `x`, `y` |
| `longpress` | `selector` or `x`, `y`; `ms` |
| `swipe` | `x1`, `y1`, `x2`, `y2` |
| `scroll` | `dx`, `dy`, or `to` (`top`, `bottom` or a number) |
| `type` | `text`, optional `selector` |
| `press` | `key` |
| `pinch` | `x`, `y`, `scale` |
| `goto` | `url` |
| `back`, `forward` | none |

### `eval`
Run JavaScript in the page and return the JSON result. Statements with `return` or `await` are wrapped in an async function. Helpers on `window.bezels`: `tap(textOrSelector)`, `waitFor(textOrSelector, ms)`, `find`, `text`, `visible`, `inView`, `rect`, `overlap(a, b)`, `sleep(ms)`, and `checkpoint(name)`, which screenshots and audits the device mid-script (results come back with the eval result). Saved `set_helpers` code is also available.

| Parameter | Type |
|---|---|
| `session` | string |
| `js` | string |

## Audits

See [Layout Audits](Layout-Audits) for every check and rule.

### `audit_layout`
Layout issues on one device as JSON. Uses the saved `audit_rules` for the site.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `rules` | object | Optional one-off override |

### `audit_all`
Run the layout audit across many devices (one at a time, in the background). Returns issues per device.

| Parameter | Type | Notes |
|---|---|---|
| `url` | string | Required |
| `devices` | devices | Default `phones` |
| `rules` | object | Optional override |

### `audit_rules`
Get or save audit rules for a site. Rules are stored per origin and used by every audit of that site.

| Parameter | Type | Notes |
|---|---|---|
| `target` | string | A session id or a URL of the site |
| `rules` | object \| null | Omit to read; an object to save (merged); `null` to reset to defaults |

Rule fields: `minTextPx` (default 12), `minTapPx` (default 44), `ignore` (selectors), `clippedIsIntended` (default true), `disable` (check types).

### `a11y_audit`
axe-core accessibility audit, including colour contrast.

| Parameter | Type |
|---|---|
| `session` | string |

## Flows

See [Flows](Flows).

### `run_flow`
Replay a flow on many devices, one at a time, each in a fresh page. At every checkpoint it takes a screenshot and runs the layout audit. Returns per-device pass/fail, the failing step, issues per checkpoint, a framed contact sheet per checkpoint (previews of the first two are attached), and `report.html`.

| Parameter | Type | Notes |
|---|---|---|
| `name` | string | Name of a saved flow, or a name for this run |
| `url` | string | Start URL |
| `devices` | devices | Default `phones` |
| `steps` | array | Strings or objects |
| `state` | object | Device state for every device |
| `rules` | object | Audit rule override |
| `timeoutMs` | number | Per-step timeout, default 15000 |

Pass `url` and `steps`, or the `name` of a saved flow (`url`, `devices` and `steps` override it).

### `save_flow`
Save a flow by name so `run_flow({ name })` can re-run it.

Parameters: `name`, `url`, `steps` (required), `devices`, `state`, `rules`, `timeoutMs` (optional).

### `list_flows`
Saved flows. No parameters.

### `set_helpers`
Save a helper script for a site. It runs on every page load of that origin, in every session and flow.

| Parameter | Type | Notes |
|---|---|---|
| `target` | string | Session id or URL |
| `js` | string \| null | `null` removes it |

## DevTools

### `console_logs`
Console messages. The focused device collects all levels; other devices collect errors and warnings.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `level` | `log` \| `info` \| `warning` \| `warn` \| `error` \| `debug` | Optional |
| `text` | string | Filter |
| `limit` | number | |

### `network_errors`
Failed requests and HTTP status 400 or above. Parameter: `session`.

### `network_log`
Request table.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `type` | string | `fetch`, `xhr`, `js`, `css`, `img`, `font`, `doc`, `ws` |
| `text` | string | Filter |
| `limit` | number | |

### `request_detail`
Headers, payload, response body (fetched on demand) and timing for one request.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | |
| `id` | number | Request id from `network_log` |

### `inspect`
Element at a selector (or x,y): box model, computed styles, matching CSS rules with the media and container queries that apply, and accessible name. Highlights it on the device.

Parameters: `session`, `selector` or `x`, `y`.

### `perf_metrics`
Web Vitals (LCP, CLS, INP, TTFB, FCP), long tasks and Chromium metrics (JS heap, nodes, layouts). Parameter: `session`.

### `storage`
localStorage, sessionStorage, cookies, IndexedDB and Cache Storage.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `op` | `list` \| `set` \| `remove` \| `clear` \| `fresh` | `fresh` clears everything and reloads |
| `area` | `local` \| `session` \| `cookies` \| `indexedDB` \| `cache` \| `all` | |
| `key` | string | |
| `value` | string | |

### `network_block`
Block requests matching URL globs (for example `"**/*.woff2"`). An empty list clears the block.

| Parameter | Type |
|---|---|
| `session` | string |
| `patterns` | string[] |

## Sensors and emulation

### `set_location`
Emulate geolocation.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | Required |
| `lat`, `lng`, `accuracy` | number | Coordinates |
| `city` | string | A preset city (matched by prefix) |
| `unavailable` | boolean | Location unavailable |
| `autoTimezone` | boolean | Also set timezone and locale from the city |

Preset cities: Bengaluru, Mumbai, Delhi, Chennai, London, Berlin, New York, San Francisco, São Paulo, Dubai, Singapore, Tokyo, Sydney.

### `set_emulation`
Set any of these in `emulation` (an object):

| Key | Values |
|---|---|
| `timezone` | IANA name |
| `locale` | for example `en-IN`, `hi-IN` |
| `orientation` | |
| `sensors` | `{ alpha, beta, gamma }` |
| `permissions` | `{ location \| camera \| microphone \| notifications \| clipboard: allow \| ask \| block }` |
| `vision` | `protanopia`, `deuteranopia`, `tritanopia`, `achromatopsia`, `blurredVision`, `none` |
| `cpu`, `network` | |
| `forcedColors`, `print`, `touch` | boolean |
| `idle` | `active`, `idle`, `locked` |
| `battery` | 0 to 1 |
| `userAgent` | string |
| `cacheDisabled` | boolean |
| `blocked` | URL globs |

Parameters: `session`, `emulation`. Some of these are Chromium only; see [Browser Engines](Browser-Engines).

## Telegram

### `telegram_events`
Every `Telegram.WebApp` method the Mini App called (with arguments and unsupported flags), plus the current Telegram UI state. Parameter: `session`.

### `telegram_trigger`
Simulate Telegram.

| Parameter | Type | Notes |
|---|---|---|
| `session` | string | |
| `what` | string | `mainButton`, `secondaryButton`, `backButton`, `settingsButton`, `themeChanged`, `dragSheet`, `popup`, `qr`, `activate`, `deactivate`, `close`, `reopen` |
| `arg` | string | Button id for `popup`, text for `qr` |

## App

### `stats`
Memory: PSS per engine, Node, total versus budget; live and frozen sessions. No parameters.

## Pausing Claude

The user can pause Claude Code's control in the UI with **Shift+K**. While paused, every tool except the read-only ones fails with a message saying control is paused. Read-only tools that keep working: `list_devices`, `list_sessions`, `console_logs`, `network_errors`, `network_log`, `request_detail`, `stats`, `telegram_events`, `perf_metrics`, `audit_rules`, `list_flows`.
