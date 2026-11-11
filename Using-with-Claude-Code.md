# Using with Claude Code

Bezels gives Claude Code an agent browser that shows pages on emulated real devices. Set it up once (see [Installation](Installation#add-the-mcp-server-to-claude-code)):

```bash
claude mcp add bezels -s user -- node ~/.bezels/dist/mcp.js
```

## Watch it work

Start the UI before asking Claude anything:

```bash
bezels serve
```

When a daemon is running, the MCP server proxies to it, so every session Claude opens appears in the UI at http://localhost:4477, and Claude's screenshots land in the same tray as yours. If no daemon is running, the MCP process runs the engine itself and serves the UI on the same port.

In the UI:

- **g k** shows Claude Code's activity (each call it made).
- **Shift+K** pauses or resumes Claude Code's control. While paused, only read-only tools work.

## The loop

1. `open(url, ["phones", "folds"])`: open the page on a set of devices.
2. `audit_all`: run the layout audit across the set.
3. Fix the CSS.
4. `audit_layout` again on the device that failed.
5. `screenshot_matrix` to confirm visually across the set.

Example request:

> Open http://localhost:3000 on phones and folds in Bezels, run audit_all, fix the layout issues, then confirm with screenshot_matrix.

## Going past the first screen

If the app changes screens without changing the URL, a URL-only audit only sees the first screen. Use a flow:

```js
run_flow({
  name: "checkout",
  url: "http://localhost:3000",
  devices: "phones,folds,tablets",
  steps: ["checkpoint home", "tap Add to cart", "wait Checkout", "checkpoint cart"],
})
```

Save it with `save_flow`, then ask Claude to re-run `run_flow({ name: "checkout" })` after every change. See [Flows](Flows).

## Tips

- **Tune the audit per site** with `audit_rules` (ignore the site shell, raise or lower `minTextPx`, disable noisy checks) so results stay useful. See [Layout Audits](Layout-Audits#rules).
- **Save shared helpers** with `set_helpers` instead of pasting the same code into every `eval`.
- **Use `fast: true`** on `screenshot` for many captures; keep framed, device-scale shots for review.
- **Check DevTools data** with `console_logs`, `network_errors` and `perf_metrics` on the focused device. Other devices only keep errors and warnings.
- **Telegram Mini Apps**: `set_state({ session, state: { telegram: { enabled: true } } })`, then `telegram_events` and `telegram_trigger`. See [Telegram Mini Apps](Telegram-Mini-Apps).

## Sessions and the live limit

Only the focused device (plus a Compare partner) is live. Other pages are frozen, and closed when idle or when memory goes over budget. A closed page reopens at the same URL and scroll position on the next call. A page is never frozen or closed while a call is using it.

If a call fails because the page navigated or reloaded mid-call (a hot reload, a redirect, a click that changed the page), the session is still open: run the call again. See [Troubleshooting](Troubleshooting).

The full tool list is in [MCP Tools Reference](MCP-Tools-Reference).
